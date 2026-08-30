# Zroutery Wiki

Welcome to the Zroutery documentation hub!

## What is Zroutery?

Zroutery is a local LLM proxy that aggregates multiple LLM providers into a single local endpoint, providing both Anthropic Messages API and OpenAI Chat Completions API.

### Architecture Overview

```
Client ──┬─ POST /v1/messages          (Anthropic dialect)
         └─ POST /v1/chat/completions  (OpenAI dialect)
                    │
              Unified IR + Routing + Failover
                    │
         ┌──────────┴──────────┐
    DeepSeek (OpenAI compat)   OpenAI / Anthropic / Ollama / vLLM …
```

## Key Features

- **Multi-provider Aggregation**: Supports OpenAI, Anthropic, DeepSeek, Ollama, vLLM, etc.
- **Unified API**: Exposes both Anthropic and OpenAI compatible endpoints
- **Smart Routing**: Five routing strategies including Balanced (Election) strategy
- **Failover**: Automatic fault detection and failover
- **Budget Control**: Set daily/monthly spending limits
- **Balance Inquiry**: Supports balance queries for multiple providers
- **Cost Estimation**: Per-currency statistics with cache hit billing
- **Circuit Breaker**: Three-state circuit breaker (Closed → Open → HalfOpen)
- **Election Mechanism**: Automatic model selection based on latency and price

## Quick Navigation

- [Getting Started](Getting-Started-EN.md) - Installation and first run
- [Configuration](Configuration-EN.md) - Three-step configuration guide
- [API Endpoints](API-EN.md) - Supported endpoints and usage
- [Architecture](Architecture-EN.md) - Project structure and protocol conversion

## Requirements

- Rust 1.80+
- Node 20+
- pnpm
- Xcode Command Line Tools (macOS)

## Project Structure

```
crates/zroutery-core/     Protocol conversion, model registry, routing, billing, budget, HTTP service
src-tauri/                Desktop shell: menu bar, keychain, config persistence, Tauri commands
ui/                       React + TypeScript dashboard
scripts/                  End-to-end tests and UI layout tests
```

## License

MIT License