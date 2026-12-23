# 5.3 容器、Helm 与迁移

[目录](../../README.md) · [上一章：CI/CD 流水线](./ci-cd.md) · [下一章：术语表](./glossary.md)

> 英文原文：[Containers, Helm and Migrations](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 5.3 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.dockerignore](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.dockerignore)
- [.env.example](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example)
- [.github/actions/determine-release-version/action.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/determine-release-version/action.yml)
- [.github/actions/docker-login-ngc/action.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/docker-login-ngc/action.yml)
- [.github/workflows/release-all.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-all.yml)
- [.gitignore](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.gitignore)
- [.vscode/launch.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json)
- [DEPLOYMENT.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/DEPLOYMENT.md)
- [Dockerfile](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/Dockerfile)
- [README.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md)
- [auto_ontology/dal/tests/test_groups.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/test_groups.py)
- [dev_tools/README.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/README.md)
- [dev_tools/release_helm_chart.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/release_helm_chart.py)
- [docker-compose.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml)
- [frontend/app/api/groups/[group_id]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/groups/%5Bgroup_id%5D/route.ts)
- [frontend/app/api/groups/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/groups/route.ts)
- `frontend/app/settings/users/GroupsSection.tsx`
- [helm/auto-ontology/Chart.yaml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/Chart.yaml)
- [helm/auto-ontology/templates/NOTES.txt](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/templates/NOTES.txt)
- [helm/auto-ontology/values.yaml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml)
- [mcp/pyproject.toml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/pyproject.toml)
- [mcp/uv.lock](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/uv.lock)

</details>

本页详细介绍了容器化策略、使用 Docker Compose 的本地部署拓扑、使用 Helm Chart的 Kubernetes 部署以及后端 (Alembic) 和前端 (Prisma) 的数据库迁移过程。

## Dockerfile 和忽略文件

Auto Ontology 项目使用 Docker 来容器化其各种服务。有两个主要的 Dockerfile：一个用于 Python 后端和摄取服务，另一个用于 Next.js 前端。

### 后端 Dockerfile

