# Zroutery Wiki

欢迎来到 Zroutery 文档中心！

## 什么是 Zroutery？

Zroutery 是一个本地 LLM 代理：把多个 provider 聚合成**一个**本地端点，对客户端同时讲四种方言，
对内统一成一套中间表示（IR），再按层级、路由策略、健康度和预算挑一个上游模型来回答。

```
客户端 ──┬─ POST /v1/messages           (Anthropic Messages)
         ├─ POST /v1/chat/completions   (OpenAI Chat Completions)
         ├─ POST /v1/responses          (OpenAI Responses)
         └─ POST /v1/generateContent    (Gemini generateContent)
                    │
              统一 IR + 路由策略 + 失败转移
                    │
         ┌──────────┴──────────┐
    DeepSeek (OpenAI 兼容)   Anthropic / OpenAI / Ollama / vLLM / Gemini …
```

桌面形态是 macOS 菜单栏应用：常驻菜单栏、无 Dock 图标、关窗不退出。

## 核心功能

### 接入与转换

- **四种客户端方言**：Anthropic Messages、OpenAI Chat Completions、OpenAI Responses、Gemini `generateContent`
- **统一 IR**：4 个 decoder + 4 个 encoder（8 次转换），避免 N×M
- **流式状态机**：每个方言各有自己的 SSE 解析器与编码器
- **请求修复器**：`thinking_signature` / `media_fallback` / `thinking_budget` 三个自动修复器

### 模型与路由

- **四级分层**：`fast` / `standard` / `reasoning` / `frontier`，级别永远由你手动指定
- **虚拟模型 id**：`fast-class` 等，另接受 Anthropic / OpenAI 风格的 `*-class` 别名
- **命名风格**：`internal` / `anthropic` / `openai` 三种展示与虚拟 id 风格
- **五种类内策略**：`priority` / `weighted_random` / `round_robin` / `lowest_latency` / `balanced`（选举）
- **路由策略引擎**：按客户端与请求形态匹配策略，带硬性约束、软性偏好和回退动作
- **分类器独立候选池**：识别 Auto Mode 侧查询，走自己的候选名单
- **失败分类与转移**：10 类失败分类，分别决定是否重试、是否计入健康度、是否触发熔断
- **电路断路器**：三状态（Closed → Open → HalfOpen）
- **运行时观测**：健康度、延迟、成本的统一信号，带新鲜度加权
- **统计**：EWMA 与百分位估计，按 (provider, model) 分开记录

### 成本与护栏

- **预算**：全局 / provider / 层级三种范围，日或月周期，超限后拒绝或降级
- **落盘账本**：`spend.json`，重启不失忆
- **费用估算**：按币种分开统计，缓存命中单独计价
- **余额查询**：5 个内置预设 + 自定义 probe

### 媒体与生成

- **视觉回退**：图片先交给视觉模型描述再替换成文本，分 preflight 与 reactive 两条路径
- **Responses 响应存储**：`/v1/responses` 的响应可查询、可删除、可取消

### 安全

- 默认只监听 `127.0.0.1` 并要求令牌；令牌用定长比较，避免时序泄露
- 令牌不进前端；API key 只从钥匙串读
- 上游错误体不外泄；上游 3xx 重定向拒绝跟随

## 库组件（尚未接入桌面界面）

`zroutery-core` 还包含若干已实现、已测试，但当前未接入桌面应用的组件：

- **ML 路由**（feature `ml`，默认关闭）：32 维特征、四个在线模型、训练数据集、评估框架、决策协调器
- **账户组件**（feature `account`，默认关闭）：账户状态推导与 newapi 适配器
- **配置迁移与代理接管**：`migration.rs`、`agent_takeover.rs`
- **会话粘性**：`session.rs`（阈值目前硬编码，服务端尚未消费）

各模块职责见[架构设计](Architecture.md)。

## 快速导航

- [快速入门](Getting-Started.md) - 安装、首次运行、连接客户端
- [配置指南](Configuration.md) - 完整配置项与界面设置
- [路由与策略](Routing.md) - 分层、策略、选举、分类器、观测与熔断
- [API 端点](API.md) - 端点、鉴权、错误与响应头
- [架构设计](Architecture.md) - 模块结构、请求管线、协议转换、开发约定

## 系统要求

- Rust 1.80+
- Node 20+
- pnpm
- Xcode Command Line Tools (macOS)

## 项目结构

```
crates/zroutery-core/     协议转换、模型注册表、路由、策略、计费、预算、HTTP 服务（无 GUI 依赖）
  src/ir/                 统一中间表示与 Responses 响应存储
  src/protocol/           anthropic / openai / responses / gemini 四方言与 SSE
  src/router.rs           候选规划、健康度、熔断、失败转移
  src/policy.rs           路由策略引擎（匹配器 / 约束 / 偏好 / 回退）
  src/election.rs         按延迟+价格给类内成员打分排序（纯函数）
  src/observation.rs      运行时观测信号与新鲜度
  src/stats_ext.rs        EWMA 与百分位估计
  src/classifier.rs       Auto Mode 侧查询识别与判定解析
  src/failure.rs          失败分类契约
  src/billing.rs          价格计算与余额 probe
  src/budget.rs           支出账本与限额判定
  src/rectifier/          请求修复器
  src/media/              媒体采集、视觉描述与替换
  src/ml/                 在线路由模型（feature `ml`）
  src/account/            账户组件（feature `account`）
  src/migration.rs        配置迁移
  src/agent_takeover.rs   代理接管
  src/server/             axum 路由、鉴权、请求管线
src-tauri/                桌面外壳：菜单栏、钥匙串、配置持久化、Tauri 命令
ui/                       React + TypeScript 仪表盘
scripts/                  端到端冒烟测试与界面布局测试
```

## 版本与许可证

- 当前版本：0.8.0
- 许可证：MIT
