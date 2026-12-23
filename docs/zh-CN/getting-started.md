# 1.1 快速入门与本地开发

[目录](../../README.md) · [上一章：项目概览](./overview.md) · [下一章：仓库布局与贡献流程](./contributing.md)

> 英文原文：[Getting Started and Local Development](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 1.1 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.env.example](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example)
- [.gitignore](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.gitignore)
- [.vscode/launch.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json)
- [README.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md)
- [dev_tools/generate_permission_resource.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/generate_permission_resource.py)
- [dev_tools/local_ingest.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/local_ingest.py)
- [dev_tools/setup_env.sh](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/setup_env.sh)
- [dev_tools/tests/test_licensing.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/tests/test_licensing.py)
- [dev_tools/tests/test_packaging.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/tests/test_packaging.py)
- [docker-compose.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml)

</details>

## 目的和范围
本文档涵盖了运行和开发 Auto Ontology 平台所需的技术设置、本地执行、容器编排、环境配置模型和 IDE 调试集成。它详细介绍了PostgreSQL矢量持久性、Docker Compose 拓扑、模型端点三元组、开发人员实用程序 (`dev_tools`) 和 VS Code 启动配置。

源码出处： [README.md:1-139](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L1-L139), [.env.example:1-148](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L1-L148)

---

## 1. 容器拓扑和 Docker Compose 架构

Auto Ontology 堆栈通过 Docker Compose 进行编排，为关系和向量持久性、后端 REST 服务、后台工作人员、迁移作业和 Next.js 前端应用程序 [docker-compose.yml:5-174](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L5-L174) 定义独立容器。

持久性由 PostgreSQL 17 管理，并启用 `pgvector` 扩展 [docker-compose.yml:6-7](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L6-L7)。架构管理分为两个专用初始化作业：`auto-ontology-migrate`，用于`public`架构 [docker-compose.yml:108-123](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L108-L123)上的后端Alembic迁移，以及`frontend-migrate`，用于Prisma架构同步 [docker-compose.yml:130-149](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L130-L149)。

### 标题：集装箱和港口拓扑

```mermaid
graph TD
    subgraph "NaturalLanguageSpace：客户端接口"
      UserBrowser["用户浏览器"] -->|HTTP:3000| FrontendContainer["auto-ontology-frontend"]
    end

    subgraph "CodeEntitySpace：容器架构"
      FrontendContainer -->|API代理：3001| BackendServer["auto_ontology.server"]
      BackendServer -->|SQL/TCP:5432| PostgresDB["postgres (pgvector/pg17)"]
      BackendServer -->|HTTP:3002| IngestionService["auto_ontology.ingestion_service"]

      MigrateJob["auto-ontology-migrate"] -->|Alembic升级头| PostgresDB
      FrontendMigrateJob["frontend-migrate"] -->|Prisma 数据库推送| PostgresDB
      PgAdmin["pgadmin"] -->|HTTP:5050| PostgresDB
    end
```
源码出处： [docker-compose.yml:5-177](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L5-L177)

---

## 2. 环境配置和模型端点三元组

运行时参数、数据库端点和 LLM 提供程序绑定通过从 `.env` [.env.example:1-148](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L1-L148) 加载的环境变量进行配置。

### 模型端点三元组
推理、嵌入和重新排名功能使用包含 `<PREFIX>_ENDPOINT`、`<PREFIX>_API_KEY` 和 `<PREFIX>_MODEL` [README.md:69-87](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L69-L87) 的 **三元组** 模式来构建。未配置的三元组字段继承来自 `DEFAULT_MODELS` 命名空间 [README.md:76-86](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L76-L86) 的值。

*   `DEFAULT_MODELS_*`：所有推理角色 [README.md:76](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L76)的基线回退。
*   `REASONING_*`：用于聊天和文本转 SQL 生成的主要推理模型 [README.md:77](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L77)。
*   `NON_REASONING_*`：用于实体提取的轻量级模型 [README.md:78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L78)。
*   `EMBED_*`：摄取和检索流程 [README.md:79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L79)所需的文本嵌入模型。
*   `RERANK_*`：检索重排序运算符 [README.md:80](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L80)使用的交叉编码器模型。

