# API 端点 / API Endpoints

## 端点列表 / Endpoint List

| 方法 / Method | 路径 / Path | 说明 / Description |
| --- | --- | --- |
| POST | `/v1/messages` | Anthropic Messages，支持 SSE / Anthropic Messages, supports SSE |
| POST | `/v1/messages/count_tokens` | 本地 token 估算 + 价格估算，不打上游 / Local token estimation + price estimation, no upstream call |
| POST | `/v1/chat/completions` | OpenAI Chat Completions，支持 SSE / OpenAI Chat Completions, supports SSE |
| GET | `/v1/models`、`/v1/models/{id}` | 同一份 JSON 同时满足两种客户端 / Same JSON satisfies both clients |
| GET | `/v1/status` | 版本、模型数、provider 数（需要 token）/ Version, model count, provider count (requires token) |
| GET | `/health` | 只回 `{"status":"ok"}`，唯一免鉴权的路由 / Only returns `{"status":"ok"}`, the only unauthenticated route |

## `/v1` 前缀 / `/v1` Prefix

**`/v1` 前缀可有可无**：上面每个路径去掉 `/v1` 也一样能用。
**`/v1` prefix is optional**: All paths above work without `/v1`.

例如 / For example:
- `/models` 等同于 `/v1/models`
- `/chat/completions` 等同于 `/v1/chat/completions`
- `/messages` 等同于 `/v1/messages`

## 响应头 / Response Headers

- `x-zroutery-model` - 实际回答的模型 ID / Model ID that actually responded
- `x-zroutery-provider` - 实际回答的提供商 / Provider that actually responded
- `x-zroutery-degraded: 1` - 所有候选都在熔断中，属于兜底调用 / All candidates circuit-broken, fallback call
- `x-zroutery-cost` - 花费（如 `CNY 0.000048`）/ Cost (e.g., `CNY 0.000048`)

## 错误处理 / Error Handling

### 路径错误 / Path Errors

路径写错时不会给你一个空的 404，而是返回 JSON 列出真实可用的端点。
Wrong paths don't return an empty 404, but return JSON listing actual available endpoints.

### 重复前缀 / Duplicate Prefix

如果是 `/v1/v1/...` 这种重复前缀，会直接告诉你去掉 base URL 里的 `/v1`。
If you have a duplicate prefix like `/v1/v1/...`, it will tell you to remove `/v1` from the base URL.

### 方法错误 / Method Errors

方法用错（比如 GET 打 `/v1/chat/completions`）会返回 405 并说明该用哪个方法。
Wrong method (e.g., GET to `/v1/chat/completions`) returns 405 and tells you which method to use.

### 预算超限 / Budget Exceeded

花费超预算时返回 **402**（`budget_exceeded`）。
Returns **402** (`budget_exceeded`) when cost exceeds budget.

```json
{
  "error": {
    "type": "budget_exceeded",
    "message": "stopped by a budget: the today limit for everything (5.00 USD) is used up"
  }
}
```

## 示例 / Examples

### Anthropic 风格请求 / Anthropic Style Request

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

### OpenAI 风格请求 / OpenAI Style Request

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

## Token 估算 / Token Estimation

`POST /v1/messages/count_tokens` 除了 `input_tokens`，还在 `zroutery` 字段里给出：
`POST /v1/messages/count_tokens` returns `input_tokens` plus a `zroutery` field with:

- 会由谁回答 / Who will respond
- 发送之前的 prompt 花费估算 / Pre-send prompt cost estimation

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