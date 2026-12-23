# 1 项目概览

[目录](../../README.md) · [下一章：快速入门与本地开发](./getting-started.md)

> 英文原文：[Overview](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 1 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.env.example](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example)
- [.gitignore](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.gitignore)
- [.vscode/launch.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json)
- [README.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md)
- [auto_ontology/dal/schema.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py)
- [auto_ontology/server/owners.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/owners.py)
- [docker-compose.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml)
- [docs/openapi/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/auto-ontology-api.json)
- [docs/openapi/backend.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json)
- [mcp/auto_ontology_mcp/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/auto_ontology_mcp/auto-ontology-api.json)

</details>

Auto Ontology 是一个开源语义层和上下文平台，它将企业关系数据与自然语言转 SQL 智能体工作流 [README.md:9](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L9) 连接起来。它在企业元数据上构建和维护可信语义目录，实现准确的文本转 SQL 转换、跨孤立数据系统的冲突协调，以及通过 API、CLI 和模型上下文协议 (MCP) 服务器 [README.md:9](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L9) 将上下文暴露给任何智能体运行框架。

源码出处： [README.md:9](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L9)

## 总体架构与核心组件

Auto Ontology 堆栈围绕现代多语言架构构建，其中包括 Next.js Web 应用程序 (`frontend/`)、FastAPI 后端服务 (`auto_ontology.server`)、异步摄取工作进程 (`auto_ontology.ingestion_service`)、由 `pgvector` (`auto_ontology.dal.schema`) 支持的 Postgres 数据库，和 MCP 服务器（`auto_ontology_mcp`）[README.md:47-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L47-L54)；[docker-compose.yml:6-174](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L6-L174)。

```mermaid
graph TD
    User["用户查询空间\n（自然语言）"] -->|"HTTP / SSE\nChatRequest"| Frontend["Next.js 前端\n(frontend/)"]
    Frontend -->|"API代理路由"| Backend["FastAPI 服务器\n(auto_ontology.server)"]
    Backend -->|"LangGraph 管道\n(auto_ontology.retrieval)"| NL2SQL["自然语言转 SQL 引擎\n(auto_ontology.retrieval)"]
    Backend -->|"SQLAlchemy 会话\n(auto_ontology.dal)"| DB[("PostgreSQL + pgvector\n(postgres)")]
    IngestWorker["摄取服务\n(auto_ontology.ingestion_service)"] -->|"元数据和嵌入\n(auto_ontology.ingestion_service)"| DB
    MCP["MCP 服务器\n(auto_ontology_mcp)"] -->|"工具调用\n(auto_ontology_mcp)"| Backend

    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*图 1：将用户自然语言查询桥接到后端执行模块（`auto_ontology.server`、`auto_ontology.retrieval`）和数据库存储（`auto_ontology.dal.schema`）的总体架构。*

源码出处： [README.md:47-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L47-L54), [docker-compose.yml:6-174](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L6-L174), [auto_ontology/dal/schema.py:5-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L5-L37)

系统组件及其运行时职责总结如下：

| 组件 | 技术栈 | 主要角色 | 默认端口 |
| :--- | :--- | :--- | :--- |
| **前端** | Next.js 16、React 19、TypeScript、Tailwind CSS 4、Better Auth、Prisma [README.md:49](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L49) | 用于聊天、目录可视化、分析仪表板和身份验证网关的 Web UI [README.md:49](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L49) | `3000` [README.md:49](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L49) |
| **后端** | FastAPI (Python 3.12+)、NeMo-Retriever、LangChain [README.md:50](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L50) | REST API (`auto_ontology.server`)、聊天会话处理、语义编译和 自然语言转 SQL 检索引擎 [README.md:50](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L50) | `3001` [docker-compose.yml:46-47](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L46-L47) |
| **摄取工作进程** | FastAPI（Python 3.12+），NeMo-Retriever [README.md:51](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L51) | 用于分析表格数据、提取模式元数据和生成嵌入的后台和调度服务 (`auto_ontology.ingestion_service`) [README.md:51](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L51)；[.env.example:64-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L64-L66) | `3002` [docker-compose.yml:75-76](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L75-L76) |
| **数据库** | PostgreSQL 17 与 `pgvector` [README.md:52](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L52)；[docker-compose.yml:6-7](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L6-L7) | 应用程序元数据、目录结构 (`auto_ontology.dal.schema`)、语义本体和向量索引的关系存储 [README.md:52](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L52) | `5432` [docker-compose.yml:10-11](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L10-L11) |
| **MCP 服务器** | Python FastMCP[README.md:16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L16) | 协议服务器 (`auto_ontology_mcp`) 向外部智能体框架公开企业语义上下文和工具调用 | `3003` [.env.example:60-62](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L60-L62) |

源码出处： [README.md:47-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L47-L54), [docker-compose.yml:6-174](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L6-L174), [.env.example:60-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L60-L66), [auto_ontology/dal/schema.py:5-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L5-L37)

```mermaid
graph LR
    subgraph "容器拓扑"
        PG["postgres:5432\n(pgvector/pgvector:pg17)"]
        BE["auto-ontology:3001\n(auto_ontology.server)"]
        ING["auto-ontology-ingestion:3002\n(auto_ontology.ingestion_service)"]
        FE["auto-ontology-frontend:3000\n(frontend)"]
    end

    FE -->|"HTTP REST / 代理"| BE
    BE -->|"SQLAlchemy 会话"| PG
    ING -->|"嵌入批量写入"| PG
    BE -->|"触发器摄取 HTTP"| ING

    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*图 2：跨 Docker Compose 服务的容器交互拓扑 (`docker-compose.yml`)。*

