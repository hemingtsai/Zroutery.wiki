# 配置指南 / Configuration Guide

## 三步配置 / Three-Step Configuration

### 1. Providers（提供商）

添加一个 provider（选 OpenAI 兼容或 Anthropic），填 base URL，粘 API key。
Add a provider (choose OpenAI compatible or Anthropic), fill in base URL, paste API key.

点 "Fetch models" 可以把上游模型列表拉下来。
Click "Fetch models" to pull down the upstream model list.

### 2. Models（模型）

给每个模型选一个 class。**级别永远由你指定，程序不猜**。
Assign each model a class. **You specify the level, the program doesn't guess**.

没选级别的模型仍可以用精确 id 调用，但不参与 `*-class` 路由。
Models without a class can still be called by exact ID but won't participate in `*-class` routing.

### 3. Routing（路由）

选类内策略、失败转移次数、熔断阈值。
Choose intra-class strategy, failover count, and circuit breaker threshold.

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

### 触发选举 / Triggering Election

- 启动时跑一次（Routing 里可关，默认开）
  Run once at startup (can be disabled in Routing, enabled by default)
- 界面上点 **Re-run now**
  Click **Re-run now** in the UI
- 命令行 `zroutery-headless --elect`
  Command line `zroutery-headless --elect`

## 模型 ID 规则 / Model ID Rules

模型的身份是 **(provider, 上游模型名)**，对外 id 由这两者推导：
The model's identity is **(provider, upstream model name)**, external ID is derived from both:

```
deepseek + deepseek-v4-pro    →  deepseek-deepseek-v4-pro
openrouter + deepseek-v4-pro  →  openrouter-deepseek-v4-pro
openrouter + deepseek/r1:free →  openrouter-deepseek-r1-free   （/ 和 : 会变成 -）
```

## 预算护栏 / Budget Guardrails

给「全部 / 某个 provider / 某个 class」设日或月上限。
Set daily or monthly limits for "all / a specific provider / a specific class".

两种处理方式：
Two handling methods:

1. **拒绝**（返回 402 并说明是哪条限额）
   **Reject** (return 402 and specify which limit)

2. **降级到便宜的 class**
   **Degrade to a cheaper class**

### 注意事项 / Notes

- 一次请求的花费只有跑完才知道，预算是「越线检测」而不是「预授权」
  Request cost is only known after completion; budget is "over-the-line detection" not "pre-authorization"

- 花费会落盘（`spend.json`，在配置目录旁边）
  Spend is persisted (`spend.json`, next to config directory)

- 依然不换算币种，USD 的预算只统计 USD 花费
  No currency conversion; USD budget only tracks USD spend

## 余额查询 / Balance Inquiry

支持的提供商预设：
Supported provider presets:

| 预设 / Preset | 端点 / Endpoint | 说明 / Description |
| --- | --- | --- |
| DeepSeek | `/user/balance` | 挂在 API 根而不是 `/v1` 下 / Mounted at API root, not `/v1` |
| Moonshot | `/users/me/balance` | |
| SiliconFlow | `/user/info` | |
| OpenRouter | `/credits` | 只给 total 和 usage，相减得余额 / Only gives total and usage, subtract for balance |
| **Sub2API** | `/v1/usage` | 中转站 / Relay |
| Custom | 自己填 / Custom | 路径 + JSON pointer |

### 命令行查询 / Command Line Query

```sh
zroutery-headless --balances     # 逐个查、打印、退出 / Check each, print, exit
zroutery-headless --elect        # 跑一次选举 / Run one election
```