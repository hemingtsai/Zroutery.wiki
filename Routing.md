# 路由与策略

Zroutery 的路由分四层：**解析模型 → 规划候选 → 逐候选尝试 → 回写观测**。
本文按这四层展开，最后讲预算与失败分类如何影响它们。

## 一次请求的完整路径

```
1. 解析 HTTP 体 → IR（decode_request）
2. 分类器检测 → RequestKind::{Main, Side(AutoMode)}
3. 构造 TaskProfile + ClientContext（user-agent / x-zroutery-client / x-zroutery-application）
4. 解析策略 resolve_policy → 零个或一个 RoutingPolicy
5. registry.resolve(model) → Resolution::{Direct, Tier}
     Direct：客户端点了精确 id/别名 → 跳过策略，直接 plan()
     Tier  ：客户端点了 *-class 或命中启发式 → 有策略用 plan_with_policy()，否则 plan()
6. 预算检查 apply_budgets → Allow / Degrade / Reject
7. 规划候选列表
8. 逐个候选：
     a. 视觉预检（候选没有 vision 能力且请求带图 → 先描述替换）
     b. 取密钥、按上游方言编码（分类器请求用 EncodeMode::Classifier）
     c. 熔断半开许可 allow_request()
     d. 发起上游请求
9. 失败时按 FailureClass 决定是否换下一个候选
10. 记账、健康度、观测、统计
```

**第 2 步只看请求形态，不看模型名**：分类器请求经常和主对话共用同一个模型名，
所以区分依据是「温度 0 + `max_tokens` 64 + `stop_sequences` 含 `</block>` + 判定 prompt 特征」
这些参数与内容的组合打分。

## 层级（Tier）

模型分四级，级别**永远由你手动指定**：

| Tier | 定位 | 虚拟 id | Anthropic 风格叫法 | OpenAI 风格叫法 |
| --- | --- | --- | --- | --- |
| `fast` | 最便宜最快，简单任务 | `fast-class` | Haiku | Luna |
| `standard` | 均衡主力 | `standard-class` | Sonnet | Terra |
| `reasoning` | 最强推理，复杂任务 | `reasoning-class` | Opus | Sol |
| `frontier` | 前沿能力 | `frontier-class` | Fable | Astra |

`routing.naming_style` 只影响**展示**与虚拟 id 的风格，不影响解析：三种风格下的 `*-class`
别名都能被认出来（`haiku-class`、`sonnet-class`、`opus-class`、`fable-class`、
`luna-class`、`terra-class`、`sol-class`、`astra-class`）。

### 模型解析阶梯

```
1. 精确 id 或别名（一次哈希查找；模型被禁用 → 报错并注明 "(disabled)"）
2. *-class 虚拟 id
3. routing.client_aliases
4. Claude 名称启发式（match_claude_names 为真时）
5. routing.unknown_model_fallback
6. Error::UnknownModel
```

客户端窗口修饰符（`claude-opus-4-8[1m]` 这类方括号后缀，需 ≤8 位 ASCII 字母数字）会先被剥掉，
再用裸名重跑一遍阶梯；原始字符串仍会记进日志与响应。

启发式词表按「先前缀、后子串」匹配：

| 词 | 映射到 |
| --- | --- |
| `opus`、`reasoning` | `reasoning` |
| `sonnet`、`standard` | `standard` |
| `haiku`、`fast` | `fast` |
| `fable`、`frontier` | `frontier` |

## 类内策略

同一个 tier 里怎么挑模型，由 `routing.strategy` 决定：

| 策略 | 行为 |
| --- | --- |
| **Balanced（选举）** | 按实测延迟 + 价格综合排序，见下 |
| `priority` | 优先级数字小的先用，同级按权重随机 |
| `weighted_random` | 按权重随机分摊 |
| `round_robin` | 轮流，忽略优先级 |
| `lowest_latency` | 谁历史上快用谁 |

### 选举（Balanced）

手动排优先级的问题是：同一 tier 里三个模型谁该当默认，取决于它们今天的价格和响应速度，
而这两件事配置文件里看不出来。所以 Balanced 靠一次**选举**：

1. 给每个 tier 的每个成员发一个 **1 token** 的最小请求，量往返延迟；
2. 用延迟和价格一起打分，**排好序钉住**；
3. 之后一直用这个顺序，直到下次选举。

**不是每个请求重算**。选举在这几个时机跑：

- 启动时（`routing.elect_on_start`，默认开）；
- 界面上点 **Rerun**；
- 命令行 `zroutery-headless --elect`，打印顺序后退出。

打分公式（`routing.scoring`）：

