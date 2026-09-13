# Architecture

## Project Structure

```
crates/zroutery-core/     Protocol conversion, model registry, routing, policy, billing, budget,
                          HTTP service (no GUI dependencies)
  src/ir/                 Canonical IR (mod.rs) plus the Responses store (response.rs)
  src/protocol/           anthropic / openai / responses / gemini dialects and their SSE state
                          machines, plus reasoning_bridge.rs (thinking across dialects)
  src/router.rs           Candidate planning, health, breaker, failover
  src/election.rs         Scores and orders a tier's members by latency and price (pure functions)
  src/policy.rs           Routing policy engine (matchers / requirements / preference / fallback /
                          decision trace)
  src/observation.rs      Runtime observation signals (health, latency, cost) and freshness
  src/stats_ext.rs        EWMA and percentile estimators, failure counts by class
  src/stats.rs            In-memory request log (for the UI)
  src/classifier.rs       Auto Mode side-query detection and verdict parsing
  src/failure.rs          Failure classification contract (FailureClass and its impact)
  src/query.rs            Request intent (main / side query)
  src/billing.rs          Price calculation (per currency), balance probes and presets
  src/budget.rs           Spend ledger (persisted) and limit verdicts: reject or degrade
  src/config.rs           Providers, model identity and id derivation, routing policy,
                          config normalisation and validation
  src/registry.rs         Model id resolution: id/alias in one hash, tier member tables precomputed
  src/rectifier/          Request rectifiers (thinking signature / media fallback / thinking budget)
  src/media/              Media collection (collect), vision description (vision), in-place
                          replacement (transform)
  src/upstream.rs         Upstream HTTP client
  src/circuit_breaker.rs  Three-state circuit breaker (Closed → Open → HalfOpen)
  src/sync.rs             Poison-tolerant lock wrapper (one thread panic must not take down the proxy)
  src/server/mod.rs       axum routes, auth, body limit, CORS, error mapping
  src/server/pipeline.rs  Per-request candidate polling, billing accounting, SSE pipeline
  src/ml/                 Online routing models (cargo feature `ml`, off by default)
  src/account/            Account component (cargo feature `account`, off by default)
  src/migration.rs        State machine for migrating from an external router
  src/agent_takeover.rs   Adopt/release lifecycle for configuration field ownership
  src/outcome.rs          The factual model of one request (attempts, final status)
  src/feedback.rs         Feedback signals and evaluation samples
  src/session.rs          Session affinity (hard-coded thresholds; not consumed by the server yet)

src-tauri/                Desktop shell: menu bar, keychain, config persistence, Tauri commands
  src/commands.rs         22 Tauri commands
  src/ccswitch.rs         Importing providers from CC Switch
  src/store.rs            Atomic reads/writes and permissions for config.json / spend.json
  src/secrets.rs          Keychain backend
  src/tray.rs             Menu-bar tray
  src/bin/headless.rs     Headless binary (--elect / --balances)

ui/                       React + TypeScript dashboard
  src/pages/              overview / models / providers / routing / activity / settings
  src/i18n.tsx            Chinese and English (persisted in localStorage)

scripts/                  smoke_test.py (end to end), ui_layout_test.py (layout), make_icons.py
.github/workflows/        ci.yml (clippy + test + workspace check), commit-lint.yml
docs/development/         Development record (workflow, history treatment map, tag remap)
```

## Data Flow

```
Client ──┬─ POST /v1/messages           (Anthropic dialect)
         ├─ POST /v1/chat/completions   (OpenAI dialect)
         ├─ POST /v1/responses          (OpenAI Responses dialect)
         └─ POST /v1/generateContent    (Gemini dialect)
                    │
          decode → canonical IR → routing and policy → encode
                    │
         ┌──────────┴──────────┐
    DeepSeek (OpenAI compat)   Anthropic / OpenAI / Ollama / vLLM / Gemini …
```

### Request Processing Flow

