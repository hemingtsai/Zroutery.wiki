# API 端点

## 端点列表

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/v1/messages` | Anthropic Messages，支持 SSE |
| POST | `/v1/messages/count_tokens` | 本地 token 估算 + 价格估算，不打上游 |
| POST | `/v1/chat/completions` | OpenAI Chat Completions，支持 SSE |
| GET | `/v1/models`、`/v1/models/{id}` | 同一份 JSON 同时满足两种客户端 |
| GET | `/v1/status` | 版本、模型数、provider 数（需要 token） |
| GET | `/health` | 只回 `{"status":"ok"}`，唯一免鉴权的路由 |

## `/v1` 前缀

**`/v1` 前缀可有可无**：上面每个路径去掉 `/v1` 也一样能用。

例如：
- `/models` 等同于 `/v1/models`
- `/chat/completions` 等同于 `/v1/chat/completions`
- `/messages` 等同于 `/v1/messages`

## 认证

支持两种认证方式：

1. **API Key** - `x-api-key: <token>` 或 `Authorization: Bearer <token>`
2. **Token** - 本地生成的访问令牌

```sh
# 使用 API key
curl -H "x-api-key: zr-..." http://127.0.0.1:8787/v1/models

# 使用 Bearer token
curl -H "Authorization: Bearer zr-..." http://127.0.0.1:8787/v1/models
```

## 响应头

- `x-zroutery-model` - 实际回答的模型 ID
- `x-zroutery-provider` - 实际回答的提供商
- `x-zroutery-degraded: 1` - 所有候选都在熔断中，属于兜底调用
- `x-zroutery-cost` - 花费（如 `CNY 0.000048`）

## 错误处理

### 错误响应格式

#### Anthropic 风格

```json
{
  "type": "error",
  "error": {
    "type": "not_found_error",
    "message": "model `unknown-model` is not available"
  }
}
```

#### OpenAI 风格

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

### 错误类型

| 错误类型 | HTTP 状态码 | 说明 |
| --- | --- | --- |
| `invalid_request_error` | 400 | 请求格式错误 |
| `request_too_large` | 413 | 请求体超过限制 |
| `not_found_error` | 404 | 模型或端点不存在 |
| `overloaded_error` | 503 | 没有可用候选 |
| `authentication_error` | 401 | 认证失败 |
| `budget_exceeded` | 402 | 预算超限 |
| `rate_limit_error` | 429 | 上游限流 |
| `timeout_error` | 504 | 请求超时 |
| `api_error` | 502 | 上游错误 |

### 路径错误

路径写错时不会给你一个空的 404，而是返回 JSON 列出真实可用的端点。

### 重复前缀

如果是 `/v1/v1/...` 这种重复前缀，会直接告诉你去掉 base URL 里的 `/v1`。

### 方法错误

方法用错（比如 GET 打 `/v1/chat/completions`）会返回 405 并说明该用哪个方法。

## 端点详解

### POST /v1/messages

Anthropic Messages API 端点。

#### 请求体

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

#### 响应体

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

OpenAI Chat Completions API 端点。

#### 请求体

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

#### 响应体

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

本地 token 估算 + 价格估算，不打上游。

#### 请求体

与 `/v1/messages` 相同，但不需要 `stream` 字段。

#### 响应体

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

返回所有可用模型的列表。

#### 响应体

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

返回代理状态信息（需要认证）。

#### 响应体

```json
{
  "version": "0.8.0",
  "model_count": 6,
  "provider_count": 2
}
```

### GET /health

健康检查端点，唯一免鉴权的路由。

#### 响应体

```json
{
  "status": "ok"
}
```

## 示例

### Anthropic 风格请求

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

### OpenAI 风格请求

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

### 流式请求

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

### 带工具的请求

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