# Zroutery Wiki

欢迎来到 Zroutery 文档中心！

## 什么是 Zroutery？

Zroutery 是一个本地 LLM 代理，将多个 LLM 提供商聚合成一个本地端点，同时提供 Anthropic Messages API 和 OpenAI Chat Completions API。

### 架构概览

```
客户端 ──┬─ POST /v1/messages          (Anthropic 方言)
         └─ POST /v1/chat/completions  (OpenAI 方言)
                    │
              统一 IR + 路由 + 失败转移
                    │
         ┌──────────┴──────────┐
    DeepSeek (OpenAI 兼容)   OpenAI / Anthropic / Ollama / vLLM …
```

## 核心功能

- **多提供商聚合**：支持 OpenAI、Anthropic、DeepSeek、Ollama、vLLM 等
- **统一 API**：同时暴露 Anthropic 和 OpenAI 兼容端点
- **智能路由**：五种路由策略，包括选举（Balanced）策略
- **失败转移**：自动故障检测和转移
- **预算控制**：按日/月设置支出上限
- **余额查询**：支持多个提供商的余额查询
- **费用估算**：按币种分开统计，支持缓存命中计费
- **电路断路器**：三状态断路器（Closed → Open → HalfOpen）
- **选举机制**：基于延迟和价格自动选择最佳模型

## 快速导航

- [快速入门](Getting-Started.md) - 安装和首次运行
- [配置指南](Configuration.md) - 三步配置详解
- [API 端点](API.md) - 支持的端点和用法
- [架构设计](Architecture.md) - 项目结构和协议转换

## 系统要求

- Rust 1.80+
- Node 20+
- pnpm
- Xcode Command Line Tools (macOS)

## 项目结构

```
crates/zroutery-core/     协议转换、模型注册表、路由、计费、预算、HTTP 服务
src-tauri/                桌面外壳：菜单栏、钥匙串、配置持久化、Tauri 命令
ui/                       React + TypeScript 仪表盘
scripts/                  端到端测试和 UI 布局测试
```

## 许可证

MIT License