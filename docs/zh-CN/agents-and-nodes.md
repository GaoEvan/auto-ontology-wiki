# 2.5.1 智能体与图节点

[目录](../../README.md) · [上一章：文本转 SQL 检索流程](./text-to-sql.md) · [下一章：交互式澄清与实体解析](./entity-resolution.md)

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- `auto_ontology/retrieval/text_to_sql/agents/calculation_subtypes.json`
- `auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py`
- `auto_ontology/retrieval/text_to_sql/agents/candidates_retrieval.py`
- `auto_ontology/retrieval/text_to_sql/agents/combined_precheck.py`
- `auto_ontology/retrieval/text_to_sql/agents/evidence_refinement.py`
- `auto_ontology/retrieval/text_to_sql/agents/information_agent.py`
- `auto_ontology/retrieval/text_to_sql/agents/information_tools.py`
- `auto_ontology/retrieval/text_to_sql/agents/sql_parse_validation.py`
- `auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py`
- `auto_ontology/retrieval/text_to_sql/agents/sql_value_validation.py`
- `auto_ontology/retrieval/text_to_sql/formatters_util.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_candidates_preparation.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_candidates_retrieval.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_evidence_refinement.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_formatters_util.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_information_agent.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_sql_from_semantic.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_sql_reconstruction.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_sql_value_validation.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_value_anchors.py`
- `auto_ontology/retrieval/text_to_sql/text_to_sql_graph.py`
- `auto_ontology/retrieval/text_to_sql/value_anchors.py`

</details>

本页记录了 `auto_ontology` 后端内文本转 SQL 检索流程的内部架构。它详细介绍了各个 LangGraph 智能体、图节点、候选检索和准备机制、证据细化、SQL生成、迭代重建、值校验与语法解析校验、实时数据库探测和提示词格式化工具。

---

## 1. 处理架构与执行流程

文本转 SQL 流程通过一系列按固定逻辑执行或由大语言模型（LLM）驱动的图节点传递共享字典状态 (`AgentState`)，将用户的自然语言问题转换为经过验证的可执行 SQL 查询。

下图将自然语言功能阶段与其底层 Python 代码实体联系起来：

<p><a href="./figures/agents-and-nodes/01.svg?raw=1"><img src="./figures/agents-and-nodes/01.svg" alt="1. 处理架构与执行流程（链接到原图）" width="700"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/agents-and-nodes/01.svg?raw=1"><img src="./figures/agents-and-nodes/01.svg" alt="1. 处理架构与执行流程" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/agents-and-nodes/01.svg?raw=1)

</details>

源码出处：
- `auto_ontology/retrieval/text_to_sql/agents/candidates_retrieval.py:1-198` `auto_ontology/retrieval/text_to_sql/agents/candidates_retrieval.py`
- `auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py:1-161` `auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py`
- `auto_ontology/retrieval/text_to_sql/agents/evidence_refinement.py:1-149` `auto_ontology/retrieval/text_to_sql/agents/evidence_refinement.py`
- `auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py:1-171` `auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py`

---

## 2. 意图分析和候选检索

### 问题意图和信息收集
在生成 SQL 之前，检索流程通过意图识别和实体提取来评估问题的要求。 `CandidateRetrievalAgent` 针对每个提取出的实体查询向量数据库（`ontology_retriever` 和 `semantic_retriever`）以定位相关的 `ColumnAttribute`、`CustomAnalysis` 和 `Term` 候选`auto_ontology/retrieval/text_to_sql/agents/candidates_retrieval.py:6-18`。

### 准备候选项
`CandidatePreparationAgent` (`auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py`) 在 SQL 生成之前处理原始语义命中：
- 使用 `fetch_tables_by_ids` `auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py:44` 获取相关表。
- 使用基于 LLM 的相关性检查 (`TABLE_RELEVANCE_FILTER_PROMPT`) `auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py:66` 过滤表。
- 使用 `find_anchor_hub_siblings` 和 `find_join_path` `auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py:33-39` 解析表连接路径和锚列。

源码出处：
- `auto_ontology/retrieval/text_to_sql/agents/candidates_retrieval.py:1-198` `auto_ontology/retrieval/text_to_sql/agents/candidates_retrieval.py`
- `auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py:1-161` `auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py`

---

## 3. 证据细化与值锚定

### 证据细化智能体
`EvidenceRefinementAgent` (`auto_ontology/retrieval/text_to_sql/agents/evidence_refinement.py`) 在 SQL 生成之前根据准备好的模式保守地建立证据文字和模式元素。

主要验证方法包括：
- `validate_schema_grounding()`：确保显式证据列正确映射到方言引用的物理列引用`auto_ontology/retrieval/text_to_sql/tests/test_evidence_refinement.py:105-128`。
- `apply_evidence_repairs()`：根据数据库样本值`auto_ontology/retrieval/text_to_sql/tests/test_evidence_refinement.py:200-215`更正字符串表示、常量值和谓词运算符。

