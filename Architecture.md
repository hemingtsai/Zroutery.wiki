# 架构设计 / Architecture

## 项目结构 / Project Structure

```
crates/zroutery-core/     协议转换、模型注册表、路由、计费、预算、HTTP 服务（无 GUI 依赖，180 个测试）
                          Protocol conversion, model registry, routing, billing, budget, HTTP service (no GUI dependencies, 180 tests)
  src/ir.rs               统一中间表示：2 个 decoder + 2 个 encoder，避免 N×M
                          Unified intermediate representation: 2 decoders + 2 encoders, avoiding N×M
  src/protocol/           anthropic.rs / openai.rs，含两个方向的 SSE 状态机
                          anthropic.rs / openai.rs, with SSE state machines in both directions
  src/billing.rs          价格计算（按币种分开）、余额 probe 与五个内置预设
                          Price calculation (by currency), balance probes with five built-in presets
  src/budget.rs           支出账本（落盘）与限额判定：拒绝或降级
                          Spend ledger (persisted) and limit determination: reject or degrade
  src/config.rs           provider、模型身份与 id 推导、路由策略、配置迁移
                          Provider, model identity and ID derivation, routing strategies, config migration
  src/registry.rs         模型 id 解析：id/别名走一次哈希，class 成员表预先算好
                          Model ID resolution: ID/alias goes through one hash, class member table pre-computed
  src/election.rs         按延迟+价格给类内成员打分排序（纯函数，15 个测试）
                          Score and sort class members by latency+price (pure function, 15 tests)
  src/router.rs           类内候选排序、健康度、熔断、失败转移
                          Intra-class candidate ranking, health, circuit breaking, failover
  src/server/mod.rs       axum 路由、鉴权、请求体上限、CORS、选举执行
                          axum routing, authentication, request body limit, CORS, election execution
  src/server/pipeline.rs  单次请求的候选轮询、计费记账、SSE 管道
                          Single request candidate polling, billing accounting, SSE pipeline
  src/sync.rs             容忍中毒的锁封装（一个线程 panic 不该拖垮整个代理）
                          Poison-tolerant lock wrapper (one thread panic shouldn't crash the whole proxy)
  src/circuit_breaker.rs  三状态电路断路器（Closed → Open → HalfOpen）
                          Three-state circuit breaker (Closed → Open → HalfOpen)
  src/upstream.rs         上游 HTTP 客户端
                          Upstream HTTP client
  src/stats.rs            请求统计和日志
                          Request statistics and logging
  src/rectifier/          请求修复器
                          Request rectifiers

src-tauri/                桌面外壳：菜单栏、钥匙串、配置持久化、Tauri 命令
                          Desktop shell: menu bar, keychain, config persistence, Tauri commands

ui/                       React + TypeScript 仪表盘
                          React + TypeScript dashboard

scripts/smoke_test.py     端到端冒烟测试（假 provider → 真二进制 → 真 HTTP）
                          End-to-end smoke test (fake provider → real binary → real HTTP)

scripts/ui_layout_test.py 无头 Chromium 量界面控件的高度和基线
                          Headless Chromium measuring UI control height and baseline
```

## 数据流 / Data Flow

```
客户端 ──┬─ POST /v1/messages          (Anthropic 方言)
         └─ POST /v1/chat/completions  (OpenAI 方言)
                    │
              统一 IR + 路由 + 失败转移
                    │
         ┌──────────┴──────────┐
    DeepSeek (OpenAI 兼容)   OpenAI / Anthropic / Ollama / vLLM …
```

### 请求处理流程 / Request Processing Flow

1. **接收请求** / **Receive Request**
   - 解析 HTTP 请求体 / Parse HTTP request body
   - 验证认证令牌 / Verify authentication token
   - 检查请求体大小限制 / Check request body size limit

2. **协议转换** / **Protocol Conversion**
   - Anthropic Messages → IR / OpenAI Chat Completions → IR
   - 统一中间表示 / Unified intermediate representation

3. **模型解析** / **Model Resolution**
   - 精确模型 ID 或别名 / Exact model ID or alias
   - `*-class` 虚拟 ID / `*-class` virtual ID
   - Claude 风格名称映射 / Claude-style name mapping

4. **预算检查** / **Budget Check**
   - 检查所有适用预算 / Check all applicable budgets
   - 决定：允许、拒绝或降级 / Decide: allow, reject, or degrade

5. **路由选择** / **Routing Selection**
   - 根据策略选择候选模型 / Select candidate models based on strategy
   - 考虑电路断路器状态 / Consider circuit breaker state
   - 生成失败转移计划 / Generate failover plan

6. **上游请求** / **Upstream Request**
   - 转换为上游协议 / Convert to upstream protocol
   - 发送 HTTP 请求 / Send HTTP request
   - 处理响应或错误 / Handle response or error

7. **响应处理** / **Response Processing**
   - 转换回客户端协议 / Convert back to client protocol
   - 记录费用 / Record cost
   - 更新健康状态 / Update health status
   - 返回响应 / Return response

## 协议转换 / Protocol Conversion

### 已覆盖 / Covered

- 文本 / Text
- system prompt
- 多轮 / Multi-turn
- 工具调用（含流式增量 JSON）/ Tool calls (including streaming incremental JSON)
- 工具结果 / Tool results
- 图片 / Images
- extended thinking ↔ `reasoning_content`
- 停止原因 / Stop reasons
- usage（含缓存命中和 reasoning tokens）
- `stop_sequences` ↔ `stop`
- `reasoning_effort` ↔ thinking budget

### 已知限制 / Known Limitations