1. **Receive**: parse the HTTP body, authenticate, enforce the body limit (32 MiB by default; anything
   larger is refused with 413 before reaching an upstream).
2. **Protocol conversion**: decode the inbound dialect into the canonical IR.
3. **Intent**: the classifier decides whether this is a side query (Auto Mode) or a main request —
   based on request shape, not the model name.
4. **Profile and context**: build a `TaskProfile` and `ClientContext` (user-agent,
   `x-zroutery-client`, `x-zroutery-application`) and resolve the single matching routing policy.
5. **Model resolution**: exact id/alias → `*-class` virtual id → client aliases → Claude-name
   heuristic → `unknown_model_fallback`. This yields `Direct` (an exact model — policy is skipped) or
   `Tier` (routed by tier).
6. **Budget check**: allow, degrade, or reject with 402. Classifier requests skip budgets.
7. **Candidate planning**: `plan` / `plan_with_policy` / `plan_classifier` produce an ordered list,
   taking tier membership, policy constraints, health and preference scoring, and breaker state into
   account.
8. **Per-candidate attempt**:
   - vision preflight (describe and replace images when the candidate cannot see them);
   - fetch the key and encode for the upstream dialect;
   - half-open permit from the breaker (one probe at a time);
   - send the upstream request.
9. **Response handling**: rectify, re-encode for the client dialect, account the cost, update health
   and observations, write statistics.
10. **Failure handling**: `FailureClass` decides whether to retry the same candidate (the rectifier
    path), move to the next candidate, or pass the error straight through.

## The Canonical IR and the Dialects

There is one internal representation, with one decoder and one encoder per dialect:

```
Anthropic ─┐                    ┌─ Anthropic
OpenAI    ─┼─→  canonical IR ─→ ┼─ OpenAI
Responses ─┤                    ├─ Responses
Gemini    ─┘                    └─ Gemini
```

That is 8 conversions instead of 16 (the N×M problem). Streaming has its own `StreamParser` /
`StreamEncoder` implementations per dialect, over an Anthropic-style `index`-based event model.

### Core Data Structures

```rust
pub struct ChatRequest {
    pub model: String,
    pub system: Vec<SystemPart>,
    pub messages: Vec<Message>,
    pub max_tokens: Option<u32>,
    pub temperature: Option<f64>,
    pub top_p: Option<f64>,
    pub top_k: Option<u32>,
    pub stop_sequences: Vec<String>,
    pub stream: bool,
    pub tools: Vec<ToolDef>,
    pub tool_choice: Option<ToolChoice>,
    pub thinking: Option<ThinkingConfig>,
    pub metadata_user: Option<String>,
    pub passthrough: Map<String, Value>,
    pub source_dialect: Dialect,
    pub unsupported_content_policy: UnsupportedContentPolicy,
    pub required_capabilities: Vec<Capability>,
}
```

`ContentBlock` covers `Text` / `Thinking` / `RedactedThinking` / `Image` / `Document` / `ToolUse` /
`ToolResult` / `File` / `Audio` / `Video` / `Citation` / `Annotation`. `StopReason` is `EndTurn` /
`MaxTokens` / `StopSequence` / `ToolUse` / `Refusal` / `Unknown`. `Usage` carries
`cache_read_tokens` / `cache_write_tokens` / `reasoning_tokens`.

Models:

```rust
pub struct ModelEntry {
    pub provider_id: String,
    pub upstream_model: String,
    pub tier: Option<ModelTier>,      // fast | standard | reasoning | frontier
    pub capabilities: ModelCapabilities,
    pub priority: i32,
    pub weight: u32,
    pub enabled: bool,
    pub display_name: Option<String>,
    pub aliases: Vec<String>,
    pub max_output_tokens: Option<u32>,
    pub pricing: Option<Pricing>,
}
```

Candidates:

```rust
pub struct Candidate {
    pub exposed_id: String,
    pub entry: ModelEntry,
    pub provider: ProviderConfig,
    pub degraded: bool,
}
```

