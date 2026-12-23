# 2.3 目录摄取与连接器

[目录](../../README.md) · [上一章：数据访问层（DAL）与模式](./data-access.md) · [下一章：语义层编译](./semantic-compilation.md)

> 英文原文：[Catalog Ingestion and Connectors](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 2.3 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.github/workflows/release-helm.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-helm.yml)
- [auto_ontology/catalog/extract.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/catalog/extract.py)
- [auto_ontology/catalog/table_filter.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/catalog/table_filter.py)
- [auto_ontology/catalog/tests/test_incremental_ingest.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/catalog/tests/test_incremental_ingest.py)
- [auto_ontology/catalog/tests/test_table_filter.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/catalog/tests/test_table_filter.py)
- [auto_ontology/connectors/registry.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/registry.py)
- [auto_ontology/connectors/tests/test_registry_connection_strings.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/tests/test_registry_connection_strings.py)
- [auto_ontology/ingestion_service/connections.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/connections.py)
- [auto_ontology/ingestion_service/data_scheduler.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/data_scheduler.py)
- [auto_ontology/ingestion_service/ingest.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py)
- [auto_ontology/ingestion_service/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/router.py)
- [auto_ontology/ingestion_service/rules.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/rules.py)
- [auto_ontology/ingestion_service/scheduler.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/scheduler.py)
- [auto_ontology/ingestion_service/semantic_scheduler.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/semantic_scheduler.py)
- [auto_ontology/ingestion_service/tests/test_completion_logs.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/tests/test_completion_logs.py)
- `auto_ontology/ingestion_service/tests/test_ingest_reset.py`
- [auto_ontology/server/tests/test_identity.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tests/test_identity.py)

</details>

## 目的和范围
本节详细介绍了`auto_ontology`后端平台中的目录摄取架构和数据库连接器注册表。它涵盖多方言数据库连接、元数据提取管道、增量摄取到`pgvector`、table/schema正则表达式过滤、后台间隔调度程序和自动 PII 检测工作流程。

---

## 1. 数据库连接器注册表和方言映射

