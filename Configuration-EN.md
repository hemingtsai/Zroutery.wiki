# Configuration Guide

## The config file

The configuration is a single JSON file, located by priority:

| Platform | Path |
| --- | --- |
| Any (override) | `$ZROUTERY_CONFIG_DIR/config.json` |
| macOS | `~/Library/Application Support/app.zroutery.desktop/config.json` |
| Windows | `%APPDATA%\app.zroutery.desktop\config.json` |
| Linux | `~/.config/app.zroutery.desktop/config.json` |

Next to it lives **`spend.json`**, the spend ledger. The config is written with **0600**
permissions, and the directory is set to 0700 when it has to be **created** (if you set
`ZROUTERY_CONFIG_DIR` explicitly, your own directory permissions are left alone). A corrupt config
is preserved as `config.broken.json` and defaults are loaded.

**Secrets are not in the config file.** A provider only stores a `key_ref`; the actual API key lives
in the OS credential store (service name `app.zroutery.desktop` — Keychain on macOS, Credential
Manager on Windows). Only `zroutery-headless` additionally honours `ZROUTERY_KEY_<REF>` environment
variables (`provider:deepseek` → `ZROUTERY_KEY_PROVIDER_DEEPSEEK`); the GUI never reads them.

`auth_token` is the local access token, generated on first run as `zr-<uuid>`. Snapshots handed to
the UI always blank `auth_token` and expose only `token_hint` (the last four characters); sending it
back empty means "keep the current one".

## Three-Step Configuration

The UI splits configuration into three steps.

### 1. Providers

Add a provider: name (the id is slugified automatically), dialect, base URL, API key.
**Fetch models** pulls the upstream catalogue — if the catalogue carries prices
(OpenRouter-style per-token strings), they are converted to per-million-token values for you.

The Providers page also lets you edit a provider, check its balance, import from **CC Switch**, and
remove it.

### 2. Models

Give each model a **tier**. **The tier is always yours to choose; Zroutery never guesses.** A model
without a tier can still be called by its exact id, but it takes no part in `*-class` routing and the
UI keeps reminding you.

A model's detail panel holds: display name, priority, weight, aliases, max_output_tokens, capability
toggles (vision / tools / thinking), and pricing (currency plus input / output / cache-read /
cache-write, all per million tokens).

### 3. Routing

Choose the in-tier strategy, failover attempts, breaker thresholds and the election switch.
See [Routing](Routing-EN.md).

## Full Configuration Structure

Every field and its default:

```json
{
  "server": {
    "host": "127.0.0.1",
    "port": 8787,
    "require_auth": true,
    "auth_token": "",
    "autostart": true,
    "allow_cors": false,
    "cors_origins": [],
    "max_body_mib": 32,
    "log_limit": 500,
    "bypass_proxy": false
  },
  "routing": {
    "strategy": "priority",
    "failover": true,
    "max_attempts": 3,
    "circuit_breaker": {
      "failure_threshold": 4,
      "success_threshold": 2,
      "timeout_secs": 60,
      "error_rate_threshold": 0.6,
      "min_requests": 10
    },
    "rectifier": {
      "enabled": true,
      "thinking_signature": true,
      "media_fallback": true,
      "thinking_budget": true
    },
    "unknown_model_fallback": null,
    "client_aliases": {},
    "match_claude_names": true,
    "scoring": {
      "price_weight": 0.5,
      "latency_weight": 0.5,
      "reference_input_tokens": 1000,
      "reference_output_tokens": 500
    },
    "elect_on_start": true,
    "naming_style": "internal",
    "capability_filter": true,
    "strict_capability_filter": false,
    "policies": {
      "policies": [],
      "default_policy": null,
      "clients": []
    }
  },
  "classifier": {
    "enabled": false,
    "strategy": "priority",
    "failover": true,
    "max_attempts": 2,
    "candidates": [],
    "detection": {
      "enabled": true,
      "minimum_confidence": 0.85,
      "builtins": {
        "anthropic_beta": true,
        "xml_classifier_signature": true,
        "model_1m_signature": true
      },
      "signatures": []
    }
  },
  "vision": {
    "enabled": false,
    "model": null,
    "placeholder": "[Unsupported Image]"
  },
  "window": {
    "launch_on_login": false,
    "silent_start": false,
    "keep_in_tray": true
  },
  "providers": [],
  "models": [],
  "budgets": []
}
```