## Media and Vision Fallback

```
request with images → collect (find every image slot)
                    → describe each one with the vision model (DESCRIBE_PROMPT, max_tokens 512, temp 0)
                    → transform::replace substitutes "[Image description: …]" in place
```

Two trigger paths:

- **preflight**: the chosen candidate lacks the `vision` capability and the request has images — swap
  before calling;
- **reactive**: the upstream explicitly rejected media (400/415/422/501 plus an error body containing
  image/vision/multimodal plus unsupported/not supported/text only) and images remain untransformed.

The whole operation has a **hard 30-second timeout**, after which remaining images degrade to the
placeholder. A single failed description affects only that image. Only `Image` blocks (both in messages
and inside tool results) participate; documents, audio and video do not.

## Request Rectifiers

When an upstream errors, Zroutery first tries to **repair the same candidate** before moving on. Three
rectifiers are tried in a fixed order, up to 3 rounds each, and this path deliberately **does not count
against the breaker** (a repaired request is no credit to the candidate, and a failed repair is no
fault of its own):

| Rectifier | Repairs |
| --- | --- |
| `thinking_signature` | Anthropic thinking-signature errors: strips every thinking/redacted_thinking block and every `signature` field |
| `media_fallback` | A provider rejecting images: replaces image blocks with a text placeholder |
| `thinking_budget` | An over-large thinking budget: halves `budget_tokens` with a floor of 1024 |

Rectifiers operate on the **encoded** wire structure, so they are dialect-specific.

## Security Design

- Listens on `127.0.0.1` by default and requires `x-api-key` or `Authorization: Bearer <token>`;
  switching to `0.0.0.0` lets anyone on the network spend your key, and the UI warns in red.
- Token comparison is constant time, avoiding timing leaks.
- **The token never enters the frontend**: the UI sees only the last four characters; Reveal fetches it
  once, and Copy writes to the clipboard from Rust.
- **API keys are read from the OS credential store only**; `ZROUTERY_KEY_*` environment variables are
  honoured by `zroutery-headless` alone, because environment variables are visible to anything on the
  machine and end up in crash reports and CI logs.
- The config and ledger are written with **0600** and the directory is **0700** when created; writes
  are atomic (temp file + fsync + rename).
- **Upstream 3xx redirects are not followed**: reqwest strips `Authorization` across hosts but not
  custom headers, and Anthropic keys ride in `x-api-key`, so following a redirect would leak the key.
- **Upstream error bodies never reach clients**: they see a status summary; the body (truncated to 2000
  characters) goes to the log only.
- The body limit is 32 MiB by default; anything larger is refused at the gateway rather than forwarded.
- CORS is off by default; turning it on with an empty origin list warns in red, and a populated list
  restricts both methods and headers to what the two APIs actually use.
- Request logs live in memory only (a ring buffer) and vanish with the process; the config file
  contains no secrets.

## Concurrency Model

- A `tokio` async runtime.
- `AppState` holds `RwLock<Arc<Registry>>` (configuration plus precomputed tables, swapped together),
  `Arc<Router>`, `Arc<Stats>`, `Upstream`, `Arc<dyn SecretStore>`, `RwLock<Ledger>`,
  `ledger_dirty: AtomicBool` and a `response_store: ResponseStore`.
- `sync.rs` offers **poison-tolerant** lock wrappers: one panicking thread must not make the lock
  permanently unavailable to the whole proxy.
- Breaker state and health use interior mutability plus atomics — read-heavy, write-light.
- The ledger uses a dirty flag and is flushed by the desktop layer on a 10-second timer rather than a
  file write per request.

## Testing Strategy

- **Unit tests**: pure functions (election scoring, policy matching, failure classification, billing,
  rectifiers).
