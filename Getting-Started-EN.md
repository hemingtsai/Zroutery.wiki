# Getting Started

## Installation

### Prerequisites

- Rust 1.80+
- Node 20+
- pnpm
- Xcode Command Line Tools (macOS)

### Installation Steps

```sh
# Clone the repository
git clone https://github.com/user/zroutery.git
cd zroutery

# Install dependencies
pnpm install

# Development mode (hot reload)
pnpm dev

# Build release version
pnpm build

# Run tests
pnpm test
```

## First Run

On first run, a config file and local token will be generated at:

```
~/Library/Application Support/app.zroutery.desktop/config.json
```

API keys are stored in the macOS Keychain and are not written to config files.

### Config File Structure

The config file `config.json` contains these main sections:

```json
{
  "server": {
    "host": "127.0.0.1",
    "port": 8787,
    "require_auth": true,
    "auth_token": "generated-token",
    "autostart": true,
    "allow_cors": false,
    "cors_origins": [],
    "max_body_mib": 32,
    "log_limit": 500,
    "bypass_proxy": false
  },
  "routing": {
    "strategy": "priority",
    "failover": true,
    "max_attempts": 3,
    "circuit_breaker": {
      "failure_threshold": 4,
      "success_threshold": 2,
      "timeout_secs": 60,
      "error_rate_threshold": 0.6,
      "min_requests": 10
    },
    "match_claude_names": true,
    "elect_on_start": true
  },
  "providers": [],
  "models": [],
  "budgets": []
}
```

## Headless Mode

In headless environments, you can run just the proxy:

```sh
cargo run -p zroutery --bin zroutery-headless
```

Optional environment variables:
- `ZROUTERY_CONFIG_DIR=/path/to/dir` - Config directory
- `ZROUTERY_KEY_PROVIDER_DEEPSEEK=sk-xxx` - API key

### Headless CLI Options

```sh
# Run election and print results
zroutery-headless --elect

# Query all provider balances
zroutery-headless --balances
```

## Connecting Clients

### Anthropic Style

```sh
export ANTHROPIC_BASE_URL=http://127.0.0.1:8787
export ANTHROPIC_AUTH_TOKEN=zr-…
export ANTHROPIC_MODEL=sonnet-class
```

### OpenAI Style

```sh
export OPENAI_BASE_URL=http://127.0.0.1:8787/v1
export OPENAI_API_KEY=zr-…
```

### Test Connection

```sh
# Anthropic style test
curl http://127.0.0.1:8787/v1/messages \
  -H "x-api-key: $TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "model": "sonnet-class",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "hi"}]
  }'

# OpenAI style test
curl http://127.0.0.1:8787/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "model": "sonnet-class",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

## Testing

```sh
# Unit tests
pnpm test

# End-to-end smoke test
pnpm smoke

# UI layout test
pnpm test:layout

# Run only core logic tests
cargo test -p zroutery-core
```

### Debug Mode

```sh
# Enable verbose logging
ZROUTERY_LOG=debug cargo run -p zroutery --bin zroutery-headless
```