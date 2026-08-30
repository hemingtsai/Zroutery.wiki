# 配置指南

## 三步配置

### 1. Providers（提供商）

添加一个 provider（选 OpenAI 兼容或 Anthropic），填 base URL，粘 API key。

点 "Fetch models" 可以把上游模型列表拉下来。

#### 提供商配置选项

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

#### 提供商类型

- `openai_compatible` - OpenAI 兼容接口（DeepSeek、Groq、Ollama、vLLM、OpenRouter 等）
- `anthropic` - Anthropic Messages API

#### 余额查询预设

| 预设 | 端点 | 说明 |
| --- | --- | --- |
| DeepSeek | `/user/balance` | 挂在 API 根而不是 `/v1` 下 |
| Moonshot | `/users/me/balance` | |
| SiliconFlow | `/user/info` | |
| OpenRouter | `/credits` | 只给 total 和 usage，相减得余额 |
| **Sub2API** | `/v1/usage` | 中转站，支持钱包/限额/订阅三种 key |
| Custom | 自己填 | 路径 + JSON pointer |

### 2. Models（模型）

给每个模型选一个 class。**级别永远由你指定，程序不猜**。

没选级别的模型仍可以用精确 id 调用，但不参与 `*-class` 路由。

#### 模型配置选项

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

#### 模型类别

- `opus` - 最强大 / 最昂贵
- `sonnet` - 平衡型
- `haiku` - 最便宜 / 最快

#### 模型 ID 规则

模型的身份是 **(provider, 上游模型名)**，对外 id 由这两者推导：

```
deepseek + deepseek-v4-pro    →  deepseek-deepseek-v4-pro
openrouter + deepseek-v4-pro  →  openrouter-deepseek-v4-pro
openrouter + deepseek/r1:free →  openrouter-deepseek-r1-free   （/ 和 : 会变成 -）
```

### 3. Routing（路由）

选类内策略、失败转移次数、熔断阈值。

#### 路由配置选项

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

## 类内路由策略

| 策略 | 行为 |
| --- | --- |
| **Balanced（选举）** | 按实测延迟 + 价格综合排序 |
| Priority | 优先级数字小的先用，同级按权重随机 |
| Weighted random | 按权重随机分摊 |
| Round robin | 轮流，忽略优先级 |
| Lowest latency | 谁历史上快用谁 |

## 选举机制

选举（Balanced）策略的工作原理：

1. 给每个 class 的每个成员发一个 **1 token** 的最小请求，量往返延迟
2. 用延迟和价格一起打分，**排好序钉住**
3. 之后一直用这个顺序，直到下次选举

### 评分算法

- 每个轴都按「是类内最好的几倍」算分（1.0 就是最好）
- 价格只有在「每个应答的成员都有价格」且「币种一致」时才参与
- 权重是相对值，填 `3` 和 `1` 等于填 `0.75` 和 `0.25`
- 探测失败的模型排最后、不给分

### 触发选举

- 启动时跑一次（Routing 里可关，默认开）
- 界面上点 **Re-run now**
- 命令行 `zroutery-headless --elect`

## 电路断路器

三状态断路器模式：

- **Closed** - 正常状态，允许请求
- **Open** - 熔断状态，拒绝请求
- **HalfOpen** - 半开状态，允许探测请求

### 断路器配置

```json
{
  "failure_threshold": 4,
  "success_threshold": 2,
  "timeout_secs": 60,
  "error_rate_threshold": 0.6,
  "min_requests": 10
}
```

## 预算护栏

给「全部 / 某个 provider / 某个 class」设日或月上限。

### 预算配置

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

### 预算范围

- `global` - 所有请求
- `provider` - 特定提供商
- `class` - 特定类别

### 预算周期

- `day` - 每日（本地午夜重置）
- `month` - 每月（本地月初重置）

### 超限处理

- `reject` - 拒绝请求，返回 402
- `degrade` - 降级到更便宜的类别

## 余额查询

### 命令行查询

```sh
zroutery-headless --balances     # 逐个查、打印、退出
zroutery-headless --elect        # 跑一次选举
```

### Sub2API 特殊处理

Sub2API 中转站有 `GET /v1/usage`，返回内容取决于 key 的类型：

- **钱包 key**：`remaining` 就是账户余额
- **限额 key**：额外给 `quota.limit` / `quota.used`
- **订阅 key**：`remaining` 是日/周/月里最紧的那个窗口还剩多少

## 请求修复器

自动修复请求问题：

```json
{
  "enabled": true,
  "thinking_signature": true,
  "media_fallback": true,
  "thinking_budget": true
}
```

- `thinking_signature` - 修复 thinking 签名问题
- `media_fallback` - 媒体文件回退
- `thinking_budget` - 修复 thinking budget 问题