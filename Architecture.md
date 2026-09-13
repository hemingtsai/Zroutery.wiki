# 架构设计

## 项目结构

```
crates/zroutery-core/     协议转换、模型注册表、路由、策略、计费、预算、HTTP 服务（无 GUI 依赖）
  src/ir/                 统一中间表示（mod.rs）+ Responses 响应存储（response.rs）
  src/protocol/           anthropic / openai / responses / gemini 四方言与 SSE 状态机
                          + reasoning_bridge.rs（thinking 跨方言桥）
  src/router.rs           候选规划、健康度、熔断、失败转移
  src/election.rs         按延迟+价格给类内成员打分排序（纯函数）
  src/policy.rs           路由策略引擎（匹配器 / 约束 / 偏好 / 回退 / 决策轨迹）
  src/observation.rs      运行时观测信号（健康度、延迟、成本）与新鲜度
  src/stats_ext.rs        EWMA 与百分位估计、按失败类别的计数
  src/stats.rs            内存请求日志（给界面看）
  src/classifier.rs       Auto Mode 侧查询识别与判定解析
  src/failure.rs          失败分类契约（FailureClass 与影响面）
  src/query.rs            请求意图（main / 侧查询）
  src/billing.rs          价格计算（按币种分开）、余额 probe 与预设
  src/budget.rs           支出账本（落盘）与限额判定：拒绝或降级
  src/config.rs           provider、模型身份与 id 推导、路由策略、配置迁移与校验
  src/registry.rs         模型 id 解析：id/别名走一次哈希，tier 成员表预先算好
  src/rectifier/          请求修复器（thinking 签名 / 媒体回退 / thinking 预算）
  src/media/              媒体采集（collect）、视觉描述（vision）、原地替换（transform）
  src/upstream.rs         上游 HTTP 客户端
  src/circuit_breaker.rs  三状态电路断路器（Closed → Open → HalfOpen）
  src/sync.rs             容忍中毒的锁封装（一个线程 panic 不该拖垮整个代理）
  src/server/mod.rs       axum 路由、鉴权、请求体上限、CORS、错误映射
  src/server/pipeline.rs  单次请求的候选轮询、计费记账、SSE 管道
  src/ml/                 在线路由模型（cargo feature `ml`，默认关闭）
  src/account/            账户组件（cargo feature `account`，默认关闭）
  src/migration.rs        从外部路由器迁移的状态机
  src/agent_takeover.rs   配置字段所有权的接管/释放生命周期
  src/outcome.rs          单次请求的事实模型（尝试、最终状态）
  src/feedback.rs         反馈信号与评估用样本
  src/session.rs          会话粘性/钉住（阈值硬编码，服务端暂未消费）

src-tauri/                桌面外壳：菜单栏、钥匙串、配置持久化、Tauri 命令
  src/commands.rs         22 个 Tauri 命令
  src/ccswitch.rs         从 CC Switch 导入 provider
  src/store.rs            config.json / spend.json 的原子读写与权限
  src/secrets.rs          钥匙串后端
  src/tray.rs             菜单栏托盘
  src/bin/headless.rs     无界面二进制（--elect / --balances）

ui/                       React + TypeScript 仪表盘
  src/pages/              overview / models / providers / routing / activity / settings
  src/i18n.tsx            中英文（localStorage 持久化）

scripts/                  smoke_test.py（端到端冒烟）、ui_layout_test.py（界面布局）、make_icons.py
.github/workflows/        ci.yml（clippy + test + workspace check）、commit-lint.yml（提交信息规范）
docs/development/         开发过程记录（工作流、历史处理映射、tag 重映射）
```

## 数据流

```
客户端 ──┬─ POST /v1/messages           (Anthropic 方言)
         ├─ POST /v1/chat/completions   (OpenAI 方言)
         ├─ POST /v1/responses          (OpenAI Responses 方言)
         └─ POST /v1/generateContent    (Gemini 方言)
                    │
          decode → 统一 IR → 路由与策略 → encode
                    │
         ┌──────────┴──────────┐
    DeepSeek (OpenAI 兼容)   Anthropic / OpenAI / Ollama / vLLM / Gemini …
```

