# 架构设计

## 项目结构

```
crates/zroutery-core/     协议转换、模型注册表、路由、计费、预算、HTTP 服务（无 GUI 依赖，180 个测试）
  src/ir.rs               统一中间表示：2 个 decoder + 2 个 encoder，避免 N×M
  src/protocol/           anthropic.rs / openai.rs，含两个方向的 SSE 状态机
  src/billing.rs          价格计算（按币种分开）、余额 probe 与五个内置预设
  src/budget.rs           支出账本（落盘）与限额判定：拒绝或降级
  src/config.rs           provider、模型身份与 id 推导、路由策略、配置迁移
  src/registry.rs         模型 id 解析：id/别名走一次哈希，class 成员表预先算好
  src/election.rs         按延迟+价格给类内成员打分排序（纯函数，15 个测试）
  src/router.rs           类内候选排序、健康度、熔断、失败转移
  src/server/mod.rs       axum 路由、鉴权、请求体上限、CORS、选举执行
  src/server/pipeline.rs  单次请求的候选轮询、计费记账、SSE 管道
  src/sync.rs             容忍中毒的锁封装（一个线程 panic 不该拖垮整个代理）
  src/circuit_breaker.rs  三状态电路断路器（Closed → Open → HalfOpen）
  src/upstream.rs         上游 HTTP 客户端
  src/stats.rs            请求统计和日志
  src/rectifier/          请求修复器

src-tauri/                桌面外壳：菜单栏、钥匙串、配置持久化、Tauri 命令

ui/                       React + TypeScript 仪表盘

scripts/smoke_test.py     端到端冒烟测试（假 provider → 真二进制 → 真 HTTP）

scripts/ui_layout_test.py 无头 Chromium 量界面控件的高度和基线
```

## 数据流

```
客户端 ──┬─ POST /v1/messages          (Anthropic 方言)
         └─ POST /v1/chat/completions  (OpenAI 方言)
                    │
              统一 IR + 路由 + 失败转移
                    │
         ┌──────────┴──────────┐
    DeepSeek (OpenAI 兼容)   OpenAI / Anthropic / Ollama / vLLM …
```

### 请求处理流程

1. **接收请求**
   - 解析 HTTP 请求体
   - 验证认证令牌
   - 检查请求体大小限制

2. **协议转换**
   - Anthropic Messages → IR / OpenAI Chat Completions → IR
   - 统一中间表示

3. **模型解析**
   - 精确模型 ID 或别名
   - `*-class` 虚拟 ID
   - Claude 风格名称映射

4. **预算检查**
   - 检查所有适用预算
   - 决定：允许、拒绝或降级

5. **路由选择**
   - 根据策略选择候选模型
   - 考虑电路断路器状态
   - 生成失败转移计划

6. **上游请求**
   - 转换为上游协议
   - 发送 HTTP 请求
   - 处理响应或错误

7. **响应处理**
   - 转换回客户端协议
   - 记录费用
   - 更新健康状态
   - 返回响应

## 协议转换

### 已覆盖

- 文本
- system prompt
- 多轮
- 工具调用（含流式增量 JSON）
- 工具结果
- 图片
- extended thinking ↔ `reasoning_content`
- 停止原因
- usage（含缓存命中和 reasoning tokens）
- `stop_sequences` ↔ `stop`
- `reasoning_effort` ↔ thinking budget

### 已知限制

- `n > 1` 只取第一个 choice（Anthropic 方言没有对应概念）
- `count_tokens` 是估算：各家 tokenizer 不同，没有可共用的实现
- Anthropic 的 `signature` / `redacted_thinking` 在转成 OpenAI 方言时会丢失，反向没问题
- 流式一旦开始就不再转移：握手失败可以换下一个候选，中途断了只能把错误透传给客户端
- 音频、文件、server-side tools 这类块会被丢掉而不是报错

## 核心数据结构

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

## 安全设计

- 默认只监听 `127.0.0.1`，并且要求 `x-api-key` 或 `Authorization: Bearer <token>`
- 改成 `0.0.0.0` 会让同网段的人可用你的 key，界面会红色告警
- token 比较用的是定长比较，避免时序泄露
- token 不进前端：界面拿到的只有 `zr-…后四位`
- API key 只从钥匙串读
- 请求体上限默认 32 MiB（Routing 面板可调）
- CORS 默认关闭
- 请求日志只在内存里（环形缓冲，默认 500 条），进程退出即消失

## 错误处理

### 错误分类

- **可重试**：网络错误、超时、上游 5xx 等
- **影响健康度**：上游错误、超时等
- **不影响健康度**：客户端错误、预算超限等

### 错误映射

```rust
impl Error {
    pub fn status(&self) -> StatusCode { ... }
    pub fn kind(&self) -> &'static str { ... }
    pub fn is_retryable(&self) -> bool { ... }
    pub fn counts_against_health(&self) -> bool { ... }
    pub fn to_wire(&self, dialect: Dialect) -> Value { ... }
}
```

## 并发模型

- 使用 `tokio` 异步运行时
- `Arc<AppConfig>` 共享配置
- `RwLock<Registry>` 读写锁
- `Mutex` 保护健康状态
- 原子操作用于断路器计数器

## 测试策略

- **单元测试**：纯函数测试，如选举算法、配置验证
- **集成测试**：端到端测试，如冒烟测试
- **UI 测试**：无头 Chromium 测量界面布局

### 测试覆盖率

- 核心逻辑：180+ 个测试
- 选举算法：15 个测试
- 配置验证：20+ 个测试
- 路由逻辑：15+ 个测试

## 开发提示

- provider 的 "Compatibility" 开关用来对付 "OpenAI 兼容" 的方言差异
- `cargo test -p zroutery-core` 只跑纯逻辑，秒级
- 想看请求细节：`ZROUTERY_LOG=debug`
- 价格是每百万 token，不是每 token
- 配置变更后，进行中的请求使用旧配置
- 电路断路器状态跨配置重新加载保持