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

## 无头模式 / Headless Mode

无图形环境时可以只跑代理：
In headless environments, you can run just the proxy:

```sh
cargo run -p zroutery --bin zroutery-headless
```

可选环境变量 / Optional environment variables:
- `ZROUTERY_CONFIG_DIR=/path/to/dir`
- `ZROUTERY_KEY_PROVIDER_DEEPSEEK=sk-xxx`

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

## 测试 / Testing

```sh
# 单元测试 / Unit tests
pnpm test

# 端到端冒烟测试 / End-to-end smoke test
pnpm smoke

# UI 布局测试 / UI layout test
pnpm test:layout
```