- `n > 1` 只取第一个 choice（Anthropic 方言没有对应概念）
  `n > 1` only takes the first choice (Anthropic dialect has no equivalent concept)

- `count_tokens` 是估算：各家 tokenizer 不同，没有可共用的实现
  `count_tokens` is an estimation: each provider's tokenizer differs, no shared implementation

- Anthropic 的 `signature` / `redacted_thinking` 在转成 OpenAI 方言时会丢失，反向没问题
  Anthropic's `signature` / `redacted_thinking` is lost when converting to OpenAI dialect, reverse is fine

- 流式一旦开始就不再转移：握手失败可以换下一个候选，中途断了只能把错误透传给客户端
  Once streaming starts, no more transfer: handshake failure can switch to next candidate, mid-stream failure passes error to client

- 音频、文件、server-side tools 这类块会被丢掉而不是报错
  Audio, file, server-side tools blocks are dropped, not errored

## 核心数据结构 / Core Data Structures

### ChatRequest (IR)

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
}
```

### ModelEntry

```rust
pub struct ModelEntry {
    pub provider_id: String,
    pub upstream_model: String,
    pub class: Option<ModelClass>,
    pub priority: i32,
    pub weight: u32,
    pub enabled: bool,
    pub supports_tools: bool,
    pub supports_vision: bool,
    pub supports_thinking: bool,
    pub display_name: Option<String>,
    pub aliases: Vec<String>,
    pub max_output_tokens: Option<u32>,
    pub pricing: Option<Pricing>,
}
```

### Candidate

```rust
pub struct Candidate {
    pub exposed_id: String,
    pub entry: ModelEntry,
    pub provider: ProviderConfig,
    pub degraded: bool,
}
```

## 安全设计 / Security Design

- 默认只监听 `127.0.0.1`，并且要求 `x-api-key` 或 `Authorization: Bearer <token>`
  Listens on `127.0.0.1` by default, requires `x-api-key` or `Authorization: Bearer <token>`

- 改成 `0.0.0.0` 会让同网段的人可用你的 key，界面会红色告警
  Changing to `0.0.0.0` allows people on the same network to use your key, UI shows red warning

- token 比较用的是定长比较，避免时序泄露
  Token comparison uses constant-time comparison to avoid timing leaks

- token 不进前端：界面拿到的只有 `zr-…后四位`
  Tokens don't enter frontend: UI only gets `zr-…last four digits`

- API key 只从钥匙串读
  API keys are only read from keychain

- 请求体上限默认 32 MiB（Routing 面板可调）
  Request body limit defaults to 32 MiB (configurable in Routing panel)

- CORS 默认关闭
  CORS is disabled by default

- 请求日志只在内存里（环形缓冲，默认 500 条），进程退出即消失
  Request logs only in memory (ring buffer, default 500 entries), disappear on process exit

## 错误处理 / Error Handling

### 错误分类 / Error Classification

- **可重试** / **Retryable**：网络错误、超时、上游 5xx 等
  Network errors, timeouts, upstream 5xx, etc.

- **影响健康度** / **Counts against health**：上游错误、超时等
  Upstream errors, timeouts, etc.

- **不影响健康度** / **Doesn't count against health**：客户端错误、预算超限等
  Client errors, budget exceeded, etc.

### 错误映射 / Error Mapping

```rust
impl Error {
    pub fn status(&self) -> StatusCode { ... }
    pub fn kind(&self) -> &'static str { ... }
    pub fn is_retryable(&self) -> bool { ... }
    pub fn counts_against_health(&self) -> bool { ... }
    pub fn to_wire(&self, dialect: Dialect) -> Value { ... }
}
```

## 并发模型 / Concurrency Model

- 使用 `tokio` 异步运行时 / Uses `tokio` async runtime
- `Arc<AppConfig>` 共享配置 / Shared configuration with `Arc<AppConfig>`
- `RwLock<Registry>` 读写锁 / Read-write lock for registry
- `Mutex` 保护健康状态 / Mutex protects health state
- 原子操作用于断路器计数器 / Atomic operations for circuit breaker counters

## 测试策略 / Testing Strategy

- **单元测试** / **Unit Tests**：纯函数测试，如选举算法、配置验证
  Pure function tests, like election algorithm, config validation

- **集成测试** / **Integration Tests**：端到端测试，如冒烟测试
  End-to-end tests, like smoke tests

- **UI 测试** / **UI Tests**：无头 Chromium 测量界面布局
  Headless Chromium measuring UI layout

### 测试覆盖率 / Test Coverage

- 核心逻辑：180+ 个测试 / Core logic: 180+ tests
- 选举算法：15 个测试 / Election algorithm: 15 tests
- 配置验证：20+ 个测试 / Config validation: 20+ tests
- 路由逻辑：15+ 个测试 / Routing logic: 15+ tests

## 开发提示 / Development Tips

- provider 的 "Compatibility" 开关用来对付 "OpenAI 兼容" 的方言差异
  Provider "Compatibility" toggle handles "OpenAI compatible" dialect differences

- `cargo test -p zroutery-core` 只跑纯逻辑，秒级
  `cargo test -p zroutery-core` runs only pure logic, completes in seconds

- 想看请求细节：`ZROUTERY_LOG=debug`
  To see request details: `ZROUTERY_LOG=debug`

- 价格是每百万 token，不是每 token
  Price is per million tokens, not per token

- 配置变更后，进行中的请求使用旧配置
  After config changes, in-flight requests use the old config

- 电路断路器状态跨配置重新加载保持
  Circuit breaker state persists across config reloads