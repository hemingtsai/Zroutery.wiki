# 配置指南

## 配置文件

配置文件是 JSON，位置按优先级：

| 平台 | 路径 |
| --- | --- |
| 任意（覆盖用） | `$ZROUTERY_CONFIG_DIR/config.json` |
| macOS | `~/Library/Application Support/app.zroutery.desktop/config.json` |
| Windows | `%APPDATA%\app.zroutery.desktop\config.json` |
| Linux | `~/.config/app.zroutery.desktop/config.json` |

同目录下还有 **`spend.json`**：支出账本。配置以 **0600** 权限写入，目录在**首次创建**时设为 0700
（如果你显式指定了 `ZROUTERY_CONFIG_DIR`，目录权限保持你原来的设置）。配置损坏时会被备份成
`config.broken.json`，然后载入默认值。

**密钥不在配置文件里**：provider 只保存一个 `key_ref`，真正的 API key 存在系统钥匙串
（服务名 `app.zroutery.desktop`；Windows 用凭据管理器）。只有 `zroutery-headless` 会额外认
`ZROUTERY_KEY_<REF>` 环境变量（`provider:deepseek` → `ZROUTERY_KEY_PROVIDER_DEEPSEEK`），GUI 不认。

`auth_token` 是本地访问令牌，首次运行生成为 `zr-<uuid>`。界面快照里的 `auth_token` 一律为空，
只给 `token_hint`（后四位）；回存时为空表示「保持不变」。

## 三步配置

界面把配置拆成三步：

### 1. Providers（提供商）

加一个 provider：填 name（id 自动 slug 化）、选方言、填 base URL、粘 API key。
点 **Fetch models** 可以把上游模型列表拉下来（目录里带价格的会自动换算成每百万 token 填好）。

Providers 页面还能：改配置、检查余额、从 **CC Switch** 导入、删 provider。

### 2. Models（模型）

给每个模型选一个 **tier**。**级别永远由你指定，程序不猜**。没选级别的模型仍可以用精确 id 调用，
但不参与 `*-class` 路由，界面会一直提醒你。

模型详情里可以改：display name、priority、weight、aliases、max_output_tokens、
能力开关（vision / tools / thinking）、价格（币种 + 输入/输出/缓存读/缓存写，均按每百万 token）。

### 3. Routing（路由）

选类内策略、失败转移次数、熔断阈值、选举开关。详见[路由与策略](Routing.md)。

## 完整配置结构

下面是全部字段及其默认值：

```json
{
  "server": {
    "host": "127.0.0.1",
    "port": 8787,
    "require_auth": true,
    "auth_token": "",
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
    "rectifier": {
      "enabled": true,
      "thinking_signature": true,
      "media_fallback": true,
      "thinking_budget": true
    },
    "unknown_model_fallback": null,
    "client_aliases": {},
    "match_claude_names": true,
    "scoring": {
      "price_weight": 0.5,
      "latency_weight": 0.5,
      "reference_input_tokens": 1000,
      "reference_output_tokens": 500
    },
    "elect_on_start": true,
    "naming_style": "internal",
    "capability_filter": true,
    "strict_capability_filter": false,
    "policies": {
      "policies": [],
      "default_policy": null,
      "clients": []
    }
  },
  "classifier": {
    "enabled": false,
    "strategy": "priority",
    "failover": true,
    "max_attempts": 2,
    "candidates": [],
    "detection": {
      "enabled": true,
      "minimum_confidence": 0.85,
      "builtins": {
        "anthropic_beta": true,
        "xml_classifier_signature": true,
        "model_1m_signature": true
      },
      "signatures": []
    }
  },
  "vision": {
    "enabled": false,
    "model": null,
    "placeholder": "[Unsupported Image]"
  },
  "window": {
    "launch_on_login": false,
    "silent_start": false,
    "keep_in_tray": true
  },
  "providers": [],
  "models": [],
  "budgets": []
}
```

