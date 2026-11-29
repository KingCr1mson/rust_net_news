# Proposal

## Why

用 Pi 的 `deepseek-v4.1-flash` 验证时，当前 `brief` 的 OpenCode 请求返回 HTTP 400。与程序分离的 HTTPS 实验表明：向 `/zen/go/v1/chat/completions` 发送同一条虚构新闻，不带 `x-opencode-session` 返回 `MissingSessionID`，加上该请求头后返回可解析的简报 JSON。

官方 Go 接入后，真实联调复现了另一处失败：原单次上限 1200 个输出 token 全用于推理，正文为空。对照请求只提高上限到 4096 后，同批新闻生成了通过本地校验的简报。

## What Changes

- 将 `brief` 的默认 AI 端点改为 OpenCode Go；`OPENCODE_BASE_URL` 支持直接填 Go 的 API 根地址 `https://opencode.ai/zen/go/v1`。保留旧推理入口的显式配置方式。
- 发往官方 Go Chat Completions 端点时带上本次调用的 `x-opencode-session`；其他端点不加该头。
- 仍使用单套配置、显式模型和运行时注入的 `OPENCODE_API_KEY`。说明如何手动隐藏输入，不新增保存凭据的能力。
- 将所有简报请求的固定输出上限提高为 4096，不增加配置项，保留一次请求及严格校验。
- 先用本地 mock 覆盖协议和回退，再用真实 `brief` 确认 stdout 是模型简报，而非仅凭退出码判定成功。
- 不交付多套配置、Key 轮换、新配置文件、新依赖、读取 Pi 配置的产品功能，或自动切换到另一个收费入口。

## Capabilities

### New Capabilities

- `ai-news-briefing`: `brief` 的模型配置、OpenCode Go 路由和失败回退。

### Modified Capabilities

无；默认文本输出、`--json` 和新闻抓取语义不变。

## Impact

涉及 `src/opencode.rs`、`src/main.rs` 的 CLI 说明与相关测试、README 和学习指南。默认服务由按量推理入口切换为 Go；已有按量用户可显式设置旧 Base URL。真实联调复用已授权的 Key，只传给官方 HTTPS 端点，不持久化或输出凭据。
