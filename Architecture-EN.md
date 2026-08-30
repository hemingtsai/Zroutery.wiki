# Architecture

## Project Structure

```
crates/zroutery-core/     Protocol conversion, model registry, routing, billing, budget, HTTP service (no GUI dependencies, 180 tests)
  src/ir.rs               Unified intermediate representation: 2 decoders + 2 encoders, avoiding N×M
  src/protocol/           anthropic.rs / openai.rs, with SSE state machines in both directions
  src/billing.rs          Price calculation (by currency), balance probes with five built-in presets
  src/budget.rs           Spend ledger (persisted) and limit determination: reject or degrade
  src/config.rs           Provider, model identity and ID derivation, routing strategies, config migration
  src/registry.rs         Model ID resolution: ID/alias goes through one hash, class member table pre-computed
  src/election.rs         Score and sort class members by latency+price (pure function, 15 tests)
  src/router.rs           Intra-class candidate ranking, health, circuit breaking, failover
  src/server/mod.rs       axum routing, authentication, request body limit, CORS, election execution
  src/server/pipeline.rs  Single request candidate polling, billing accounting, SSE pipeline
  src/sync.rs             Poison-tolerant lock wrapper (one thread panic shouldn't crash the whole proxy)
  src/circuit_breaker.rs  Three-state circuit breaker (Closed → Open → HalfOpen)
  src/upstream.rs         Upstream HTTP client
  src/stats.rs            Request statistics and logging
  src/rectifier/          Request rectifiers

src-tauri/                Desktop shell: menu bar, keychain, config persistence, Tauri commands

ui/                       React + TypeScript dashboard

scripts/smoke_test.py     End-to-end smoke test (fake provider → real binary → real HTTP)

scripts/ui_layout_test.py Headless Chromium measuring UI control height and baseline
```

## Data Flow

```
Client ──┬─ POST /v1/messages          (Anthropic dialect)
         └─ POST /v1/chat/completions  (OpenAI dialect)
                    │
              Unified IR + Routing + Failover
                    │
         ┌──────────┴──────────┐
    DeepSeek (OpenAI compat)   OpenAI / Anthropic / Ollama / vLLM …
```

### Request Processing Flow

1. **Receive Request**
   - Parse HTTP request body
   - Verify authentication token
   - Check request body size limit

2. **Protocol Conversion**
   - Anthropic Messages → IR / OpenAI Chat Completions → IR
   - Unified intermediate representation

3. **Model Resolution**
   - Exact model ID or alias
   - `*-class` virtual ID
   - Claude-style name mapping

4. **Budget Check**
   - Check all applicable budgets
   - Decide: allow, reject, or degrade

5. **Routing Selection**
   - Select candidate models based on strategy
   - Consider circuit breaker state
   - Generate failover plan

6. **Upstream Request**
   - Convert to upstream protocol
   - Send HTTP request
   - Handle response or error

7. **Response Processing**
   - Convert back to client protocol
   - Record cost
   - Update health status
   - Return response

## Protocol Conversion

### Covered

- Text
- System prompt
- Multi-turn
- Tool calls (including streaming incremental JSON)
- Tool results
- Images
- Extended thinking ↔ `reasoning_content`
- Stop reasons
- Usage (including cache hits and reasoning tokens)
- `stop_sequences` ↔ `stop`
- `reasoning_effort` ↔ thinking budget

### Known Limitations

- `n > 1` only takes the first choice (Anthropic dialect has no equivalent concept)
- `count_tokens` is an estimation: each provider's tokenizer differs, no shared implementation
- Anthropic's `signature` / `redacted_thinking` is lost when converting to OpenAI dialect, reverse is fine
- Once streaming starts, no more transfer: handshake failure can switch to next candidate, mid-stream failure passes error to client
- Audio, file, server-side tools blocks are dropped, not errored

## Core Data Structures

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

## Security Design

- Listens on `127.0.0.1` by default, requires `x-api-key` or `Authorization: Bearer <token>`
- Changing to `0.0.0.0` allows people on the same network to use your key, UI shows red warning
- Token comparison uses constant-time comparison to avoid timing leaks
- Tokens don't enter frontend: UI only gets `zr-…last four digits`
- API keys are only read from keychain
- Request body limit defaults to 32 MiB (configurable in Routing panel)
- CORS is disabled by default
- Request logs only in memory (ring buffer, default 500 entries), disappear on process exit

## Error Handling

### Error Classification

- **Retryable**: Network errors, timeouts, upstream 5xx, etc.
- **Counts against health**: Upstream errors, timeouts, etc.
- **Doesn't count against health**: Client errors, budget exceeded, etc.

### Error Mapping

```rust
impl Error {
    pub fn status(&self) -> StatusCode { ... }
    pub fn kind(&self) -> &'static str { ... }
    pub fn is_retryable(&self) -> bool { ... }
    pub fn counts_against_health(&self) -> bool { ... }
    pub fn to_wire(&self, dialect: Dialect) -> Value { ... }
}
```

## Concurrency Model

- Uses `tokio` async runtime
- `Arc<AppConfig>` shared configuration
- `RwLock<Registry>` read-write lock
- `Mutex` protects health state
- Atomic operations for circuit breaker counters

## Testing Strategy

- **Unit Tests**: Pure function tests, like election algorithm, config validation
- **Integration Tests**: End-to-end tests, like smoke tests
- **UI Tests**: Headless Chromium measuring UI layout

### Test Coverage

- Core logic: 180+ tests
- Election algorithm: 15 tests
- Config validation: 20+ tests
- Routing logic: 15+ tests

## Development Tips

- Provider "Compatibility" toggle handles "OpenAI compatible" dialect differences
- `cargo test -p zroutery-core` runs only pure logic, completes in seconds
- To see request details: `ZROUTERY_LOG=debug`
- Price is per million tokens, not per token
- After config changes, in-flight requests use the old config
- Circuit breaker state persists across config reloads