## `server`

| Field | Default | Meaning |
| --- | --- | --- |
| `host` | `127.0.0.1` | Listen address. A non-loopback value raises the `server.exposed` warning |
| `port` | `8787` | |
| `require_auth` | `true` | With this off, anything that can reach the port can spend your credit |
| `auth_token` | `""` | Filled with `zr-<uuid>` on load; auth on with a blank token is a `server.empty_token` error |
| `autostart` | `true` | Start the proxy when the desktop app launches |
| `allow_cors` | `false` | |
| `cors_origins` | `[]` | CORS on with an empty list raises the `server.cors_any_origin` warning |
| `max_body_mib` | `32` | Clamped to 1–512 on load |
| `log_limit` | `500` | In-memory ring-buffer log lines; gone when the process exits |
| `bypass_proxy` | `false` | Ignore the system proxy (also `ZROUTERY_NO_PROXY`) |

## `routing`

| Field | Default | Meaning |
| --- | --- | --- |
| `strategy` | `priority` | `priority` / `weighted_random` / `round_robin` / `lowest_latency` / `balanced` |
| `failover` | `true` | Move to the next candidate on failure |
| `max_attempts` | `3` | Candidates tried per request |
| `elect_on_start` | `true` | `balanced` only: run one election at startup |
| `naming_style` | `internal` | `internal` / `anthropic` / `openai` — display and virtual-id style only |
| `match_claude_names` | `true` | Map opus/sonnet/haiku-style words in a model name to a tier |
| `capability_filter` | `true` | Filter candidates by the capabilities the request needs |
| `strict_capability_filter` | `false` | A declared `false` counts as "unknown" instead of "unsupported", so it does not reject by default |
| `client_aliases` | `{}` | Client name → tier, e.g. `{"claude-sonnet-4-5-20250929": "standard"}` |
| `unknown_model_fallback` | `null` | Tier to fall back to for an unrecognised model name |
| `scoring` | see below | Election scoring parameters |
| `policies` | empty | The routing policy engine; see [Routing](Routing-EN.md) |

`circuit_breaker`:

```json
{
  "failure_threshold": 4,
  "success_threshold": 2,
  "timeout_secs": 60,
  "error_rate_threshold": 0.6,
  "min_requests": 10
}
```

> ⚠️ These fields carry **no** individual serde defaults: once you write the `circuit_breaker` key you
> must supply all five. Omitting the key entirely uses the defaults above.

`rectifier`: four switches — `enabled` (master), `thinking_signature`, `media_fallback`,
`thinking_budget` — all `true` by default.

`scoring`:

| Field | Default | Meaning |
| --- | --- | --- |
| `price_weight` | `0.5` | Price weight |
| `latency_weight` | `0.5` | Latency weight |
| `reference_input_tokens` | `1000` | Reference request input tokens |
| `reference_output_tokens` | `500` | Reference request output tokens |

**Deprecated but still read**: `break_after_failures` and `cooldown_secs` are folded into
`circuit_breaker.failure_threshold` / `.timeout_secs` on load and are not written back.

## `classifier` (Auto Mode routing)

Off by default. When on, detected side queries go to a **dedicated candidate pool**.

| Field | Default |
| --- | --- |
| `enabled` | `false` |
| `strategy` | `priority` |
| `failover` | `true` |
| `max_attempts` | `2` |
| `candidates` | `[]` |
| `detection.enabled` | `true` |
| `detection.minimum_confidence` | `0.85` |
| `detection.signatures` | `[]` |

A candidate references an **existing model** (exposed id or alias) and reuses its provider, secret,
protocol, pricing and health:

```json
{"model": "zai-glm-5.3", "priority": 10, "enabled": true}
```

Built-in signatures are hard-coded, not configured: `claude-auto-mode-stage-1`
(`max_tokens` 64, temperature 0, stop containing `</block>`) and `claude-auto-mode-stage-2`
(4096, temperature 0). Custom signatures go in `detection.signatures`:

```json
{"name": "my-stage-1", "max_tokens": 64, "temperature": 0.0,
 "stop_sequence": "</block>", "system_contains": ["security monitor for autonomous AI coding agents"]}
```

