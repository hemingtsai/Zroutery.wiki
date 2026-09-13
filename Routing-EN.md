# Routing and Policy

Routing in Zroutery has four layers: **resolve the model → plan candidates → try each candidate →
write back observations**. This page walks those layers, then covers how budgets and failure
classification feed into them.

## The Full Path of a Request

```
1. Parse the HTTP body into the IR (decode_request)
2. Classifier detection → RequestKind::{Main, Side(AutoMode)}
3. Build a TaskProfile and ClientContext (user-agent / x-zroutery-client / x-zroutery-application)
4. resolve_policy → zero or one RoutingPolicy
5. registry.resolve(model) → Resolution::{Direct, Tier}
     Direct: the client named an exact id/alias → policy is skipped, plan() is used
     Tier  : the client named a *-class or matched the heuristic → plan_with_policy() if a
             policy matched, else plan()
6. Budget check apply_budgets → Allow / Degrade / Reject
7. Plan the candidate list
8. For each candidate:
     a. Vision preflight (candidate lacks vision and the request carries images → describe and replace)
     b. Fetch the key, encode for the upstream dialect (classifier requests use EncodeMode::Classifier)
     c. Half-open permit via allow_request()
     d. Send the upstream request
9. On failure, FailureClass decides whether to move to the next candidate
10. Accounting, health, observations, statistics
```

**Step 2 looks only at request shape, never at the model name**: classifier queries frequently share a
model name with the main conversation, so detection scores a combination of parameters and content —
temperature 0, `max_tokens` 64, `stop_sequences` containing `</block>`, and classifier prompt markers.

## Tiers

Models belong to one of four tiers, and **the tier is always assigned by you**:

| Tier | Role | Virtual id | Anthropic-style name | OpenAI-style name |
| --- | --- | --- | --- | --- |
| `fast` | Cheapest and fastest, simple tasks | `fast-class` | Haiku | Luna |
| `standard` | Balanced workhorse | `standard-class` | Sonnet | Terra |
| `reasoning` | Strongest reasoning, complex tasks | `reasoning-class` | Opus | Sol |
| `frontier` | Pushing the capability boundary | `frontier-class` | Fable | Astra |

`routing.naming_style` affects **display** and virtual-id styling only, not resolution: the `*-class`
aliases of all three styles resolve (`haiku-class`, `sonnet-class`, `opus-class`, `fable-class`,
`luna-class`, `terra-class`, `sol-class`, `astra-class`).

### The Resolution Ladder

```
1. Exact id or alias (one hash lookup; a disabled model errors with "(disabled)")
2. *-class virtual id
3. routing.client_aliases
4. Claude-name heuristic (when match_claude_names is on)
5. routing.unknown_model_fallback
6. Error::UnknownModel
```

A client window modifier (`claude-opus-4-8[1m]`, a bracketed suffix of up to 8 ASCII alphanumerics) is
stripped first and the ladder re-run on the bare name; the original string still appears in logs and
responses.

The heuristic matches prefixes first, then substrings:

| Word | Maps to |
| --- | --- |
| `opus`, `reasoning` | `reasoning` |
| `sonnet`, `standard` | `standard` |
| `haiku`, `fast` | `fast` |
| `fable`, `frontier` | `frontier` |

## In-Tier Strategies

How a model is picked inside a tier is set by `routing.strategy`:

| Strategy | Behaviour |
| --- | --- |
| **Balanced (election)** | Ordered by measured latency plus price; see below |
| `priority` | Lowest priority number first; equals break randomly by weight |
| `weighted_random` | Random distribution by weight |
| `round_robin` | Rotates, ignoring priority |
| `lowest_latency` | Whoever has been historically faster |

### Election (Balanced)

The problem with hand-ranked priorities is that which of three models in a tier should be the default
depends on their price and speed *today*, and neither is visible in a config file. So Balanced runs an
**election**:

1. Send a **1-token** minimal request to every member of each tier and measure the round trip;
2. Score latency and price together, then **pin the order**;
3. Keep using that order until the next election.

It is **not recomputed per request**. Elections run:

- at startup (`routing.elect_on_start`, on by default);
- when you click **Rerun** in the UI;
- via `zroutery-headless --elect`, which prints the order and exits.

Scoring (`routing.scoring`) makes a few deliberate choices:

