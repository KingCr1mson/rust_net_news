# Tasks

## 1. 简报 CLI 与本地回归

- [x] 1.1 先补回归测试并记录 RED：用虚拟时钟和受控请求证明等待行在请求未结束时于 5 秒、10 秒出现且已刷新，结束后不再出现；用本地 HTTP mock 断言抓取、截取（如有）、请求、校验、完成提示按序进入 stderr，快速成功不报等待、stdout 保持原样。保留并扩展现有失败、超时、无新闻和 flush 失败用例：失败不报完成，只发原有次数的请求，仍按原逻辑回退。
- [x] 1.2 实现简报阶段和定时反馈，重跑单测得到 GREEN。更新 README 的运行说明与进度样例，保留现有 `cargo run --locked -- brief` 和隐藏读 Key 示例。

## 2. 验证

- [x] 2.1 运行 `cargo test --locked --bin rust_net_news`、`cargo build --locked --bin rust_net_news` 和 `./scripts/check-fast.sh`，记录结果与未覆盖场景；检查 `Cargo.lock`、`.env*` 无变化。以本地延迟 mock 演示：等待期间有输出、完成后不再提示、stdout 中没有进度，无需使用真实凭据。
- [x] 2.2 由不同会话独立审查实现与测试，核对只创建一次请求 future、结束时取消计时、未改变超时/回退、日志不包含敏感信息、`--json` 和默认列表不变。记录审查基准、结论和剩余风险。

## 范围和接续

- 前置工作区保留 `fix-opencode-go-brief` 现有未提交改动；本变更不清理、不重新暂存、不提交、不推送、不归档。
- 编码可写 `src/main.rs`、`tests/cli.rs`、`README.md`；`Cargo.toml` 只允许为现有 Tokio 依赖声明 `time` feature。传输、新闻抓取、前置变更及本变更规约只读；禁止改 `.env*`、锁文件和 Pi 配置，禁止读写或发送真实凭据。进度不需要流式、分批、重试、改动超时或输出预算。
- 由编码 Agent 实现；独立评审仅测试、核对及反馈，不改被评审的实现。任务结论记在这里。

## 验证与独立审查记录

- **1.1 / 1.2 · RED → GREEN**：编码会话先加阶段断言，`cargo test --locked --offline --bin rust_net_news` 在旧行为下 21 通过、1 失败（`stderr` 无抓取提示）；扩展异常路径后确认缺失的阶段提示，加入虚拟时钟测试时等待 helper 尚未定义。实现后 `cargo test --locked --bin rust_net_news` 25 通过。虚拟时钟验证了 5/10 秒提示在请求仍挂起时可读且刷新、结束后不补打、错过计时点不成批补打、同时就绪时请求优先；编码会话确认修改间隔或移除 flush 都会使相应测试失败。
- **2.1 · 本地门禁**：复跑 `cargo test --locked --bin rust_net_news`（25 通过）、`cargo build --locked --bin rust_net_news`、`./scripts/check-fast.sh`（fmt、Clippy `-D warnings`、153 项测试通过；3 项真实 RSS 测试按设计忽略）和 `git diff --check HEAD`，均通过。`Cargo.lock`、`.env*` 无改动。
- **2.1 · 本地 CLI 延迟演示**：运行 `python3 /tmp/rust-net-news-progress-baseline.TaP6t0/smoke.py`。在一次性源码副本中只替换两个 RSS 地址，离线构建并用环回 HTTP mock 提供 51 条新闻。mock 保持 AI 请求挂起，直到从 CLI `stderr` 实时读到 5 秒、10 秒提示（进程启动后约 5.06、10.06 秒），此时 `stdout` 尚无输出。释放响应后只出现校验与写出完成提示，不再提示等待；`stdout` 只有简报。HTTP 400 无完成提示，回退全部 51 条且不泄露 mock Key 或错误正文；回退列表与默认文本输出一致。默认文本和 `--json` 均无进度、零 AI 请求。两个 `brief` 运行各只发一次非流式请求，`max_tokens` 均为 4096。
- **2.2 · 独立审查**：由未参与编码的 Codex 会话复核，以 `master` 的 `838e303067b4c3de77446c53d149a7df8eec4646` 加开工前工作区快照为基准（工作区 patch SHA-256 `5c9758e3834b1e8ae3674c2506a25226e9a2dfa2b8e1d83028649ff8e0cfa68b`，本变更无新提交）。本轮实现差异仅 `src/main.rs`、`README.md`、`Cargo.toml`，前置文件和暂存区保持原样。核对阶段提示只在 `brief` 路径，内容不含凭据、提示词或正文；同一个请求 future 与定时器竞争，无后台任务，返回即停止计时；仍将同一 60 秒超时传给未变的传输层，严格校验、完整列表回退与退出码不变。完成提示在 `stdout` 写入并刷新成功后才输出。未发现阻塞问题。
- **验证边界**：未调用真实 OpenCode、未使用真实凭据或访问真实 RSS；超时回退使用测试注入的短超时验证，未等待完整生产 60 秒。`stderr` 成功时不再为空，依赖空 `stderr` 判断成功的调用方需调整。
