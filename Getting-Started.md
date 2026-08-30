# 快速入门 / Getting Started

## 安装 / Installation

### 前置条件 / Prerequisites

- Rust 1.80+
- Node 20+
- pnpm
- Xcode Command Line Tools (macOS)

### 安装步骤 / Installation Steps

```sh
# 克隆仓库 / Clone the repository
git clone https://github.com/user/zroutery.git
cd zroutery

# 安装依赖 / Install dependencies
pnpm install

# 开发模式（热更新）/ Development mode (hot reload)
pnpm dev

# 构建发布版本 / Build release version
pnpm build

# 运行测试 / Run tests
pnpm test
```

## 首次运行 / First Run

首次运行会在以下位置生成配置文件和本地 token：
On first run, a config file and local token will be generated at:

```
~/Library/Application Support/app.zroutery.desktop/config.json
```

API key 存储在 macOS 钥匙串中，不会写入配置文件。
API keys are stored in the macOS Keychain and are not written to config files.

### 配置文件结构 / Config File Structure

配置文件 `config.json` 包含以下主要部分：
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

## 无头模式 / Headless Mode

无图形环境时可以只跑代理：
In headless environments, you can run just the proxy:

```sh
cargo run -p zroutery --bin zroutery-headless
```

可选环境变量 / Optional environment variables:
- `ZROUTERY_CONFIG_DIR=/path/to/dir` - 配置目录 / Config directory
- `ZROUTERY_KEY_PROVIDER_DEEPSEEK=sk-xxx` - API key / API key

### 无头模式命令行选项 / Headless CLI Options

```sh
# 运行选举并打印结果 / Run election and print results
zroutery-headless --elect

# 查询所有提供商余额 / Query all provider balances
zroutery-headless --balances
```

## 连接客户端 / Connecting Clients

### Anthropic 风格 / Anthropic Style

```sh
export ANTHROPIC_BASE_URL=http://127.0.0.1:8787
export ANTHROPIC_AUTH_TOKEN=zr-…
export ANTHROPIC_MODEL=sonnet-class
```

### OpenAI 风格 / OpenAI Style

```sh
export OPENAI_BASE_URL=http://127.0.0.1:8787/v1
export OPENAI_API_KEY=zr-…
```

### 测试连接 / Test Connection

```sh
# Anthropic 风格测试 / Anthropic style test
curl http://127.0.0.1:8787/v1/messages \
  -H "x-api-key: $TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "model": "sonnet-class",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "hi"}]
  }'

# OpenAI 风格测试 / OpenAI style test
curl http://127.0.0.1:8787/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "model": "sonnet-class",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

## 测试 / Testing

```sh
# 单元测试 / Unit tests
pnpm test

# 端到端冒烟测试 / End-to-end smoke test
pnpm smoke

# UI 布局测试 / UI layout test
pnpm test:layout

# 仅运行核心逻辑测试 / Run only core logic tests
cargo test -p zroutery-core
```

### 调试模式 / Debug Mode

```sh
# 启用详细日志 / Enable verbose logging
ZROUTERY_LOG=debug cargo run -p zroutery --bin zroutery-headless
```