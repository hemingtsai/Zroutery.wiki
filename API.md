# API 端点

## 端点列表

| 方法 | 路径 | 鉴权 | 说明 |
| --- | --- | --- | --- |
| POST | `/v1/messages` | ✓ | Anthropic Messages，支持 SSE |
| POST | `/v1/messages/count_tokens` | ✓ | 本地 token 估算 + 价格估算，不打上游 |
| POST | `/v1/chat/completions` | ✓ | OpenAI Chat Completions，支持 SSE |
| POST | `/v1/responses` | ✓ | OpenAI Responses，支持 SSE |
| GET | `/v1/responses/{response_id}` | ✓ | 取回已存响应 |
| DELETE | `/v1/responses/{response_id}` | ✓ | 删除已存响应 |
| POST | `/v1/responses/{response_id}/cancel` | ✓ | 取消进行中的响应 |
| POST | `/v1/generateContent` | ✓ | Gemini `generateContent`，支持 SSE |
| GET | `/v1/models` | ✓ | 模型列表 |
| GET | `/v1/models/{id}` | ✓ | 单个模型 |
| GET | `/v1/status` | ✓ | 版本、模型数、provider 数、是否需要鉴权 |
| GET | `/health` | ✗ | 只回 `{"status":"ok"}`，唯一免鉴权路由 |

## `/v1` 前缀

**`/v1` 前缀可有可无**：上面每个路径去掉 `/v1` 也一样能用（`/models`、`/chat/completions`、
`/messages`、`/responses`、`/generateContent` …），因为各家客户端对「base URL 要不要带 `/v1`」
的约定并不一致。所以：

- `OPENAI_BASE_URL` 填 `http://127.0.0.1:8787` 或 `http://127.0.0.1:8787/v1` 都行；
- `ANTHROPIC_BASE_URL` 填根地址即可。

### 路径写错时

不会给你一个空的 404，而是返回 JSON 列出真实可用的端点（`zroutery.endpoints` 字段），
并按路径猜你的方言给出对应形状的错误体。

**重复前缀**：如果是 `/v1/v1/...`（把带 `/v1` 的 base URL 配给了会自己拼 `/v1` 的 SDK，
Anthropic 系最常见），会额外返回 `zroutery.likely_cause` 直接告诉你去掉 base URL 里的 `/v1`。

**方法用错**（比如 GET 打 `/v1/chat/completions`）返回 **405**，说明该用哪个方法，
并附上可用端点列表。注意 405 的响应体固定是 OpenAI 形状。

## 认证

两种头都接受：

```sh
curl -H "x-api-key: zr-..."        http://127.0.0.1:8787/v1/models
curl -H "Authorization: Bearer zr-..." http://127.0.0.1:8787/v1/models
```

- `x-api-key` 优先；它不可用时才看 `Authorization`（前缀 `Bearer ` 区分大小写）。
- 令牌比较是**定长比较**，长度不同也不会提前返回，避免时序泄露。
- 界面里 **token 不进前端**：快照只给后四位，点 Reveal 才单独取一次，Copy 是在 Rust 侧直接写剪贴板。
- `require_auth` 关掉后完全放行，**不会**因为监听非回环地址就硬性拒绝；界面会用红色告警提醒你。
  开启鉴权但 `auth_token` 为空会直接报配置错误（否则会拒绝所有人）。

> `bearer_auth` 是**出站**设置，不是入站：它让 Anthropic 类型的 provider 在发上游时
> 除 `x-api-key` 外再带一个 `Authorization: Bearer`，给只认 Bearer 的中转用。

## 响应头

| 头 | 何时出现 | 说明 |
| --- | --- | --- |
| `x-zroutery-model` | 总是 | 实际回答的模型暴露 id（`<provider>-<模型名>`） |
| `x-zroutery-provider` | 总是 | 实际回答的 provider 名 |
| `x-zroutery-degraded` | 所有候选都在熔断中时 | 值为 `1`，表示这是兜底调用 |
| `x-zroutery-classifier` | 分类器请求 | 值为 `1` |
| `x-zroutery-cost` | 配了价格的**非流式**请求 | 形如 `CNY 0.000048` |

流式响应额外带 `content-type: text/event-stream`、`cache-control: no-cache`、
`x-accel-buffering: no`；**流式拿不到 `x-zroutery-cost`**（响应头早就发出去了），但费用照样记账。

## 错误处理

### 错误体形状

Anthropic 方言：

```json
{"type": "error", "error": {"type": "not_found_error", "message": "model `unknown-model` is not available"}}
```

OpenAI / Responses / Gemini 方言：

```json
{"error": {"message": "model `unknown-model` is not available", "type": "not_found_error",
           "code": "not_found_error", "param": null}}
```

**上游错误体不会外泄**：客户端只会看到 `upstream <provider> returned <status>` 这类摘要，
完整正文（截断到 2000 字符）只进日志。

### 错误类型

| 类型 | HTTP | 说明 |
| --- | --- | --- |
| `invalid_request_error` | 400 | 请求格式错误、未知响应 id |
| `request_too_large` | 413 | 请求体超过 `server.max_body_mib` |
| `not_found_error` | 404 | 模型或端点不存在 |
| `authentication_error` | 401 | 认证失败 |
| `authentication_error` | 412 | provider 没配 API key（`PRECONDITION_FAILED`） |
| `budget_exceeded` | 402 | 预算超限 |
| `rate_limit_error` | 429 | 上游限流 |
| `overloaded_error` | 503 | 没有可用候选 |
| `api_error` | 502 | 上游错误 / 传输失败 / 响应不可解析 |
| `timeout_error` | 504 | 请求超时 |