- **每个轴都按「是类内最好的几倍」算分**（1.0 就是最好），这样倍数关系不会丢：贵 50 倍会压过慢 2 倍，
  而不是两者都糊成「差一点」。单轴最多算到 100 倍封顶——否则「免费 vs 收费」是无穷倍，
  另一个轴就再也说不上话了；免费模型也因此不会除零。
- **价格只有在「每个应答的成员都有价格」且「币种一致」时才参与**，否则退化成只看延迟，
  并把原因写在界面上，而不是偷偷编一个数。
- 价格是每百万 token 的，要比较必须先定一个**参照请求**（`reference_input_tokens` /
  `reference_output_tokens`，默认 1000 / 500）。
- `price_weight` 与 `latency_weight` 默认都是 0.5。
- 探测失败的模型排最后、不给分，错误原因留着。
- 完全平手时退回手填的优先级，再退回 id，保证两次跑结果一致。

选举没见过的模型（之后新加的，或当时没应答的）排在见过的后面，按优先级——新模型立刻可用，
但不会悄悄拿到它从没被测过的首选位。探测本身走正常编码路径，所以它同时也是最新的健康信号，会记进健康表。

## 能力过滤

`routing.capability_filter`（默认开）会按请求需要的能力过滤候选。

`routing.strict_capability_filter`（默认**关**）决定「模型没声明某能力」怎么解释：

- **关**（默认）：`capabilities` 里的 `false` 被当作**「未知」**，不淘汰候选；
- **开**：`false` 被当作**「不支持」**，会淘汰候选。

换句话说，默认配置下能力声明只是「加分项」而不是「拦路虎」——这是刻意的，
因为大多数 provider 不会告诉你模型的全部能力。

## 路由策略引擎

`routing.policies` 是一个策略集合，每条策略由四部分组成：

| 部分 | 作用 |
| --- | --- |
| `matchers` | 这条策略**适用于哪些请求** |
| `requirements` | 硬性约束，不满足就淘汰候选 |
| `preference` | 软性偏好，给候选打分 |
| `fallback` | 一个候选都不剩时怎么办 |

### 任务画像（TaskProfile）

策略匹配的依据是从请求本身推导出来的画像：

- `complexity`：`simple` / `standard`（默认）/ `complex` / `frontier`
  - `frontier`：上下文 > 200k **且** 开启 thinking **且** 带工具
  - `complex`：开启 thinking **或** 总 token > 100k
  - `standard`：总 token > 10k **或** 带工具
  - 否则 `simple`
- `task_type`：带工具 → `tool_use`；带图 → `vision`；否则 `chat`
- `context_tokens`、`estimated_output_tokens`（`max_tokens` 缺省按 4096 估）
- `streaming`、`has_tools`、`has_vision`、`required_capabilities`

`suggested_tier()` 会把复杂度映射成建议层级：`frontier`→`frontier`、`complex`→`reasoning`、
`standard`→`standard`、`simple`→`fast`。

### 匹配器（matchers）

`type` 标签决定类型：

| `type` | 值 | 含义 |
| --- | --- | --- |
| `client` | 字符串 | 客户端标识 |
| `application` | 字符串 | 对应 `x-zroutery-application` 头 |
| `model_prefix` | 字符串 | 请求模型名的前缀 |
| `streaming` | 布尔 | 是否要求流式 |
| `has_tools` | 布尔 | 是否带工具 |
| `has_vision` | 布尔 | 是否带图 |
| `min_complexity` | 复杂度 | 最低复杂度 |
| `task_type` | 任务类型 | 任务类型 |

**空 `matchers` 表示「永远匹配」**（这是默认策略的行为）。

### 硬性约束（requirements）

```json
{
  "required_capabilities": ["vision"],
  "strict_capabilities": false,
  "min_tier": "standard",
  "max_tier": "frontier",
  "allowed_providers": [],
  "forbidden_providers": [],
  "allowed_models": [],
  "forbidden_models": []
}
```

候选被拒时会记下原因（`RejectionReason`）：`missing_capability:<能力>`、`below_min_tier`、
`above_max_tier`、`unknown_tier`、`provider_forbidden`、`provider_not_allowed`、
`model_forbidden`、`model_not_allowed`、`circuit_open`。

注意：一旦设了层级上下界，**层级未知的候选会被拒**（`unknown_tier`）；不设上下界则不受影响。

### 软性偏好（preference）

```json
{
  "preferred_tier": "standard",
  "health_weight": 0.2,
  "latency_weight": 0.2,
  "cost_weight": 0.2,
  "priority_weight": 0.2,
  "tier_weight": 0.2
}
```

五个轴各自归一到 `[0,1]` 后加权平均（总权重为 0 时得 0 分）：

