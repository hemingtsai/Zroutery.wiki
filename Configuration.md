# 配置指南 / Configuration Guide

## 三步配置 / Three-Step Configuration

### 1. Providers（提供商）

添加一个 provider（选 OpenAI 兼容或 Anthropic），填 base URL，粘 API key。
Add a provider (choose OpenAI compatible or Anthropic), fill in base URL, paste API key.

点 "Fetch models" 可以把上游模型列表拉下来。
Click "Fetch models" to pull down the upstream model list.

#### 提供商配置选项 / Provider Configuration Options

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

#### 提供商类型 / Provider Types

- `openai_compatible` - OpenAI 兼容接口（DeepSeek、Groq、Ollama、vLLM、OpenRouter 等）
  OpenAI compatible interface (DeepSeek, Groq, Ollama, vLLM, OpenRouter, etc.)
- `anthropic` - Anthropic Messages API
  Anthropic Messages API

#### 余额查询预设 / Balance Query Presets

| 预设 / Preset | 端点 / Endpoint | 说明 / Description |
| --- | --- | --- |
| DeepSeek | `/user/balance` | 挂在 API 根而不是 `/v1` 下 / Mounted at API root, not `/v1` |
| Moonshot | `/users/me/balance` | |
| SiliconFlow | `/user/info` | |
| OpenRouter | `/credits` | 只给 total 和 usage，相减得余额 / Only gives total and usage, subtract for balance |
| **Sub2API** | `/v1/usage` | 中转站，支持钱包/限额/订阅三种 key / Relay, supports wallet/quota/subscription keys |
| Custom | 自己填 / Custom | 路径 + JSON pointer / Path + JSON pointer |

### 2. Models（模型）

给每个模型选一个 class。**级别永远由你指定，程序不猜**。
Assign each model a class. **You specify the level, the program doesn't guess**.

没选级别的模型仍可以用精确 id 调用，但不参与 `*-class` 路由。
Models without a class can still be called by exact ID but won't participate in `*-class` routing.

#### 模型配置选项 / Model Configuration Options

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

#### 模型类别 / Model Classes

- `opus` - 最强大 / 最昂贵 / Most capable / most expensive
- `sonnet` - 平衡型 / Balanced workhorse
- `haiku` - 最便宜 / 最快 / Cheapest and fastest

#### 模型 ID 规则 / Model ID Rules

模型的身份是 **(provider, 上游模型名)**，对外 id 由这两者推导：
The model's identity is **(provider, upstream model name)**, external ID is derived from both:

```
deepseek + deepseek-v4-pro    →  deepseek-deepseek-v4-pro
openrouter + deepseek-v4-pro  →  openrouter-deepseek-v4-pro
openrouter + deepseek/r1:free →  openrouter-deepseek-r1-free   （/ 和 : 会变成 -）
```

### 3. Routing（路由）

选类内策略、失败转移次数、熔断阈值。
Choose intra-class strategy, failover count, and circuit breaker threshold.

#### 路由配置选项 / Routing Configuration Options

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

## 类内路由策略 / Intra-Class Routing Strategies

| 策略 / Strategy | 行为 / Behavior |
| --- | --- |
| **Balanced（选举）/ Balanced (Election)** | 按实测延迟 + 价格综合排序 / Sorted by measured latency + price |
| Priority | 优先级数字小的先用，同级按权重随机 / Lower priority number first, same level random by weight |
| Weighted random | 按权重随机分摊 / Random distribution by weight |
| Round robin | 轮流，忽略优先级 / Round robin, ignoring priority |
| Lowest latency | 谁历史上快用谁 / Use whoever is historically faster |

## 选举机制 / Election Mechanism

选举（Balanced）策略的工作原理：
How the Balanced (Election) strategy works:

1. 给每个 class 的每个成员发一个 **1 token** 的最小请求，量往返延迟
   Send a **1 token** minimal request to each class member to measure round-trip latency

2. 用延迟和价格一起打分，**排好序钉住**
   Score based on latency and price, **sort and pin**

3. 之后一直用这个顺序，直到下次选举
   Use this order until the next election

### 评分算法 / Scoring Algorithm

- 每个轴都按「是类内最好的几倍」算分（1.0 就是最好）
  Each axis is scored as a multiple of the best in the class (1.0 is best)
- 价格只有在「每个应答的成员都有价格」且「币种一致」时才参与
  Price only participates when every responding member has a price and currencies match
- 权重是相对值，填 `3` 和 `1` 等于填 `0.75` 和 `0.25`
  Weights are relative; `3` and `1` equals `0.75` and `0.25`
- 探测失败的模型排最后、不给分
  Models that fail probing rank last with no score

### 触发选举 / Triggering Election

- 启动时跑一次（Routing 里可关，默认开）
  Run once at startup (can be disabled in Routing, enabled by default)
- 界面上点 **Re-run now**
  Click **Re-run now** in the UI
- 命令行 `zroutery-headless --elect`
  Command line `zroutery-headless --elect`

## 电路断路器 / Circuit Breaker

三状态断路器模式：
Three-state circuit breaker pattern:

- **Closed** - 正常状态，允许请求 / Normal state, allows requests
- **Open** - 熔断状态，拒绝请求 / Circuit broken, rejects requests
- **HalfOpen** - 半开状态，允许探测请求 / Half-open, allows probe requests

### 断路器配置 / Circuit Breaker Config

```json
{
  "failure_threshold": 4,
  "success_threshold": 2,
  "timeout_secs": 60,
  "error_rate_threshold": 0.6,
  "min_requests": 10
}
```

## 预算护栏 / Budget Guardrails

给「全部 / 某个 provider / 某个 class」设日或月上限。
Set daily or monthly limits for "all / a specific provider / a specific class".

### 预算配置 / Budget Configuration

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

### 预算范围 / Budget Scopes

- `global` - 所有请求 / All requests
- `provider` - 特定提供商 / Specific provider
- `class` - 特定类别 / Specific class

### 预算周期 / Budget Periods

- `day` - 每日（本地午夜重置）/ Daily (resets at local midnight)
- `month` - 每月（本地月初重置）/ Monthly (resets at local month start)

### 超限处理 / Exceeded Handling

- `reject` - 拒绝请求，返回 402 / Reject request, return 402
- `degrade` - 降级到更便宜的类别 / Degrade to cheaper class

## 余额查询 / Balance Inquiry

### 命令行查询 / Command Line Query

```sh
zroutery-headless --balances     # 逐个查、打印、退出 / Check each, print, exit
zroutery-headless --elect        # 跑一次选举 / Run one election
```

### Sub2API 特殊处理 / Sub2API Special Handling

Sub2API 中转站有 `GET /v1/usage`，返回内容取决于 key 的类型：
Sub2API relay has `GET /v1/usage`, return content depends on key type:

- **钱包 key**：`remaining` 就是账户余额 / `remaining` is account balance
- **限额 key**：额外给 `quota.limit` / `quota.used` / Quota key gives additional `quota.limit` / `quota.used`
- **订阅 key**：`remaining` 是日/周/月里最紧的那个窗口还剩多少 / Subscription key gives the tightest window remaining

## 请求修复器 / Request Rectifiers

自动修复请求问题：
Automatic request repair:

```json
{
  "enabled": true,
  "thinking_signature": true,
  "media_fallback": true,
  "thinking_budget": true
}
```

- `thinking_signature` - 修复 thinking 签名问题 / Fix thinking signature issues
- `media_fallback` - 媒体文件回退 / Media file fallback
- `thinking_budget` - 修复 thinking budget 问题 / Fix thinking budget issues