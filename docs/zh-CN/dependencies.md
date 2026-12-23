# 5.1 依赖管理与打包

[目录](../../README.md) · [上一章：构建、部署与运维](./operations.md) · [下一章：CI/CD 流水线](./ci-cd.md)

> 英文原文：[Dependency Management and Packaging](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 5.1 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [THIRD_PARTY_NOTICES.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/THIRD_PARTY_NOTICES.md)
- [frontend/.gitignore](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/.gitignore)
- [frontend/.npmrc](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/.npmrc)
- [frontend/Dockerfile](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/Dockerfile)
- [frontend/README.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/README.md)
- [frontend/THIRD_PARTY_NOTICES.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/THIRD_PARTY_NOTICES.md)
- [frontend/app/api/health/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/health/route.ts)
- [frontend/package.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json)
- [frontend/pnpm-lock.yaml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/pnpm-lock.yaml)
- [frontend/pnpm-workspace.yaml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/pnpm-workspace.yaml)
- [frontend/prisma.config.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma.config.ts)
- [frontend/prisma/migrate.sh](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma/migrate.sh)
- [mcp/THIRD_PARTY_NOTICES.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/THIRD_PARTY_NOTICES.md)
- [pyproject.toml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml)
- [uv.lock](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/uv.lock)

</details>

本页详细介绍了 Auto Ontology 代码库中采用的依赖管理和打包策略。它涵盖使用 `uv` 和 `pyproject.toml` 的 Python 依赖项管理、使用 `pnpm` 工作区的 Node.js 依赖项管理、用于数据库架构管理的 Prisma 配置、通过 `frontend/Dockerfile` 的容器构建隔离以及通过第三方通知实现的合规性。

## 使用 `uv`

进行 Python 依赖管理

Auto Ontology仓库中的Python项目，特别是`auto-ontology-server`和`auto-ontology-mcp`，利用`uv`进行依赖管理。依赖关系在 `pyproject.toml` 文件中声明，并生成 `uv.lock` 文件以确保可重现的构建。

### `pyproject.toml` 配置

每个 Python 项目都定义其项目元数据、依赖项和构建系统要求。对于主后端服务器，`pyproject.toml`指定`duckdb`、`fastapi`、`httpx`、`langchain-openai`、`langgraph`、`nemo-retriever`、`pydantic`、`pandas`等核心依赖， `psycopg`、`sqlalchemy`以及各种数据库连接器 [pyproject.toml:5-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L5-L64)。它还包括 `apache-ossie-nvidia-auto-ontology` [pyproject.toml:42](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L42) 的直接 Git 参考。

`pyproject.toml` 中的`[tool.uv]` 部分管理特定的依赖关系约束、覆盖和排除：
*   **`constraint-dependencies`**：指定包的最低版本，以解决漏洞或确保兼容性，例如`pyjwt>=2.15.1` [pyproject.toml:86-89](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L86-L89)。
*   **`override-dependencies`**：强制特定版本范围覆盖传递性要求，例如 `urllib3>=2.8.0,<3` [pyproject.toml:90-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L90-L92)。
*   **`exclude-dependencies`**：从解析图中完全排除有问题的包，例如由`nemo-retriever`传递拉取的`ray-haproxy`[pyproject.toml:98-100](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L98-L100)。

### 图：Python 依赖解析流程

```mermaid
graph TD
    pyproject_toml["pyproject.toml"] --> uv_resolver["uv_resolver"]
    uv_resolver --> direct_deps["direct_dependencies"]
    uv_resolver --> constraint_deps["constraint_dependencies"]
    uv_resolver --> override_deps["override_dependencies"]
    uv_resolver --> exclude_deps["exclude_dependencies"]
    direct_deps --> uv_lock["uv.lock"]
    constraint_deps --> uv_lock
    override_deps --> uv_lock
    exclude_deps --> uv_lock
    uv_lock --> python_env["Python_Environment"]

    subgraph "代码实体"
        pyproject_toml
        uv_lock
    end

    subgraph "系统实体"
        uv_resolver
        python_env
    end
```
源码出处：
- [pyproject.toml:5-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L5-L64)
- [pyproject.toml:42](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L42)
- [pyproject.toml:86-100](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L86-L100)
- [uv.lock:1-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/uv.lock#L1-L17)

## Node.js `pnpm` 工作空间

的依赖管理

前端应用程序使用 `pnpm` 来管理其 Node.js 依赖项。工作空间根在`frontend/pnpm-workspace.yaml`中定义，包括当前目录作为包 [frontend/pnpm-workspace.yaml:5-6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/pnpm-workspace.yaml#L5-L6)。

`onlyBuiltDependencies`部分配置需要编译而不是链接的本机包，例如`@prisma/engines`、`prisma`、`sharp`和`unrs-resolver`[frontend/pnpm-workspace.yaml:7-11](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/pnpm-workspace.yaml#L7-L11)。

依赖项通过 `frontend/pnpm-lock.yaml` 锁定并在 `frontend/package.json` 中声明，它指定了 `next`、`react`、`@prisma/client` 和各种 Better Auth 模块 [frontend/package.json:19-43](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L19-L43) 等依赖项。

## 数据库架构管理和 Prisma 配置

前端通过 Prisma 与 PostgreSQL 交互。配置在`frontend/prisma.config.ts`中管理，它使用`dotenv`[frontend/prisma.config.ts:5-8](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma.config.ts#L5-L8)加载环境变量并构造数据库连接字符串 [frontend/prisma.config.ts:10-27](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma.config.ts#L10-L27)。

### 模式隔离和迁移防护

数据源 URL 附加 `?schema=frontend` 以强制共享 PostgreSQL 实例 [frontend/prisma.config.ts:26](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma.config.ts#L26) 内的架构隔离。

容器化迁移通过`frontend/prisma/migrate.sh`执行，这确保`frontend`架构存在，并在运行`prisma db push`[frontend/prisma/migrate.sh:31-59](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma/migrate.sh#L31-L59)之前处理预功能数据库架构漂移（例如，如果缺少所需列，则截断`conversation_analytics`）。

### 图：Prisma 配置和迁移流程

```mermaid
graph TD
    prisma_config["frontend/prisma.config.ts"] --> prisma_client["PrismaClient"]
    dotenv_lib["dotenv"] --> prisma_config
    prisma_config --> postgres_db["PostgreSQL_Database"]
    migrate_sh["frontend/prisma/migrate.sh"] --> schema_check["Schema_Drift_Check"]
    schema_check --> db_push["prisma_db_push"]
    db_push --> postgres_db

    subgraph "代码实体"
        prisma_config
        migrate_sh
        prisma_client
    end

    subgraph "系统实体"
        dotenv_lib
        postgres_db
    end
```
源码出处：
- [frontend/prisma.config.ts:1-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma.config.ts#L1-L28)
- [frontend/prisma/migrate.sh:1-59](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma/migrate.sh#L1-L59)

## 容器打包与依赖隔离

前端应用程序的容器映像是使用 `frontend/Dockerfile` [frontend/Dockerfile:1-146](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/Dockerfile#L1-L146) 中的多阶段构建构建的。

构建管道将关注点分为多个阶段：
1.  `base-node`：在 NVIDIA Ubuntu 基础映像 [frontend/Dockerfile:28-40](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/Dockerfile#L28-L40) 上安装 Node.js。
2.  `deps`：使用 `pnpm --frozen-lockfile` [frontend/Dockerfile:42-63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/Dockerfile#L42-L63) 安装生产和构建依赖项。
3.  `builder`：编译Next.js应用程序并启用独立输出模式(`NEXT_OUTPUT=standalone`)[frontend/Dockerfile:65-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/Dockerfile#L65-L92)。
4.  `runner`：最小生产运行时阶段，仅包含独立服务器输出、静态文件和修剪后的迁移工作空间 [frontend/Dockerfile:94-146](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/Dockerfile#L94-L146)。

源码出处：
- [frontend/Dockerfile:1-146](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/Dockerfile#L1-L146)

## 第三方通知和合规性

开源合规性通过位于仓库根目录、`frontend/THIRD_PARTY_NOTICES.md`和`mcp/THIRD_PARTY_NOTICES.md`[THIRD_PARTY_NOTICES.md:1-63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/THIRD_PARTY_NOTICES.md#L1-L63)中的`THIRD_PARTY_NOTICES.md`文件来维护。

这些文档逐项列出了后端 Python 依赖项、前端 Node.js 包、许可证、项目 URL 和特定的捆绑例外（例如 GPL-2.0 下的 `mysql-connector-python` 和通用 FOSS 例外，以及 `psycopg[binary]` 本机库捆绑）[THIRD_PARTY_NOTICES.md:40-70](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/THIRD_PARTY_NOTICES.md#L40-L70)。

源码出处：
- [THIRD_PARTY_NOTICES.md:1-63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/THIRD_PARTY_NOTICES.md#L1-L63)
- [frontend/THIRD_PARTY_NOTICES.md:1-126](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/THIRD_PARTY_NOTICES.md#L1-L126)
- [mcp/THIRD_PARTY_NOTICES.md:1-126](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/THIRD_PARTY_NOTICES.md#L1-L126)
