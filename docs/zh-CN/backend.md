# 2 后端平台（auto_ontology）

[目录](../../README.md) · [上一章：仓库布局与贡献流程](./contributing.md) · [下一章：FastAPI 服务与路由](./fastapi.md)

> 英文原文：[Backend Platform (auto_ontology)](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 2 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [auto_ontology/dal/schema.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py)
- [auto_ontology/server/owners.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/owners.py)
- [auto_ontology/server/responses.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/responses.py)
- [auto_ontology/server/users/__init__.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/__init__.py)
- [docs/openapi/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/auto-ontology-api.json)
- [docs/openapi/backend.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json)
- [mcp/auto_ontology_mcp/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/auto_ontology_mcp/auto-ontology-api.json)

</details>

`auto_ontology`后端是一个基于Python的平台，构建于FastAPI、SQLAlchemy和LangGraph之上。它提供企业数据编目、数据库连接管理、自动 PII 检测、语义层编译和有状态的文本转 SQL 检索流程。

此页面是后端服务、路由层、数据库访问机制、摄取工作人员和检索框架的高级概述。详细的技术故障保留在各自的子页面中。

### 系统架构概述

```mermaid
graph TD
    Client["Next.js 前端/MCP 服务器"] -->|HTTP / SSE API 请求| FastAPI["FastAPI 服务器auto_ontology/server"]
    FastAPI -->|DAL 会话和交易| DAL["数据访问层auto_ontology/dal"]
    FastAPI -->|LangGraph 代理管道| Agents["检索流程auto_ontology/agent"]
    Ingestion["摄取服务auto_ontology/ingestion_service"] -->|元数据提取| Connectors["连接器注册表auto_ontology/connectors"]
    Ingestion -->|PII 分类器和标签| PII["PII 服务 auto_ontology/pii_detection"]
    Ingestion -->|嵌入| VDB["pgvector 矢量存储 auto_ontology/vdb"]
    DAL -->|PostgreSQL 架构| PG["PostgreSQL 数据库auto_ontology/dal/schema.py"]
    Agents -->|探测与验证| PG

    subgraph "代码实体空间"
        FastAPI
        DAL
        Agents
        Ingestion
        Connectors
        PII
        VDB
    end

    subgraph "存储空间"
        PG
    end
```
源码出处： [auto_ontology/dal/tags.py:44-74](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L44-L74), [auto_ontology/dal/schema.py:5-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L5-L37), [auto_ontology/pii_detection/service.py:1-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/service.py#L1-L33)

---

## 2.1. FastAPI 服务器和路由器

FastAPI 应用程序充当前端和外部客户端的主要 HTTP 和服务器发送事件 (SSE) 入口点。路由器被组织成模块化组件，处理聊天完成、数据源、目录术语、标签、规则、全局搜索、区域、探索图、模型交换和自定义分析。

这一层处理的关键方面包括：
- **Request/Response 模型**：定义有效负载的类型化 Pydantic 模式，例如 `ChatRequest` 和 `ColumnAttribute` [docs/openapi/backend.json:36-113](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json#L36-L113)。
- **分页和过滤**：offset/limit查询和分面过滤的标准化参数。
- **身份和标头**：通过 `resolve_internal_user` [auto_ontology/server/owners.py:101-103](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/owners.py#L101-L103) 进行访问控制和多租户审核的上下文请求传播。

详情请参见[FastAPI 服务与路由](./fastapi.md)。

源码出处： [docs/openapi/backend.json:36-113](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json#L36-L113), [auto_ontology/server/owners.py:101-103](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/owners.py#L101-L103)

---

## 2.2.数据访问层（DAL） 和架构

数据访问层使用 SQLAlchemy 核心和 ORM 模式管理PostgreSQL的关系持久性和事务边界。

核心架构元素包括：
- **会话和事务管理**：上下文管理器处理 DAL 模块 [auto_ontology/dal/schema.py:73-94](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L73-L94) 中定义的 read/write 会话和事务。
- **DAL 模块和公共表面**：通过定义的公共表面 (`dal_surface.json`) 公开的模块化查询功能，跨属性、连接、自定义分析、数据源和探索 [auto_ontology/dal/schema.py:5-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L5-L37) 分离关注点。
- **目录存储架构和 Alembic**：使用规范化命名约定 (`NAMING_CONVENTION`) [auto_ontology/dal/schema.py:76-93](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L76-L93) 索引数据库、架构、表、目录列、标记目标和约束的关系表。

详情请参见[数据访问层（DAL）与模式](./data-access.md)。

源码出处： [auto_ontology/dal/schema.py:5-103](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L5-L103)

---

## 2.3.目录摄取和连接器

摄取服务从外部数据平台提取结构元数据、索引表格模式、填充向量存储并触发下游语义编译。

主要功能包括：
- **数据库连接器注册表**：支持PostgreSQL、Snowflake、Databricks、DuckDB、Trino/Kyuubi 等的统一连接器抽象。
- **增量摄取和连接重用**：共享连接上下文管理器优化长时间运行的元数据检查通道。
- **嵌入同步**：实时批量嵌入块增量写入`pgvector`。

详情请参见[目录摄取与连接器](./ingestion.md)。

源码出处： [auto_ontology/dal/schema.py:5-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L5-L37)

---

## 2.4.语义层编译

语义编译子系统将原始表格模式转换为业务一致的企业模型。它通过确定性传递和启发式管道运行来建立：
- **业务术语和属性**：将物理列和计算的 SQL 表达式映射到业务概念（`ColumnAttribute`、`SqlAttribute`）。
- **语义外键和桥接表**：识别不同目录模式之间的隐式关系和多对多连接路径。
- **嵌入生成**：向量化术语和表上下文以进行语义发现和检索基础。

详情请参见[语义层编译](./semantic-compilation.md)。

源码出处： [auto_ontology/dal/schema.py:5-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L5-L37)

---

## 2.5.文本转 SQL 检索流程

检索流程使用 LangGraph 来编排多步骤代理推理，将自然语言问题转换为可执行的、经过验证的 SQL 查询。

### 检索流程代理流程

```mermaid
graph TD
    Question["用户问题ChatRequest"] --> Intent["question_intent 节点"]
    Intent --> Retrieval["候选人检索和准备"]
    Retrieval --> Refinement["证据细化节点"]
    Refinement --> Compile["sql_from_semantic 节点"]
    Compile --> Reconstruction["sql_reconstruction 节点"]
    Reconstruction --> Probing["数据库探测和验证"]
    Probing --> Output["格式化 SQL/结果气泡"]

    subgraph "LangGraph 管道"
        Intent
        Retrieval
        Refinement
        Compile
        Reconstruction
        Probing
    end

    subgraph "代码实体空间"
        Question
        Output
    end
```
源码出处： [docs/openapi/backend.json:36-98](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json#L36-L98)

该管道包括三个主要功能领域：
- **代理和图节点**：处理意图解析、候选准备、证据细化、SQL 构造、值验证、解析验证和实时数据库探测[智能体与图节点](./agents-and-nodes.md)的专用节点。
- **交互式澄清和实体解析**：自动歧义处理、基础、完整性检查和后续查询合并[交互式澄清与实体解析](./entity-resolution.md)。
- **可视化、KumoRFM 和分析**：结果格式化、图表生成、预测 KumoRFM 分析和自定义 SQL 分析 [可视化、KumoRFM 与分析](./visualization-and-analyses.md)。

详情请参见[文本转 SQL 检索流程](./text-to-sql.md)。

源码出处： [docs/openapi/backend.json:36-98](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json#L36-L98)

---

## 2.6。 PII 检测和标记规则

该平台结合了自动 PII 分类和策略驱动的标记机制，以保护整个目录中的敏感数据资产。

关键模块包括：
- **PII 检测器服务**：分类管道将基于规则的启发式方法和基于 LLM 的分类器与置信阈值相结合。
- **属性传播**：系统管理的标签从基本目录列自动传播到依赖列属性和 SQL 属性。
- **标签 CRUD 和规则重放**：不区分大小写的标签词汇管理、受保护的系统标签和批量规则评估。

详情请参见[个人身份信息（PII）检测与标记规则](./pii.md)。

源码出处： [auto_ontology/dal/schema.py:5-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L5-L37)
