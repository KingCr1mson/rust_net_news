# Proposal

## Why

`brief` 在打印“当天新闻超过 50 条”后会等待非流式 AI 响应。这段时间终端可能没有输出，用户无法区分程序正在等待还是已经卡住。

## What Changes

- 在抓取新闻、请求 AI、校验响应和成功写出简报时，在标准错误显示阶段提示。
- 等待 AI 超过 5 秒时，每 5 秒报告已等待时间；不显示无法得知的百分比。
- 保持标准输出格式、单次请求、60 秒 AI 总超时及失败回退不变。不新增分批、重试、流式响应或配置项。

## Capabilities

### Modified Capabilities

- `ai-news-briefing`：为 `brief` 增加阶段和等待提示。该能力由前置变更 `fix-opencode-go-brief` 定义，尚未归档；本变更在相同能力下增加独立要求，不改写前置要求。

## Impact

CLI 简报编排、相关本地测试和 README；默认文本列表、`--json`、新闻源及 AI HTTP 协议不变。使用现有 Tokio 定时器，不引入新依赖。
