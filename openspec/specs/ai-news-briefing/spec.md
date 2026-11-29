# ai-news-briefing Specification

## Purpose

通过命令行将当天新闻生成为可核查的中文简报，明确区分 AI 简报与失败回退。OpenCode 配置仅在显式运行简报时生效，密钥由调用者在运行时提供。

## Requirements

### Requirement: 单套运行时配置
系统 SHALL 仅在 `brief` 模式读取 `OPENCODE_MODEL`、`OPENCODE_API_KEY` 和可选的 `OPENCODE_BASE_URL`，且 MUST 在访问网络前校验。模型和密钥 MUST 显式提供。系统 MUST NOT 读取持久化凭据文件或接受明文密钥命令行参数。

#### Scenario: 禁止隐式读取密钥
- **WHEN** 用户运行 `brief` 但未提供运行时密钥
- **THEN** 程序不访问网络，退出码为 2，错误指出缺失的配置项且不包含任何密钥

#### Scenario: 列表模式不依赖 AI 配置
- **WHEN** 用户运行默认列表或 `--json`
- **THEN** 程序不读取 AI 配置且不发起模型请求

### Requirement: 使用 OpenCode Go 生成简报
系统 SHALL 默认使用 `https://opencode.ai/zen/go/v1` 作为 API 根地址。以 `/v1` 结尾的根地址 MUST 仅追加 `/chat/completions`；尾随斜杠不改变语义。已有非 `/v1` 的路径前缀 SHALL 保留原有的 `/openai/v1/chat/completions` 拼接行为。发往官方 Go HTTPS 端点的请求 MUST 携带非空、每次简报新生成的 `x-opencode-session`；其他端点 MUST NOT 携带该请求头。系统 SHALL 至多发送一次非流式请求，不跟随重定向、不重试。

#### Scenario: Go 请求发送到正确地址
- **WHEN** 存在当天新闻且选择默认或显式的官方 Go API 根地址
- **THEN** 模型请求发送到 `https://opencode.ai/zen/go/v1/chat/completions`，携带 `x-opencode-session` 和 Bearer 认证头

#### Scenario: 非官方端点不接收 Go 会话标识
- **WHEN** 用户显式配置另一个端点，包括同一路径但使用不同协议、主机或非默认端口
- **THEN** 程序按该 Base URL 的路径规则组装请求，不添加 `x-opencode-session`

#### Scenario: 下一次简报使用新的会话
- **WHEN** 用户分别运行两次 `brief`，且两次均向官方 Go 端点发起模型请求
- **THEN** 发送的两个非空会话标识不同，且均不含 Key 或新闻内容

#### Scenario: 显式旧推理入口仍兼容
- **WHEN** 用户将 Base URL 设为 `https://opencode.ai/inference`
- **THEN** 模型请求仍使用 `/inference/openai/v1/chat/completions`，不携带 Go 会话头

#### Scenario: 简报请求设置固定的单次输出上限
- **WHEN** 系统向已配置的简报端点发送请求
- **THEN** 请求体 MUST 设置 `max_tokens` 为 4096，且不增加自动重试或放宽本地简报校验

#### Scenario: 模型返回可用内容
- **WHEN** 返回经本地校验的简报 JSON
- **THEN** 程序输出中文简报，用本地新闻补回来源和链接，不输出回退提示

### Requirement: 模型失败仍可查看当天新闻
系统 SHALL 在模型请求、响应或简报校验失败时，向 stderr 报告不含凭据的错误与回退提示，并在 stdout 输出完整的当天原始列表。写出成功的回退 SHALL 返回退出码 0，写出失败 SHALL 返回退出码 1。没有当天新闻或全源失败时 MUST NOT 调用模型。

#### Scenario: 上游拒绝请求
- **WHEN** 模型端点返回 HTTP 400
- **THEN** 程序不重试，不回显上游正文，清楚标注回退，输出完整原始列表且写出成功时返回 0

### Requirement: 简报阶段与等待反馈
`brief` SHALL 把运行进度写入并及时刷新标准错误，标准输出仍只包含简报、原始新闻列表或无新闻提示。系统 MUST NOT 用百分比估计非流式 AI 请求的完成程度。进度提示 MUST NOT 包含密钥、提示词或模型响应正文。默认文本列表和 `--json` MUST NOT 增加这些进度输出。

#### Scenario: 开始抓取和请求
- **WHEN** `brief` 配置校验通过并开始抓取新闻，随后取得可供简报的新闻
- **THEN** 抓取前提示“正在抓取当天新闻”；在已有 50 条截取提示（如有）之后、等待 AI 响应之前，提示正在请求 AI 并说明 AI 超时时间

#### Scenario: AI 响应慢
- **WHEN** AI 请求仍未结束，且等待时间达到 5 秒或后续 5 秒间隔
- **THEN** 向标准错误报告实际经过的等待秒数；在请求结束前持续提示，不在结束后补发

#### Scenario: AI 快速成功
- **WHEN** 5 秒内收到可校验的 AI 正文，且简报成功校验和写出
- **THEN** 不输出等待提示；在校验前报告收到响应，在标准输出写出并刷新成功后报告简报生成完成

#### Scenario: AI 失败或标准输出写出失败
- **WHEN** AI 请求失败、超时、简报校验失败或写出失败
- **THEN** 不再输出等待提示，也不报告完成；保留既有错误、回退和退出码规则，不增加任何模型请求

#### Scenario: 未发起模型请求
- **WHEN** `brief` 配置无效、当天无新闻或所有新闻源均失败
- **THEN** 不输出 AI 请求、等待、校验或完成提示；保留既有输出和退出码
