# Tasks

## 1. 传输与配置

- [x] 1.1 编码 Agent：在 `src/opencode.rs`、`tests/opencode.rs` 中先补失败测试，覆盖 Go 默认地址、显式 `/v1`（含尾斜杠）、旧前缀、官方 Go 会话头与其他端点无会话头。记录 RED；再实现 URL 规则和每次调用的会话头，保持已有配置校验、认证、脱敏和失败分类。运行 `cargo test --locked opencode` 和 `cargo test --locked --test opencode`，记录 GREEN。
- [x] 1.2 编码 Agent：在 `src/main.rs`、`tests/cli.rs`（有需要时）更新配置说明与对应覆盖；在 `README.md`、`docs/learning-guide.md` 更新默认端点、旧端点兼容写法，以及 Bash 隐藏读取 Key 的单次运行示例。保持默认列表和 `--json` 不读 AI 配置。运行 `cargo test --locked --test cli` 和 `cargo test --locked --bin rust_net_news`。

- [x] 1.3 编码 Agent：把 `tests/opencode.rs::sends_expected_chat_completion_request` 的实际请求体上限断言改为 4096 并验证先失败，再在 `src/opencode.rs` 将生产输出上限提高至 4096 并重跑通过。同值更新 `README.md`、`docs/learning-guide.md`。其他可写范围和行为不变；不新增配置或依赖。运行 `scripts/check-fast.sh`，回报 RED/GREEN。

## 2. 独立验证

- [x] 2.1 评审 Agent：对照变更规约，独立审查实际 diff、RED/GREEN 证据和未覆盖场景。重点检查 URL 与凭据发送边界、是否在不安全的目的地附加会话头、无配置时不联网以及 400 回退行为。记录评审提交或 diff 基准和结论；发现问题由编码 Agent 修复。
- [x] 2.2 运行 `scripts/check-fast.sh` 与 `scripts/check-full.sh`（推送前）；记录实际命令、结果和未覆盖场景，不改锁文件。若受环境限制，记录具体失败与替代命令。
- [x] 2.3 主会话执行一次实际 `rust_net_news brief`：使用显式 `OPENCODE_MODEL=deepseek-v4.1-flash` 和官方 Go 根地址，只向子进程临时注入已有授权 Key。成功必须同时满足退出码 0、stdout 有中文模型简报及本地来源引用、stderr 无回退提示。若没有当天新闻、服务拒绝或只回退，报告未通过并记录脱敏诊断；不自动重试或把测试凭据写入文件。

- [x] 2.4 评审 Agent：独立核对 1.3 的实现差异，复跑本地门禁并记录结果；确认仅调整上限、测试和对应文档。

## 执行顺序与验收细节

1. 传输层先用离线测试重现旧路径与缺失会话头；检查真实构造出的请求而不是仅测试孤立的 URL 谓词。负例覆盖相似主机、HTTP、非默认端口和非 Go 路径。验证两个官方请求的会话标识不同，其他请求没有该头。
2. 文档中的交互示例只在隐藏输入成功后才执行；失败或取消不得继续使用遗留 Key。命令末尾用一次性环境注入，不将 Key 拼进参数。
3. 本地验证、真实联调和独立评审分开记录。实际网络输出只记录脱敏证据；检查 `stdout` 的简报标题与来源区块，不以返回码代替验证。

## 路径与角色边界

- 编码 Agent 可写：`src/opencode.rs`、`src/main.rs`、`tests/opencode.rs`、`tests/cli.rs`、`README.md`、`docs/learning-guide.md`。评审 Agent 对实现只读；主会话可更新本变更 `tasks.md` 的进度和证据。
- 只读：本变更验收规约、现有主规范、抓取与渲染其余模块、检查脚本。禁止修改 `.env*`、锁文件、依赖清单、现有 Pi 配置。任何真实密钥不得出现在示例、命令参数、日志或 Git 里。
- 顺序执行，默认共享当前工作区。禁止改动验收标准；不推送、不归档，直至用户验收。非交付项：多套配置、存储凭据、新依赖、自动故障切换。

## 已有证据（改动前）

- 原程序 `brief`：AI HTTP 400，完整列表回退，退出 0；不能当成 AI 成功。
- 手工对官方 Go 路径发送相同虚构新闻：无会话头 → HTTP 400 `MissingSessionID`；加头 → HTTP 200，内容可解析为 JSON，含正确的 `source_ids: [1]`。这不是 Rust 集成验证。


## 实现、独立评审与验收记录（2026-11-29）

