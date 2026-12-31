# Freefall · 29 fixes adopted upstream · 上游已采纳的 29 项修复

[Freefall](https://github.com/walidboulanouar/freefall) shipped these fixes through batched commits or adapted the proposed approach. Each original PR counts once, even when GitHub shows it as open or closed rather than merged. The links below pair each PR with upstream evidence.

Freefall 通过批量提交纳入修复，或采纳原 PR 的方案后另行实现。每个原始 PR 只计一次，部分在 GitHub 上仍显示为开放或已关闭。下方列出原始 PR 及对应的上游采纳记录。

## [07f9462](https://github.com/walidboulanouar/freefall/commit/07f946267b24154658c5506bef07ae13e83a074e) · Task verification, desktop input & Live · 任务验证、桌面输入与实时会话

- [#438](https://github.com/walidboulanouar/freefall/pull/438) Wait for the first screen frame before answering remote MCP questions · 等待首帧画面后再回答远程 MCP 屏幕问题。
- [#461](https://github.com/walidboulanouar/freefall/pull/461) Report the new task state after MCP reactivates or finishes a stopped task · MCP 重新激活或完成已停止的任务后，返回更新后的状态。
- [#490](https://github.com/walidboulanouar/freefall/pull/490) Avoid mistaking Finder for the app Drive just opened · 避免把 Finder 误认成 Drive 刚打开的应用。
- [#494](https://github.com/walidboulanouar/freefall/pull/494) Check the minimum screenshot size in pixels rather than grid units · 按像素而非网格单位检查截图的最小尺寸。
- [#815](https://github.com/walidboulanouar/freefall/pull/815) Preserve unsent Ask drafts when replaying a task on macOS · 在 macOS 上回放任务时保留未发送的 Ask 草稿。
- [#817](https://github.com/walidboulanouar/freefall/pull/817) Refresh macOS element references when a shared window moves · 共享窗口移动后刷新 macOS 界面元素引用。
- [#823](https://github.com/walidboulanouar/freefall/pull/823) Distinguish mouse strokes with different starting points · 避免将起点不同的鼠标笔画误判为重复操作。
- [#868](https://github.com/walidboulanouar/freefall/pull/868) Cancel pending answer insertion on macOS when the user presses Stop · 在 macOS 上按下停止后取消待执行的答案插入操作。
- [#869](https://github.com/walidboulanouar/freefall/pull/869) Route multi-step requests with quoted text to the planner · 将含引号输入文本的多步请求交给规划器处理。
- [#871](https://github.com/walidboulanouar/freefall/pull/871) Show retry hints from OpenAI Responses stream errors · 显示 OpenAI Responses 流式错误中的重试提示。
- [#937](https://github.com/walidboulanouar/freefall/pull/937) Avoid reporting invisible annotations as drawn in the Live CLI · 避免在 Live 命令行中将不可见的标注报告为已绘制。
- [#945](https://github.com/walidboulanouar/freefall/pull/945) Reply to queued Live tool calls cancelled by Stop · 为停止操作取消的排队工具调用返回响应。
- [#946](https://github.com/walidboulanouar/freefall/pull/946) Preserve full-length typing commands from the ChatGPT planner · 保留 ChatGPT 规划器生成的完整文本输入指令。
- [#950](https://github.com/walidboulanouar/freefall/pull/950) Discard stale completion scores when a voice transcript changes · 语音转写更新后丢弃基于旧内容的完成度评分。
- [#1126](https://github.com/walidboulanouar/freefall/pull/1126) Distinguish a screen change that triggered replanning from an animation · 避免将触发重新规划的画面变化误判为动画。

## [97f98bf](https://github.com/walidboulanouar/freefall/commit/97f98bf46f8c0a16b076d06df7ee9cda64954deb) · Task completion · 任务完成判断

- [#936](https://github.com/walidboulanouar/freefall/pull/936) Report a stuck task instead of success when the repeat guard skips every action · 防重复机制跳过全部操作时，将任务标记为卡住，避免误报完成。[v0.4.0 release credits · 版本致谢](https://github.com/walidboulanouar/freefall/releases/tag/v0.4.0)

## [5b2430c](https://github.com/walidboulanouar/freefall/commit/5b2430cd1ff8417cf43e6cdbc0bb0ecd66b7436e) · Push-to-talk transcription · 按键通话转写

- [#870](https://github.com/walidboulanouar/freefall/pull/870) Preserve a soft word that grows louder after a pause · 保留停顿后音量逐渐增强的轻声词语，避免转写漏词。

## [3353e62](https://github.com/walidboulanouar/freefall/commit/3353e6265c6103ae8f437257df86f4077e17bda8) · CLI & benchmarks · 命令行与基准测试

- [#428](https://github.com/walidboulanouar/freefall/pull/428) Preserve speech duration for WAV files with sample rates other than 24 kHz · 修正非 24 kHz WAV 文件在基准测试中的语音时长。
- [#429](https://github.com/walidboulanouar/freefall/pull/429) Keep the configured OpenAI Responses decider when its API key is available · 检测到可用密钥时，沿用配置的 OpenAI Responses 决策模型。

## [38935eb](https://github.com/walidboulanouar/freefall/commit/38935eb473e61f1976d1522080972f3a8f081107) · Windows UI Automation · Windows 界面自动化

- [#437](https://github.com/walidboulanouar/freefall/pull/437) Prevent text append from overwriting a field when its current value cannot be read · 读取输入框内容失败时停止追加，避免覆盖已有文本。

## [b015caa](https://github.com/walidboulanouar/freefall/commit/b015caacb838178b6cb7855e0b2e413e052725a5) · Live sessions & replay · 实时会话与回放

- [#751](https://github.com/walidboulanouar/freefall/pull/751) Distinguish automatic drawing removal from user dismissal · 区分系统自动清除标注与用户手动关闭。
- [#754](https://github.com/walidboulanouar/freefall/pull/754) Include the inspected screen region in the next Gemini Live planner prompt · 将局部截图传给下一轮 Gemini Live 规划请求。
- [#756](https://github.com/walidboulanouar/freefall/pull/756) Report a timeout when Dexter’s last command goes unacknowledged · Dexter 最后一条指令未收到确认时报告超时。
- [#757](https://github.com/walidboulanouar/freefall/pull/757) Run only tool calls that OpenAI Realtime marks as complete · 仅执行 OpenAI Realtime 标记为已完成的工具调用。
- [#758](https://github.com/walidboulanouar/freefall/pull/758) Keep pending commands active when Live connects · 建立 Live 连接时保留待处理指令。
- [#760](https://github.com/walidboulanouar/freefall/pull/760) Use the latest screenshot to identify what the cursor points to · 使用最新截图识别光标所指的对象。
- [#764](https://github.com/walidboulanouar/freefall/pull/764) Include instant commands in session replays · 在会话回放中保留即时指令。
- [#765](https://github.com/walidboulanouar/freefall/pull/765) Mark cancelled tasks as stopped when Live closes · Live 关闭时将已取消的任务标记为已停止。

## [4ddb9ab](https://github.com/walidboulanouar/freefall/commit/4ddb9ab5ba59b7576f63ae4d8a7423344bd25bee) · Streaming responses · 流式响应

- [#1064](https://github.com/walidboulanouar/freefall/pull/1064) Stop resending the same screenshot when a provider returns no stream events · 模型服务未返回流式事件时，停止重复发送同一张截图。[Maintainer confirmation · 维护者说明](https://github.com/walidboulanouar/freefall/pull/1064#issuecomment-7787686187)
