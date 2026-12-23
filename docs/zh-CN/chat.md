# 3.2 聊天体验

[目录](../../README.md) · [上一章：应用框架、路由与数据获取](./app-shell.md) · [下一章：数据目录工作区](./catalog-workspace.md)

> 英文原文：[Chat Experience](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 3.2 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [frontend/api/chat.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/chat.ts)
- [frontend/api/conversations.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/conversations.ts)
- [frontend/app/api/chat/cancel/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/chat/cancel/route.ts)
- [frontend/app/api/chat/completions/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/chat/completions/route.ts)
- [frontend/app/api/chat/watch/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/chat/watch/route.ts)
- [frontend/app/layout.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx)
- [frontend/components/chatPage/ChatInput.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ChatInput.tsx)
- [frontend/components/chatPage/ChatSidebar.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ChatSidebar.tsx)
- [frontend/components/chatPage/ChatView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ChatView.tsx)
- [frontend/components/chatPage/MessageList.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/MessageList.tsx)
- [frontend/components/chatPage/ThinkingMessage.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ThinkingMessage.tsx)
- [frontend/components/chatPage/index.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/index.ts)
- [frontend/lib/answerMessages.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/answerMessages.ts)
- [frontend/lib/chatConversations.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/chatConversations.ts)
- [frontend/lib/parseSqlResponse.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/parseSqlResponse.ts)
- [frontend/lib/sqlResponse.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/sqlResponse.ts)
- [frontend/lib/useChat.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/useChat.ts)
- [frontend/types/chat.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/chat.ts)

</details>

## 目的和范围
本页详细介绍了 Auto Ontology (`frontend/`) 中的聊天体验实现，重点介绍了服务器发送事件 (SSE) 流架构、`useChat` 状态机钩子、组件组成（`ChatView`、`ChatSidebar`、`MessageList`、`MessageBubble`、`ThinkingMessage`、 `ChatInput`）、分步代理执行跟踪和 Illumex 风格的双消息渲染（prose/SQL 后跟charts/tables）。

---

## 1. SSE 流媒体架构和 API 客户端

聊天子系统使用服务器发送事件 (SSE) 从后端传输实时代理执行状态、生成的 SQL、结果和图表。由于 Next.js 开发服务器会重写缓冲区流响应，因此专用的自定义路由处理程序 (`frontend/app/api/chat/completions/route.ts`) 将 HTTP 流量代理到 FastAPI 后端，同时保留分块传输编码 (`text/event-stream`) [frontend/app/api/chat/completions/route.ts:5-15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/chat/completions/route.ts#L5-L15)。

```mermaid
graph TD
    User["用户问题（自然语言）"] -->|"提交有效负载"| StreamChat["streamChat() / watchChat() frontend/api/chat.ts"]
    StreamChat -->|"HTTP POST /api/chat/completions"| RouteHandler["POST() 路由处理程序 frontend/app/api/chat/completions/route.ts"]
    RouteHandler -->|"使用 SSO 和身份标头转发"| FastAPI["FastAPI 上游 /api/chat/completions"]
    FastAPI -->|"SSE 块流"| RouteHandler
    RouteHandler -->|"拆分 text/event-stream"| ConsumeSse["consumeSseStream() frontend/api/chat.ts"]
    ConsumeSse -->|"解析的 JSON 事件"| Callbacks["ChatEventCallbacks onStep/onSql/onResult/onCharts"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*来源：[frontend/api/chat.ts:63-176](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/chat.ts#L63-L176)、[frontend/app/api/chat/completions/route.ts:49-126](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/chat/completions/route.ts#L49-L126)*

客户端交互依赖于`frontend/api/chat.ts`：
- 中定义的核心函数

`streamChat`：向`/api/chat/completions`提交`ChatRequest`，初始化`AbortController`，并调用`consumeSseStream`[frontend/api/chat.ts:132-176](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/chat.ts#L132-L176)。
- `watchChat`：通过`/api/chat/watch`重新连接到活动对话线程，重播缓冲步骤并跟踪实时更新 [frontend/api/chat.ts:188-217](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/chat.ts#L188-L217)。
- `consumeSseStream`：逐行解析传入的原始文本块，隔离`data:`前缀，反序列化JSON事件（`step`，`sql`，`result`，`charts`，`error`），并通过`[DONE]`处理连接终止 [frontend/api/chat.ts:63-125](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/chat.ts#L63-L125)。

源码出处： [frontend/api/chat.ts:63-217](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/chat.ts#L63-L217), [frontend/app/api/chat/completions/route.ts:49-126](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/chat/completions/route.ts#L49-L126)

---

## 2. `useChat` 钩子和状态管理

`useChat` 自定义挂钩 (`frontend/lib/useChat.ts`) 管理活动对话生命周期、流状态、步骤跟踪和实时 SQL 可视化。

```mermaid
graph TD
    UserAction["自然语言提示输入"] -->|sendMessage| StreamCall["streamChat() frontend/api/chat.ts"]
    StreamCall -->|onStart| Optimistic["先将用户消息写入界面（乐观更新）"]
    StreamCall -->|onStep| StepHandler["applyStepEvent() frontend/lib/useChat.ts"]
    StreamCall -->|onSql| SqlHandler["updateLiveSql() frontend/lib/useChat.ts"]
    StreamCall -->|onResult| ResultHandler["appendSqlAnswerMessage() frontend/lib/answerMessages.ts"]
    StreamCall -->|onCharts| ChartsHandler["appendChartsMessage() frontend/lib/useChat.ts"]

    subgraph "代码状态存储 (useChat)"
        Messages["messages: ChatMessage[]"]
        Steps["steps: GraphStep[]"]
        LiveSql["liveSql: string | null"]
        IsLoading["isLoading: boolean"]
    end

    StepHandler --> Steps
    SqlHandler --> LiveSql
    ResultHandler --> Messages
    ChartsHandler --> Messages

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*来源：[frontend/lib/useChat.ts:55-155](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/useChat.ts#L55-L155)、[frontend/types/chat.ts:5-102](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/chat.ts#L5-L102)*

`useChat`内的关键机制：
- **步骤累积 (`applyStepEvent`)**：节点发出 `start` 和 `end` 阶段。 `start` 打开一个活动步骤，而 `end` 使用计算的想法更新现有步骤，避免重复的日志行 [frontend/lib/useChat.ts:36-53](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/useChat.ts#L36-L53)。
- **实时SQL跟踪（`updateLiveSql`）**：保存当前在数据库中执行的经过验证的查询，允许用户在最终结果到达 [frontend/lib/useChat.ts:63-97](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/useChat.ts#L63-L97)之前在思维泡泡中检查SQL查询。
- **轮询持续的助手 (`pollForPersistedAssistant`)**：重新连接或恢复对话时，挂钩轮询消息 2 (charts/tables) 以同步离线或中断的流会话 [frontend/lib/useChat.ts:153-170](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/useChat.ts#L153-L170)。

源码出处： [frontend/lib/useChat.ts:55-170](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/useChat.ts#L55-L170), [frontend/types/chat.ts:5-102](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/chat.ts#L5-L102)

---

## 3. 组件层次结构和布局

聊天 UI 被组织为模块化布局和演示组件，位于`frontend/components/chatPage/`：

- `ChatView.tsx`：主要协调器组件。它读取 URL 搜索参数 (`focus`)，通过 `conversationsApi.get()` 获取对话历史记录，使用 `semanticCompilationApi.getStatus()` 检查语义层准备情况，并协调侧边栏和主聊天面板 [frontend/components/chatPage/ChatView.tsx:24-255](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ChatView.tsx#L24-L255)。
- `ChatSidebar.tsx`：渲染对话列表、单独的`ConversationItem`rename/delete弹出窗口和移动切换抽屉 [frontend/components/chatPage/ChatSidebar.tsx:33-243](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ChatSidebar.tsx#L33-L243)。
- `MessageList.tsx`：通过`MessageBubble`条目显示消息历史记录，在内容增长时自动将视口坐标固定到底部，并在活动生成 [frontend/components/chatPage/MessageList.tsx:25-83](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/MessageList.tsx#L25-L83)期间渲染`ThinkingMessage`。
- `MessageBubble.tsx`：渲染用户与助手气泡、解析 SQL 响应、动态结果表或原始代码块 [frontend/components/chatPage/MessageBubble.tsx:1-134](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/MessageBubble.tsx#L1-L134)。
- `ThinkingMessage.tsx`：使用已完成的步骤清单 (`GraphStep[]`)、活动步骤标签、`liveSql` SQL 代码块和动画弹跳点 [frontend/components/chatPage/ThinkingMessage.tsx:31-112](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ThinkingMessage.tsx#L31-L112) 可视化执行进度。
- `ChatInput.tsx`：自动调整大小的文本区域，支持 Markdown 样式的回车、字符检查提交状态和生成停止 (`onStop`) [frontend/components/chatPage/ChatInput.tsx:26-134](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ChatInput.tsx#L26-L134)。

源码出处： [frontend/components/chatPage/ChatView.tsx:24-255](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ChatView.tsx#L24-L255), [frontend/components/chatPage/ChatSidebar.tsx:33-243](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ChatSidebar.tsx#L33-L243), [frontend/components/chatPage/MessageList.tsx:25-83](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/MessageList.tsx#L25-L83), [frontend/components/chatPage/ThinkingMessage.tsx:31-112](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ThinkingMessage.tsx#L31-L112), [frontend/components/chatPage/ChatInput.tsx:26-134](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/ChatInput.tsx#L26-L134)

---

## 4. 消息管道和 Illumex 风格的两部分响应

Auto Ontology 采用 Illumex 风格的 2 部分辅助响应格式，由 `frontend/lib/answerMessages.ts` 管理：

1. **消息 1 (Prose + SQL)**：当代理完成 SQL 查询和自然语言答案 (`buildSqlAnswerMessage`) [frontend/lib/answerMessages.ts:61-75](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/answerMessages.ts#L61-L75) 的制定后立即发送。图表栅栏（` ```图表`）已从消息 1 中删除，因此散文保持干净 [frontend/lib/answerMessages.ts:42-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/answerMessages.ts#L42-L46)。
2. **消息 2（图表或结果表）**：在 `_pump` SSE 阶段期间在服务器端生成，并通过后续 `charts` 事件传递，包含结构化图表、轮播或后备结果网格 [frontend/types/chat.ts:75-86](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/chat.ts#L75-L86)。

源码出处： [frontend/lib/answerMessages.ts:1-75](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/answerMessages.ts#L1-L75), [frontend/types/chat.ts:75-86](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/chat.ts#L75-L86)