### 请求处理流程

1. **接收请求**：解析 HTTP 体、鉴权、请求体大小限制（默认 32 MiB，超出直接 413，不转发上游）。
2. **协议转换**：按入站方言 decode 成统一 IR。
3. **意图判定**：分类器识别出侧查询（Auto Mode）还是主请求——只看请求形态，不看模型名。
4. **画像与上下文**：构造 `TaskProfile` 与 `ClientContext`（user-agent、`x-zroutery-client`、
   `x-zroutery-application`），解析出唯一命中的路由策略。
5. **模型解析**：精确 id/别名 → `*-class` 虚拟 id → 客户端别名 → Claude 名称启发式 →
   `unknown_model_fallback`。得到 `Direct`（精确指定，跳过策略）或 `Tier`（按层路由）。
6. **预算检查**：允许、降级或拒绝（402）。分类器请求不走预算。
7. **候选规划**：`plan` / `plan_with_policy` / `plan_classifier` 产出有序候选，
   考虑层级成员、策略约束、健康度、偏好的打分与熔断状态。
8. **逐候选尝试**：
   - 视觉预检（候选不具备视觉能力但请求带图时，先描述并替换）；
   - 取密钥、按上游方言编码；
   - 熔断半开许可（同一时刻只放一个探测）；
   - 发起上游请求。
9. **响应处理**：整流、转回客户端方言、记账、更新健康度与观测、写统计。
10. **失败处理**：按 `FailureClass` 决定是否重试同候选（修复器路径）、换下一个候选，还是直接透传。

## 统一 IR 与方言

内部只有一套中间表示，四个方言各一个 decoder 和一个 encoder：

```
Anthropic ─┐                    ┌─ Anthropic
OpenAI    ─┼─→  统一 IR  ─→     ┼─ OpenAI
Responses ─┤                    ├─ Responses
Gemini    ─┘                    └─ Gemini
```

8 次转换而不是 16 次（N×M 问题）。流式另有 `StreamParser` / `StreamEncoder` 两组实现，
事件模型是 Anthropic 风格的 `index` 分块。

### 核心数据结构

```rust
pub struct ChatRequest {
    pub model: String,
    pub system: Vec<SystemPart>,
    pub messages: Vec<Message>,
    pub max_tokens: Option<u32>,
    pub temperature: Option<f64>,
    pub top_p: Option<f64>,
    pub top_k: Option<u32>,
    pub stop_sequences: Vec<String>,
    pub stream: bool,
    pub tools: Vec<ToolDef>,
    pub tool_choice: Option<ToolChoice>,
    pub thinking: Option<ThinkingConfig>,
    pub metadata_user: Option<String>,
    pub passthrough: Map<String, Value>,
    pub source_dialect: Dialect,
    pub unsupported_content_policy: UnsupportedContentPolicy,
    pub required_capabilities: Vec<Capability>,
}
```

`ContentBlock` 覆盖 `Text` / `Thinking` / `RedactedThinking` / `Image` / `Document` /
`ToolUse` / `ToolResult` / `File` / `Audio` / `Video` / `Citation` / `Annotation`；
`StopReason` 有 `EndTurn` / `MaxTokens` / `StopSequence` / `ToolUse` / `Refusal` / `Unknown`；
`Usage` 带 `cache_read_tokens` / `cache_write_tokens` / `reasoning_tokens`。

模型侧：

```rust
pub struct ModelEntry {
    pub provider_id: String,
    pub upstream_model: String,
    pub tier: Option<ModelTier>,      // fast | standard | reasoning | frontier
    pub capabilities: ModelCapabilities,
    pub priority: i32,
    pub weight: u32,
    pub enabled: bool,
    pub display_name: Option<String>,
    pub aliases: Vec<String>,
    pub max_output_tokens: Option<u32>,
    pub pricing: Option<Pricing>,
}
```

候选：

```rust
pub struct Candidate {
    pub exposed_id: String,
    pub entry: ModelEntry,
    pub provider: ProviderConfig,
    pub degraded: bool,
}
```