- **Integration tests**: more than twenty files under `crates/zroutery-core/tests/`, covering protocol
  golden files (`protocol_golden_test.rs`), routing policy (`routing_policy_test.rs`), the tier
  contract, observations, evaluation, model identity, accounts, vision, Gemini, Responses, the
  breaker, and end to end.
- **End-to-end smoke**: `pnpm smoke` starts a fake provider and drives the real binary over real HTTP.
- **UI layout tests**: `pnpm test:layout` first self-checks its own assertion logic (`--self-test`),
  then measures real control heights and baselines in headless Chromium.

Test counts: about **900** with default features, about **1160** with all features (including `ml` and
`account`).

## Development Conventions

### Commands

```sh
pnpm install      # installs the Tauri CLI and frontend dependencies
pnpm dev          # development mode (hot reload)
pnpm build        # produces target/release/bundle/{macos,dmg}
pnpm test         # cargo test --workspace
pnpm smoke        # end-to-end smoke test
pnpm test:layout  # UI layout test
```

> The DMG step inside `pnpm build` uses `hdiutil` and Finder, so it needs a normal desktop session.
> For just the `.app`, use `pnpm tauri build --bundles app`.

### Commit Message Convention

Every commit must be `<type>(<scope>): <summary>`:

- `type`: `feat` | `fix` | `refactor` | `test` | `perf` | `docs` | `build` | `ci` | `chore`
- `scope`: `core` | `router` | `protocol` | `policy` | `runtime` | `ml` | `account` |
  `provider` | `integration` | `tauri` | `workflow` | `repo`
- `summary`: lowercase start, imperative, at most 72 characters, no trailing period

A commit message describes only the change the commit introduces. Do not copy task prompts, roadmaps,
gate reports, test transcripts or future-stage plans into commit messages — that belongs in
`docs/development/`. CI's `commit-lint` workflow checks every commit in a pull request.

### CI

| Workflow | Trigger | Contents |
| --- | --- | --- |
| `ci` | push / PR to `main` | `core` job (ubuntu): `cargo clippy -p zroutery-core --all-features -- -D warnings` plus `cargo test -p zroutery-core --all-features`; `desktop` job (macOS): `cargo check --workspace` |
| `commit-lint` | PRs to `main` only | Validates the subject and body of every commit in the PR |

## Library Components (not wired into the desktop app)

These modules are implemented and tested but are **not** consumed by the serving path or the desktop
commands. Think of them as the public library surface of `zroutery-core`:

| Module | Purpose | Feature |
| --- | --- | --- |
| `ml/` | Online routing models: 32 features, four linear/logistic models, a dataset, evaluation, a decision coordinator | `ml` (off by default) |
| `account/` | Account identity, status, quota, usage and rate-limit tracking; a `newapi` adapter | `account` (off by default); `newapi` implies `account` |
| `migration.rs` | Migration state machine from an external router: `Detected → Prepared → Verified → Switched → Completed`, with snapshots, rollback and recovery | none |
| `agent_takeover.rs` | Ownership lifecycle for configuration fields: `Verified → Adopted → Released`, with external-modification detection, conflict resolution and Claude/Codex/Gemini adapters | none |
| `session.rs` | Session affinity: `free` / `sticky` / `pinned` | none |
| `outcome.rs` / `feedback.rs` | The factual per-request model and feedback signals (the ML data source) | none |

By contrast, `policy.rs` (routing policy), `observation.rs` and `stats_ext.rs` **are** wired in: the
policy is resolved in `server/pipeline.rs`, and observations and statistics feed health and scoring in
`router.rs`.

## Known Documentation Drift

A few in-code comments lag behind the implementation; watch for these when reading the source:

- The `ir/mod.rs` and `protocol/mod.rs` module comments still say "two decoders / two encoders", but
  there are four dialects.
- `ir/response.rs` mentions `GET /input_items`, but no such route exists.
- `F_STAT_TOTAL_REQUESTS` is documented as `log2(count + 1) / 20.0`; the implementation computes
  `log2(count) / 20.0`.