## `server`

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `host` | `127.0.0.1` | 监听地址。非回环地址会触发 `server.exposed` 警告 |
| `port` | `8787` | |
| `require_auth` | `true` | 关闭后任何人只要能连上端口就能花你的额度 |
| `auth_token` | `""` | 载入时自动填 `zr-<uuid>`；开启鉴权但为空会报 `server.empty_token` 错误 |
| `autostart` | `true` | 启动桌面应用时自动起代理 |
| `allow_cors` | `false` | |
| `cors_origins` | `[]` | 开了 CORS 却不填会触发 `server.cors_any_origin` 警告 |
| `max_body_mib` | `32` | 读取时钳制到 1–512 |
| `log_limit` | `500` | 内存环形日志条数，进程退出即消失 |
| `bypass_proxy` | `false` | 忽略系统代理（也可用 `ZROUTERY_NO_PROXY`） |

## `routing`

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `strategy` | `priority` | `priority` / `weighted_random` / `round_robin` / `lowest_latency` / `balanced` |
| `failover` | `true` | 失败后是否换下一个候选 |
| `max_attempts` | `3` | 单次请求最多尝试几个候选 |
| `elect_on_start` | `true` | 仅 `balanced` 生效：启动时跑一次选举 |
| `naming_style` | `internal` | `internal` / `anthropic` / `openai`，只影响展示与虚拟 id 风格 |
| `match_claude_names` | `true` | 按名字里的 opus/sonnet/haiku 等词映射到对应 tier |
| `capability_filter` | `true` | 按请求所需能力过滤候选 |
| `strict_capability_filter` | `false` | 声明为 `false` 的能力视为「未知」而非「不支持」，因此默认不会因此淘汰候选 |
| `client_aliases` | `{}` | 客户端名 → tier，例如 `{"claude-sonnet-4-5-20250929": "standard"}` |
| `unknown_model_fallback` | `null` | 认不出的模型名兜底到哪个 tier |
| `scoring` | 见下 | 选举打分参数 |
| `policies` | 空 | 路由策略引擎，见[路由与策略](Routing.md) |

`circuit_breaker`：

```json
{
  "failure_threshold": 4,
  "success_threshold": 2,
  "timeout_secs": 60,
  "error_rate_threshold": 0.6,
  "min_requests": 10
}
```

> ⚠️ 这个对象的字段**没有**各自的 serde 默认值：一旦写了 `circuit_breaker` 键，就必须把五个字段
> 都写全；完全不写这个键则会用上面这套默认值。

`rectifier`：四个开关分别是 `enabled`（总开关）、`thinking_signature`、`media_fallback`、
`thinking_budget`，默认全为 `true`。

`scoring`：

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `price_weight` | `0.5` | 价格权重 |
| `latency_weight` | `0.5` | 延迟权重 |
| `reference_input_tokens` | `1000` | 参照请求的输入 token |
| `reference_output_tokens` | `500` | 参照请求的输出 token |

**已废弃但仍可读**（`break_after_failures`、`cooldown_secs`）会在载入时被折算进
`circuit_breaker.failure_threshold` / `.timeout_secs`，随后不再写回。

## `classifier`（Auto Mode 分类器路由）

默认关闭。开启后，识别出的侧查询走**独立候选池**。

| 字段 | 默认 |
| --- | --- |
| `enabled` | `false` |
| `strategy` | `priority` |
| `failover` | `true` |
| `max_attempts` | `2` |
| `candidates` | `[]` |
| `detection.enabled` | `true` |
| `detection.minimum_confidence` | `0.85` |
| `detection.signatures` | `[]` |

候选只引用**已存在的模型**（暴露 id 或别名），复用它的 provider、密钥、协议、价格和健康度：

```json
{"model": "zai-glm-5.3", "priority": 10, "enabled": true}
```

内置指纹（硬编码，不占配置）：`claude-auto-mode-stage-1`（`max_tokens` 64、温度 0、stop 含
`</block>`）与 `claude-auto-mode-stage-2`（4096、温度 0）。自定义指纹写 `detection.signatures`：

```json
{"name": "my-stage-1", "max_tokens": 64, "temperature": 0.0,
 "stop_sequence": "</block>", "system_contains": ["security monitor for autonomous AI coding agents"]}
```

## `vision`（图片回退）

```json
{"enabled": false, "model": null, "placeholder": "[Unsupported Image]"}
```

`model` 填一个已有模型的暴露 id 或别名（该模型需声明 `vision` 能力）。

> ⚠️ `placeholder` 也**没有** serde 默认值：写 `"vision": {}` 会解析失败，要么整个键不写，
> 要么把 `placeholder` 填上。