## 媒体与视觉回退

```
请求带图 → collect（找出所有图片槽位）
        → 视觉模型逐张描述（DESCRIBE_PROMPT，max_tokens 512，温度 0）
        → transform::replace 原地替换成 "[Image description: …]"
```

两条触发路径：

- **preflight**：候选不具备 `vision` 能力且请求带图，调用前先换；
- **reactive**：上游明确拒绝媒体（400/415/422/501 + 错误文案含 image/vision/multimodal
  + unsupported/not supported/text only），且仍有图片未处理。

整段操作有 **30 秒硬超时**，超时后剩余图片退化为占位符。单张描述失败也只影响那一张。
只有 `Image`（消息内与工具结果内）参与回退；文档、音频、视频不参与。

## 请求修复器（Rectifier）

上游报错时，先尝试**修好同一个候选**再换人。三个修复器按固定顺序尝试，每个最多 3 轮，
且这条路径**刻意不计入熔断**（修好了不算候选的功劳，修不好也不该算它的错）：

| 修复器 | 修复什么 |
| --- | --- |
| `thinking_signature` | Anthropic thinking 签名类报错：删掉所有 thinking/redacted_thinking 块与 `signature` 字段 |
| `media_fallback` | provider 拒绝图片：把图片块替换成文本占位符 |
| `thinking_budget` | thinking 预算过大：把 `budget_tokens` 减半，下限 1024 |

修复器工作在**编码后的** wire 结构上，因此是按方言生效的。

## 安全设计

- 默认只监听 `127.0.0.1`，并要求 `x-api-key` 或 `Authorization: Bearer <token>`；
  改成 `0.0.0.0` 会让同网段的人可用你的 key，界面会红色告警。
- 令牌比较用定长比较，避免时序泄露。
- **token 不进前端**：界面拿到的只有 `zr-…后四位`，点 Reveal 才单独取一次，Copy 在 Rust 侧写剪贴板。
- **API key 只从钥匙串读**；`ZROUTERY_KEY_*` 环境变量只有 `zroutery-headless` 认，
  因为环境变量同机可见，还会进崩溃报告和 CI 日志。
- 配置文件与账本以 **0600** 写入，目录首次创建时 **0700**；写入是原子替换（临时文件 + fsync + rename）。
- **上游 3xx 不跟随**：reqwest 会跨主机剥掉 `Authorization`，但不会剥自定义头，
  而 Anthropic 的密钥走 `x-api-key`，跟随重定向就会泄露密钥。
- **上游错误体不外泄**：客户端只看到状态摘要，正文（截断 2000 字符）只进日志。
- 请求体上限默认 32 MiB，超限直接在网关 413，不转发。
- CORS 默认关闭；打开后不填 origin 列表会红色告警，填了就只允许列出的 origin，
  方法和请求头也收敛到两个 API 真正用到的那些。
- 请求日志只在内存里（环形缓冲），进程退出即消失；配置文件里不含任何密钥。

## 并发模型

- `tokio` 异步运行时。
- `AppState` 持有：`RwLock<Arc<Registry>>`（配置加预计算表整体替换）、`Arc<Router>`、
  `Arc<Stats>`、`Upstream`、`Arc<dyn SecretStore>`、`RwLock<Ledger>`、
  `ledger_dirty: AtomicBool`、`response_store: ResponseStore`。
- `sync.rs` 提供**容忍中毒**的锁封装：一个线程 panic 不该让整个代理再也拿不到锁。
- 熔断状态与健康度用内部可变结构 + 原子量，读多写少。
- 账本用脏标记，由桌面层按 10 秒定时落盘，而不是每个请求写一次文件。

## 测试策略

- **单元测试**：纯函数（选举打分、策略匹配、失败分类、计费、修复器）。
- **集成测试**：`crates/zroutery-core/tests/` 下有 20 多个集成测试文件，
  覆盖协议金样（`protocol_golden_test.rs`）、路由策略（`routing_policy_test.rs`）、
  层级契约、观测、评估、模型身份、账户、视觉、Gemini、Responses、断路器、e2e 等。
