# 2.5 文本转 SQL 检索流程

[目录](../../README.md) · [上一章：语义层编译](./semantic-compilation.md) · [下一章：智能体与图节点](./agents-and-nodes.md)

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- `auto_ontology/retrieval/text_to_sql/agents/question_intent.py`
- `auto_ontology/retrieval/text_to_sql/agents/sql_from_semantic.py`
- [auto_ontology/retrieval/text_to_sql/main.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/main.py)
- [auto_ontology/retrieval/text_to_sql/node_labels.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py)
- [auto_ontology/retrieval/text_to_sql/prompts.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/prompts.py)
- [auto_ontology/retrieval/text_to_sql/state.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py)
- [auto_ontology/retrieval/text_to_sql/tests/test_main_evidence.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/tests/test_main_evidence.py)
- `auto_ontology/retrieval/text_to_sql/tests/test_question_intent.py`

</details>

## 目的和范围

文本转 SQL 检索流程充当`auto-ontology`的核心推理引擎，将自然语言企业问题转换为语法和语义上有效的 SQL 查询。该管道构建于LangGraph`auto_ontology/retrieval/text_to_sql/text_to_sql_graph.py:9-10`之上，并由NVIDIA LLM端点 [auto_ontology/retrieval/text_to_sql/state.py:16-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L16-L17)提供支持，协调意图分类 [auto_ontology/retrieval/text_to_sql/node_labels.py:21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py#L21)、候选检索 [auto_ontology/retrieval/text_to_sql/node_labels.py:25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py#L25)、证据细化 [auto_ontology/retrieval/text_to_sql/node_labels.py:28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py#L28)、SQL生成 [auto_ontology/retrieval/text_to_sql/node_labels.py:30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py#L30)、迭代重建 [auto_ontology/retrieval/text_to_sql/node_labels.py:31](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py#L31)、值验证 [auto_ontology/retrieval/text_to_sql/node_labels.py:32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py#L32)、parse/intent 验证 [auto_ontology/retrieval/text_to_sql/node_labels.py:33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py#L33)，以及实时数据库探测 [auto_ontology/retrieval/text_to_sql/node_labels.py:29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py#L29)。

作为父页面，本文档提供了管道、状态管理和执行流的总体架构概述，链接到专用子页面以获取详细的细分。

源码出处：
- `auto_ontology/retrieval/text_to_sql/text_to_sql_graph.py:9-10`
- `auto_ontology/retrieval/text_to_sql/state.py:16-17`
- `auto_ontology/retrieval/text_to_sql/node_labels.py:21-33`

---

## 管道架构和状态管理

检索流程通过`auto_ontology/retrieval/text_to_sql/state.py`中定义的类型化状态结构来管理执行状态。传入的 HTTP 请求提供一个 `TextToSQLPayload` [auto_ontology/retrieval/text_to_sql/state.py:34-65](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L34-L65)，它通过 `_build_state` 标准化为 `AgentState` 图形容器 [auto_ontology/retrieval/text_to_sql/state.py:79-108](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L79-L108)。

标题：“PipelineExecutionFlow”
<p><a href="./figures/text-to-sql/01.svg?raw=1"><img src="./figures/text-to-sql/01.svg" alt="管道架构和状态管理（预览，链接到原图）" width="141"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/text-to-sql/01.svg?raw=1"><img src="./figures/text-to-sql/01.svg" alt="管道架构和状态管理" width="560"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/text-to-sql/01.svg?raw=1)

</details>

源码出处：
- `auto_ontology/retrieval/text_to_sql/state.py:34-108`
- `auto_ontology/retrieval/text_to_sql/main.py:135-190`
- `auto_ontology/retrieval/text_to_sql/agents/sql_from_semantic.py:90-107`

为了将自然语言概念与底层执行结构联系起来，管道将传入查询和域规则直接映射到 Python 类和状态字典：

标题：“NaturalLanguageToCodeEntityMapping”
<p><a href="./figures/text-to-sql/02.svg?raw=1"><img src="./figures/text-to-sql/02.svg" alt="管道架构和状态管理（图 2）（预览，链接到原图）" width="264"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/text-to-sql/02.svg?raw=1"><img src="./figures/text-to-sql/02.svg" alt="管道架构和状态管理（图 2）" width="843"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/text-to-sql/02.svg?raw=1)

</details>

源码出处：
- `auto_ontology/retrieval/text_to_sql/state.py:34-65`
- `auto_ontology/retrieval/text_to_sql/agents/question_intent.py:32-53`
- `auto_ontology/retrieval/text_to_sql/agents/sql_from_semantic.py:90-107`

执行流程依赖于关键的运行时组件：
- **`TextToSQLPayload`**：包含原始`question`，可选`evidence`，`sql_examples`，`value_anchors`，`calculation_only`，`shorten_answer`，`data_retriever`，`semantic_retriever`和数据库的字典`connectors`[auto_ontology/retrieval/text_to_sql/state.py:34-65](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L34-L65)。
- **`AgentState`**：跨LangGraph节点传递的可变状态字典，跟踪活动`llm`、`reasoning_llm`、`messages`、`decision`、`path_state`和错误重试日志 [auto_ontology/retrieval/text_to_sql/state.py:79-108](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L79-L108)。
- **`NODE_LABELS`**：将内部图节点标识符映射到人类可读的进度描述，通过服务器发送事件（SSE）[auto_ontology/retrieval/text_to_sql/node_labels.py:20-40](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py#L20-L40)流回前端。

源码出处：
- `auto_ontology/retrieval/text_to_sql/state.py:34-108`
- `auto_ontology/retrieval/text_to_sql/node_labels.py:20-40`

---

## 核心子主题和子页面

管道执行被模块化为不同的操作层。请参阅子页面了解深入的技术规格：

1. **[智能体与图节点](./agents-and-nodes.md)**
   - 涵盖各个LangGraph代理（`question_intent`、候选检索和准备、证据细化、`sql_from_semantic`、`sql_reconstruction`、值验证、解析验证、数据库探测和格式化程序）。
   - 详细介绍错误恢复、重试上限和确定性回退循环。

2. **[交互式澄清与实体解析](./entity-resolution.md)**
   - 探索交互模块处理问题澄清、实体解析、语义基础、完整性检查、输出类型检测和后续对话合并。
   - 文档功能标志控制交互行为。

3. **[可视化、KumoRFM 与分析](./visualization-and-analyses.md)**
   - 解释从 SQL 结果生成执行后图表、预测 KumoRFM/PQL 分析、自定义分析集成和供应商的扩展轮。

源码出处：
- `auto_ontology/retrieval/text_to_sql/text_to_sql_graph.py:11-72`
- `auto_ontology/retrieval/text_to_sql/agents/sql_from_semantic.py:90-107`