### 值锚 (`value_anchors.py`)
值匹配从问题中提取短语并将其与存储的数据库值进行匹配。模块`auto_ontology/retrieval/text_to_sql/value_anchors.py`提供：
- `split_schema_named_anchors()`：将命名架构元素（e.g.、表或列名称）的锚点与过滤实际数据值`auto_ontology/retrieval/text_to_sql/value_anchors.py:71-95`的锚点分开。
- `anchor_tables_missing_from_scope()`：标识由初始检索范围`auto_ontology/retrieval/text_to_sql/value_anchors.py:98-125` 中省略的锚点指向的表引用。

源码出处：
- `auto_ontology/retrieval/text_to_sql/agents/evidence_refinement.py:1-149` `auto_ontology/retrieval/text_to_sql/agents/evidence_refinement.py`
- `auto_ontology/retrieval/text_to_sql/value_anchors.py:1-128` `auto_ontology/retrieval/text_to_sql/value_anchors.py`

---

## 4. SQL 生成与重构

<p><a href="./figures/agents-and-nodes/02.svg?raw=1"><img src="./figures/agents-and-nodes/02.svg" alt="4. SQL 生成与重构（链接到原图）" width="590"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/agents-and-nodes/02.svg?raw=1"><img src="./figures/agents-and-nodes/02.svg" alt="4. SQL 生成与重构" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/agents-and-nodes/02.svg?raw=1)

</details>

源码出处：
- `auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py:1-171` `auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py`
- `auto_ontology/retrieval/text_to_sql/agents/sql_value_validation.py:1-183` `auto_ontology/retrieval/text_to_sql/agents/sql_value_validation.py`

### 根据语义模型生成 SQL (`sql_from_semantic.py`)
`SQLFromCandidatesAgent` 通过推理 LLM 客户端 `auto_ontology/retrieval/text_to_sql/tests/test_sql_from_semantic.py:111-153` 使用结构化输出 (`SQLGenerationModel`) 编译最终 SQL 查询。它融合了权威证据、投影规则和结构计算模板`auto_ontology/retrieval/text_to_sql/tests/test_sql_from_semantic.py:95-109`。

### SQL 重构（`sql_reconstruction.py`）
当生成的 SQL 查询验证或执行失败时，`SQLReconstructionAgent` (`auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py`) 会处理修复：
- 对第一次重建尝试`auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py:8-10`时的错误类型进行分类。
- 对于`MISSING_DATA`错误，执行向量存储表搜索并合并新的架构信息`auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py:10-14`。
- 从消息历史记录中删除之前的修复轮次，以防止重试时出现架构重复 (`_without_prior_repair_turns`) `auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py:123-137`。

源码出处：
- `auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py:1-171` `auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_sql_from_semantic.py:1-192` `auto_ontology/retrieval/text_to_sql/tests/test_sql_from_semantic.py`

---

## 5. 验证和数据库探测

### 值验证 (`sql_value_validation.py`)
`SQLValueValidationAgent` (`auto_ontology/retrieval/text_to_sql/agents/sql_value_validation.py`) 对生成的 SQL 查询`auto_ontology/retrieval/text_to_sql/agents/sql_value_validation.py:5` 中使用的文字执行只读、代理验证。
- `extract_value_checks()` 通过`sqlglot` 解析表达式以隔离列绑定文字`auto_ontology/retrieval/text_to_sql/agents/sql_value_validation.py:147-183`。
- 使用 `ProbeExecutor` 验证数据库中的值，强制执行精确匹配搜索、空格修剪和 `LIKE` 发现，然后再回退到语义同义词 `auto_ontology/retrieval/text_to_sql/agents/sql_value_validation.py:54-67`。

### 解析验证和数据库探测
解析验证代理确保生成的查询符合方言规则。 `ProbeExecutor` (`auto_ontology/retrieval/text_to_sql/db_probe/executor.py`) 执行只读 `SELECT` 查询 (`is_read_only_select`) 以确认文字存在并安全返回预览行 `auto_ontology/retrieval/text_to_sql/agents/sql_value_validation.py:27-30`。

源码出处：
- `auto_ontology/retrieval/text_to_sql/agents/sql_value_validation.py:1-183` `auto_ontology/retrieval/text_to_sql/agents/sql_value_validation.py`
- `auto_ontology/retrieval/text_to_sql/tests/test_sql_value_validation.py:1-213` `auto_ontology/retrieval/text_to_sql/tests/test_sql_value_validation.py`

---

## 6. 提示词格式化工具

提示生成依赖于位于`formatters_util.py`和`prompts.py`的辅助实用程序：
- `format_tables_for_prompt()`：将架构定义、表属性、列、数据类型和示例值序列化为 LLM 上下文的文本块。
- `qualify_table()`：根据目标 SQL 方言格式化数据库、模式和表名称。
- `format_authoritative_evidence()`：构建业务规则和语义映射以注入系统和用户提示。

源码出处：
- `auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py:37-46` `auto_ontology/retrieval/text_to_sql/agents/sql_reconstruction.py`
- `auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py:57-57` `auto_ontology/retrieval/text_to_sql/agents/candidates_preparation.py`