- **1.1 / 1.2：** 编码 Agent 在 `838e303` 上先做回归测试。RED：`cargo test --locked --offline opencode` 报原默认地址、重复 `/v1` 路径和官方会话头断言失败；`cargo test --locked --offline --test opencode` 中新 `/v1` 用例得到 mock HTTP 404。实现后，`cargo test --locked opencode` 的传输单测 27 项通过，CLI 9 项和二进制单测 22 项通过。最初传输集成测试 14 通过、1 失败；失败是旧测试假定 `127.0.0.1:1` 会拒绝连接，此环境直连该端口实际超时，且 `838e303` 也可复现。改用系统分配且只绑定、不监听的回环端口后，原脱敏断言不变，单测复跑通过（退出 0）。默认计费入口变为 Go，旧入口须显式设置；没有修改依赖或锁文件。
- **2.1：** 由与编码 Agent 不同会话的 Codex 审查，基准 `838e303067b4c3de77446c53d149a7df8eec4646`；最终六个实现、测试及说明文件的 `git diff --binary HEAD`（限定这六个文件）SHA-256 为 `bc1753d189f8b10c9cff9b4a32978e7c6809cd2e8572e965cf37e7e8ceb371cc`。未发现阻挡这一版传输规则的代码问题。核对 `/v1` 与旧路由、官方目的地的 HTTPS/主机/端口/路径检查、非官方端点不带会话头、Bearer 仅随当前配置的请求发送且生产客户端不跟随重定向、不重试，以及缺少配置时在新闻抓取之前退出。另以 `cargo test --locked --bin rust_net_news brief_ai_400_falls_back_to_all_items_even_above_50` 验证 HTTP 400 只发一次请求、不回显响应正文、完整回退 51 条并退出 0。用 Bash 伪终端和模拟命令测试两处文档示例：输入后仅执行一次，固定官方目的地；EOF、Ctrl-C、无终端都不执行；打开 `xtrace` 也未输出虚构 Key。未对真实旧计费入口做联网验证。
- **2.2：** `scripts/check-fast.sh` 与 `scripts/check-full.sh` 均退出 0；格式、Clippy、150 项本地测试、全目标构建、3 项 OpenSpec 严格校验通过。门禁按设计略过 3 项独立的真实 RSS 联网测试。`git diff --check HEAD` 通过，`.env*`、依赖清单及锁文件无改动。未提交、推送或归档。
- **2.3（原 1200 上限）：首次未通过。** `cargo build --locked --bin rust_net_news` 通过。真实 CLI 以官方 Go 根地址和显式 `deepseek-v4.1-flash` 执行一次（Key 只注入该子进程，未输出或写盘），约 17.21 秒，退出码 0。上游响应通过 HTTP 与 Chat Completions 外层解析，但简报内容在第 1 行第 0 列报 JSON 提前结束；没有简报标题或来源区块，stderr 有回退提示。可确认此次已越过之前的 HTTP 400，不能确认模型能对真实新闻产出完整简报。未自动重试。另用 50 条虚构新闻和相同输出预算（1200 tokens）发出一次独立 HTTPS 诊断请求，返回 HTTP 403，未取得 `finish_reason` 或用量，不能据此判定是推理耗尽输出预算。后续建议先获取脱敏的结束原因与用量，再决定是否调整该模型的思考模式或输出预算；不放松对简报 JSON 的校验。

## 真实响应诊断（2026-11-29）

使用临时诊断副本复用现有 Rust 客户端、官方 Go 端点、会话头、`deepseek-v4.1-flash`、提示词和本地校验/渲染。先用生产二进制的 `--json` 抓取当天 60 条新闻，只在进程间内存中保留这份输入；两次请求使用完全相同的前 50 条（`prompt_tokens=10053`）。只记录脱敏元数据，不记录凭据、提示词、正文或推理原文。

| 单次输出上限 | HTTP | `finish_reason` | `completion_tokens` | 其中 `reasoning_tokens` | `message.content` | 结果 |
| --- | --- | --- | --- | --- | --- | --- |
| 1200 | 200 | `length` | 1200 | 1200 | 空字符串，0 字节 | 本地 JSON 提前结束，回退原始列表；退出 0（16.09 秒） |
| 4096（仅诊断） | 200 | `stop` | 1837 | 831 | 3856 字节 | 通过既有 JSON 与来源 ID 校验，进入简报渲染；输出含来源标记，无回退，退出 0（18.24 秒） |

原上限下复现的直接原因是推理用完了该次请求的 1200 个输出 token，模型没有生成可见 JSON；这与账户剩余额度是两件事。提高上限的单次对照验证了该输入可以生成有效简报，但不足以证明 4096 对所有输入都够用。以上是临时诊断结果，不计作正式验收；生产上限调整后的正式 CLI 结果见下节。

## 4096 上限复验（2026-11-29）

- **1.3：** `cargo test --locked --offline --test opencode sends_expected_chat_completion_request -- --exact` 先 RED（实际请求 `max_tokens=1200`，预期 4096），再 GREEN（生产常量改为 4096，1 项通过）。README 和学习指南同步更新。编码 Agent 执行 `./scripts/check-fast.sh` 退出 0，150 项本地测试通过，3 项真实 RSS 专项测试按默认配置略过。
- **2.3：正式 CLI 验收通过。** `cargo build --locked --offline --bin rust_net_news` 构建成功，随后执行一次 `./target/debug/rust_net_news brief`，显式指定 `deepseek-v4.1-flash` 与 `https://opencode.ai/zen/go/v1`，已授权 Key 仅注入该子进程，未写盘或输出。用时 23.34 秒，退出 0，stdout 首行是 `AI 简报`，含中文概览、5 条重点、5 个来源区块及 32 处本地原始来源链接；输入按规定截取到 50 条。stderr 无 AI 失败或回退提示。未重复请求；1837 token 属于上节的对照诊断，不是这次正式运行的用量。
- **2.4：独立复核无阻塞问题。** 基准 `838e303067b4c3de77446c53d149a7df8eec4646`，六个实现、测试和说明文件的 `git diff --binary HEAD` SHA-256 为 `957f642621d99e86e14e1ecce6941bc0aa219698223bbd944e0b735bfd6a1863`。只在临时 Git 索引还原输出上限、断言与说明，所得 diff SHA-256 与 2.1 完全一致；60 秒总超时、至多一次非流式请求、不重试、不跟随重定向、严格 JSON 和来源校验、失败回退均未改动。复跑 `scripts/check-full.sh` 退出 0：格式、Clippy、150 项本地测试、全目标构建、3 项 OpenSpec 严格校验通过；3 项真实 RSS 专项测试按默认配置略过。`git diff --check HEAD` 通过；`.env*`、依赖清单、锁文件无改动。
- **剩余风险：** 4096 是上限，不是固定用量，也不保证所有输入都能在此预算和 60 秒内完成；超出预算或超时仍走原有回退。未对旧计费入口做真实联网复验。未提交、推送或归档。
