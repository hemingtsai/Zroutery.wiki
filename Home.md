# Zroutery Wiki

欢迎来到 Zroutery 文档中心！

Welcome to the Zroutery documentation hub!

## 什么是 Zroutery？

Zroutery 是一个本地 LLM 代理，将多个 LLM 提供商聚合成一个本地端点，同时提供 Anthropic Messages API 和 OpenAI Chat Completions API。

Zroutery is a local LLM proxy that aggregates multiple LLM providers into a single local endpoint, providing both Anthropic Messages API and OpenAI Chat Completions API.

## 核心功能 / Key Features

- **多提供商聚合** / **Multi-provider Aggregation**：支持 OpenAI、Anthropic、DeepSeek、Ollama、vLLM 等
- **统一 API** / **Unified API**：同时暴露 Anthropic 和 OpenAI 兼容端点
- **智能路由** / **Smart Routing**：五种路由策略，包括选举（Balanced）策略
- **失败转移** / **Failover**：自动故障检测和转移
- **预算控制** / **Budget Control**：按日/月设置支出上限
- **余额查询** / **Balance Inquiry**：支持多个提供商的余额查询
- **费用估算** / **Cost Estimation**：按币种分开统计，支持缓存命中计费

## 快速导航 / Quick Navigation

- [快速入门](Getting-Started.md) - 安装和首次运行 / Installation and first run
- [配置指南](Configuration.md) - 三步配置详解 / Three-step configuration guide
- [API 端点](API.md) - 支持的端点和用法 / Supported endpoints and usage
- [架构设计](Architecture.md) - 项目结构和协议转换 / Project structure and protocol conversion

## 系统要求 / Requirements

- Rust 1.80+
- Node 20+
- pnpm
- Xcode Command Line Tools (macOS)

## 许可证 / License

MIT License