## `vision` (image fallback)

```json
{"enabled": false, "model": null, "placeholder": "[Unsupported Image]"}
```

`model` is the exposed id or alias of an existing model that declares the `vision` capability.

> ⚠️ `placeholder` also has **no** serde default: `"vision": {}` fails to parse. Either omit the whole
> key or supply the placeholder.

## `window` (window behaviour)

| Field | Default | Meaning |
| --- | --- | --- |
| `launch_on_login` | `false` | Start at login |
| `silent_start` | `false` | Do not open the window at launch (macOS never does anyway) |
| `keep_in_tray` | `true` | The close button hides instead of quitting |

## `providers`

```json
{
  "id": "deepseek",
  "name": "DeepSeek",
  "kind": "openai_compatible",
  "base_url": "https://api.deepseek.com/v1",
  "key_ref": "provider:deepseek",
  "extra_headers": {},
  "enabled": true,
  "timeout_secs": 600,
  "connect_timeout_secs": 15,
  "anthropic_version": null,
  "impersonate_claude_code": false,
  "bearer_auth": false,
  "quirks": {
    "use_max_completion_tokens": false,
    "drop_temperature": false,
    "drop_top_p": false,
    "drop_stop": false,
    "stream_usage": true,
    "system_as_developer": false,
    "send_reasoning_effort": false
  },
  "balance": {"preset": "deepseek", "custom": null}
}
```

`kind` takes only two values:

- `openai_compatible` — OpenAI-compatible APIs (DeepSeek, Groq, Ollama, vLLM, OpenRouter, Sub2API …)
- `anthropic` — the Anthropic Messages API

**Note**: clients can speak four dialects (`openai_responses` and `gemini` in addition to these two),
but a provider is configured as one of these two. The other dialects matter for **inbound**
translation; upstream traffic is always encoded as one of these two.

| Field | Default | Meaning |
| --- | --- | --- |
| `timeout_secs` | `600` | Whole-request timeout when buffered; **inter-chunk idle** timeout when streaming |
| `connect_timeout_secs` | `15` | TCP connect timeout |
| `anthropic_version` | `null` | Anthropic API version header; defaults to `2023-06-01`, ignored for OpenAI-compatible |
| `impersonate_claude_code` | `false` (`true` in `new()` for Anthropic) | Mimic Claude Code's UA/`x-app`/`anthropic-beta` and add an identity system line |
| `bearer_auth` | `false` | For Anthropic providers, also send `Authorization: Bearer`, for relays that reject `x-api-key` alone |
| `extra_headers` | `{}` | Merged into every request; overriding `content-type` and friends raises a warning |

`quirks` apply to the OpenAI dialect only (Anthropic ignores them):

| Field | Default | Effect |
| --- | --- | --- |
| `use_max_completion_tokens` | `false` | Send `max_completion_tokens` instead of `max_tokens` |
| `drop_temperature` | `false` | Omit `temperature` |
| `drop_top_p` | `false` | Omit `top_p` |
| `drop_stop` | `false` | Omit `stop` |
| `stream_usage` | **`true`** | Ask for the usage trailer when streaming |
| `system_as_developer` | `false` | Send the system prompt as `role: "developer"` |
| `send_reasoning_effort` | `false` | Translate thinking budget into `reasoning_effort` |

### Balance presets

`balance.preset` takes `none` (default), `deepseek`, `moonshot`, `silicon_flow`, `open_router`,
`sub2api` or `custom`.

| Preset | Endpoint | Notes |
| --- | --- | --- |
| DeepSeek | `https://api.deepseek.com/user/balance` | An absolute URL, because it sits at the API root rather than under `/v1` |
| Moonshot | `/users/me/balance` | |
| SiliconFlow | `/user/info` | |
| OpenRouter | `/credits` | Gives only total and usage; subtract to get the balance |
| Sub2API | `/v1/usage` (varies by dialect) | Relay; see below |
| Custom | your own | Path plus JSON pointers |

`custom` uses a `BalanceProbe`: `path` (required; an absolute URL or a path appended to the base),
`remaining_pointer`, `total_pointer`, `used_pointer`, `currency_pointer`, `currency`.

**Sub2API**'s path follows the dialect: an OpenAI-compatible base already ends in `/v1`, so it uses
`/usage`, while an Anthropic base is the root, so it uses `/v1/usage`. The auth header is sent
per dialect too.