- **Every axis is scored as "how many times worse than the best in the tier"** (1.0 is best), so
  ratios survive: being 50× more expensive outweighs being 2× slower, instead of both collapsing into
  "a bit worse". Each axis caps at 100× — otherwise "free vs paid" is infinite and the other axis
  could never speak; capping also avoids dividing by zero for free models.
- **Price only participates when every responding member has a price and the currencies match.**
  There is no honest way to compare 2 CNY with 3 USD, so instead it degrades to latency-only and
  **says so in the UI** rather than quietly inventing a number.
- Prices are per million tokens, so a **reference request** is needed first
  (`reference_input_tokens` / `reference_output_tokens`, 1000 / 500 by default).
- `price_weight` and `latency_weight` both default to 0.5.
- Models whose probe failed rank last with no score, keeping their error.
- A complete tie falls back to the hand-set priority, then to the id, so two runs agree.

Models the election has never seen (added later, or silent at the time) rank behind the ones it has,
ordered by priority — a new model is usable immediately but never quietly inherits a top slot it has
not been measured for. The probe goes through the normal encoding path, so it doubles as fresh health
signal and is recorded as such.

## Capability Filtering

`routing.capability_filter` (on by default) filters candidates by what the request needs.

`routing.strict_capability_filter` (off by **default**) decides how "this model did not declare the
capability" is read:

- **off** (default): a `false` in `capabilities` means **"unknown"**, and does not reject the candidate;
- **on**: a `false` means **"unsupported"**, and does reject it.

In other words, capability declarations are a tiebreaker rather than a gate by default. That is
deliberate: most providers do not tell you everything their models can do.

## The Routing Policy Engine

`routing.policies` holds a set of policies, each with four parts:

| Part | Role |
| --- | --- |
| `matchers` | **Which requests** the policy applies to |
| `requirements` | Hard constraints; a candidate that fails them is out |
| `preference` | Soft preferences; they score candidates |
| `fallback` | What to do when no candidate is left |

### Task Profile

Policy matching is driven by a profile derived from the request itself:

- `complexity`: `simple` / `standard` (default) / `complex` / `frontier`
  - `frontier`: context > 200k **and** thinking enabled **and** tools present
  - `complex`: thinking enabled **or** total tokens > 100k
  - `standard`: total tokens > 10k **or** tools present
  - otherwise `simple`
- `task_type`: `tool_use` when tools are present, `vision` when images are, otherwise `chat`
- `context_tokens`, `estimated_output_tokens` (from `max_tokens`, assumed 4096 when absent)
- `streaming`, `has_tools`, `has_vision`, `required_capabilities`

`suggested_tier()` maps complexity to a tier: `frontier`→`frontier`, `complex`→`reasoning`,
`standard`→`standard`, `simple`→`fast`.

### Matchers

The `type` tag selects the kind:

| `type` | Value | Meaning |
| --- | --- | --- |
| `client` | string | Client identifier |
| `application` | string | Matches the `x-zroutery-application` header |
| `model_prefix` | string | Prefix of the requested model name |
| `streaming` | bool | Whether streaming is required |
| `has_tools` | bool | Whether tools are present |
| `has_vision` | bool | Whether images are present |
| `min_complexity` | complexity | Minimum complexity |
| `task_type` | task type | Task type |

**An empty `matchers` list means "always matches"** (that is what the default policy does).

### Hard Requirements

```json
{
  "required_capabilities": ["vision"],
  "strict_capabilities": false,
  "min_tier": "standard",
  "max_tier": "frontier",
  "allowed_providers": [],
  "forbidden_providers": [],
  "allowed_models": [],
  "forbidden_models": []
}
```

Rejections are recorded as a `RejectionReason`: `missing_capability:<capability>`, `below_min_tier`,
`above_max_tier`, `unknown_tier`, `provider_forbidden`, `provider_not_allowed`, `model_forbidden`,
`model_not_allowed`, `circuit_open`.

Note that once a tier bound is set, **a candidate with an unknown tier is rejected**
(`unknown_tier`); with no bounds it is unaffected.

### Soft Preferences

```json
{
  "preferred_tier": "standard",
  "health_weight": 0.2,
  "latency_weight": 0.2,
  "cost_weight": 0.2,
  "priority_weight": 0.2,
  "tier_weight": 0.2
}
```

Five axes are each normalised to `[0,1]` and averaged by weight (a total weight of 0 scores 0):