| 轴 | 计分方式 |
| --- | --- |
| health | 观测健康分，钳制到 `[0,1]` |
| latency | 延迟 ≤ 0 记 1.0，否则 `min(1000 / 毫秒, 1.0)` |
| cost | 有完整价格与任务画像时按参照请求成本算，否则按 `min(10 / 每百万均价, 1.0)`，缺价格记 0.5 |
| priority | `priority ≤ 0` 记 1.0，否则 `1 - priority/100` |
| tier | `1 - 层级距离/3`，任一侧缺失记 0.5 |

`preferred_tier` 就是用来算层级距离的锚点。

> 小坑：整个 `preference` 块不写时，`cost_weight` 的实际默认是 **0.1**；但只要写了块里任何一部分，
> 缺省的权重就都是 **0.2**。

### 回退动作（fallback）

| `action` | 行为 |
| --- | --- |
| `reject` | 直接拒绝 |
| `escalate` | 向上提升层级（默认开启，`max_steps` 2） |
| `degrade` | 向下降级层级（默认开启，`max_steps` 2） |
| `ignore_requirements` | 忽略硬性约束 |

不写时默认 `escalate`（`enabled: true`、`max_steps: 2`）。

### 客户端画像（clients）

```json
{
  "clients": [
    {
      "id": "claude-code",
      "name": "Claude Code",
      "policy_id": "long-context",
      "matchers": [{"type": "user_agent", "value": "claude-cli"}]
    }
  ]
}
```

`ClientMatcher` 支持 `user_agent`（大小写不敏感子串）、`api_key_prefix`（前缀）、
`header`（头名大小写不敏感、值精确）、`model_prefix`、`client_id`。

**空 `matchers` 永远不匹配**——与 `RoutingPolicy` 正好相反，这是刻意的防误吞设计。

### 解析顺序

一次请求只会命中一条策略：

```
1. 第一个匹配的 client profile 指向的 policy（且该 policy 处于 enabled）
2. 第一条 matchers 全部通过的 policy
3. policies.default_policy 指向的 policy（且 enabled）
4. 内置默认策略（偏好 standard、回退 escalate）
```

### 决策轨迹

每次路由都会留一份 `RouteDecision`：`decision_id`、时间戳、任务画像摘要、命中的 `policy_id`、
`client_id`、每个候选的「是否合格 / 拒绝原因 / 得分」、最终选中项、回退链、回退原因，
以及一份 `policy_revision`（策略 id、是否启用、约束与偏好的内容哈希），用于事后复现「当时为什么这么选」。

## 分类器路由（Auto Mode）

Claude Code 的 Auto Mode 在执行 Bash / Edit 之前会发一个独立的**侧查询**：一个很小的判定请求，
让模型回答 `<block>yes|no</block>`。Zroutery 把它识别出来，送进**独立候选池**：

```json
"classifier": {
  "enabled": true,
  "strategy": "priority",
  "failover": true,
  "max_attempts": 2,
  "candidates": [
    {"model": "zai-glm-5.3", "priority": 10},
    {"model": "deepseek-deepseek-v4", "priority": 20}
  ],
  "detection": {"enabled": true, "minimum_confidence": 0.85}
}
```

几条边界值得知道：

- **候选引用的是已有的模型**。provider、密钥、协议、价格、健康度全部复用，不存在第二套 provider 配置。
- **主请求永远不进分类器池，分类器请求永远不进主池**——这是被集成测试锁死的不变量。
- **模型健康度两个池共享**：provider 挂了就是挂了。但请求统计按 `main` / `auto_mode` 分开，
  界面上「审批慢」和「模型慢」能分得清。
- **判定协议必须保真**：`stop_sequences` 跨方言保持数组，provider 上「兼容性」类的 quirks
  （`drop_stop` 之类）对分类器请求不生效。
- **fail closed**：候选全部失败、或者返回里没有 `<block>` 判定，就把错误原样还给 Claude Code，
  它会退回人工审批。Zroutery 绝不把「看起来安全」翻译成放行。
- **预算不作用于分类器请求**：判定请求不该被你的花费上限拦掉。
- 指纹可配置，Claude Code 换版本时改 `detection.signatures` 即可，不用等 Zroutery 发版。

## 失败分类与健康度

### 失败分类（FailureClass）

十类，各自决定四件事：是否影响观测、是否影响熔断、是否可重试、是否可换候选（另有是否算 provider 的错）。