## `window`（窗口行为）

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `launch_on_login` | `false` | 登录时启动 |
| `silent_start` | `false` | 启动时不弹窗（macOS 本来就不弹） |
| `keep_in_tray` | `true` | 点关闭按钮时隐藏而不是退出 |

## `providers`

```json
{
  "id": "deepseek",
  "name": "DeepSeek",
  "kind": "openai_compatible",
  "base_url": "https://api.deepseek.com/v1",
  "key_ref": "provider:deepseek",
  "extra_headers": {},
  "enabled": true,
  "timeout_secs": 600,
  "connect_timeout_secs": 15,
  "anthropic_version": null,
  "impersonate_claude_code": false,
  "bearer_auth": false,
  "quirks": {
    "use_max_completion_tokens": false,
    "drop_temperature": false,
    "drop_top_p": false,
    "drop_stop": false,
    "stream_usage": true,
    "system_as_developer": false,
    "send_reasoning_effort": false
  },
  "balance": {"preset": "deepseek", "custom": null}
}
```

`kind` 只有两个取值：

- `openai_compatible` — OpenAI 兼容接口（DeepSeek、Groq、Ollama、vLLM、OpenRouter、Sub2API 等）
- `anthropic` — Anthropic Messages API

**注意**：客户端可用的方言有四种（另有 `openai_responses` 与 `gemini`），但 provider 只能配这两种，
另外两种方言用于**入站**转换。上游一律以这两种之一编码。

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `timeout_secs` | `600` | 非流式为整请求超时；流式为**块间空闲**超时 |
| `connect_timeout_secs` | `15` | TCP 连接超时 |
| `anthropic_version` | `null` | Anthropic API 版本头，缺省用 `2023-06-01`；对 OpenAI 兼容无意义 |
| `impersonate_claude_code` | `false`（`new()` 建 Anthropic 时为 `true`） | 伪装 Claude Code 的 UA/`x-app`/`anthropic-beta`，并加一行身份 system |
| `bearer_auth` | `false` | Anthropic provider 额外再发一个 `Authorization: Bearer`，给只认 Bearer 的中转 |
| `extra_headers` | `{}` | 合并进每个请求；覆盖 `content-type` 等关键头会触发警告 |

`quirks` 只对 OpenAI 方言生效（Anthropic 忽略）：

| 字段 | 默认 | 作用 |
| --- | --- | --- |
| `use_max_completion_tokens` | `false` | 发 `max_completion_tokens` 而不是 `max_tokens` |
| `drop_temperature` | `false` | 不发 `temperature` |
| `drop_top_p` | `false` | 不发 `top_p` |
| `drop_stop` | `false` | 不发 `stop` |
| `stream_usage` | **`true`** | 流式时索要 usage 尾包 |
| `system_as_developer` | `false` | system prompt 用 `role: "developer"` |
| `send_reasoning_effort` | `false` | 把 thinking 预算翻译成 `reasoning_effort` |

### 余额查询预设

`balance.preset` 取值：`none`（默认）、`deepseek`、`moonshot`、`silicon_flow`、`open_router`、
`sub2api`、`custom`。

| 预设 | 端点 | 说明 |
| --- | --- | --- |
| DeepSeek | `https://api.deepseek.com/user/balance` | 绝对地址，因为它挂在 API 根而不是 `/v1` 下 |
| Moonshot | `/users/me/balance` | |
| SiliconFlow | `/user/info` | |
| OpenRouter | `/credits` | 只给 total 和 usage，相减得余额 |
| Sub2API | `/v1/usage`（跟着方言变） | 中转站，见下 |
| Custom | 自己填 | 路径 + JSON pointer |

`custom` 用 `BalanceProbe`：`path`（必填，绝对 URL 或拼到 base 后的路径）、`remaining_pointer`、
`total_pointer`、`used_pointer`、`currency_pointer`、`currency`。

**Sub2API** 的路径跟着 dialect 变：OpenAI 兼容的 base 已经以 `/v1` 结尾，用 `/usage`；
Anthropic 的 base 是根，用 `/v1/usage`。鉴权头也各按各的方言发。

## `models`