| Axis | Score |
| --- | --- |
| health | Observed health, clamped to `[0,1]` |
| latency | 1.0 when latency ≤ 0, otherwise `min(1000 / ms, 1.0)` |
| cost | With full pricing and a task profile, the reference-request cost; otherwise `min(10 / avg per Mtok, 1.0)`; 0.5 when pricing is missing |
| priority | 1.0 when `priority ≤ 0`, otherwise `1 - priority/100` |
| tier | `1 - tier distance/3`, or 0.5 when either side is missing |

`preferred_tier` is the anchor for the tier distance.

> Small trap: with no `preference` block at all, `cost_weight` effectively defaults to **0.1**; as soon
> as any part of the block is present, missing weights default to **0.2**.

### Fallback Actions

| `action` | Behaviour |
| --- | --- |
| `reject` | Refuse outright |
| `escalate` | Move up a tier (on by default, `max_steps` 2) |
| `degrade` | Move down a tier (on by default, `max_steps` 2) |
| `ignore_requirements` | Ignore the hard constraints |

The default when unspecified is `escalate` (`enabled: true`, `max_steps: 2`).

### Client Profiles

```json
{
  "clients": [
    {
      "id": "claude-code",
      "name": "Claude Code",
      "policy_id": "long-context",
      "matchers": [{"type": "user_agent", "value": "claude-cli"}]
    }
  ]
}
```

`ClientMatcher` supports `user_agent` (case-insensitive substring), `api_key_prefix` (prefix),
`header` (case-insensitive name, exact value), `model_prefix` and `client_id`.

**An empty `matchers` list never matches** — the exact opposite of `RoutingPolicy`, and deliberately so,
to avoid a catch-all.

### Resolution Order

Exactly one policy applies per request:

```
1. The policy named by the first matching client profile (if that policy is enabled)
2. The first policy whose matchers all pass
3. The policy named by policies.default_policy (if enabled)
4. The built-in default policy (prefers standard, falls back by escalating)
```

### Decision Trace

Every routing decision leaves a `RouteDecision`: a `decision_id`, a timestamp, the task profile
summary, the matched `policy_id` and `client_id`, per-candidate eligibility / rejection reason /
score, the selected candidate, the fallback chain and reason, plus a `policy_revision`
(policy id, enabled flag, and content hashes of the requirements and preference) so you can reproduce
"why did it pick that at the time".

## Classifier Routing (Auto Mode)

Before running Bash or Edit, Claude Code's Auto Mode sends a separate **side query**: a very small
decision request asking the model to answer `<block>yes|no</block>`. Zroutery detects it and routes it
to a **dedicated candidate pool**:

```json
"classifier": {
  "enabled": true,
  "strategy": "priority",
  "failover": true,
  "max_attempts": 2,
  "candidates": [
    {"model": "zai-glm-5.3", "priority": 10},
    {"model": "deepseek-deepseek-v4", "priority": 20}
  ],
  "detection": {"enabled": true, "minimum_confidence": 0.85}
}
```

Boundaries worth knowing:

- **Candidates reference existing models.** Provider, key, protocol, pricing and health are all reused;
  there is no second provider configuration.
- **Main requests never enter the classifier pool, and classifier requests never enter the main pool** —
  an invariant locked down by integration tests.
- **Model health is shared between the pools**: a provider that is down is down. Request statistics are
  split by `main` / `auto_mode` so "the review step is slow" and "the model is slow" stay
  distinguishable.
- **The verdict protocol must be preserved**: `stop_sequences` stays an array across dialects, and
  provider compatibility quirks (such as `drop_stop`) do not apply to classifier requests.
- **Fail closed**: if every candidate fails, or the response carries no `<block>` verdict, the error is
  returned to Claude Code as-is and it falls back to asking a human. Zroutery never translates
  "looks safe" into an approval — the output parser takes no part in the decision.
- **Budgets do not apply to classifier requests**: a review query should not be blocked by your spend cap.
- Signatures are configurable, so a new Claude Code version is a config change in
  `detection.signatures`, not a release.

## Failure Classification and Health

### FailureClass

Ten classes, each deciding four things: whether it affects observations, whether it affects the
breaker, whether it can be retried, and whether it can move to another candidate (plus whether the
provider is at fault).

