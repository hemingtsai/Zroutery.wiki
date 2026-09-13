# 快速入门

## 安装

### 前置条件

- Rust 1.80+
- Node 20+
- pnpm
- Xcode Command Line Tools (macOS)

### 从源码构建

```sh
git clone https://github.com/hemingtsai/Zroutery.git
cd Zroutery

pnpm install      # 装 tauri CLI 和前端依赖
pnpm dev          # 开发模式（热更新）
pnpm build        # 构建发布版本
pnpm test         # cargo test --workspace
```

> `pnpm build` 里的 DMG 步骤用 `hdiutil` + Finder，需要在正常桌面会话里跑；
> 只要 `.app` 的话用 `pnpm tauri build --bundles app`。打出来的 `.app` 约 13MB，
> 里面同时带了 `zroutery-headless`。

## 首次运行

首次运行会生成配置文件和本地访问令牌：

| 平台 | 配置目录 |
| --- | --- |
| macOS | `~/Library/Application Support/app.zroutery.desktop/` |
| Windows | `%APPDATA%\app.zroutery.desktop\` |
| Linux | `~/.config/app.zroutery.desktop/` |

目录里有两个文件：

- **`config.json`** — 全部配置（provider、模型、路由、预算等），**不含任何密钥**；
- **`spend.json`** — 支出账本，重启后预算限额不失忆。

两者都以 0600 权限写入，目录在首次创建时设为 0700。API key 存在系统钥匙串里
（macOS 钥匙串 / Windows 凭据管理器），配置文件里只有一个 `key_ref`。

> 想换目录：设 `ZROUTERY_CONFIG_DIR=/path/to/dir`。

## 三步配置

1. **Providers**：加一个 provider（选 OpenAI 兼容或 Anthropic），填 base URL，粘 API key。
   点 **Fetch models** 可以把上游模型列表拉下来。如果 provider 提供余额接口，
   在新增表单里就能顺手选好预设。
2. **Models**：给每个模型选一个 **tier**（`fast` / `standard` / `reasoning` / `frontier`）。
   **级别永远由你指定，程序不猜**。没选级别的模型仍可以用精确 id 调用，但不参与
   `*-class` 路由，界面会一直提醒你。
3. **Routing**：选类内策略、失败转移次数、熔断阈值。详见[路由与策略](Routing.md)。

配好之后对外可用的模型形如：

```
deepseek-deepseek-v4-flash   (fast)          openai-gpt-5.3-sol   (reasoning)
deepseek-deepseek-v4-pro     (standard)      frontier-class  reasoning-class
                                             standard-class  fast-class
```

## 无头模式

无图形环境时可以只跑代理：

```sh
cargo run -p zroutery --bin zroutery-headless
```

可选环境变量：

- `ZROUTERY_CONFIG_DIR=/path/to/dir` — 配置目录
- `ZROUTERY_KEY_PROVIDER_DEEPSEEK=sk-xxx` — API key（**只有无头模式认**，GUI 不认）
- `ZROUTERY_NO_PROXY=1` — 忽略系统代理
- `ZROUTERY_LOG=debug` — 日志级别

### 命令行选项

```sh
zroutery-headless --elect      # 跑一次选举，打印每个 tier 的排序后退出
zroutery-headless --balances   # 逐个查 provider 余额、打印后退出，适合塞进 cron
```

`--elect` 与 `--balances` 同时给出时以 `--elect` 为准。两个选项都没有 `--help`/`--version`；
有 provider 检查失败时 `--balances` 会以非零码退出。

```sh
$ zroutery-headless --elect
standard-class:
  deepseek-deepseek-v4-pro     primary: 640 ms, 0.0060 CNY per reference request
  openai-gpt-sonnet            fallback 1: 710 ms, 0.0600 CNY per reference request

$ zroutery-headless --balances
deepseek: 48.75 CNY remaining
```

## 连接客户端

### Anthropic 风格（含 Claude Code）

```sh
export ANTHROPIC_BASE_URL=http://127.0.0.1:8787
export ANTHROPIC_AUTH_TOKEN=zr-…        # 界面里 Copy token
export ANTHROPIC_MODEL=standard-class
```

### OpenAI 风格

```sh
export OPENAI_BASE_URL=http://127.0.0.1:8787/v1
export OPENAI_API_KEY=zr-…
```

### 测试连接

```sh
# Anthropic 方言
curl http://127.0.0.1:8787/v1/messages \
  -H "x-api-key: $TOKEN" -H 'content-type: application/json' \
  -d '{"model":"standard-class","max_tokens":256,"messages":[{"role":"user","content":"hi"}]}'

# OpenAI 方言
curl http://127.0.0.1:8787/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"model":"standard-class","max_tokens":256,"messages":[{"role":"user","content":"hi"}]}'

# Responses 方言
curl http://127.0.0.1:8787/v1/responses \
  -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"model":"standard-class","input":[{"type":"message","role":"user","content":[{"type":"input_text","text":"hi"}]}]}'

# 免鉴权的健康检查
curl http://127.0.0.1:8787/health
```

响应头里的 `x-zroutery-model` / `x-zroutery-provider` 告诉你这次实际是谁答的。

## 界面一览

| 页面 | 内容 |
| --- | --- |
| **Overview** | 网关状态、模型/provider 计数、路由流向图、最近请求 |
| **Models** | 模型列表与详情（tier、能力、价格、延迟、故障） |
| **Providers** | provider 列表与详情、密钥、余额检查、CC Switch 导入、模型抓取 |
| **Routing** | 类内策略、选举、失败转移、熔断、Auto Mode 分类器候选池 |
| **Activity** | 请求时间线、模型健康度、花费汇总、重置计数 |
| **Settings** | 外观与语言、窗口行为、视觉回退、网关、CORS、预算、别名与打分、内部日志 |

界面语言支持**中文 / English**，在 Settings → Appearance 切换（存在浏览器 localStorage 里，
不写进配置文件）。主题有跟随系统 / 亮 / 暗三种。

## 测试

```sh
pnpm test         # cargo test --workspace
cargo test -p zroutery-core          # 只跑纯逻辑，秒级
cargo test -p zroutery-core --all-features   # 连 ml / account 一起测
pnpm smoke        # 端到端：假 provider → 真二进制 → 真 HTTP
pnpm test:layout  # 无头 Chromium 量真实界面的控件
```

### 调试

```sh
ZROUTERY_LOG=debug cargo run -p zroutery --bin zroutery-headless
```

界面 Settings 最下方还有内部日志查看器（每 1.5 秒轮询一次）。