```json
{
  "provider_id": "deepseek",
  "upstream_model": "deepseek-v4-pro",
  "tier": "standard",
  "priority": 0,
  "weight": 1,
  "enabled": true,
  "capabilities": {
    "vision": false,
    "tools": true,
    "thinking": false,
    "structured_output": false,
    "audio": false,
    "video": false,
    "files": false
  },
  "display_name": "DeepSeek V4 Pro",
  "aliases": ["ds-pro"],
  "max_output_tokens": null,
  "pricing": {
    "currency": "CNY",
    "input_per_mtok": 2.0,
    "output_per_mtok": 8.0,
    "cache_read_per_mtok": 0.5,
    "cache_write_per_mtok": 1.0
  }
}
```

- 模型的身份是 **(provider_id, upstream_model)**；对外 id 由两者推导，不存储。
- `tier` 可写 `fast` / `standard` / `reasoning` / `frontier`，也接受旧写法
  `haiku` / `sonnet` / `opus`；字段名还可写 `class`（导入别名，导出统一为 `tier`）。
- `priority` 越小越先用；`weight` 用于同优先级下的随机与加权分摊。
- 旧字段 `supports_tools` / `supports_vision` / `supports_thinking` 仍可读入，会被折进
  `capabilities`，之后不再写出。

### 模型 ID 规则

对外 id = `<provider_id>-<upstream_model>`，其中所有非 `[A-Za-z0-9._-]` 的字符都替换成 `-`：

```
deepseek   + deepseek-chat              →  deepseek-deepseek-chat
openrouter + deepseek/deepseek-chat:free →  openrouter-deepseek-deepseek-chat-free
openai     + gpt-5.3-sol                →  openai-gpt-5.3-sol      （点号保留）
```

发给上游的仍然是原始模型名。嫌长可以在 `aliases` 里加短名。老配置里手写的 `id` 会被自动转成别名。

### 价格

`Pricing` 按**每百万 token** 计，币种填 provider 计费的那个。`cache_read_per_mtok` 不填则退回输入价，
`cache_write_per_mtok` 不填按 `0` 算。缓存命中的 token 按缓存读价计费，且不会再按输入价重复算一遍。
没填价格的模型记为「无价格」而不是 0。

## `budgets`

```json
{
  "id": "budget_3f2a...",
  "scope": {"kind": "global"},
  "period": "day",
  "limit": {"currency": "USD", "amount": 10.0},
  "on_exceeded": {"action": "reject"},
  "enabled": true
}
```

- `scope.kind`：`global` / `provider`（带 `id`）/ `tier`（带 `tier`，也接受 `class`）
- `period`：`day`（本地午夜重置）/ `month`（本地月初重置）
- `on_exceeded.action`：`reject`（默认）或 `degrade`（带 `to`，降级到更便宜的 tier）

`id` 留空会自动补成 `budget_<uuid>`。详见[路由与策略](Routing.md)中的预算一节。

## 校验与迁移

配置**没有版本号字段**，也没有按版本走的迁移步骤。「迁移」指的是 `normalize()` 做的字段形状归一化，
每次反序列化后都会跑：

1. 把 `break_after_failures` / `cooldown_secs` 折进 `circuit_breaker`；
2. 把旧的手写模型 `id` 转成 alias（界面会提示新 id 是什么）；
3. 把废弃的 `supports_*` 折进 `capabilities`；
4. 给空 `id` 的预算补 uuid。

`validate()` 产出问题列表，分级为 `error` / `warning`，界面按级别展示：

- **错误**：`provider.duplicate_id`、`provider.base_url_empty`、`provider.zero_timeout`、
  `server.cors_origin_invalid`、`server.empty_token`、`model.orphan`、`model.no_upstream`、
  `model.reserved_id`、`model.bad_pricing`、`model.duplicate_id`（含别名冲突）、
  `classifier.candidate_empty`、`classifier.candidate_unknown`、`budget.impossible`
- **警告**：`provider.extra_header_override`、`model.unclassified`、`tier.empty`、
  `server.exposed`、`server.no_auth`、`server.no_auth_reachable`、`server.cors_any_origin`、
  `classifier.*`（候选为空/被禁用/provider 关着/置信度越界）、
  `budget.unused_currency`、`budget.orphan`、`budget.degrade_nowhere`