| Class | Observation | Breaker | Retryable | Fallback | Provider fault |
| --- | --- | --- | --- | --- | --- |
| `Transport` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `Timeout` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `ProviderUnavailable` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `Unknown` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `RateLimit` | ✓ | ✗ | ✓ | ✓ | ✗ |
| `Protocol` | ✓ | ✓ | ✗ | ✓ | ✓ |
| `Capability` | ✗ | ✗ | ✗ | ✓ | ✗ |
| `Authentication` | ✗ | ✗ | ✗ | ✗ | ✗ |
| `InvalidRequest` | ✗ | ✗ | ✗ | ✗ | ✗ |
| `ClientCancelled` | ✗ | ✗ | ✗ | ✗ | ✗ |

### Circuit Breaker

Three states: **Closed** (normal) → **Open** (tripped) → **HalfOpen** (probe) → Closed.

```json
{
  "failure_threshold": 4,
  "success_threshold": 2,
  "timeout_secs": 60,
  "error_rate_threshold": 0.6,
  "min_requests": 10
}
```

- `failure_threshold` consecutive failures trips it;
- an error rate above `error_rate_threshold`, once `min_requests` samples exist, also trips it;
- `timeout_secs` after tripping it goes half-open, admitting **one probe at a time**;
- `success_threshold` consecutive successes in half-open return it to closed.

When every candidate is circuit-broken, one fallback call is still attempted, marked with the
`x-zroutery-degraded: 1` response header.

### Runtime Observations

Health, latency and cost are unified into signals carrying a **freshness**:

| Freshness | Age | Weight |
| --- | --- | --- |
| `Fresh` | < 30 s | 1.0 |
| `Recent` | < 5 min | 0.8 |
| `Stale` | < 30 min | 0.4 |
| `Unknown` | older or never | 0.1 |

Health is `Healthy` / `Degraded` / `Unavailable` / `Unknown`, derived from **recent** behaviour:
five consecutive failures make it `Unavailable`, two make it `Degraded`. So the short-term state can
disagree with the cumulative rate — 8 successes and 2 failures gives a 0.8 success rate but a
`Degraded` state.

Observations are keyed by **(provider, model)**: the same model on two providers is two independent
records. `get_best(model_id)` returns whichever has the higher health score.

### Statistics

Two separate stores, neither replacing the other:

- **Request log** (`stats.rs`): an in-memory ring buffer for the UI, 500 entries by default, gone when
  the process exits;
- **Lifetime stats** (`stats_ext.rs`): one record per (provider, model), with success/failure counts,
  latency EWMA (α = 0.3), p50/p95 percentiles (a 500-sample ring buffer, nearest-rank, no
  interpolation), and failure counts by `FailureClass`.

## How Budgets Intervene

Budgets are checked **before** candidate planning, with three outcomes:

| Outcome | Behaviour |
| --- | --- |
| `Allow` | Continue normally |
| `Degrade { to, because }` | Re-plan at a cheaper tier (at most one degrade per tier; looping back becomes a rejection) |
| `Reject { because }` | Return 402 naming the limit that was hit |

Three things shape the behaviour:

- **A request's cost is only known once it finishes**, so a budget is a line-crossing detector rather
  than a pre-authorisation: the request that crosses the line completes and the next one is stopped,
  bounding overshoot to one request.
- **Spend is persisted** (`spend.json`), on a 10-second timer and at shutdown, so a hard kill loses
  seconds at most.
- **Currencies are never converted.** A USD budget counts USD spend only; a limit whose currency your
  models never bill in will never fire, and validation warns about it.

Degrading cannot route around a limit: the cheaper tier's own budget still applies. A request stopped
by a budget is not retried, not failed over, and does not count against model health — retrying would
spend the money that was just refused.

## Sessions and ML (Library Components)

Both are implemented and tested, but **not currently wired into the desktop app's serving path**:

- **Session affinity** (`session.rs`): three modes, `free` / `sticky` / `pinned`. A context of ≥ 100k
  tokens is `pinned`; ≥ 2 requests is `sticky` (`pinned` wins); three consecutive failures unpin.
  The three thresholds are **hard-coded** in `SessionStore::new()` with no config field.
- **ML routing** (cargo feature `ml`, off by default): a 32-dimensional feature vector, four online
  models (success / latency / TTFT / cost), a training dataset, an evaluation framework (log loss,
  Brier, MAE/RMSE, A/B comparison), and a decision coordinator (session constraint > switch cap >
  utility > hysteresis). Defaults are `switch_threshold` 0.1 and at most 5 switches per session.
  Enable it with `cargo test -p zroutery-core --features ml`, or by turning the feature on for the
  `src-tauri` dependency.