### 功能标志和探测控制
环境模式还控制解析器规则、交互式澄清工作流程和主动数据库探测 [.env.example:88-147](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L88-L147)。关键标志包括：
*   `INTERACTIVE`：启用澄清和实体解析管道的主开关 [.env.example:88-93](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L88-L93)。
*   `ASK_OUTPUT_TYPE`：控制模式提示是否评估问题是否需要标量或表格响应 [.env.example:95-103](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L95-L103)。
*   `DB_PROBE_PROACTIVE`、`DB_PROBE_JSONB_PATH_CHECK`、`DB_PROBE_JOIN_PATH_CHECK`：实时数据库验证检查，对源数据库执行预执行探测，以防止幻觉过滤器或无效连接 [.env.example:118-137](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L118-L137)。

源码出处： [README.md:55-87](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L55-L87), [.env.example:1-148](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L1-L148)

---

## 3. 脚本化环境设置 (`setup_env.sh`)

`dev_tools/setup_env.sh` 实用程序协调选择性容器启动，以支持各种主机开发工作流程 [dev_tools/setup_env.sh:1-81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/setup_env.sh#L1-L81)。

### 执行模式
*   **默认堆栈**：启动基础设施（`postgres`、`pgadmin`、`ingestion-service`）、后端（`auto-ontology`）和前端（`auto-ontology-frontend`）容器 [dev_tools/setup_env.sh:70-81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/setup_env.sh#L70-L81)。
*   `--dev`模式：仅启动持久性和摄取基础设施，允许开发人员通过主机 [dev_tools/setup_env.sh:27-42](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/setup_env.sh#L27-L42)上的`uv`本地执行`auto_ontology.server`。
*   `--ds` 模式：启动基础架构和前端容器，同时在主机 [dev_tools/setup_env.sh:44-68](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/setup_env.sh#L44-L68) 上本地运行 FastAPI 后端。

源码出处： [dev_tools/setup_env.sh:1-81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/setup_env.sh#L1-L81)

---

## 4. 开发者工具和本地摄取管道

`dev_tools.local_ingest` 等开发人员实用程序可自动执行模式提取、密集向量嵌入生成和批量向量存储持久化 [dev_tools/local_ingest.py:1-72](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/local_ingest.py#L1-L72)。

### 本地摄取数据流 (`local_ingest.py`)
该管道连接到`CONNECTION_STRINGS`中定义的外部源数据库，通过`ingest_catalog`提取数据库模式，计算向量表示，并将记录写入`PostgresVDB`[dev_tools/local_ingest.py:32-52](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/local_ingest.py#L32-L52)。

### 标题：本地摄取数据流

```mermaid
graph TD
    subgraph "NaturalLanguageSpace：关系来源"
      SourceDB["外部数据库 (CONNECTION_STRINGS)"] -->|元数据和模式| Connector["auto_ontology.connectors.registry.create_connector"]
    end

    subgraph "CodeEntitySpace：摄取管道"
      Connector -->|数据库连接器| IngestCatalog["auto_ontology.catalog.ingest_catalog"]
      IngestCatalog -->|模式字典| EmbedRows["auto_ontology.utils.embedding_rows.CatalogEmbeddingRowsOp"]
      EmbedRows -->|嵌入记录| BatchEmbed["auto_ontology.utils.embedding.batch_embed"]
      BatchEmbed -->|熊猫DataFrame| IngestOp["nemo_retriever.operators.vdb.IngestVdbOperator"]
      IngestOp -->|向量嵌入| VectorStore["auto_ontology.vdb.PostgresVDB"]
    end
```
源码出处： [dev_tools/local_ingest.py:1-72](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/local_ingest.py#L1-L72)

---

## 5. IDE 集成：VS Code 启动配置

`.vscode/launch.json` 中预配置的调试配置文件支持使用 `debugpy` [.vscode/launch.json:1-41](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json#L1-L41) 逐步执行 Python 组件。

### 配置的启动目标
*   **调试本地摄取**：使用从 `.env` [.vscode/launch.json:7-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json#L7-L17) 加载的环境变量执行 `dev_tools.local_ingest`。
*   **调试摄取服务**：启动后台摄取工作模块`auto_ontology.ingestion_service`[.vscode/launch.json:18-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json#L18-L28)。
*   **调试自动本体服务器**：运行FastAPI服务器入口点`auto_ontology.server`，并禁用热重载以进行断点检查 [.vscode/launch.json:29-40](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json#L29-L40)。

源码出处： [.vscode/launch.json:1-41](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json#L1-L41)
