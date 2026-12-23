# 2.6 个人身份信息（PII）检测与标记规则

[目录](../../README.md) · [上一章：可视化、KumoRFM 与分析](./visualization-and-analyses.md) · [下一章：前端应用](./frontend.md)

> 英文原文：[PII Detection and Tagging Rules](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 2.6 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [alembic/versions/6347ede6dac1_add_pii_processed_to_catalog_columns.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/alembic/versions/6347ede6dac1_add_pii_processed_to_catalog_columns.py)
- [auto_ontology/catalog/store/schemas.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/catalog/store/schemas.py)
- [auto_ontology/dal/pii.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py)
- [auto_ontology/dal/tags.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py)
- [auto_ontology/dal/tests/dal_surface.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json)
- [auto_ontology/dal/tests/test_tags.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/test_tags.py)
- [auto_ontology/pii_detection/__init__.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/__init__.py)
- [auto_ontology/pii_detection/detector.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/detector.py)
- [auto_ontology/pii_detection/models.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/models.py)
- [auto_ontology/pii_detection/rules.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/rules.py)
- [auto_ontology/pii_detection/service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/service.py)
- [auto_ontology/pii_detection/tests/test_detector.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/tests/test_detector.py)
- [auto_ontology/pii_detection/tests/test_service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/tests/test_service.py)
- [frontend/api/rules.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/rules.ts)
- [frontend/api/tags.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/tags.ts)
- [frontend/app/api/rules/[rule_id]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/rules/%5Brule_id%5D/route.ts)
- [frontend/app/settings/rules/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/rules/page.tsx)

</details>

## 目的和范围
本页详细介绍了 `auto-ontology` 后端平台中个人身份信息 (PII) 检测、自动标记、数据库约束、属性传播和 API 验证保护措施的实现。它涵盖元数据驱动的规则匹配、LLM 后备分类、批量摄取处理、语义属性级联和 API 控制工作流程。

源码出处： [auto_ontology/dal/tags.py:1-42](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L1-L42), [auto_ontology/pii_detection/service.py:1-6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/service.py#L1-L6)

---

## 1. 标签 CRUD、系统管理的 PII 标签和存储架构

语义层中的标签对术语、表、列、列属性和SQL属性进行分类。标签名称通过模式迁移中定义的数据库索引`uq_tag_name_lower`[auto_ontology/dal/tags.py:7-9](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L7-L9)对其修剪值进行唯一约束，不区分大小写。

### 可标记对象类型
DAL（`auto_ontology/dal/tags.py`）定义了通过`_TARGET_COLUMNS`[auto_ontology/dal/tags.py:115-121](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L115-L121)映射的五种统一标签目标类型：
* `TARGET_TERM` (`term_id`)
* `TARGET_TABLE` (`table_id`)
* `TARGET_COLUMN` (`column_id`)
* `TARGET_COLUMN_ATTRIBUTE` (`column_attribute_id`)
* `TARGET_SQL_ATTRIBUTE` (`sql_attribute_id`)

### 受保护的系统标签
系统管理的`PII`标签由`PII_TAG_NAME = "PII"`标识，并通过`is_protected_tag()`[auto_ontology/dal/tags.py:84-86](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L84-L86)进行验证。由于目录提取通过名称引用此标签，因此无法通过 API 操作 [auto_ontology/server/tags/router.py:150-161](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L150-L161) 删除或重命名它。

架构跟踪通过 Alembic 迁移进行扩展，它将 `pii_processed` 跟踪布尔列添加到 `catalog_column` 记录 [alembic/versions/6347ede6dac1_add_pii_processed_to_catalog_columns.py:28-36](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/alembic/versions/6347ede6dac1_add_pii_processed_to_catalog_columns.py#L28-L36)。

源码出处： [auto_ontology/dal/tags.py:7-121](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L7-L121), [auto_ontology/server/tags/router.py:150-161](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L150-L161), [alembic/versions/6347ede6dac1_add_pii_processed_to_catalog_columns.py:25-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/alembic/versions/6347ede6dac1_add_pii_processed_to_catalog_columns.py#L25-L37)

---

## 2. 基于规则的混合 PII 检测引擎

PII 检测模块 (`auto_ontology/pii_detection/`) 在回退到 LLM 语义评估 [auto_ontology/pii_detection/rules.py:5](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/rules.py#L5) 之前执行高可信度、仅元数据检查。

### 标准化和模式匹配
通过 `normalize()` [auto_ontology/pii_detection/rules.py:13-19](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/rules.py#L13-L19) 清理标识符以去除非字母数字字符。规则分为：
* **`DIRECT_PII_PATTERNS`**：明确的个人数据字段，例如社会安全号码、电子邮件地址、信用卡和电话号码 [auto_ontology/pii_detection/rules.py:77-136](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/rules.py#L77-L136)。
* **`CONDITIONAL_PII_PATTERNS`**：姓名、地址、年龄和通用 ID 等字段需要针对人员表进行上下文验证 (`PERSON_TABLE_PATTERN`) [auto_ontology/pii_detection/rules.py:138-180](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/rules.py#L138-L180)。

### 图：检测管道（自然语言空间到代码实体空间）
```mermaid
graph TD
  ColumnInputNode["ColumnInput (auto_ontology/pii_detection/models.py)"] --> NormalizeFunc["标准化（）（auto_ontology/pii_detection/rules.py）"]
  NormalizeFunc --> EvalRules["evaluate_rules() (auto_ontology/pii_detection/rules.py)"]
  EvalRules --> MatchDecision{"直接匹配还是条件匹配？"}
  MatchDecision -- "Yes" --> RuleDecision["PiiDecision（来源='规则'）"]
  MatchDecision -- "No" --> LLMClassifier["LlmPiiClassifier (auto_ontology/pii_detection/detector.py)"]
  LLMClassifier --> LLMDecision["PiiDecision（来源='llm'）"]
```
源码出处： [auto_ontology/pii_detection/rules.py:13-214](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/rules.py#L13-L214), `auto_ontology/pii_detection/detector.py`

源码出处： [auto_ontology/pii_detection/rules.py:1-214](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/rules.py#L1-L214), `auto_ontology/pii_detection/detector.py`

---

## 3. 目录摄取集成和批量处理管道

在元数据摄取期间 (`auto_ontology/ingestion_service/ingest.py`)，通过`detect_and_tag_pii()` [auto_ontology/ingestion_service/ingest.py:112-113](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L112-L113)；[auto_ontology/pii_detection/service.py:140-145](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/service.py#L140-L145) 评估表格列的 PII 分类。

### 批量执行
为了保护事务大小并处理大型模式而不达到查询绑定限制：
* 列以由`PII_COLUMN_BATCH`（与`IN_QUERY_BATCH`对齐）[auto_ontology/pii_detection/service.py:37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/service.py#L37)定义的块进行处理。
* 成功扫描的列通过 `mark_columns_pii_processed()` [auto_ontology/dal/pii.py:24-50](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L24-L50) 进行标记。
* 如果候选分类分数超过`AUTO_TAG_THRESHOLD`（0.9），则附加共享的`PII`标签[auto_ontology/pii_detection/service.py:33，106-126]。

源码出处： [auto_ontology/ingestion_service/ingest.py:68-80](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L68-L80), [auto_ontology/pii_detection/service.py:33-138](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/service.py#L33-L138), [auto_ontology/dal/pii.py:24-50](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L24-L50)

---

## 4. PII 标签传播到语义属性

一旦目录列被标记为 PII，标签就会通过 `tag_attributes_of_tagged_columns()` [auto_ontology/dal/pii.py:130-157](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L130-L157) 传播到相关语义属性。

### 传播途径
1. **列属性 (`_column_attributes_of_tagged_columns`)**：通过 `tag_target` 和 `column__has_attribute` 连接以查找链接到术语层 [auto_ontology/dal/pii.py:53-89](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L53-L89) 的 `ColumnAttribute` 记录。外键列 (`column__semantic_fk`) 不会传播 PII 以避免标记引用的目标列。
2. **SQL 属性 (`_sql_attributes_of_tagged_columns`)**：通过 `sql_query__column` 和 `sql_attribute__sql` 映射 [auto_ontology/dal/pii.py:92-127](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L92-L127) 访问属性。

### 图：属性传播管道（自然语言空间到代码实体空间）
```mermaid
graph TD
  TagTargetTable["tag_target (auto_ontology/dal/schema.py)"] --> ColAttrFunc["_column_attributes_of_tagged_columns() (auto_ontology/dal/pii.py)"]
  TagTargetTable --> SqlAttrFunc["_sql_attributes_of_tagged_columns() (auto_ontology/dal/pii.py)"]
  ColAttrFunc --> PropagateFunc["tag_attributes_of_tagged_columns() (auto_ontology/dal/pii.py)"]
  SqlAttrFunc --> PropagateFunc
  PropagateFunc --> InsertTarget["s.tag_target 数据库插入"]
```
源码出处： [auto_ontology/dal/pii.py:53-157](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L53-L157)

源码出处： [auto_ontology/dal/pii.py:53-157](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L53-L157)

---

## 5. API 路由、防护措施与级联分离

标签管理的 API 交互通过 FastAPI 路由器 (`auto_ontology/server/tags/router.py`) 公开。

| 端点 | 方法 | 描述 | 保护/行为 |
| :--- | :--- | :--- | :--- |
| `/tags` | `GET` | 列出带有搜索过滤器和分页的标签 | 返回分页词汇记录 [auto_ontology/server/tags/router.py:51-76](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L51-L76)。 |
| `/tags` | `POST` | 创建一个新的自定义标签 | 拒绝空或重复的名称 [auto_ontology/server/tags/router.py:164-180](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L164-L180)。 |
| `/tags/{tag_id}` | `DELETE` | 删除标签 | 如果 `is_protected_tag()` 为 true [auto_ontology/server/tags/router.py:150-161](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L150-L161)，则返回 `403 Forbidden`。 |
| `/tags/{tag_id}/targets` | `GET` | 列出所有 5 种类型的标记对象 | 联合术语、表、列和属性目标 [auto_ontology/server/tags/router.py:98-129](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L98-L129)。 |
| `/tags/{tag_id}/targets/{type}/{id}` | `DELETE` | 从对象上分离标签 | 如果将 `PII` 从列 (`untag_attributes_of_column`) [auto_ontology/server/tags/router.py:95-114](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L95-L114) 分离，则级联属性取消标记。 |

源码出处： [auto_ontology/server/tags/router.py:9-161](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L9-L161)
