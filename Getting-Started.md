# 快速入门

## 安装

### 前置条件

- Rust 1.80+
- Node 20+
- pnpm
- Xcode Command Line Tools (macOS)

### 安装步骤

```sh
# 克隆仓库
git clone https://github.com/user/zroutery.git
cd zroutery

# 安装依赖
pnpm install

# 开发模式（热更新）
pnpm dev

# 构建发布版本
pnpm build

# 运行测试
pnpm test
```

## 首次运行

首次运行会在以下位置生成配置文件和本地 token：

```
~/Library/Application Support/app.zroutery.desktop/config.json
```

API key 存储在 macOS 钥匙串中，不会写入配置文件。

### 配置文件结构

配置文件 `config.json` 包含以下主要部分：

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

## 无头模式

无图形环境时可以只跑代理：

```sh
cargo run -p zroutery --bin zroutery-headless
```

可选环境变量：
- `ZROUTERY_CONFIG_DIR=/path/to/dir` - 配置目录
- `ZROUTERY_KEY_PROVIDER_DEEPSEEK=sk-xxx` - API key

### 无头模式命令行选项

```sh
# 运行选举并打印结果
zroutery-headless --elect

# 查询所有提供商余额
zroutery-headless --balances
```

## 连接客户端

### Anthropic 风格

```sh
export ANTHROPIC_BASE_URL=http://127.0.0.1:8787
export ANTHROPIC_AUTH_TOKEN=zr-…
export ANTHROPIC_MODEL=sonnet-class
```

### OpenAI 风格

```sh
export OPENAI_BASE_URL=http://127.0.0.1:8787/v1
export OPENAI_API_KEY=zr-…
```

### 测试连接

```sh
# Anthropic 风格测试
curl http://127.0.0.1:8787/v1/messages \
  -H "x-api-key: $TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "model": "sonnet-class",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "hi"}]
  }'

# OpenAI 风格测试
curl http://127.0.0.1:8787/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' \
  -d '{
    "model": "sonnet-class",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

## 测试

```sh
# 单元测试
pnpm test

# 端到端冒烟测试
pnpm smoke

# UI 布局测试
pnpm test:layout

# 仅运行核心逻辑测试
cargo test -p zroutery-core
```

### 调试模式

```sh
# 启用详细日志
ZROUTERY_LOG=debug cargo run -p zroutery --bin zroutery-headless
```