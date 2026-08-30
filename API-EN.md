# API Endpoints

## Endpoint List

| Method | Path | Description |
| --- | --- | --- |
| POST | `/v1/messages` | Anthropic Messages, supports SSE |
| POST | `/v1/messages/count_tokens` | Local token estimation + price estimation, no upstream call |
| POST | `/v1/chat/completions` | OpenAI Chat Completions, supports SSE |
| GET | `/v1/models`, `/v1/models/{id}` | Same JSON satisfies both clients |
| GET | `/v1/status` | Version, model count, provider count (requires token) |
| GET | `/health` | Only returns `{"status":"ok"}`, the only unauthenticated route |

## `/v1` Prefix

**`/v1` prefix is optional**: All paths above work without `/v1`.

For example:
- `/models` is equivalent to `/v1/models`
- `/chat/completions` is equivalent to `/v1/chat/completions`
- `/messages` is equivalent to `/v1/messages`

## Authentication

Two authentication methods supported:

1. **API Key** - `x-api-key: <token>` or `Authorization: Bearer <token>`
2. **Token** - Locally generated access token

```sh
# Using API key
curl -H "x-api-key: zr-..." http://127.0.0.1:8787/v1/models

# Using Bearer token
curl -H "Authorization: Bearer zr-..." http://127.0.0.1:8787/v1/models
```

## Response Headers

- `x-zroutery-model` - Model ID that actually responded
- `x-zroutery-provider` - Provider that actually responded
- `x-zroutery-degraded: 1` - All candidates circuit-broken, fallback call
- `x-zroutery-cost` - Cost (e.g., `CNY 0.000048`)

## Error Handling

### Error Response Format

#### Anthropic Style

```json
{
  "type": "error",
  "error": {
    "type": "not_found_error",
    "message": "model `unknown-model` is not available"
  }
}
```

#### OpenAI Style

```json
{
  "error": {
    "message": "model `unknown-model` is not available",
    "type": "not_found_error",
    "code": "not_found_error",
    "param": null
  }
}
```

### Error Types

| Error Type | HTTP Status | Description |
| --- | --- | --- |
| `invalid_request_error` | 400 | Malformed request |
| `request_too_large` | 413 | Request body exceeds limit |
| `not_found_error` | 404 | Model or endpoint not found |
| `overloaded_error` | 503 | No available candidates |
| `authentication_error` | 401 | Authentication failed |
| `budget_exceeded` | 402 | Budget exceeded |
| `rate_limit_error` | 429 | Upstream rate limited |
| `timeout_error` | 504 | Request timed out |
| `api_error` | 502 | Upstream error |

### Path Errors

Wrong paths don't return an empty 404, but return JSON listing actual available endpoints.

### Duplicate Prefix

If you have a duplicate prefix like `/v1/v1/...`, it will tell you to remove `/v1` from the base URL.

### Method Errors

Wrong method (e.g., GET to `/v1/chat/completions`) returns 405 and tells you which method to use.

## Endpoint Details

### POST /v1/messages

Anthropic Messages API endpoint.

#### Request Body

```json
{
  "model": "sonnet-class",
  "max_tokens": 1024,
  "system": "You are a helpful assistant.",
  "messages": [
    {
      "role": "user",
      "content": "Hello, how are you?"
    }
  ],
  "stream": true,
  "temperature": 0.7,
  "top_p": 0.9,
  "stop_sequences": ["END"],
  "tools": [
    {
      "name": "get_weather",
      "description": "Get weather for a location",
      "input_schema": {
        "type": "object",
        "properties": {
          "location": {"type": "string"}
        }
      }
    }
  ],
  "thinking": {
    "enabled": true,
    "budget_tokens": 10000
  }
}
```

#### Response Body

```json
{
  "id": "msg-...",
  "model": "deepseek-deepseek-v4-pro",
  "content": [
    {
      "type": "text",
      "text": "I'm doing well, thank you!"
    }
  ],
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 42,
    "output_tokens": 15,
    "cache_read_tokens": 0,
    "cache_write_tokens": 0,
    "reasoning_tokens": 0
  }
}
```

### POST /v1/chat/completions

OpenAI Chat Completions API endpoint.

#### Request Body

```json
{
  "model": "sonnet-class",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful assistant."
    },
    {
      "role": "user",
      "content": "Hello, how are you?"
    }
  ],
  "stream": true,
  "temperature": 0.7,
  "top_p": 0.9,
  "stop": ["END"],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get weather for a location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {"type": "string"}
          }
        }
      }
    }
  ]
}
```

#### Response Body

```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "model": "deepseek-deepseek-v4-pro",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "I'm doing well, thank you!"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 42,
    "completion_tokens": 15,
    "total_tokens": 57
  }
}
```

### POST /v1/messages/count_tokens

Local token estimation + price estimation, no upstream call.

#### Request Body

Same as `/v1/messages`, but without `stream` field.

#### Response Body

```json
{
  "input_tokens": 42,
  "zroutery": {
    "estimated": true,
    "model": "deepseek-deepseek-v4-pro",
    "estimated_input_cost": {
      "currency": "CNY",
      "amount": 0.000084
    },
    "input_per_mtok": 2.0,
    "output_per_mtok": 8.0
  }
}
```

### GET /v1/models

Returns list of all available models.

#### Response Body

```json
{
  "object": "list",
  "data": [
    {
      "id": "deepseek-deepseek-v4-pro",
      "object": "model",
      "display_name": "DeepSeek V4 Pro",
      "provider_name": "DeepSeek",
      "class": "sonnet",
      "virtual_model": false,
      "member_count": 0,
      "aliases": ["ds-pro"],
      "supports_tools": true,
      "supports_vision": false,
      "supports_thinking": false
    },
    {
      "id": "sonnet-class",
      "object": "model",
      "display_name": "sonnet-class (auto)",
      "provider_name": null,
      "class": "sonnet",
      "virtual_model": true,
      "member_count": 3,
      "aliases": [],
      "supports_tools": true,
      "supports_vision": true,
      "supports_thinking": true
    }
  ]
}
```

### GET /v1/status

Returns proxy status information (requires authentication).

#### Response Body

```json
{
  "version": "0.8.0",
  "model_count": 6,
  "provider_count": 2
}
```

### GET /health

Health check endpoint, the only unauthenticated route.

#### Response Body

```json
{
  "status": "ok"
}
```

## Examples

### Anthropic Style Request

```sh
curl http://127.0.0.1:8787/v1/messages \
  -H "x-api-key: $TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "model": "opus-class",
    "max_tokens": 256,
    "stream": true,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

### OpenAI Style Request

```sh
curl http://127.0.0.1:8787/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "model": "sonnet-class",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

### Streaming Request

```sh
curl http://127.0.0.1:8787/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "model": "sonnet-class",
    "max_tokens": 256,
    "stream": true,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

### Request with Tools

```sh
curl http://127.0.0.1:8787/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "model": "sonnet-class",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "What is the weather in Tokyo?"}],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get weather for a location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": {"type": "string"}
          },
          "required": ["location"]
        }
      }
    }]
  }'
```