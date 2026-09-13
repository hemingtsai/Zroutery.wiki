# Zroutery Wiki

Welcome to the Zroutery documentation hub!

## What is Zroutery?

Zroutery is a local LLM proxy: it aggregates several providers behind **one** local endpoint, speaks
four client dialects, translates everything into a single canonical intermediate representation (IR),
and then picks an upstream model by tier, routing policy, health and budget.

```
Client ──┬─ POST /v1/messages           (Anthropic Messages)
         ├─ POST /v1/chat/completions   (OpenAI Chat Completions)
         ├─ POST /v1/responses          (OpenAI Responses)
         └─ POST /v1/generateContent    (Gemini generateContent)
                    │
              Unified IR + routing policy + failover
                    │
         ┌──────────┴──────────┐
    DeepSeek (OpenAI compat)   Anthropic / OpenAI / Ollama / vLLM / Gemini …
```

The desktop build is a macOS menu-bar app: it lives in the menu bar, has no Dock icon, and closing
the window does not quit it.

## Key Features

### Ingress and translation

- **Four client dialects**: Anthropic Messages, OpenAI Chat Completions, OpenAI Responses, Gemini `generateContent`
- **Canonical IR**: 4 decoders + 4 encoders (8 conversions) instead of N×M
- **Streaming state machines**: a dedicated SSE parser and encoder per dialect
- **Request rectifiers**: `thinking_signature`, `media_fallback`, `thinking_budget`

### Models and routing

- **Four tiers**: `fast` / `standard` / `reasoning` / `frontier` — always assigned by you, never guessed
- **Virtual model ids**: `fast-class` and friends, plus Anthropic- and OpenAI-style `*-class` aliases
- **Naming styles**: `internal` / `anthropic` / `openai`
- **Five in-tier strategies**: `priority` / `weighted_random` / `round_robin` / `lowest_latency` / `balanced` (election)
- **Routing policy engine**: match on client and request shape, with hard requirements, soft preferences and fallback actions
- **Dedicated classifier pool**: Auto Mode side queries get their own candidate list
- **Failure classification and failover**: ten failure classes deciding retry, health and circuit attribution
- **Circuit breaker**: three states (Closed → Open → HalfOpen)
- **Runtime observations**: unified health, latency and cost signals with freshness weighting
- **Statistics**: EWMA and percentile estimates per (provider, model)

### Cost and guardrails

- **Budgets**: global / provider / tier scope, daily or monthly, reject or degrade on breach
- **Persistent ledger**: `spend.json`, so limits survive restarts
- **Cost estimation**: accounted per currency, with separate cache-hit pricing
- **Balance probes**: 5 built-in presets plus a custom probe

### Media and generation

- **Vision fallback**: images are described by a vision model and replaced with text, via a preflight
  and a reactive path
- **Responses store**: `/v1/responses` results can be fetched, deleted and cancelled

### Security

- Listens on `127.0.0.1` and requires a token by default; tokens are compared in constant time
- The token never enters the frontend; API keys are read from the OS keychain only
- Upstream error bodies are never leaked to clients; upstream 3xx redirects are refused

## Library Components (not yet wired into the desktop app)

`zroutery-core` also contains components that are implemented and tested but not currently consumed
by the desktop app:

- **ML routing** (cargo feature `ml`, off by default): 32-dimensional features, four online models,
  a training dataset, an evaluation framework and a decision coordinator
- **Account component** (cargo feature `account`, off by default): account status derivation and a
  NewAPI adapter
- **Config migration and agent takeover**: `migration.rs`, `agent_takeover.rs`
- **Session affinity**: `session.rs` (thresholds are hard-coded; the server does not consume it yet)

See [Architecture](Architecture-EN.md) for what each module does.

## Quick Navigation

- [Getting Started](Getting-Started-EN.md) - Installation, first run, connecting clients
- [Configuration](Configuration-EN.md) - Full configuration reference and UI settings
- [Routing](Routing-EN.md) - Tiers, strategies, election, classifier, observations, breaker
- [API Endpoints](API-EN.md) - Endpoints, auth, errors and response headers
- [Architecture](Architecture-EN.md) - Modules, request pipeline, protocol conversion, development

## Requirements

- Rust 1.80+
- Node 20+
- pnpm
- Xcode Command Line Tools (macOS)

## Project Structure

```
crates/zroutery-core/     Protocol conversion, model registry, routing, policy, billing, budget,
                          HTTP service (no GUI dependencies)
  src/ir/                 Canonical IR and the Responses store
  src/protocol/           anthropic / openai / responses / gemini dialects and their SSE handling
  src/router.rs           Candidate planning, health, breaker, failover
  src/policy.rs           Routing policy engine (matchers / requirements / preference / fallback)
  src/election.rs         Scores and orders a tier's members by latency and price (pure functions)
  src/observation.rs      Runtime observation signals and freshness
  src/stats_ext.rs        EWMA and percentile estimators
  src/classifier.rs       Auto Mode side-query detection and verdict parsing
  src/failure.rs          Failure classification contract
  src/billing.rs          Price calculation and balance probes
  src/budget.rs           Spend ledger and limit verdicts
  src/rectifier/          Request rectifiers
  src/media/              Media collection, vision description, in-place replacement
  src/ml/                 Online routing models (feature `ml`)
  src/account/            Account component (feature `account`)
  src/migration.rs        Config migration
  src/agent_takeover.rs   Agent takeover
  src/server/             axum routes, auth, request pipeline
src-tauri/                Desktop shell: menu bar, keychain, config persistence, Tauri commands
ui/                       React + TypeScript dashboard
scripts/                  End-to-end smoke test and UI layout test
```

## Version and License

- Current version: 0.8.0
- License: MIT
