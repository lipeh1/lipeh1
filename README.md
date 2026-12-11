![lipeh1 · Full-Stack AI Agent Developer](assets/profile-banner.svg)

**AI Agent 全栈开发（偏后端）**

我做从 PC / H5 到后端的 Agent 应用。前端用 React / TypeScript 和 SSE 展示执行步骤与工具结果；后端负责 Agent 路由、ReAct 循环、函数调用与 MCP 工具路由，管理上下文和记忆，让中断的任务能从已有进度继续。

I build AI agent applications end to end: streaming UIs, server-side ReAct and MCP tool routing, and state that survives an interrupted run.

## Open source · 已合并的代表贡献

- **DeepTutor · Windows / Electron** — [#2940](https://github.com/HKUDS/DeepTutor/pull/2940)：为会话文件加原生右键操作，文件找不到时也能从预览返回对话。
- **DeepTutor · LLM streaming** — [#3315](https://github.com/HKUDS/DeepTutor/pull/3315)：接入 Claude Code SDK 的文本增量事件，最终消息只补发缺失的尾段。
- **DeepTutor · Tool-call continuation** — [#2800](https://github.com/HKUDS/DeepTutor/pull/2800)：回放工具调用上下文时保留显式为空的 DeepSeek 推理字段，避免续接请求返回 400。
- **LanceDB · TypeScript / Rust** — [#5579](https://github.com/lancedb/lancedb/pull/5579)：复用 Rust 重排链路，让 Node.js 全文检索支持内置 RRF 和自定义重排。
- **Lance · Arrow query performance** — [#12310](https://github.com/lance-format/lance/pull/12310)：让符合条件的 `ORDER BY` 键使用 Arrow View，不改变索引训练路径。
- **RocketMQ-Rust · Broker correctness** — [#13769](https://github.com/mxsm/rocketmq-rust/pull/13769)：修复静态 Topic 跨映射段重试时的偏移量换算，避免消费者回到已读区间。

[查看全部已合并的 PR · All merged PRs](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Alipeh1&type=pullrequests)

## Projects · 个人项目

- [IELTS Coach](https://github.com/lipeh1/ielts-coach) — AI writing feedback. 服务端按四项评分重算总分，并检查模型引用的证据是否出现在作文原文。
- [一起看 · Yiqikan](https://github.com/lipeh1/yiqikan) — Watch together over WebRTC. 屏幕共享与音视频通话走两路实时流，通话不打断共享画面。