数据库连接器注册表根据连接字符串方案 [auto_ontology/connectors/registry.py:44-56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/registry.py#L44-L56)动态解析和实例化 SQL 数据库适配器。每个注册的连接器都会公开一个与 `sqlglot` 兼容的 `dialect` 属性，以解析、转换和验证表达式，而无需中间转换层 [auto_ontology/connectors/registry.py:31-36](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/registry.py#L31-L36)。

```mermaid
graph TD
    subgraph "自然语言空间"
        N1["PostgreSQL 连接"]
        N2["雪花连接"]
        N3["数据块连接"]
    end

    subgraph "代码实体空间：auto_ontology/connectors/registry.py"
        C1["PostgresDatabase"]
        C2["SnowflakeDatabase"]
        C3["DatabricksDatabase"]
        REG["CONNECTOR_REGISTRY"]
        FUNC["create_connector()"]
    end

    N1 -->|方案：postgresql| REG
    N2 -->|方案：雪花| REG
    N3 -->|方案：databricks| REG
    REG --> C1
    REG --> C2
    REG --> C3
    FUNC --> REG

    style REG fill:#fff,stroke:#333,stroke-width:2px
    style FUNC fill:#fff,stroke:#333,stroke-width:2px
```
*图 1：通过 `CONNECTOR_REGISTRY`.*

将连接字符串规范桥接到具体数据库适配器类

连接字符串通过 `parse_connection_strings()` [auto_ontology/connectors/registry.py:61-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/registry.py#L61-L67) 解析，支持逗号和换行符分隔输入 [auto_ontology/connectors/tests/test_registry_connection_strings.py:8-20](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/tests/test_registry_connection_strings.py#L8-L20)。为了操作安全，在日志 [auto_ontology/connectors/registry.py:70-87](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/registry.py#L70-L87) 中发出之前，通过 `_redact()` 清除凭证和敏感属性（例如 `truststore_data`）。

源码出处： [auto_ontology/connectors/registry.py:31-174](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/registry.py#L31-L174), [auto_ontology/connectors/tests/test_registry_connection_strings.py:1-20](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/tests/test_registry_connection_strings.py#L1-L20)

---

## 2. 元数据提取和摄取管道

核心摄取编排器`run_ingest()`为给定的`SQLDatabase`连接器 [auto_ontology/ingestion_service/ingest.py:97-114](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L97-L114)执行元数据提取、向量嵌入和持久化。

```mermaid
graph TD
    subgraph "执行理念"
        E1["连接初始化"]
        E2["目录内省"]
        E3["嵌入生成"]
        E4["矢量数据库存储"]
    end

    subgraph "代码实体空间：auto_ontology/ingestion_service/ingest.py"
        F1["_shared_connection()"]
        F2["ingest_catalog()"]
        F3["CatalogEmbeddingRowsOp"]
        F4["batch_embed_chunks()"]
        F5["get_data_vdb()"]
    end

    E1 --> F1
    E2 --> F2
    E3 --> F3
    E3 --> F4
    E4 --> F5

    F1 --> F2
    F2 --> F3
    F3 --> F4
    F4 --> F5

    style F1 fill:#fff,stroke:#333,stroke-width:2px
    style F2 fill:#fff,stroke:#333,stroke-width:2px
    style F4 fill:#fff,stroke:#333,stroke-width:2px
    style F5 fill:#fff,stroke:#333,stroke-width:2px
```
*图 2：将摄取里程碑映射到 `ingest.py`.*

中的代码实体的执行流程

为了针对 Databricks 等高延迟引擎优化性能，实现 `reuse_connection()` 上下文管理器的连接器在自省调用 [auto_ontology/ingestion_service/ingest.py:38-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L38-L54) 之间维护单个会话。

嵌入是通过`batch_embed_chunks()`生成的，并仅在处理第一个非空块 [auto_ontology/ingestion_service/ingest.py:141-154](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L141-L154)时通过`get_data_vdb(reset=True)`增量写入`pgvector`。这种惰性重置可确保嵌入失败（e.g.、错误的 API 密钥或下游超时）不会清除先前成功运行中的现有向量记录 [auto_ontology/ingestion_service/ingest.py:147-154](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L147-L154)，已通过测试套件`auto_ontology/ingestion_service/tests/test_ingest_reset.py:88-120` 进行验证。

源码出处： [auto_ontology/ingestion_service/ingest.py:37-171](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L37-L171), `auto_ontology/ingestion_service/tests/test_ingest_reset.py:1-120`

---

## 3. 表和模式过滤

摄取的范围可以通过显式模式允许列表和正则表达式表过滤器 [auto_ontology/connectors/registry.py:89-118](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/registry.py#L89-L118)来确定。
* **架构白名单**：由 `_schema_filter()` 处理，用于支持本机命名空间修剪的引擎（Databricks、Snowflake、Kyuubi、Trino）[auto_ontology/connectors/registry.py:89-100](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/registry.py#L89-L100)。
* **表过滤器**：通过通过`from_connection()`[auto_ontology/catalog/table_filter.py:109-120](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/catalog/table_filter.py#L109-L120)构造的`TableFilter`实例进行集中管理，允许在数据帧提取 [auto_ontology/catalog/table_filter.py:89-98](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/catalog/table_filter.py#L89-L98)期间对表和视图名称进行细粒度include/exclude模式匹配。

源码出处： [auto_ontology/connectors/registry.py:89-118](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/connectors/registry.py#L89-L118), [auto_ontology/catalog/table_filter.py:78-141](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/catalog/table_filter.py#L78-L141)

---

## 4. 后台调度程序和并发协调

目录数据和语义层通过继承于`IntervalScheduler`：`DataScheduler`和`SemanticScheduler`[auto_ontology/ingestion_service/semantic_scheduler.py:79-82](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/semantic_scheduler.py#L79-L82)的后台间隔调度程序进行同步。

```mermaid
graph TD
    A["SemanticScheduler._run_once"] --> B["is_semantic_compilation_enabled"]
    B --> C["_depends_on.first_pass_done"]
    C --> D["run_semantic_compilation"]
    D --> E["SemanticScheduler._reapply_rules"]
    E --> F["replay_rules_in_thread"]

    style A fill:#fff,stroke:#333,stroke-width:2px
    style D fill:#fff,stroke:#333,stroke-width:2px
    style F fill:#fff,stroke:#333,stroke-width:2px
```
*图3：语义调度器执行流程和规则重新应用协调。*

### 启动协调和节奏
* **启动依赖**：`SemanticScheduler`接受指向`DataScheduler`[auto_ontology/ingestion_service/semantic_scheduler.py:84-94](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/semantic_scheduler.py#L84-L94)的`depends_on`参数。启动时，语义编译器等待初始元数据摄取过程完成，从而防止语义编译尝试针对空目录 [auto_ontology/ingestion_service/semantic_scheduler.py:25-32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/semantic_scheduler.py#L25-L32)运行的竞争条件。
* **节奏**：以 24 小时间隔执行一次，从上一次运行 [auto_ontology/ingestion_service/semantic_scheduler.py:58-60](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/semantic_scheduler.py#L58-L60) 的*完成*开始测量。手动 API 触发器会重置此计时器 [auto_ontology/ingestion_service/semantic_scheduler.py:5-10](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/semantic_scheduler.py#L5-L10)。
* **实时配置检查**：两个调度程序都会在每次传递时重新评估功能标志（e.g.、`is_semantic_compilation_enabled()`），以立即尊重管理切换，而无需重新启动容器 [auto_ontology/ingestion_service/semantic_scheduler.py:11-15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/semantic_scheduler.py#L11-L15)。规则重放通过`replay_rules_in_thread()`[auto_ontology/ingestion_service/rules.py:51-58](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/rules.py#L51-L58)异步执行。

源码出处： [auto_ontology/ingestion_service/semantic_scheduler.py:35-146](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/semantic_scheduler.py#L35-L146), [auto_ontology/ingestion_service/data_scheduler.py:39-103](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/data_scheduler.py#L39-L103), [auto_ontology/ingestion_service/rules.py:33-58](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/rules.py#L33-L58)

---

## 5. 自动 PII 检测和标记

在目录表和列持久性之后，`_run_pii_detection()` 根据个人身份信息 (PII) 规则和模型 [auto_ontology/ingestion_service/ingest.py:83-95](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L83-L95) 对列元数据进行分类。

* **分类和标记**：通过列数据框 [auto_ontology/ingestion_service/ingest.py:87](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L87)上的`detect_and_tag_pii()`执行。
* **错误遏制**：封装在 try/except 块中，以便 PII 检测失败不会中止整个目录摄取 [auto_ontology/ingestion_service/ingest.py:86-93](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L86-L93)。
* **属性传播**：`run_pii_propagation()` 将 PII 标签从基本目录列复制到派生属性 [auto_ontology/ingestion_service/ingest.py:94](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L94)。

源码出处： [auto_ontology/ingestion_service/ingest.py:31-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py#L31-L33), `[auto_ontology/ingestion_service/ingest.py:83-95`
