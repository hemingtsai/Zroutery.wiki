# Configuration Guide

## Three-Step Configuration

### 1. Providers

Add a provider (choose OpenAI compatible or Anthropic), fill in base URL, paste API key.

Click "Fetch models" to pull down the upstream model list.

#### Provider Configuration Options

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
  "quirks": {
    "rejects_max_tokens": false,
    "rejects_temperature": false,
    "rejects_stream_options": false
  },
  "balance": {
    "preset": "deepseek",
    "custom": null
  }
}
```

#### Provider Types

- `openai_compatible` - OpenAI compatible interface (DeepSeek, Groq, Ollama, vLLM, OpenRouter, etc.)
- `anthropic` - Anthropic Messages API

#### Balance Query Presets

| Preset | Endpoint | Description |
| --- | --- | --- |
| DeepSeek | `/user/balance` | Mounted at API root, not `/v1` |
| Moonshot | `/users/me/balance` | |
| SiliconFlow | `/user/info` | |
| OpenRouter | `/credits` | Only gives total and usage, subtract for balance |
| **Sub2API** | `/v1/usage` | Relay, supports wallet/quota/subscription keys |
| Custom | Custom | Path + JSON pointer |

### 2. Models

Assign each model a class. **You specify the level, the program doesn't guess**.

Models without a class can still be called by exact ID but won't participate in `*-class` routing.

#### Model Configuration Options

```json
{
  "provider_id": "deepseek",
  "upstream_model": "deepseek-v4-pro",
  "class": "sonnet",
  "priority": 0,
  "weight": 1,
  "enabled": true,
  "supports_tools": true,
  "supports_vision": false,
  "supports_thinking": false,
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

#### Model Classes

- `opus` - Most capable / most expensive
- `sonnet` - Balanced workhorse
- `haiku` - Cheapest and fastest

#### Model ID Rules

The model's identity is **(provider, upstream model name)**, external ID is derived from both:

```
deepseek + deepseek-v4-pro    →  deepseek-deepseek-v4-pro
openrouter + deepseek-v4-pro  →  openrouter-deepseek-v4-pro
openrouter + deepseek/r1:free →  openrouter-deepseek-r1-free   （/ and : become -）
```

### 3. Routing

Choose intra-class strategy, failover count, and circuit breaker threshold.

#### Routing Configuration Options

```json
{
  "strategy": "balanced",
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
  "client_aliases": {
    "claude-sonnet-4-5-20250929": "sonnet"
  },
  "match_claude_names": true,
  "scoring": {
    "price_weight": 0.5,
    "latency_weight": 0.5,
    "reference_input_tokens": 1000,
    "reference_output_tokens": 500
  },
  "elect_on_start": true
}
```

## In-Class Routing Strategies

| Strategy | Behavior |
| --- | --- |
| **Balanced (Election)** | Sorted by measured latency + price |
| Priority | Lower priority number first, same level random by weight |
| Weighted random | Random distribution by weight |
| Round robin | Round robin, ignoring priority |
| Lowest latency | Use whoever is historically faster |

## Election Mechanism

How the Balanced (Election) strategy works:

1. Send a **1 token** minimal request to each class member to measure round-trip latency
2. Score based on latency and price, **sort and pin**
3. Use this order until the next election

### Scoring Algorithm

- Each axis is scored as a multiple of the best in the class (1.0 is best)
- Price only participates when every responding member has a price and currencies match
- Weights are relative; `3` and `1` equals `0.75` and `0.25`
- Models that fail probing rank last with no score

### Triggering Election

- Run once at startup (can be disabled in Routing, enabled by default)
- Click **Re-run now** in the UI
- Command line `zroutery-headless --elect`

## Circuit Breaker

Three-state circuit breaker pattern:

- **Closed** - Normal state, allows requests
- **Open** - Circuit broken, rejects requests
- **HalfOpen** - Half-open, allows probe requests

### Circuit Breaker Config

```json
{
  "failure_threshold": 4,
  "success_threshold": 2,
  "timeout_secs": 60,
  "error_rate_threshold": 0.6,
  "min_requests": 10
}
```

## Budget Guardrails

Set daily or monthly limits for "all / a specific provider / a specific class".

### Budget Configuration

```json
{
  "id": "budget-uuid",
  "scope": {
    "kind": "global"
  },
  "period": "day",
  "limit": {
    "currency": "USD",
    "amount": 10.0
  },
  "on_exceeded": {
    "action": "reject"
  },
  "enabled": true
}
```

### Budget Scopes

- `global` - All requests
- `provider` - Specific provider
- `class` - Specific class

### Budget Periods

- `day` - Daily (resets at local midnight)
- `month` - Monthly (resets at local month start)

### Exceeded Handling

- `reject` - Reject request, return 402
- `degrade` - Degrade to cheaper class

## Balance Inquiry

### Command Line Query

```sh
zroutery-headless --balances     # Check each, print, exit
zroutery-headless --elect        # Run one election
```

### Sub2API Special Handling

Sub2API relay has `GET /v1/usage`, return content depends on key type:

- **Wallet key**: `remaining` is account balance
- **Quota key**: Additional `quota.limit` / `quota.used`
- **Subscription key**: `remaining` gives the tightest window remaining

## Request Rectifiers

Automatic request repair:

```json
{
  "enabled": true,
  "thinking_signature": true,
  "media_fallback": true,
  "thinking_budget": true
}
```

- `thinking_signature` - Fix thinking signature issues
- `media_fallback` - Media file fallback
- `thinking_budget` - Fix thinking budget issues