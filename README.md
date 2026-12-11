# AI Agent 全栈开发

偏后端，做从 **PC / H5** 到 **Agent Runtime** 的完整链路：对话与任务进度实时反馈，工具结果回到原调用，任务中断后能从已有进度继续。

## 前端｜用户交互

用 **React / TypeScript** 做 PC 和 H5 工作台，通过 **SSE** 展示对话增量、任务步骤和工具结果，处理长会话与断线重连。交互设计还要让用户看见任务在哪一步、何时需要人工确认。

## 后端｜服务与状态

拆分 API、组织和会话路由，服务端把工具结果按 `callId` 关联回原调用。服务设计上把流式入口和运行状态分开：API 层尽量无状态，对话、任务进度和待确认参数外置，便于恢复和扩展。

## 核心｜Agent 编排

服务端用 **ReAct** 驱动执行，通过 **Agent 路由、Function Calling 和 MCP** 选择、调用工具。短期上下文保留当前目标和已完成步骤；持久化记忆支持跨会话恢复；**RAG** 负责按需检索外部知识。缺参数时先询问，用户补齐后继续，不重复已经完成的动作。

## 工程化｜验证与交付

把工具执行、状态恢复和流式输出纳入**回归测试**；对模型输出做结构校验，核对证据能否在原文找到。生产设计关注每步决策、工具调用、延迟、Token 和成本，用 **Prompt / Context / Harness** 分别解决任务指令、上下文质量和执行可靠性。

<details>
<summary>技术选型参考</summary>

- **交互**：React / Next.js 做应用，Streamlit / Gradio 做原型；单向流式用 SSE，语音等双向通信考虑 WebSocket；跨框架事件对接可看 AG-UI。
- **服务**：FastAPI / Node.js 可做流式网关；需要跨请求恢复时，把会话与执行状态交给独立存储。
- **编排**：显式状态图和长流程可看 LangGraph；工具型 Agent 可看 OpenAI Agents SDK；多角色原型可看 CrewAI；TypeScript 优先可看 Mastra。按场景选 ReAct、分步推理（CoT）、树式探索（ToT）或反思；跨 Agent 通信考虑 A2A，知识检索按需选向量库与 RAG。
- **工程化**：OpenTelemetry / Langfuse 追踪执行，自动评测结合人工校验或 LLM-as-Judge；关注正确性、延迟和成本。

</details>

[按 Stars 浏览公开仓库](https://github.com/lipeh1?tab=repositories&q=&type=&language=&sort=stargazers)
