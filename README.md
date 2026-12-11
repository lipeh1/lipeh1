<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/profile-hero-compact-dark.svg" width="600" height="380">
  <source media="(max-width: 600px)" srcset="assets/profile-hero-compact.svg" width="600" height="380">
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-hero-dark.svg" width="1000" height="312">
  <img src="assets/profile-hero.svg" width="1000" height="312" alt="lipeh1 · Full-stack agent engineering">
</picture>

# AI Agent 全栈开发

偏后端，做从 PC / H5 到 Agent 服务的应用，支持工具调用、实时反馈和断点续跑。

I build AI agent applications end to end, from streaming interfaces to tool execution and session recovery.

## Agent 全栈链路

- **交互**：React / TypeScript + SSE，在 PC 和 H5 展示执行步骤与工具结果。
- **编排**：后端做 Agent 路由和 ReAct 循环，选择并调用函数或 MCP 工具。
- **恢复**：管理上下文和记忆，从已有进度继续中断的任务。

## 开源贡献 · Merged PRs

### Agent 与桌面

- [**DeepTutor #2940**](https://github.com/HKUDS/DeepTutor/pull/2940) · Windows / Electron：为会话文件加原生右键操作，文件找不到时也能从预览返回对话。
- [**DeepTutor #3315**](https://github.com/HKUDS/DeepTutor/pull/3315) · LLM 流式输出：接入 Claude Code SDK 文本增量，最终消息只补发缺失的尾段。
- [**DeepTutor #2800**](https://github.com/HKUDS/DeepTutor/pull/2800) · 工具调用续接：回放上下文时保留显式为空的 DeepSeek 推理字段，避免续接请求返回 400。

### 检索、数据与消息

- [**LanceDB #5579**](https://github.com/lancedb/lancedb/pull/5579) · TypeScript / Rust：复用 Rust 重排链路，让 Node.js 全文检索支持内置 RRF 和自定义重排。
- [**Lance #12310**](https://github.com/lance-format/lance/pull/12310) · Arrow 查询性能：让符合条件的 `ORDER BY` 键使用 Arrow View，不改变索引训练路径。
- [**RocketMQ-Rust #13769**](https://github.com/mxsm/rocketmq-rust/pull/13769) · Broker 正确性：修复静态 Topic 跨映射段重试时的偏移量换算，避免消费者回到已读区间。

[查看全部已合并的 PR](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Alipeh1&type=pullrequests)

## 个人项目 · Projects

- [**IELTS Coach**](https://github.com/lipeh1/ielts-coach) · AI 写作反馈。服务端按四项评分重算总分，并检查模型引用的证据是否出现在作文原文。
- [**一起看 · Yiqikan**](https://github.com/lipeh1/yiqikan) · WebRTC 一起看。屏幕共享与音视频通话走两路实时流，通话不打断共享画面。
