# 2.5.2 交互式澄清与实体解析

[目录](../../README.md) · [上一章：智能体与图节点](./agents-and-nodes.md) · [下一章：可视化、KumoRFM 与分析](./visualization-and-analyses.md)

> 英文原文：[Interactive Clarification and Entity Resolution](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 2.5.2 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [auto_ontology/infra/feature_flags.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/infra/feature_flags.py)
- [auto_ontology/infra/tests/test_feature_flags.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/infra/tests/test_feature_flags.py)
- `auto_ontology/retrieval/text_to_sql/agents/question_intent.py`
- `auto_ontology/retrieval/text_to_sql/agents/sql_from_semantic.py`
- [auto_ontology/retrieval/text_to_sql/main.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/main.py)
- [auto_ontology/retrieval/text_to_sql/node_labels.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/node_labels.py)
- [auto_ontology/retrieval/text_to_sql/prompts.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/prompts.py)
- [auto_ontology/retrieval/text_to_sql/state.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py)
- [auto_ontology/retrieval/text_to_sql/tests/test_main_evidence.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/tests/test_main_evidence.py)
- `auto_ontology/retrieval/text_to_sql/tests/test_question_intent.py`
- [frontend/app/api/configurations/pii-detection/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/configurations/pii-detection/openapi.ts)
- [frontend/app/api/configurations/pii-detection/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/configurations/pii-detection/route.ts)
- `frontend/app/settings/pii/PiiSettingsForm.tsx`
- `frontend/app/settings/pii/page.tsx`
- [frontend/lib/configurations.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/configurations.ts)

</details>

## 目的和范围

本节介绍自动本体文本转 SQL 检索流程的交互模块。交互式子系统通过澄清问题、实体解析、目录向量数据库基础、完整性检查、输出类型检测、后续查询合并以及控制它们的运行时配置和功能标志来处理用户查询歧义。

源码出处： [auto_ontology/infra/feature_flags.py:1-163](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/infra/feature_flags.py#L1-L163), [frontend/lib/configurations.ts:1-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/configurations.ts#L1-L69)

---

## 功能标志和配置架构

交互式和检索配置管道依赖于存储在前端 `configurations` 表中的实例范围设置，并由 Next.js 路由处理程序和 Python 后端服务通过 `psycopg` 直接读取。

| 配置键 | 默认行为 | 角色/描述 |
| ----------------- | ---------------- | ------------------ |
| `distinct_value_probing_enabled` | 已启用 (`True`) | 选择退出标志控制语义编译是否运行每列 `SELECT DISTINCT` 探针。 |
| `pii_detection_enabled` | 已禁用 (`False`) | 选择加入标志控制摄取是否对目录列进行分类并附加共享 PII 标签。 |
| `sql_query_timeout_seconds` | `30`秒 | 有界整数 (1–3600) 确定代理发出的 SQL 语句在取消之前可以运行多长时间。 |

Python 阅读器 (`auto_ontology/infra/feature_flags.py`) 和 TypeScript 配置助手 (`frontend/lib/configurations.ts`) 都对存储的字符串值进行相同的规范化，以防止层之间的配置漂移。

```mermaid
graph TD
    subgraph "前端层"
        A["设置用户界面 / PiiSettingsForm.tsx"] --> B["frontend/app/api/configurations/pii-detection/route.ts"]
        B --> C["Prisma配置表"]
    end

    subgraph "Python 后端"
        C --> D["auto_ontology/infra/feature_flags.py"]
        D --> E["is_distinct_value_probing_enabled()"]
        D --> F["is_pii_detection_enabled()"]
        D --> G["get_sql_query_timeout_seconds()"]
    end
```
源码出处： [auto_ontology/infra/feature_flags.py:28-163](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/infra/feature_flags.py#L28-L163), [frontend/lib/configurations.ts:33-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/configurations.ts#L33-L69), [frontend/app/api/configurations/pii-detection/route.ts:11-60](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/configurations/pii-detection/route.ts#L11-L60)

---

## 管道数据流：自然语言空间到代码实体空间

交互模块将自然语言空间中的原始用户查询桥接到代码实体空间中由图代理和向量检索器处理的结构化参数。

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["UserQuestion"] --> B["FollowUpConversationHistory"]
        B --> C["RawEvidenceAndTextPrompts"]
    end

    subgraph "CodeEntitySpace"
        D["TextToSQLPayload"] --> E["_build_state()"]
        E --> F["AgentStateTypedDict"]
        F --> G["QuestionIntentAgent"]
        G --> H["CandidateRetrievalAgent"]
        H --> I["CandidatePreparationAgent"]
        I --> J["SQLFromCandidatesAgent"]
    end

    C --> D

    subgraph "ResolverAndProbes"
        K["question_intent.py"]
        L["feature_flags.py"]
    end

    I -.-> K
    J -.-> L
```
源码出处： [auto_ontology/retrieval/text_to_sql/main.py:135-190](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/main.py#L135-L190), [auto_ontology/retrieval/text_to_sql/state.py:34-109](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L34-L109), `auto_ontology/retrieval/text_to_sql/agents/question_intent.py:32-90`

---

## 输出类型检测、意图解析和提示注入

问题预处理使用结构化输出模型和计算分类法对传入请求进行分类。意图解析器将问题分解为可执行查询和孤立的证据。

- **计算子类型**：通过`CalculationSubtype`定义并从目录定义加载，类别包括基于匹配、排名、比较、计数、聚合和数值计算`auto_ontology/retrieval/text_to_sql/agents/question_intent.py:32-90`。
- **意图模型**：`QuestionIntentModel`验证顶级类型（`QuestionType.INFORMATION`、`QuestionType.PREDICTION`、`QuestionType.CALCULATION`）并确保满足条件约束`auto_ontology/retrieval/text_to_sql/agents/question_intent.py:126-184`。
- **投影规则**：提示格式化实用程序（例如`format_projection_rules`）注入严格的投影指导，确保scalar/tabular输出尊重用户规范并使用`CASE WHEN`结构而不是不受支持的语法 [auto_ontology/retrieval/text_to_sql/prompts.py:29-45](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/prompts.py#L29-L45)。

```mermaid
graph TD
    subgraph "OutputResolutionFlow"
        M["IncomingUserQuestion"] --> N{"QuestionIntentAgent.execute()"}
        N --> O["QuestionIntentModelValidation"]
        O --> P{"CalculationType?"}
        P -- Calculation --> Q["CalculationSubtypeMatching"]
        P -- InformationOrPrediction --> R["StandardRetrievalFlow"]
        Q --> S["format_projection_rules()"]
        S --> T["SQLGenerationAndValidation"]
    end
```
源码出处： [auto_ontology/retrieval/text_to_sql/prompts.py:29-45](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/prompts.py#L29-L45), `auto_ontology/retrieval/text_to_sql/agents/question_intent.py:32-184`

---

## 实体解析、接地机制和状态管理

实体解析将提取的名词短语和术语与语义目录进行匹配。状态管理将原始提交与标准化处理目标和执行缓冲区分开。

- **状态隔离**：`AgentState`管理隔离路径，通过`get_original_question()`[auto_ontology/retrieval/text_to_sql/state.py:110-112](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L110-L112)维护原始用户输入，通过`get_standalone_question()`[auto_ontology/retrieval/text_to_sql/state.py:115-128](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L115-L128)维护独立上下文，并通过`get_question_for_processing()`[auto_ontology/retrieval/text_to_sql/state.py:131-141](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L131-L141)重写语义搜索。
- **恢复边界**：`RetryRestoreState`[auto_ontology/retrieval/text_to_sql/state.py:67-77](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L67-L77)提供了一个不可变的检查点，允许图清除瞬态路径键（在`_FULL_RETRY_PATH_KEYS_TO_CLEAR`[auto_ontology/retrieval/text_to_sql/main.py:78-132](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/main.py#L78-L132)中定义），同时保留恢复循环的原始上下文。

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        U["SubmittedQuestion"] --> V["get_original_question()"]
        V --> W["get_standalone_question()"]
    end

    subgraph "CodeEntitySpace"
        W --> X["get_question_for_processing()"]
        X --> Y["AgentStateTypedDict"]
        Y --> Z["RetryRestoreStateCheckpoint"]
        Z --> AA["_FULL_RETRY_PATH_KEYS_TO_CLEAR"]
    end
```
源码出处： [auto_ontology/retrieval/text_to_sql/main.py:75-132](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/main.py#L75-L132), [auto_ontology/retrieval/text_to_sql/state.py:67-141](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/retrieval/text_to_sql/state.py#L67-L141)