上游错误的状态码会被尽量透传，并按状态映射类型：400→`invalid_request_error`、
401/403→`authentication_error`、404→`not_found_error`、429→`rate_limit_error`、
529→`overloaded_error`，其余→`api_error`。

## 端点详解

### POST /v1/messages

Anthropic Messages API。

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

响应：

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

OpenAI Chat Completions API。请求/响应沿用 OpenAI 形状，`stop` 是数组、system 用
`role: "system"` 消息、工具用 `{"type":"function","function":{...}}`。

流式以 `data: [DONE]` 结束；`stream_options.include_usage = true` 时才会附 usage 尾包。

### POST /v1/responses

OpenAI Responses API。与 Chat Completions 的主要差异：

| 概念 | Chat Completions | Responses |
| --- | --- | --- |
| 输入 | `messages` | `input` 条目数组 + `instructions` |
| 输出 | `choices[].message` | `output[]` 条目 |
| 上限 | `max_tokens` | `max_output_tokens` |
| 推理 | `reasoning_effort` | `reasoning.effort` |
| 停止序列 | `stop` | **不支持** |
| 流式结束 | `data: [DONE]` | `response.completed`（无 `[DONE]`） |

请求示例：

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

`reasoning.effort` 与 thinking 预算的换算：`none` → 关闭，`low` → 1024，`medium` → 4096，
`high` → 16384。

**流式事件序列**（Zroutery 作为服务端发出）：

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

带思考时会出现 `response.reasoning_summary_text.delta` / `.done`（`part.type: "reasoning"`）；
带工具调用时是 `response.output_item.added` → `response.function_call_arguments.delta` × N →
`response.function_call_arguments.done` → `response.output_item.done`。出错时发 `response.failed`。

**响应存储**：完成的响应存进内存（容量 1000，按创建时间淘汰最旧的），可用
`GET /v1/responses/{id}` 取回、`DELETE` 删除、`POST /v1/responses/{id}/cancel` 取消进行中的请求
（取消会留下一个 `cancelled` 占位）。`previous_response_id` 只会**原样转发并存下来**，
Zroutery 自己不做服务端解析；`store` / `truncation` / `include` 同理，不解释。

### POST /v1/generateContent

Gemini `generateContent` 形状（`contents[].parts` / `system_instruction` / `generationConfig` /
`tools[].functionDeclarations`）。

需要知道的差异：

- 流式用纯 `data:` 帧，**没有** `event:` 行；
- 工具调用是**完整的一次性 `functionCall`**，不是增量 JSON；
- `thinking` / `redacted_thinking` 会在转换中被丢弃；
- `top_k`、thinking 配置、`metadata_user` 不会编码到上游。

### POST /v1/messages/count_tokens

本地估算，不打上游。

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

`model` 是这次**会由谁回答**（取候选规划的第一个候选），价格是**发送之前**的 prompt 花费估算。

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

先列已启用的具体模型（按 id 排序），再列每个非空 tier 的虚拟模型（`member_count` 是成员数）。
虚拟模型的能力是成员能力的**与**（tools/vision/thinking）／**或**（其余）。

`owned_by` 与 `zroutery.provider` 都是 provider 的**显示名**（如 `DeepSeek`），不是它的 id；
虚拟模型没有归属 provider，所以 `owned_by` 回退成 `zroutery`，`zroutery.provider` 为 `null`。

### GET /v1/status

```json
{"status": "ok", "version": "0.8.0", "models": 6, "providers": 2, "auth_required": true}
```

### GET /health

```json
{"status": "ok"}
```

唯一免鉴权路由，固定只回这一个字段。

## 接客户端

Anthropic 风格（含 Claude Code）：

```sh
export ANTHROPIC_BASE_URL=http://127.0.0.1:8787
export ANTHROPIC_AUTH_TOKEN=zr-…
export ANTHROPIC_MODEL=standard-class
```

OpenAI 风格：

```sh
export OPENAI_BASE_URL=http://127.0.0.1:8787/v1
export OPENAI_API_KEY=zr-…
```

Claude 系命名（`claude-sonnet-4-5-…`、`claude-3-5-haiku-…`）默认按名字里的
opus/sonnet/haiku/… 映射到对应 tier，可以在 Routing 里关掉或用精确别名覆盖。

## 协议转换支持情况

**已覆盖**：文本、system prompt、多轮、工具调用（含流式增量 JSON）、工具结果、图片、
extended thinking ↔ `reasoning_content`、停止原因、usage（含缓存命中和 reasoning tokens）、
`stop_sequences` ↔ `stop`、`reasoning_effort` ↔ thinking budget、四个方言之间的互转。

**已知限制**：

- `n > 1` 只取第一个 choice（Anthropic 方言没有对应概念）。
- `count_tokens` 是估算：各家 tokenizer 不同，没有可共用的实现。
- Anthropic 的 `signature` / `redacted_thinking` 转成 OpenAI Chat Completions 方言时会丢失，
  反向没问题；Responses 方言通过 `reasoning` 条目承载（带 `zroutery-reasoning-v1:` 前缀的加密块），
  非本代理产生的 reasoning 条目会被当作普通摘要。
- Gemini 方言丢弃 thinking 块；Responses 方言丢弃 `STOP` 类停止序列。
- 流式一旦开始就不再转移：握手失败可以换下一个候选，中途断了只能把错误透传给客户端。
- 音频、文件、server-side tools 这类块会被丢掉而不是报错；`unsupported_content_policy`
  的 `transform` 目前与 `drop` 等价（不做 URL 下载转 base64）。

## 示例

```sh
curl http://127.0.0.1:8787/v1/messages -H "x-api-key: $TOKEN" \
  -H 'content-type: application/json' -d '{
    "model": "reasoning-class", "max_tokens": 256, "stream": true,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```