源码出处： [docker-compose.yml:6-174](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L6-L174)

```mermaid
graph TD
    NL["自然语言查询\n(ChatRequest)"] -->|"POST /api/chat"| Route["FastAPI 服务器路由\n(auto_ontology.server)"]
    Route -->|"调用图"| Agent["LangGraph 检索流程\n(auto_ontology.retrieval)"]
    Agent -->|"VDB相似性搜索"| VDB[("pgvector 表格存储\n(auto_ontology.dal.schema)")]
    Agent -->|"已验证的 SQL"| DBConnect["数据库连接器\n(auto_ontology.connectors)"]
    DBConnect -->|"查询执行"| TargetDB[("目标企业数据库\n(CONNECTION_STRINGS)")]

    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*图 3：自然语言到代码实体空间的映射，从用户提示 (`ChatRequest`) 通过后端处理程序 (`auto_ontology.server`) 到数据库连接器 (`auto_ontology.connectors`) 和向量存储 (`auto_ontology.dal.schema`)。*

源码出处： [docs/openapi/backend.json:36-98](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json#L36-L98), [auto_ontology/dal/schema.py:5-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L5-L37), [.env.example:13-18](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L13-L18)

## 仓库结构概述

代码库被组织成不同的包和目录，分隔 Python 后端平台、前端客户端、MCP 集成和 Kubernetes Chart：
- `auto_ontology/`：核心Python FastAPI后端、数据访问层(`auto_ontology.dal.schema`)、目录编译引擎和LangGraph检索流程 [README.md:50](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L50)。
- `frontend/`：Next.js 16 客户端应用处理路由、服务器操作、状态管理和 API 路由处理程序 [README.md:49](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L49)。
- `mcp/`：`auto-ontology-mcp` 包提供模型上下文协议功能 [README.md:16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L16)。
- `helm/`：Kubernetes 集群部署的 Helm Chart模板和值 [helm/auto-ontology/Chart.yaml:5-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/Chart.yaml#L5-L17)。
- `skills/`：可重复使用的智能体技能、参考资料和评估清单。

有关包映射、编码标准和审查自动化的详细演练，请参阅 [仓库布局与贡献流程](./contributing.md)。

源码出处： [README.md:45-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L45-L54), [helm/auto-ontology/Chart.yaml:5-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/Chart.yaml#L5-L17), [auto_ontology/dal/schema.py:5-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L5-L37)

## 开始使用

在本地运行 Auto Ontology 需要 Docker 和 Docker Compose v2，以及为 NVIDIA NIM 模型端点 [README.md:90-96](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L90-L96) 配置的 NVIDIA API 密钥 (`nvapi-...`)。配置通过`.env`环境变量 [README.md:114-116](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L114-L116)进行管理，支持模型三元组（`DEFAULT_MODELS_*`、`REASONING_*`、`EMBED_*`、`RERANK_*`）[.env.example:22-56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L22-L56)。

有关设置本地虚拟环境、运行数据库迁移、利用 VS Code 调试配置 [.vscode/launch.json:8-39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json#L8-L39)以及管理测试夹具的完整说明，请参阅[快速入门与本地开发](./getting-started.md)。

源码出处： [README.md:90-139](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L90-L139), [.env.example:22-56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L22-L56), [.vscode/launch.json:8-39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json#L8-L39)

## 子章节

- **[快速入门与本地开发](./getting-started.md)** — 使用 `docker-compose`、`.env` 配置、模型端点三元组、`Makefile`、开发工具（`local_ingest`、`setup_env`、`fixtures`）和 VS Code 启动配置运行堆栈。
- **[仓库布局与贡献流程](./contributing.md)** — 包和模块映射（`auto_ontology`、`frontend`、`mcp`、`helm`、`skills`）、`CLAUDE.md`/`AGENTS.md`、`CODEOWNERS` 的编码约定以及贡献工作流程。