## `models`

```json
{
  "provider_id": "deepseek",
  "upstream_model": "deepseek-v4-pro",
  "tier": "standard",
  "priority": 0,
  "weight": 1,
  "enabled": true,
  "capabilities": {
    "vision": false,
    "tools": true,
    "thinking": false,
    "structured_output": false,
    "audio": false,
    "video": false,
    "files": false
  },
  "display_name": "DeepSeek V4 Pro",
  "aliases": ["ds-pro"],
  "max_output_tokens": null,
  "pricing": {
    "currency": "CNY",
    "input_per_mtok": 2.0,
    "output_per_mtok": 8.0,
    "cache_read_per_mtok": 0.5,
    "cache_write_per_mtok": 1.0
  }
}
```

- A model's identity is **(provider_id, upstream_model)**; the exposed id is derived from those two
  and never stored.
- `tier` accepts `fast` / `standard` / `reasoning` / `frontier`, and also the older
  `haiku` / `sonnet` / `opus` spellings. The field may also be written `class` on import; it is always
  exported as `tier`.
- `priority` — lower wins; `weight` — used for random and weighted distribution among equals.
- The old `supports_tools` / `supports_vision` / `supports_thinking` fields are still read and folded
  into `capabilities`, then no longer written.

### Model ID rules

The exposed id is `<provider_id>-<upstream_model>`, with every character outside `[A-Za-z0-9._-]`
replaced by `-`:

```
deepseek   + deepseek-chat               →  deepseek-deepseek-chat
openrouter + deepseek/deepseek-chat:free →  openrouter-deepseek-deepseek-chat-free
openai     + gpt-5.3-sol                 →  openai-gpt-5.3-sol      (dots survive)
```

The upstream still receives the original model name. Add short names in `aliases` if the derived id
is too long. A hand-written `id` in an old config is automatically turned into an alias.

### Pricing

`Pricing` is **per million tokens**, in whatever currency the provider bills in.
`cache_read_per_mtok` falls back to the input price; `cache_write_per_mtok` falls back to `0`.
Cached tokens are billed at the cache-read price and never also as fresh input. A model with no
price is recorded as "unpriced" rather than zero.

## `budgets`

```json
{
  "id": "budget_3f2a...",
  "scope": {"kind": "global"},
  "period": "day",
  "limit": {"currency": "USD", "amount": 10.0},
  "on_exceeded": {"action": "reject"},
  "enabled": true
}
```

- `scope.kind`: `global` / `provider` (with `id`) / `tier` (with `tier`, also accepts `class`)
- `period`: `day` (resets at local midnight) / `month` (resets at the start of the local month)
- `on_exceeded.action`: `reject` (default) or `degrade` (with `to`, a cheaper tier)

A blank `id` is filled in as `budget_<uuid>`. See the budget section of
[Routing](Routing-EN.md) for the behaviour.

## Validation and Migration

There is **no version field** in the config and no version-step migration. "Migration" means the
field-shape normalisation `normalize()` performs after every deserialisation:

1. `break_after_failures` / `cooldown_secs` are folded into `circuit_breaker`;
2. a consumed legacy model `id` becomes an alias (the UI tells you the new id);
3. deprecated `supports_*` fields are folded into `capabilities`;
4. budgets with a blank `id` get a uuid.

`validate()` returns a list of issues, graded `error` or `warning`, which the UI displays by level:

- **Errors**: `provider.duplicate_id`, `provider.base_url_empty`, `provider.zero_timeout`,
  `server.cors_origin_invalid`, `server.empty_token`, `model.orphan`, `model.no_upstream`,
  `model.reserved_id`, `model.bad_pricing`, `model.duplicate_id` (including alias collisions),
  `classifier.candidate_empty`, `classifier.candidate_unknown`, `budget.impossible`
- **Warnings**: `provider.extra_header_override`, `model.unclassified`, `tier.empty`,
  `server.exposed`, `server.no_auth`, `server.no_auth_reachable`, `server.cors_any_origin`,
  `classifier.*` (no candidates / disabled candidate / provider off / confidence out of range),
  `budget.unused_currency`, `budget.orphan`, `budget.degrade_nowhere`
