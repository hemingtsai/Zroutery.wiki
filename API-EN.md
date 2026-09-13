# API Endpoints

## Endpoint List

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| POST | `/v1/messages` | ✓ | Anthropic Messages, supports SSE |
| POST | `/v1/messages/count_tokens` | ✓ | Local token plus price estimation, no upstream call |
| POST | `/v1/chat/completions` | ✓ | OpenAI Chat Completions, supports SSE |
| POST | `/v1/responses` | ✓ | OpenAI Responses, supports SSE |
| GET | `/v1/responses/{response_id}` | ✓ | Fetch a stored response |
| DELETE | `/v1/responses/{response_id}` | ✓ | Delete a stored response |
| POST | `/v1/responses/{response_id}/cancel` | ✓ | Cancel an in-flight response |
| POST | `/v1/generateContent` | ✓ | Gemini `generateContent`, supports SSE |
| GET | `/v1/models` | ✓ | Model list |
| GET | `/v1/models/{id}` | ✓ | One model |
| GET | `/v1/status` | ✓ | Version, model count, provider count, whether auth is required |
| GET | `/health` | ✗ | Returns only `{"status":"ok"}`; the only unauthenticated route |

## `/v1` Prefix

**The `/v1` prefix is optional**: every path above also works without it (`/models`,
`/chat/completions`, `/messages`, `/responses`, `/generateContent` …), because clients disagree about
whether the base URL should carry `/v1`. So:

- `OPENAI_BASE_URL` may be `http://127.0.0.1:8787` or `http://127.0.0.1:8787/v1`;
- `ANTHROPIC_BASE_URL` should be the bare root.

### When the path is wrong

You do not get an empty 404. Instead you get JSON listing the real endpoints (in `zroutery.endpoints`),
with an error envelope shaped for the dialect the path suggests.

**Duplicate prefix**: for `/v1/v1/...` (a base URL ending in `/v1` handed to an SDK that appends its
own — most common on the Anthropic side) the response also carries `zroutery.likely_cause`, telling
you to drop the `/v1` from the base URL.

**Wrong method** (say GET on `/v1/chat/completions`) returns **405** naming the method to use, plus the
endpoint list. Note the 405 body is always OpenAI-shaped.

## Authentication

Both headers are accepted:

```sh
curl -H "x-api-key: zr-..."           http://127.0.0.1:8787/v1/models
curl -H "Authorization: Bearer zr-..." http://127.0.0.1:8787/v1/models
```

- `x-api-key` wins; `Authorization` (prefix `Bearer `, case-sensitive) is only consulted when it is
  unusable.
- Token comparison is **constant time** and length-independent, so a shared prefix never passes.
- **The token never enters the frontend**: snapshots carry only the last four characters; Reveal
  fetches it once, and Copy writes to the clipboard from Rust.
- With `require_auth` off, everything is allowed and binding to a non-loopback address is **not**
  hard-refused; the UI shows a red warning instead. Auth on with a blank `auth_token` is a
  configuration error (it would reject everyone).

> `bearer_auth` is an **upstream** setting, not an inbound one: it makes an Anthropic-kind provider
> send `Authorization: Bearer` alongside `x-api-key`, for relays that reject the latter alone.

## Response Headers

| Header | When | Meaning |
| --- | --- | --- |
| `x-zroutery-model` | always | The exposed id of the model that answered (`<provider>-<model>`) |
| `x-zroutery-provider` | always | The provider that answered |
| `x-zroutery-degraded` | when every candidate is circuit-broken | `1`, marking a fallback call |
| `x-zroutery-classifier` | classifier requests | `1` |
| `x-zroutery-cost` | **buffered** requests with a priced model | e.g. `CNY 0.000048` |

Streaming responses additionally carry `content-type: text/event-stream`, `cache-control: no-cache`
and `x-accel-buffering: no`. **Streams never get `x-zroutery-cost`** (headers are long gone by then),
but the cost is still recorded.

## Error Handling

### Envelope shapes

Anthropic dialect:

```json
{"type": "error", "error": {"type": "not_found_error", "message": "model `unknown-model` is not available"}}
```

OpenAI / Responses / Gemini dialects:

```json
{"error": {"message": "model `unknown-model` is not available", "type": "not_found_error",
           "code": "not_found_error", "param": null}}
```

**Upstream error bodies are never leaked**: clients see a summary such as
`upstream <provider> returned <status>`; the full body (truncated to 2000 characters) goes to the log only.