后端 Dockerfile [Dockerfile:1-159](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/Dockerfile#L1-L159) 为 FastAPI 应用程序构建多阶段映像，该应用程序同时服务于主 API 和摄取服务。

**构建阶段：**
1.  **`builder`**：此阶段 [Dockerfile:34-74](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/Dockerfile#L34-L74)设置Python环境，安装`uv`（Python包安装程序和解析器），并将resolves/installs项目依赖项安装到`/opt/venv`中。它还删除了不必要的 Ray JAR，以减少图像大小和潜在漏洞 [Dockerfile:72-73](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/Dockerfile#L72-L73)。
2.  **`runtime`**：此阶段 [Dockerfile:78-159](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/Dockerfile#L78-L159)从`builder`阶段获取依赖项，安装必要的系统包，如`libpq5`和`tini`，并复制应用程序代码、Alembic迁移和配置文件。它定义了一个 `entrypoint.sh` 脚本 [Dockerfile:112-134](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/Dockerfile#L112-L134) 在 `server`、`ingestion_service` 和 `migrate` 命令之间分派。

**主要特点：**
*   **多阶段构建**：通过将构建时依赖项与运行时依赖项分离来减小最终映像的大小。
*   **`uv` 用于依赖关系管理**：确保快速且可重复的依赖关系解析。
*   **`entrypoint.sh`**：提供一种灵活的方式来从同一映像运行不同的服务或一次性作业。
*   **健康检查**：配置为使用 `/api/health/live` [Dockerfile:155-156](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/Dockerfile#L155-L156) 进行活性探针，确保仅在应用程序本身没有响应时重新启动容器，而不是由于数据库等外部依赖项而重新启动。

### 前端 Dockerfile

前端 Dockerfile 为 Next.js 应用程序构建多阶段映像。

**构建阶段：**
1.  **`base-node`**：在 NVIDIA Ubuntu 基础映像之上安装 Node.js。此阶段由后续阶段共享，以确保Node.js仅安装一次。
2.  **`deps`**：安装`pnpm`，然后使用`pnpm install --frozen-lockfile`安装项目依赖项。此阶段利用BuildKit的缓存来存储`pnpm`。
3.  **`builder`**：从`deps`阶段复制依赖项，复制应用程序源代码，然后运行`pnpm build`以创建Next.js独立输出。 `PYTHON_API_URL` 参数被烘焙到构建中以进行 Next.js 重写。
4.  **`runner`**：最后阶段针对生产进行了优化。它复制独立的Next.js服务器、静态资产和公共文件。它还包括 Prisma CLI 和用于迁移作业的架构。

### Docker 忽略文件

该项目使用 `.dockerignore` [.dockerignore:1-57](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.dockerignore#L1-L57) 和前端忽略文件从 Docker 构建上下文中排除不必要的文件和目录，从而加快构建速度并减小图像大小。常见的排除包括：
*   `**/.git` [.dockerignore:5](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.dockerignore#L5)
*   `**/node_modules` [.dockerignore:25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.dockerignore#L25)
*   `**/.venv` [.dockerignore:16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.dockerignore#L16)
*   `**/__pycache__` [.dockerignore:17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.dockerignore#L17)
*   `.env*` 文件 [.dockerignore:36-39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.dockerignore#L36-L39)

源码出处：
*   [Dockerfile:1-159](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/Dockerfile#L1-L159)
*   [.dockerignore:1-57](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.dockerignore#L1-L57)
*   [.gitignore:1-97](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.gitignore#L1-L97)

## Docker 组合拓扑

`docker-compose.yml`文件 [docker-compose.yml:1-177](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L1-L177)定义了Auto Ontology的本地开发环境，编排了多种服务。

### Docker Compose 服务图

```mermaid
graph TD
    subgraph "LocalDevelopmentEnvironment"
        postgres["postgres (pgvector/pgvector:pg17)"]:::code
        pgadmin["pgadmin (dpage/pgadmin4:latest)"]:::code
        auto_ontology["自动本体（Dockerfile）"]:::code
        ingestion_service["摄取服务（Dockerfile）"]:::code
        auto_ontology_migrate["自动本体迁移（alembic）"]:::code
        frontend_migrate["前端迁移（prisma）"]:::code
        auto_ontology_frontend["自动本体前端 (Next.js)"]:::code
    end

    auto_ontology -->|depends_on| postgres
    auto_ontology -->|depends_on| ingestion_service
    auto_ontology -->|depends_on| auto_ontology_migrate
    ingestion_service -->|depends_on| postgres
    ingestion_service -->|depends_on| auto_ontology_migrate
    pgadmin -->|depends_on| postgres
    auto_ontology_migrate -->|depends_on| postgres
    frontend_migrate -->|depends_on| postgres
    auto_ontology_frontend -->|depends_on| auto_ontology
    auto_ontology_frontend -->|depends_on| frontend_migrate

    classDef code font-family:monospace;
```
图表：“Docker Compose 服务拓扑将服务映射到容器运行时和迁移作业”
源码出处：
*   [docker-compose.yml:1-177](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L1-L177)

### 服务细分

*   **`postgres`**:
    *   使用`pgvector/pgvector:pg17`图像 [docker-compose.yml:6-7](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L6-L7)。
    *   暴露端口`5432`（从`.env`中的`POSTGRES_PORT`映射）[docker-compose.yml:10-11](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L10-L11)。
    *   将数据存储在命名卷`postgres_data`[docker-compose.yml:16-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L16-L17)中。
    *   包括使用 `pg_isready` [docker-compose.yml:18-22](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L18-L22) 的健康检查。

*   **`pgadmin`**:
    *   使用`dpage/pgadmin4:latest`图像 [docker-compose.yml:24-25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L24-L25)。
    *   暴露端口 `5050` [docker-compose.yml:28-29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L28-L29)。
    *   取决于`postgres`[docker-compose.yml:36-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L36-L37)。

*   **`auto-ontology`（后端）**：
    *   从主`Dockerfile`[docker-compose.yml:40-42](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L40-L42)构建。
    *   暴露端口 `3001` [docker-compose.yml:46-47](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L46-L47)。
    *   内部`POSTGRES_HOST`设置为`postgres`，`POSTGRES_PORT`设置为`5432`[docker-compose.yml:50-53](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L50-L53)。
    *   取决于 `postgres`、`auto-ontology-migrate` 和 `ingestion-service` [docker-compose.yml:55-65](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L55-L65)。

*   **`ingestion-service`**:
    *   从主 `Dockerfile` [docker-compose.yml:67-70](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L67-L70) 和 `command: ["ingestion_service"]` [docker-compose.yml:74](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L74) 构建。
    *   暴露端口 `3002` [docker-compose.yml:75-76](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L75-L76)。
    *   在端口 `3002` [docker-compose.yml:81-90](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L81-L90) 上有自己的针对 `/health/live` 的运行状况检查。

*   **`auto-ontology-migrate`（蒸馏作业）**：
    *   通过 `command: ["migrate"]` [docker-compose.yml:108-119](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L108-L119) 运行 `alembic upgrade head` 的一次性容器。
    *   取决于`postgres`是否健康 [docker-compose.yml:121-124](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L121-L124)。

*   **`frontend-migrate`（棱镜作业）**：
    *   一次性容器运行 `sh prisma/migrate.sh` [docker-compose.yml:126-144](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L126-L144)。
    *   同步前端的 Postgres 模式（由 Prisma 所有）[docker-compose.yml:126-130](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L126-L130)。

*   **`auto-ontology-frontend`**:
    *   从前端容器配置 [docker-compose.yml:150-155](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L150-L155)构建。
    *   暴露端口 `3000` [docker-compose.yml:159-160](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L159-L160)。
    *   `PYTHON_API_URL` 设置为 `http://auto-ontology:3001` [docker-compose.yml:164](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L164)。

源码出处：
*   [docker-compose.yml:1-177](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L1-L177)
*   [.env.example:1-148](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L1-L148)
*   [README.md:131-139](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L131-L139)

## Helm Chart值和模板

Auto Ontology 项目使用 Helm 部署到 Kubernetes。 Helm Chart位于 `helm/auto-ontology/`。

### 图表结构

*   `helm/auto-ontology/Chart.yaml`：有关图表的元数据。
*   `helm/auto-ontology/values.yaml`：默认配置值。
*   `helm/auto-ontology/templates/`：Kubernetes 清单模板。

### 关键`values.yaml`配置

`values.yaml` 文件 [helm/auto-ontology/values.yaml:1-188](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L1-L188) 集中了所有组件的配置。

*   `imagePullPolicy`：默认为`IfNotPresent`[helm/auto-ontology/values.yaml:9](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L9)。
*   `bundledSecret.enabled`：控制图表是否渲染集群内 Secret [helm/auto-ontology/values.yaml:20-21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L20-L21)。
*   模型三元组和凭据（`defaultModelsApiKey`、`postgresPassword`、`adminEmail`、`adminPassword`、`connectionStrings`）[helm/auto-ontology/values.yaml:32-88](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L32-L88)。
*   `backend.alembicRevision`：预期的 Alembic 头部修订版 [helm/auto-ontology/values.yaml:133-137](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L133-L137)。

源码出处：
*   [helm/auto-ontology/values.yaml:1-188](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L1-L188)
*   [DEPLOYMENT.md:1-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/DEPLOYMENT.md#L1-L69)

## Alembic 和 Prisma 迁移作业

Auto Ontology 使用两个不同的迁移系统来管理其数据库模式：用于 Python 后端的 Alembic 和用于Next.js 前端的 Prisma Migrate。两者都针对相同的PostgreSQL数据库，但管理不同的模式。

### 数据库架构所有权

*   **Alembic**：管理`public`模式，包含目录和语义层 [docker-compose.yml:102-107](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L102-L107)。
*   **Prisma**：管理`frontend`架构，存储用户数据、会话和对话分析 [docker-compose.yml:126-130](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L126-L130)。

### 迁移流程图

```mermaid
graph TD
    subgraph "MigrationExecution"
        Start["DeploymentStart"]:::code --> CheckPostgres["CheckPostgresHealth"]:::code
        CheckPostgres --> AlembicMigrate["自动本体迁移（alembic升级头）"]:::code
        AlembicMigrate --> PrismaMigrate["前端迁移（prisma 数据库推送）"]:::code
        PrismaMigrate --> BackendApp["自动本体（服务器）"]:::code
        PrismaMigrate --> IngestionApp["摄取服务 (ingestion_service)"]:::code
        BackendApp --> FrontendApp["自动本体前端 (Next.js)"]:::code
    end

    classDef code font-family:monospace;
```
图：“在应用程序启动之前协调 Alembic 和 Prisma 作业的数据库迁移流程”
源码出处：
*   [docker-compose.yml:102-149](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L102-L149)
*   [Dockerfile:112-134](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/Dockerfile#L112-L134)

源码出处：
*   [Dockerfile:1-159](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/Dockerfile#L1-L159)
*   [docker-compose.yml:1-177](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L1-L177)
*   [helm/auto-ontology/values.yaml:1-188](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L1-L188)
*   [DEPLOYMENT.md:1-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/DEPLOYMENT.md#L1-L69)
