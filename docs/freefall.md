# Freefall · 12 fixes shipped upstream · 上游已采纳的 12 项修复

[Freefall](https://github.com/walidboulanouar/freefall) incorporated these fixes in four commits that credit `yutianjiang39` as a co-author. Some of the original PRs are still open on GitHub, so the two counts overlap.

Freefall 通过以下四个提交将修复纳入主线，均将 `yutianjiang39` 列为共同作者。部分原始 PR 在 GitHub 上仍显示为 Open，因此已采纳数与开放 PR 数有重叠。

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