### Error types

| Type | HTTP | Meaning |
| --- | --- | --- |
| `invalid_request_error` | 400 | Malformed request; unknown response id |
| `request_too_large` | 413 | Body exceeds `server.max_body_mib` |
| `not_found_error` | 404 | Model or endpoint not found |
| `authentication_error` | 401 | Authentication failed |
| `authentication_error` | 412 | Provider has no API key configured (`PRECONDITION_FAILED`) |
| `budget_exceeded` | 402 | A budget stopped the request |
| `rate_limit_error` | 429 | Upstream rate limited |
| `overloaded_error` | 503 | No candidate available |
| `api_error` | 502 | Upstream error, transport failure, unparseable payload |
| `timeout_error` | 504 | Request timed out |

Upstream statuses are passed through where possible and mapped to a type: 400→`invalid_request_error`,
401/403→`authentication_error`, 404→`not_found_error`, 429→`rate_limit_error`,
529→`overloaded_error`, otherwise `api_error`.

## Endpoint Details

### POST /v1/messages

```json
{
  "model": "standard-class",
  "max_tokens": 1024,
  "system": "You are a helpful assistant.",
  "messages": [{"role": "user", "content": "Hello, how are you?"}],
  "stream": true,
  "temperature": 0.7,
  "top_p": 0.9,
  "stop_sequences": ["END"],
  "tools": [
    {"name": "get_weather", "description": "Get weather for a location",
     "input_schema": {"type": "object", "properties": {"location": {"type": "string"}}}}
  ],
  "thinking": {"enabled": true, "budget_tokens": 10000}
}
```

```json
{
  "id": "msg-...",
  "model": "deepseek-deepseek-v4-pro",
  "content": [{"type": "text", "text": "I'm doing well, thank you!"}],
  "stop_reason": "end_turn",
  "usage": {"input_tokens": 42, "output_tokens": 15,
            "cache_read_tokens": 0, "cache_write_tokens": 0, "reasoning_tokens": 0}
}
```

### POST /v1/chat/completions

OpenAI shapes throughout: `stop` is an array, the system prompt is a `role: "system"` message, and
tools are `{"type":"function","function":{...}}`.

The stream ends with `data: [DONE]`; a usage trailer is only attached when
`stream_options.include_usage = true`.

### POST /v1/responses

Differences from Chat Completions:

| Concept | Chat Completions | Responses |
| --- | --- | --- |
| Input | `messages` | `input` items plus `instructions` |
| Output | `choices[].message` | `output[]` items |
| Limit | `max_tokens` | `max_output_tokens` |
| Reasoning | `reasoning_effort` | `reasoning.effort` |
| Stop sequences | `stop` | **not supported** |
| Stream end | `data: [DONE]` | `response.completed` (no `[DONE]`) |

```json
{
  "model": "standard-class",
  "instructions": "You are a helpful assistant.",
  "input": [{"type": "message", "role": "user",
             "content": [{"type": "input_text", "text": "hi"}]}],
  "max_output_tokens": 256,
  "stream": true
}
```

`reasoning.effort` maps to a thinking budget: `none` disables it, `low` → 1024, `medium` → 4096,
`high` → 16384.

**Streaming event lifecycle** (emitted by Zroutery):

```
response.created
  └ response.output_item.added
    └ response.content_part.added
      └ response.output_text.delta × N
        └ response.output_text.done
          └ response.content_part.done
            └ response.output_item.done
response.completed
```

With thinking there are `response.reasoning_summary_text.delta` / `.done` events
(`part.type: "reasoning"`); with tool calls the sequence is `response.output_item.added` →
`response.function_call_arguments.delta` × N → `response.function_call_arguments.done` →
`response.output_item.done`. On error the encoder emits `response.failed`.

**Response store**: completed responses are kept in memory (capacity 1000, oldest `created_at`
evicted) and can be fetched with `GET /v1/responses/{id}`, deleted with `DELETE`, or cancelled with
`POST /v1/responses/{id}/cancel` (cancelling leaves a `cancelled` placeholder). `previous_response_id`
is only **echoed upstream and stored** — Zroutery never resolves it server-side; `store`, `truncation`
and `include` are likewise not interpreted.

### POST /v1/generateContent

Gemini `generateContent` shapes (`contents[].parts`, `system_instruction`, `generationConfig`,
`tools[].functionDeclarations`).

Worth knowing:

- Streaming uses bare `data:` frames with **no** `event:` line;
- Tool calls arrive as a **complete `functionCall`**, not incremental JSON;
- `thinking` / `redacted_thinking` blocks are dropped in translation;
- `top_k`, thinking config and `metadata_user` are not encoded upstream.

### POST /v1/messages/count_tokens

Local estimation; no upstream call.

```json
{
  "input_tokens": 42,
  "zroutery": {
    "estimated": true,
    "model": "deepseek-deepseek-v4-pro",
    "estimated_input_cost": {"currency": "CNY", "amount": 0.000084},
    "input_per_mtok": 2.0,
    "output_per_mtok": 8.0
  }
}
```

`model` is **who would answer** (the first planned candidate), and the price is the prompt cost
estimated **before sending**.

### GET /v1/models

```json
{
  "object": "list",
  "data": [
    {
      "id": "deepseek-deepseek-v4-pro",
      "object": "model",
      "type": "model",
      "created": 1730000000,
      "created_at": "2025-10-27T...",
      "display_name": "DeepSeek V4 Pro",
      "owned_by": "DeepSeek",
      "zroutery": {
        "tier": "standard", "virtual": false, "member_count": 0,
        "provider": "DeepSeek", "supports_tools": true,
        "supports_vision": false, "supports_thinking": false,
        "capabilities": {"vision": false, "tools": true, "thinking": false}
      }
    },
    {
      "id": "standard-class",
      "object": "model",
      "display_name": "standard-class (auto)",
      "owned_by": "zroutery",
      "zroutery": {"tier": "standard", "virtual": true, "member_count": 3}
    }
  ],
  "has_more": false,
  "first_id": "deepseek-deepseek-v4-pro",
  "last_id": "standard-class"
}
```

Enabled concrete models come first (sorted by id), then each non-empty tier as a virtual model
(`member_count` is its size). A virtual model's capabilities are the **AND** (tools/vision/thinking) or
**OR** (the rest) of its members.

`owned_by` and `zroutery.provider` both carry the provider's **display name** (such as `DeepSeek`),
not its id; a virtual model belongs to no provider, so `owned_by` falls back to `zroutery` and
`zroutery.provider` is `null`.

### GET /v1/status

```json
{"status": "ok", "version": "0.8.0", "models": 6, "providers": 2, "auth_required": true}
```

### GET /health

```json
{"status": "ok"}
```

The only unauthenticated route, and always exactly this one field.

## Connecting Clients

Anthropic style (including Claude Code):

```sh
export ANTHROPIC_BASE_URL=http://127.0.0.1:8787
export ANTHROPIC_AUTH_TOKEN=zr-…
export ANTHROPIC_MODEL=standard-class
```

OpenAI style:

```sh
export OPENAI_BASE_URL=http://127.0.0.1:8787/v1
export OPENAI_API_KEY=zr-…
```

Claude-style names (`claude-sonnet-4-5-…`, `claude-3-5-haiku-…`) map by the opus/sonnet/haiku/… word
in the name by default; that can be turned off in Routing or overridden with an exact alias.

## Protocol Conversion Support

**Covered**: text, system prompts, multi-turn, tool calls (including streamed incremental JSON), tool
results, images, extended thinking ↔ `reasoning_content`, stop reasons, usage (including cache hits and
reasoning tokens), `stop_sequences` ↔ `stop`, `reasoning_effort` ↔ thinking budget, and conversion
between all four dialects.

**Known limitations**:

- `n > 1` keeps only the first choice (the Anthropic dialect has no equivalent).
- `count_tokens` is an estimate: tokenizers differ and there is no shared implementation.
- Anthropic `signature` / `redacted_thinking` are lost when converting to the OpenAI Chat Completions
  dialect (not the other way); the Responses dialect carries them in `reasoning` items as an encrypted
  blob prefixed `zroutery-reasoning-v1:`. Foreign reasoning items are treated as plain summaries.
- The Gemini dialect drops thinking blocks; the Responses dialect drops stop sequences.
- Once a stream has started there is no failover: a failed handshake can move to the next candidate,
  but a mid-stream break can only be passed through to the client.
- Audio, file and server-side tool blocks are dropped rather than errored, and
  `unsupported_content_policy: transform` currently behaves like `drop` (no URL→base64 download).

## Example

```sh
curl http://127.0.0.1:8787/v1/messages -H "x-api-key: $TOKEN" \
  -H 'content-type: application/json' -d '{
    "model": "reasoning-class", "max_tokens": 256, "stream": true,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```