| 类别 | 影响观测 | 影响熔断 | 可重试 | 可换候选 | provider 的错 |
| --- | --- | --- | --- | --- | --- |
| `Transport` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `Timeout` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `ProviderUnavailable` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `Unknown` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `RateLimit` | ✓ | ✗ | ✓ | ✓ | ✗ |
| `Protocol` | ✓ | ✓ | ✗ | ✓ | ✓ |
| `Capability` | ✗ | ✗ | ✗ | ✓ | ✗ |
| `Authentication` | ✗ | ✗ | ✗ | ✗ | ✗ |
| `InvalidRequest` | ✗ | ✗ | ✗ | ✗ | ✗ |
| `ClientCancelled` | ✗ | ✗ | ✗ | ✗ | ✗ |

### 电路断路器

三状态：**Closed**（正常）→ **Open**（熔断）→ **HalfOpen**（半开探测）→ Closed。

```json
{
  "failure_threshold": 4,
  "success_threshold": 2,
  "timeout_secs": 60,
  "error_rate_threshold": 0.6,
  "min_requests": 10
}
```

- 连续失败达到 `failure_threshold` 开闸；
- 错误率超过 `error_rate_threshold` 且样本数够 `min_requests` 也开闸；
- 开闸 `timeout_secs` 后进入半开，**同一时刻只放一个探测请求**；
- 半开下连续 `success_threshold` 次成功才回到 Closed。

所有候选都在熔断中时，会做一次兜底调用，并在响应头里带 `x-zroutery-degraded: 1`。

### 运行时观测（Observation）

健康度、延迟、成本都统一成带**新鲜度**的信号：

| 新鲜度 | 年龄 | 权重 |
| --- | --- | --- |
| `Fresh` | < 30 秒 | 1.0 |
| `Recent` | < 5 分钟 | 0.8 |
| `Stale` | < 30 分钟 | 0.4 |
| `Unknown` | 更久或从未 | 0.1 |

健康状态分 `Healthy` / `Degraded` / `Unavailable` / `Unknown`，由**近期**表现推导：
连续失败 ≥ 5 次变 `Unavailable`，≥ 2 次变 `Degraded`。
所以短期状态和累计成功率可能不一致——8 次成功 + 2 次失败会得到 0.8 的成功率但状态是 `Degraded`。

观测按 **(provider, model)** 分开存：同一个模型挂在两个 provider 上是两条独立记录。
`get_best(model_id)` 取其中健康分最高的那条。

### 统计（Stats）

两套统计互不替代：

- **请求日志**（`stats.rs`）：内存环形缓冲，给界面看，默认 500 条，进程退出即消失；
- **累计统计**（`stats_ext.rs`）：每个 (provider, model) 一份，含成功/失败计数、
  延迟 EWMA（α = 0.3）、p50/p95 百分位（环形缓冲 500 个样本，最近邻取值不插值）、
  以及按 `FailureClass` 分类的失败计数。

## 预算如何介入

预算在候选规划**之前**检查，三种结果：

| 结果 | 行为 |
| --- | --- |
| `Allow` | 正常继续 |
| `Degrade { to, because }` | 换到更便宜的 tier 重跑（每个 tier 最多降级一次，绕圈会变成拒绝） |
| `Reject { because }` | 返回 402 并说明是哪条限额 |

三件事决定了它的行为：

- **一次请求的花费只有跑完才知道**，所以预算是「越线检测」而不是「预授权」：越线那一次会正常完成，
  下一次才被拦，最多超出一次请求的量。
- **花费会落盘**（`spend.json`）。落盘是定时（10 秒）+ 退出时，硬杀最多丢几秒。
- **依然不换算币种**。USD 预算只统计 USD 花费；限额币种你的模型压根不用时永远不会触发，
  校验里会直接警告。

降级不能用来绕开限额：便宜 tier 自己的预算照样生效。被预算拦下的请求不重试、不失败转移，
也不计入模型健康度——重试就等于把刚拒掉的钱花出去。

## 会话与 ML（库组件）

以下两部分已实现并测试，但**当前未接入桌面应用的服务路径**：

- **会话粘性**（`session.rs`）：三种模式 `free` / `sticky` / `pinned`。上下文 ≥ 100k token 判为
  `pinned`，请求数 ≥ 2 判为 `sticky`（`pinned` 优先）；连续失败 ≥ 3 次解除钉住。
  三个阈值目前**硬编码**在 `SessionStore::new()` 里，没有对应的配置字段。
- **ML 路由**（cargo feature `ml`，默认关闭）：32 维特征向量、四个在线模型
  （成功 / 延迟 / TTFT / 成本）、训练数据集、评估框架（log loss、Brier、MAE/RMSE、A/B 比较）、
  以及决策协调器（会话约束 > 切换次数上限 > 效用 > 迟滞）。默认 `switch_threshold` 0.1、
  每会话最多切换 5 次。启用方式：`cargo test -p zroutery-core --features ml`，
  或在 `src-tauri` 的依赖上打开该 feature。