- **端到端冒烟**：`pnpm smoke` 起一个假 provider，跑真二进制与真 HTTP。
- **界面布局测试**：`pnpm test:layout` 先用 `--self-test` 自检判定逻辑，
  再用无头 Chromium 量真实界面的控件高度与基线。

测试数量：默认特性约 **900** 个；开启全部特性（含 `ml` 与 `account`）约 **1160** 个。

## 开发约定

### 命令

```sh
pnpm install      # 装 tauri CLI 和前端依赖
pnpm dev          # 开发模式（热更新）
pnpm build        # 产出 target/release/bundle/{macos,dmg}
pnpm test         # cargo test --workspace
pnpm smoke        # 端到端冒烟测试
pnpm test:layout  # 界面布局测试
```

> `pnpm build` 里的 DMG 步骤用 `hdiutil` + Finder，需要在正常桌面会话里跑；
> 只要 `.app` 的话用 `pnpm tauri build --bundles app`。

### 提交信息规范

每个提交必须是 `<type>(<scope>): <summary>`：

- `type`：`feat` | `fix` | `refactor` | `test` | `perf` | `docs` | `build` | `ci` | `chore`
- `scope`：`core` | `router` | `protocol` | `policy` | `runtime` | `ml` | `account` |
  `provider` | `integration` | `tauri` | `workflow` | `repo`
- `summary`：小写开头、祈使句、不超过 72 字符、句末不加句号

提交信息只描述本次改动本身；不要把任务提示、路线图、评审报告、测试记录或后续计划写进提交信息，
那些属于 `docs/development/`。CI 的 `commit-lint` 工作流会在每个 PR 上逐条校验。

### CI

| 工作流 | 触发 | 内容 |
| --- | --- | --- |
| `ci` | push / PR 到 `main` | `core` 任务（ubuntu）：`cargo clippy -p zroutery-core --all-features -- -D warnings` + `cargo test -p zroutery-core --all-features`；`desktop` 任务（macOS）：`cargo check --workspace` |
| `commit-lint` | 仅 PR 到 `main` | 校验该 PR 内每个提交的主题与正文 |

## 库组件（尚未接入桌面应用）

以下模块已实现并有测试，但当前**没有**被服务路径或桌面命令消费。
把它们理解为 `zroutery-core` 对外的库 API：

| 模块 | 作用 | Feature |
| --- | --- | --- |
| `ml/` | 在线路由模型：32 维特征、四个线性/逻辑模型、数据集、评估、决策协调器 | `ml`（默认关） |
| `account/` | 账户身份、状态、配额、用量、限流跟踪；`newapi` 适配器 | `account`（默认关），`newapi` 依赖 `account` |
| `migration.rs` | 从外部路由器迁移的状态机：`Detected → Prepared → Verified → Switched → Completed`，含快照、回滚与恢复 | 无 |
| `agent_takeover.rs` | 配置字段所有权生命周期：`Verified → Adopted → Released`，含外部修改检测、冲突解决与 Claude/Codex/Gemini 适配器 | 无 |
| `session.rs` | 会话粘性：`free` / `sticky` / `pinned` | 无 |
| `outcome.rs` / `feedback.rs` | 单次请求事实模型与反馈信号（ML 的数据来源） | 无 |

其中 `policy.rs`（路由策略）、`observation.rs`、`stats_ext.rs` 是**已接入**的：
策略在 `server/pipeline.rs` 里解析，观测与统计在 `router.rs` 里参与健康度与打分。

## 已知的文档偏差

代码内部有几处注释落后于实现，读源码时注意：

- `ir/mod.rs` 与 `protocol/mod.rs` 的模块注释仍写「两个 decoder / 两个 encoder」，实际是四个方言。
- `ir/response.rs` 的注释提到 `GET /input_items`，但该路由并不存在。
- `F_STAT_TOTAL_REQUESTS` 的注释写 `log2(count + 1) / 20.0`，实现是 `log2(count) / 20.0`。
