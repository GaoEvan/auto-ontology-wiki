# 5.2 CI/CD 流水线

[目录](../../README.md) · [上一章：依赖管理与打包](./dependencies.md) · [下一章：容器、Helm 与迁移](./containers-and-helm.md)

> 英文原文：[CI/CD Pipelines](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 5.2 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.github/actions/setup-docker-buildx/action.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/setup-docker-buildx/action.yml)
- [.github/workflows/ci-client.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml)
- [.github/workflows/ci-mcp.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml)
- [.github/workflows/ci-openapi.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml)
- [.github/workflows/ci-python.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml)
- [.github/workflows/release-docker.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml)
- [.github/workflows/request-nvskills-ci.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/request-nvskills-ci.yml)
- [.github/workflows/staging-publish-chart.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml)
- [.github/workflows/staging-publish-frontend.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-frontend.yml)
- [.github/workflows/staging-publish-image.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml)
- [.github/workflows/staging-publish-mcp.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-mcp.yml)
- [mcp/.dockerignore](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/.dockerignore)
- [mcp/Dockerfile](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/Dockerfile)

</details>

本页详细介绍了使用 Auto Ontology 项目的 GitHub 操作实现的连续 Integration/Continuous 交付 (CI/CD) 管道。它涵盖了负责检查、测试、构建和发布系统不同组件的各种工作流程，包括 Python 后端、前端客户端、OpenAPI 规范和 MCP 服务器。它还描述了将 Docker 映像和 Helm Chart发布到 `nvcr.io` 的暂存和发布工作流程。

## GitHub 操作工作流程

Auto Ontology 项目利用多个 GitHub Actions 工作流程来确保代码质量、构建工件并促进部署。这些工作流程由特定分支上的`push`和`pull_request`事件或路径变化触发，有些还可以通过`workflow_dispatch`手动触发。

### `ci-python` 工作流程

`ci-python`工作流程负责Python后端组件的CI，包括`auto_ontology`服务器、`alembic`迁移和`dev_tools`。

**触发器：**
*   `push` 到 `main` 分支。
*   当 `auto_ontology/**`、`dev_tools/**`、`alembic/**`、`pyproject.toml`、`uv.lock` 或 `.github/workflows/ci-python.yml` 发生更改时，`pull_request` 到 `main` 分支。 [.github/workflows/ci-python.yml:8-22](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L8-L22)

**工作：**

1.  **`lint_and_format`**:
    *   **目的**：使用 Ruff 检查 Python 代码的 linting 问题和格式合规性。
    *   **步骤**：
        *   结帐代码。 [.github/workflows/ci-python.yml:29-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L29-L33)
        *   在 `auto_ontology`、`alembic` 和 `dev_tools` 目录上运行 `ruff check`。 [.github/workflows/ci-python.yml:38-43](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L38-L43)
        *   在同一目录上运行 `ruff format --check`。 [.github/workflows/ci-python.yml:46-50](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L46-L50)
    *   **工具**：`astral-sh/ruff-action@v4.1.0`[.github/workflows/ci-python.yml:38-50](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L38-L50)

2.  **`build_image`**:
    *   **用途**：为 Auto Ontology FastAPI 服务器构建 Docker 镜像。
    *   **步骤**：
        *   可用磁盘空间。 [.github/workflows/ci-python.yml:62-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L62-L66)
        *   结帐代码。 [.github/workflows/ci-python.yml:68-72](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L68-L72)
        *   设置 Docker Buildx。 [.github/workflows/ci-python.yml:74-75](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L74-L75)
        *   如果 `NGC_API_KEY` 可用，请登录 `nvcr.io` 来拉取基础镜像。 [.github/workflows/ci-python.yml:77-82](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L77-L82)
        *   使用 `Dockerfile` 在仓库根目录构建 Docker 映像，无需推送。缓存已启用。 [.github/workflows/ci-python.yml:84-94](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L84-L94)
    *   **工具**：`docker/setup-buildx-action@v4`、`docker/login-action@v4`、`docker/build-push-action@v7` [.github/workflows/ci-python.yml:74-94](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L74-L94)

3.  **`tests`**:
    *   **目的**：使用 `pytest` 针对 PostgreSQL 数据库运行 Python 测试套件。
    *   **服务**：一个`pgvector/pgvector:pg17` Docker 容器作为测试服务启动，配置了`auto_ontology` 用户、密码和数据库。 [.github/workflows/ci-python.yml:104-117](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L104-L117)
    *   **环境变量**：`POSTGRES_HOST`、`POSTGRES_PORT`、`POSTGRES_USER`、`POSTGRES_PASSWORD`、`POSTGRES_DATABASE`是为测试运行而设置的。 [.github/workflows/ci-python.yml:120-124](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L120-L124)
    *   **步骤**：
        *   结帐代码。 [.github/workflows/ci-python.yml:127-131](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L127-L131)
        *   安装`uv`。 [.github/workflows/ci-python.yml:133-137](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L133-L137)
        *   使用`uv sync --locked --extra kumo`安装Python依赖项以包含Kumo SDK以进行相关测试。 [.github/workflows/ci-python.yml:141-144](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L141-L144)
        *   使用 `dev_tools.fixtures.seed_fixtures` 的种子夹具数据库（pagila、chinook）。 [.github/workflows/ci-python.yml:147-151](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L147-L151)
        *   使用`alembic upgrade head`迁移自动本体架构。 [.github/workflows/ci-python.yml:153-154](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L153-L154)
        *   使用 `dev_tools.fixtures.seed_graph_fixture` 播种确定性图夹具。 [.github/workflows/ci-python.yml:156-160](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L156-L160)
        *   运行 `alembic check` 确保数据库架构与 SQLAlchemy 模型匹配。 [.github/workflows/ci-python.yml:164-168](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L164-L168)
        *   运行`pytest auto_ontology dev_tools -q --durations=10`。 [.github/workflows/ci-python.yml:170-173](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L170-L173)
        *   如果依赖测试夹具的测试默默地跳过，则失败，确保所有预期的测试运行。 [.github/workflows/ci-python.yml:175-181](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L175-L181)
    *   **工具**：`astral-sh/setup-uv@v7`[.github/workflows/ci-python.yml:133-137](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml#L133-L137)

```mermaid
graph TD
    A["推送到主站 / PR 到主站"] --> B{"路径改变了？"};
    B -- "Yes" --> C["ci-python 工作流程已触发"];

    C --> J1["工作：lint_and_format"];
    J1 --> J1a["Checkout"];
    J1a --> J1b["绒毛：auto_ontology、蒸馏器、dev_tools"];
    J1b --> J1c["Ruff 格式检查：auto_ontology、alembic、dev_tools"];

    C --> J2["工作：build_image"];
    J2 --> J2a["可用磁盘空间"];
    J2a --> J2b["Checkout"];
    J2b --> J2c["设置 Docker Buildx"];
    J2c --> J2d{"NGC_API_KEY存在吗？"};
    J2d -- "Yes" --> J2e["登录nvcr.io"];
    J2e --> J2f["构建自动本体服务器镜像（无推送）"];
    J2d -- "No" --> J2f;

    C --> J3["工作：测试"];
    J3 --> J3s["服务：pgvector/pgvector:pg17"];
    J3s --> J3a["Checkout"];
    J3a --> J3b["安装uv"];
    J3b --> J3c["安装依赖项（uv同步--extra kumo）"];
    J3c --> J3d["种子夹具数据库"];
    J3d --> J3e["迁移自动本体架构"];
    J3e --> J3f["种子确定性图形夹具"];
    J3f --> J3g["Alembic 检查（模式漂移）"];
    J3g --> J3h["运行 Pytest 套件"];
    J3h --> J3i["如果跳过了依赖测试夹具的测试，则失败"];
```
**图表：`ci-python`工作流程概述**
源码出处：
- [.github/workflows/ci-python.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-python.yml)

### `ci-client` 工作流程

`ci-client` 工作流程处理Next.js 前端应用程序的 CI。

**触发器：**
*   `push` 到 `main` 分支。
*   当`frontend/**`发生变化时，`pull_request`到`main`分支。 [.github/workflows/ci-client.yml:8-14](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L8-L14)

**默认**：作业中的所有`run`步骤默认为`working-directory: frontend`，除非被覆盖。 [.github/workflows/ci-client.yml:15-18](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L15-L18)

**工作：**

1.  **`lint_and_build`**:
    *   **用途**：运行 Prettier、ESLint，并构建前端应用程序。
    *   **步骤**：
        *   结帐代码。 [.github/workflows/ci-client.yml:25-29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L25-L29)
        *   安装`pnpm`（v4）。 [.github/workflows/ci-client.yml:30-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L30-L37)
        *   设置Node.js (v22)。 [.github/workflows/ci-client.yml:39-43](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L39-L43)
        *   获取`pnpm`存储目录并设置缓存。 [.github/workflows/ci-client.yml:44-55](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L44-L55)
        *   使用`pnpm install --frozen-lockfile`安装依赖项。 [.github/workflows/ci-client.yml:56-57](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L56-L57)
        *   运行`pnpm format:check`（更漂亮）。 [.github/workflows/ci-client.yml:59-60](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L59-L60)
        *   运行 `pnpm lint` (ESLint)。 [.github/workflows/ci-client.yml:62-63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L62-L63)
        *   运行`pnpm build`。 [.github/workflows/ci-client.yml:65-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L65-L66)
    *   **工具**：`pnpm/action-setup@v4`、`actions/setup-node@v5`、`actions/cache@v5` [.github/workflows/ci-client.yml:30-55](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L30-L55)

2.  **`build_image`**:
    *   **用途**：为前端应用程序构建 Docker 映像。
    *   **默认**：将此作业覆盖 `working-directory` 至 `.`。 [.github/workflows/ci-client.yml:71-77](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L71-L77)
    *   **环境变量**：`NGC_API_KEY`是从秘密中浮现出来的。 [.github/workflows/ci-client.yml:78-81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L78-L81)
    *   **步骤**：
        *   可用磁盘空间。 [.github/workflows/ci-client.yml:83-87](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L83-L87)
        *   结帐代码。 [.github/workflows/ci-client.yml:89-93](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L89-L93)
        *   设置 Docker Buildx。 [.github/workflows/ci-client.yml:94-95](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L94-L95)
        *   如果 `NGC_API_KEY` 可用，请登录`nvcr.io`。 [.github/workflows/ci-client.yml:97-103](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L97-L103)
        *   从 `frontend/Dockerfile` 构建前端 Docker 镜像，无需推送。 `PYTHON_API_URL` 构建参数设置为 `http://auto-ontology:3001`。缓存已启用。 [.github/workflows/ci-client.yml:105-117](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L105-L117)
    *   **工具**：`docker/setup-buildx-action@v4`、`docker/login-action@v4`、`docker/build-push-action@v7` [.github/workflows/ci-client.yml:94-117](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml#L94-L117)

```mermaid
graph TD
    A["推送到主站 / PR 到主站"] --> B{"前端路径已更改/**？"};
    B -- "Yes" --> C["ci-client 工作流程已触发"];

    C --> J1["工作：lint_and_build"];
    J1 --> J1a["Checkout"];
    J1a --> J1b["安装 pnpm"];
    J1b --> J1c["设置Node.js"];
    J1c --> J1d["设置 pnpm 缓存"];
    J1d --> J1e["安装依赖项（pnpm install）"];
    J1e --> J1f["更漂亮的检查（pnpm 格式：检查）"];
    J1f --> J1g["ESLint（pnpm lint）"];
    J1g --> J1h["构建（pnpm 构建）"];

    C --> J2["工作：build_image"];
    J2 --> J2a["可用磁盘空间"];
    J2a --> J2b["Checkout"];
    J2b --> J2c["设置 Docker Buildx"];
    J2c --> J2d{"NGC_API_KEY存在吗？"};
    J2d -- "Yes" --> J2e["登录nvcr.io"];
    J2e --> J2f["使用 PYTHON_API_URL"];
    J2d -- "No" --> J2f;
```
构建前端图像（无推送）

**图表：`ci-client`工作流程概述**
源码出处：
- [.github/workflows/ci-client.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-client.yml)

### `ci-openapi` 工作流程

`ci-openapi` 工作流程确保生成的 OpenAPI 规范是最新的并已提交。

**触发器：**
*   `push` 到 `main` 分支。
*   当 `frontend/app/api/**`、`frontend/scripts/generate-openapi.ts`、`frontend/lib/openapiSchemas.ts`、`frontend/types/openapi.ts`、`frontend/package.json`、`auto_ontology/**`、`dev_tools/generate_backend_openapi.py`、`docs/openapi/**` 发生更改时，`pull_request` 到`main` 分支，或`mcp/auto_ontology_mcp/auto-ontology-api.json`。 [.github/workflows/ci-openapi.yml:8-26](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L8-L26)

**工作：**

1.  **`public_spec`**:
    *   **用途**：验证公共 OpenAPI 规范 (`auto-ontology-api.json`) 是否是最新的。该规范是从前端路由处理程序和*提交的*后端规范生成的。
    *   **步骤**：
        *   结帐代码。 [.github/workflows/ci-openapi.yml:34-38](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L34-L38)
        *   安装`pnpm`。 [.github/workflows/ci-openapi.yml:39-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L39-L46)
        *   设置Node.js (v22)。 [.github/workflows/ci-openapi.yml:47-51](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L47-L51)
        *   在`frontend`目录中安装前端依赖项（`pnpm install --frozen-lockfile`）。 [.github/workflows/ci-openapi.yml:52-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L52-L54)
        *   使用 `frontend` 目录中的 `pnpm openapi` 重新生成公共规范。 [.github/workflows/ci-openapi.yml:56-59](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L56-L59)
        *   如果 `docs/openapi/auto-ontology-api.json` 或 `mcp/auto_ontology_mcp/auto-ontology-api.json` 偏离生成的版本，则失败。 [.github/workflows/ci-openapi.yml:62-65](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L62-L65)
    *   **工具**：`pnpm/action-setup@v4`、`actions/setup-node@v5` [.github/workflows/ci-openapi.yml:39-51](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L39-L51)

2.  **`backend_spec`**:
    *   **用途**：验证内部后端OpenAPI规范（`backend.json`、`ingestion.json`）是否是最新的。
    *   **步骤**：
        *   结帐代码。 [.github/workflows/ci-openapi.yml:73-77](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L73-L77)
        *   安装`uv`。 [.github/workflows/ci-openapi.yml:78-82](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L78-L82)
        *   使用 `uv sync --frozen` 同步 Python 依赖项。 [.github/workflows/ci-openapi.yml:83-85](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L83-L85)
        *   使用`uv run python -m dev_tools.generate_backend_openapi`重新生成后端规范。 [.github/workflows/ci-openapi.yml:86-88](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L86-L88)
        *   如果 `docs/openapi/backend.json` 或 `docs/openapi/ingestion.json` 发生漂移，则失败。 [.github/workflows/ci-openapi.yml:89-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L89-L92)
    *   **工具**：`astral-sh/setup-uv@v7`[.github/workflows/ci-openapi.yml:78-82](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml#L78-L82)

```mermaid
graph TD
    A["推送到主站 / PR 到主站"] --> B{"OpenAPI相关文件的路径已更改？"};
    B -- "Yes" --> C["ci-openapi 工作流程已触发"];

    C --> J1["工作：public_spec"];
    J1 --> J1a["Checkout"];
    J1a --> J1b["安装 pnpm"];
    J1b --> J1c["设置Node.js"];
    J1c --> J1d["安装前端依赖项"];
    J1d --> J1e["重新生成公共规范（pnpm openapi）"];
    J1e --> J1f["如果承诺的公共规范发生偏差，则失败"];

    C --> J2["工作：backend_spec"];
    J2 --> J2a["Checkout"];
    J2a --> J2b["安装uv"];
    J2b --> J2c["同步 Python 依赖项"];
    J2c --> J2d["重新生成后端规格 (dev_tools.generate_backend_openapi)"];
    J2d --> J2e["如果提交的后端规范发生偏差，则失败"];
```
**图表：`ci-openapi`工作流程概述**
源码出处：
- [.github/workflows/ci-openapi.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-openapi.yml)

### `ci-mcp` 工作流程

`ci-mcp` 工作流程重点关注 Auto Ontology MCP 服务器的 CI。

**触发器：**
*   `push` 到 `main` 分支。
*   当`mcp/**`或`.github/workflows/ci-mcp.yml`发生变化时，`pull_request`到`main`分支。 [.github/workflows/ci-mcp.yml:11-19](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L11-L19)

**工作：**

1.  **`lint_and_format`**:
    *   **用途**：使用 Ruff 检查 MCP Python 代码的检查和格式化。
    *   **步骤**：
        *   结帐代码。 [.github/workflows/ci-mcp.yml:24-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L24-L28)
        *   在 `mcp` 目录上运行 `ruff check`。 [.github/workflows/ci-mcp.yml:30-36](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L30-L36)
        *   在 `mcp` 目录上运行 `ruff format --check`。 [.github/workflows/ci-mcp.yml:37-43](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L37-L43)
    *   **工具**：`astral-sh/ruff-action@v4.1.0`[.github/workflows/ci-mcp.yml:30-43](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L30-L43)

2.  **`test`**:
    *   **用途**：为 MCP 服务器运行 `pytest` 套件。
    *   **步骤**：
        *   结帐代码。 [.github/workflows/ci-mcp.yml:47-51](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L47-L51)
        *   安装`uv`。 [.github/workflows/ci-mcp.yml:53-57](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L53-L57)
        *   使用 `mcp` 目录中的 `uv sync` 同步依赖项。 [.github/workflows/ci-mcp.yml:60-62](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L60-L62)
        *   运行`mcp`目录下的`pytest -q`。 [.github/workflows/ci-mcp.yml:64-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L64-L66)
    *   **工具**：`astral-sh/setup-uv@v7`[.github/workflows/ci-mcp.yml:53-57](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L53-L57)

3.  **`packaging`**:
    *   **用途**：验证 MCP 轮是否正确安装以及服务器是否独立运行，特别是检查是否包含 OpenAPI 规范和图标。
    *   **步骤**：
        *   结帐代码。 [.github/workflows/ci-mcp.yml:71-75](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L71-L75)
        *   安装`uv`。 [.github/workflows/ci-mcp.yml:77-81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L77-L81)
        *   使用`mcp`目录中的`uv build --wheel --out-dir dist`构建轮子。 [.github/workflows/ci-mcp.yml:86-88](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L86-L88)
        *   将构建的轮子安装到干净的虚拟环境中。 [.github/workflows/ci-mcp.yml:90-93](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L90-L93)
        *   以编程方式启动服务器并断言它列出了预期的工具并带有图标，确认OpenAPI规范和资产已打包。 [.github/workflows/ci-mcp.yml:95-125](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L95-L125)
    *   **工具**：`astral-sh/setup-uv@v7`[.github/workflows/ci-mcp.yml:77-81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml#L77-L81)

```mermaid
graph TD
    A["推送到主站 / PR 到主站"] --> B{"mcp/** 中的路径已更改？"};
    B -- "Yes" --> C["ci-mcp 工作流程已触发"];

    C --> J1["工作：lint_and_format"];
    J1 --> J1a["Checkout"];
    J1a --> J1b["绒毛：mcp"];
    J1b --> J1c["Ruff 格式检查：mcp"];

    C --> J2["工作：测试"];
    J2 --> J2a["Checkout"];
    J2a --> J2b["安装uv"];
    J2b --> J2c["同步依赖项（mcp 中的 uv 同步）"];
    J2c --> J2d["Pytest（uv 在 mcp 中运行 pytest）"];

    C --> J3["工作：包装"];
    J3 --> J3a["Checkout"];
    J3a --> J3b["安装uv"];
    J3b --> J3c["构建轮（mcp 中的 UV 构建）"];
    J3c --> J3d["将轮子安装到干净的环境中"];
    J3d --> J3e["验证服务器启动并列出 tools/icons"];
```
**图表：`ci-mcp`工作流程概述**
源码出处：
- [.github/workflows/ci-mcp.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/ci-mcp.yml)

### 暂存发布工作流程

这些工作流程负责构建 Docker 映像和 Helm Chart并将其发布到 `nvcr.io/nvstaging/gsf` 以用于临时环境。它们通常在`push`到`main`或`feat/astra-nightly-deploy`分支上触发，或者通过`workflow_dispatch`手动触发。

#### `staging-publish-image.yml`

发布 Auto Ontology FastAPI/ingestion 应用 Docker 镜像。

**触发器：**
*   `workflow_dispatch`（带有可选`tag`输入的手动触发）。 [.github/workflows/staging-publish-image.yml:17-21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml#L17-L21)
*   当`auto_ontology/**`、`pyproject.toml`、`uv.lock`、`Dockerfile`或`.github/workflows/staging-publish-image.yml`发生变化时，`push`到`main`或`feat/astra-nightly-deploy`分支。 [.github/workflows/staging-publish-image.yml:22-29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml#L22-L29)

**环境变量**：`IMAGE`设置为`nvcr.io/nvstaging/gsf/auto-ontology`。 [.github/workflows/staging-publish-image.yml:31-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml#L31-L35)

**工作：`publish-image`**：
*   **用途**：构建`linux/amd64`应用程序映像并将其推送到`nvcr.io`。
*   **步骤**：
    *   可用磁盘空间。 [.github/workflows/staging-publish-image.yml:42-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml#L42-L46)
    *   结帐代码。 [.github/workflows/staging-publish-image.yml:48-51](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml#L48-L51)
    *   计算图像标签：默认为`stg.<timestamp>`或使用`workflow_dispatch`输入。 [.github/workflows/staging-publish-image.yml:53-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml#L53-L66)
    *   设置 Docker Buildx。 [.github/workflows/staging-publish-image.yml:68-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml#L68-L69)
    *   使用 `NGC_API_KEY` 秘密登录`nvcr.io`。 [.github/workflows/staging-publish-image.yml:71-76](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml#L71-L76)
    *   在根目录下使用 `Dockerfile` 构建并推送镜像。 [.github/workflows/staging-publish-image.yml:78-87](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml#L78-L87)
    *   在GitHub步骤摘要中总结已发布的图像详细信息。 [.github/workflows/staging-publish-image.yml:89-104](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml#L89-L104)

源码出处：
- [.github/workflows/staging-publish-image.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml)

#### `staging-publish-frontend.yml`

发布 Auto Ontology Next.js 前端 Docker 镜像。

**触发器：**
*   `workflow_dispatch`（手动触发，带有可选的`tag`输入）。 [.github/workflows/staging-publish-frontend.yml:17-21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-frontend.yml#L17-L21)
*   当`frontend/**`或`.github/workflows/staging-publish-frontend.yml`发生变化时，`push`到`main`或`feat/astra-nightly-deploy`分支。 [.github/workflows/staging-publish-frontend.yml:22-26](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-frontend.yml#L22-L26)

**环境变量**：
*   `IMAGE`: `nvcr.io/nvstaging/gsf/auto-ontology-frontend`. [.github/workflows/staging-publish-frontend.yml:28-31](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-frontend.yml#L28-L31)
*   `PYTHON_API_URL`：`http://auto-ontology:3001`（烘焙为Next.js重写）。 [.github/workflows/staging-publish-frontend.yml:33-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-frontend.yml#L33-L35)

**工作：`publish-frontend`**：
*   **目的**：构建`linux/amd64`前端图像并将其推送到`nvcr.io`。
*   **步骤**：与`staging-publish-image.yml`类似，但使用`frontend/Dockerfile`并将`PYTHON_API_URL`作为构建参数传递。 [.github/workflows/staging-publish-frontend.yml:37-106](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-frontend.yml#L37-L106)

源码出处：
- [.github/workflows/staging-publish-frontend.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-frontend.yml)

#### `staging-publish-mcp.yml`

发布Auto Ontology MCP服务器Docker镜像。

**触发器：**
*   `workflow_dispatch`（手动触发，带有可选的`tag`输入）。 [.github/workflows/staging-publish-mcp.yml:12-16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-mcp.yml#L12-L16)
*   当`mcp/**`或`.github/workflows/staging-publish-mcp.yml`发生变化时，`push`到`main`或`feat/astra-nightly-deploy`分支。 [.github/workflows/staging-publish-mcp.yml:17-21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-mcp.yml#L17-L21)

**环境变量**：`IMAGE`设置为`nvcr.io/nvstaging/gsf/auto-ontology-mcp`。 [.github/workflows/staging-publish-mcp.yml:23-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-mcp.yml#L23-L24)

**工作：`publish-mcp`**：
*   **目的**：构建`linux/amd64` MCP 镜像并将其推送到`nvcr.io`。
*   **步骤**：与其他暂存发布工作流程类似，但使用`mcp/Dockerfile`和`context: ./mcp`。 [.github/workflows/staging-publish-mcp.yml:27-84](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-mcp.yml#L27-L84)

源码出处：
- [.github/workflows/staging-publish-mcp.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-mcp.yml)
- [mcp/Dockerfile](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/Dockerfile)

#### `staging-publish-chart.yml`

将 Auto Ontology Helm Chart发布为 OCI 工件。

**触发器：**
*   `workflow_dispatch`（手动触发，带有可选的`version`输入）。 [.github/workflows/staging-publish-chart.yml:13-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L13-L17)
*   当`helm/auto-ontology/**`发生变化时，`push`到`main`分支。 [.github/workflows/staging-publish-chart.yml:18-21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L18-L21)

**环境变量**：
*   `CHART_DIR`: `helm/auto-ontology`. [.github/workflows/staging-publish-chart.yml:23-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L23-L24)
*   `OCI_REPO`: `oci://nvcr.io/nvstaging/gsf`. [.github/workflows/staging-publish-chart.yml:25-29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L25-L29)

**工作：`publish-chart`**：
*   **目的**：将Helm图表打包并推送到`nvcr.io`。
*   **步骤**：
    *   结帐代码。 [.github/workflows/staging-publish-chart.yml:35-38](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L35-L38)
    *   设置 Helm (v3.16.4)。 [.github/workflows/staging-publish-chart.yml:40-43](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L40-L43)
    *   计算图表版本：默认为`<Chart base>-stg.<timestamp>`或使用`workflow_dispatch`输入。 [.github/workflows/staging-publish-chart.yml:45-55](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L45-L55)
    *   使用 `helm lint` 的 Lint 图表。 [.github/workflows/staging-publish-chart.yml:57-58](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L57-L58)
    *   使用 `NGC_API_KEY` 秘密登录`nvcr.io`。 [.github/workflows/staging-publish-chart.yml:60-63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L60-L63)
    *   使用`helm package`和`helm push`打包并推送图表。 [.github/workflows/staging-publish-chart.yml:65-71](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L65-L71)
    *   总结已发布的图表详细信息。 [.github/workflows/staging-publish-chart.yml:73-75](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml#L73-L75)

源码出处：
- [.github/workflows/staging-publish-chart.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml)

```mermaid
graph TD
    subgraph Staging Publish Workflows
        A["推至main/feat/astra-nightly-deploy或workflow_dispatch"] --> B{"组件改变了？"};

        B -- "auto_ontology/**，Dockerfile" --> C1["staging-publish-image.yml"];
        C1 --> C1a["计算图像标签"];
        C1a --> C1b["登录nvcr.io"];
        C1b --> C1c["构建并推送自动本体镜像"];

        B -- "前端/**" --> C2["staging-publish-frontend.yml"];
        C2 --> C2a["计算图像标签"];
        C2a --> C2b["登录nvcr.io"];
        C2b --> C2c["构建并推送自动本体前端镜像"];

        B -- "mcp/**" --> C3["staging-publish-mcp.yml"];
        C3 --> C3a["计算图像标签"];
        C3a --> C3b["登录nvcr.io"];
        C3b --> C3c["构建并推送 auto-ontology-mcp 镜像"];

        B -- "helm/auto-ontology/**" --> C4["staging-publish-chart.yml"];
        C4 --> C4a["计算图表版本"];
        C4a --> C4b["Lint 图表"];
        C4b --> C4c["登录nvcr.io"];
        C4c --> C4d["包装及推舵图"];
    end
```
**图：暂存发布工作流程概述**
源码出处：
- [.github/workflows/staging-publish-image.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-image.yml)
- [.github/workflows/staging-publish-frontend.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-frontend.yml)
- [.github/workflows/staging-publish-mcp.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-mcp.yml)
- [.github/workflows/staging-publish-chart.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/staging-publish-chart.yml)

### 发布工作流程

该项目还包括正式版本的工作流程，例如`release-docker.yml`和`release-helm.yml`。这些通常通过`workflow_dispatch`手动触发或通过工作流程dispatch/reuse合约调用（e.g.，`release-docker.yml`支持`workflow_call`）[.github/workflows/release-docker.yml:49-76](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L49-L76)，处理多平台图像构建（`linux/amd64`，`linux/arm64`）[.github/workflows/release-docker.yml:80-81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L80-L81)和使用可重用操作 [.github/workflows/release-docker.yml:99-104](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L99-L104)确定版本。

### 发布 Docker 工作流程 (`release-docker.yml`)

`release-docker.yml` 工作流程跨多个架构（`linux/amd64`、`linux/arm64`）为后端、前端和 MCP 组件构建生产发布映像。

**触发器：**
*   `workflow_dispatch` 具有版本覆盖、源参考、目标注册表、试运行模式和标签覆盖保护选项。 [.github/workflows/release-docker.yml:20-47](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L20-L47)
*   `workflow_call` 用于通过父发布管道进行编排。 [.github/workflows/release-docker.yml:49-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L49-L78)

**工作：**

1.  **`determine-version`**:
    *   **用途**：使用`.github/actions/determine-release-version`从分支名称或手动输入中提取或验证目标发布版本。 [.github/workflows/release-docker.yml:87-104](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L87-L104)
2.  **`build-and-publish`**:
    *   **目的**：跨 `auto-ontology`、`auto-ontology-frontend` 和 `auto-ontology-mcp` 进行矩阵驱动构建。 [.github/workflows/release-docker.yml:105-126](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L105-L126)
    *   **步骤**：
        *   可用磁盘空间和结账代码。 [.github/workflows/release-docker.yml:132-143](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L132-L143)
        *   通过 `.github/actions/setup-docker-buildx` 设置 Docker Buildx。 [.github/workflows/release-docker.yml:144-148](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L144-L148)
        *   使用`.github/actions/docker-login-ngc`登录NGC注册表。 [.github/workflows/release-docker.yml:150-155](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L150-L155)
        *   检查标签冲突，除非 `overwrite` 或 `dry-run` 处于活动状态。 [.github/workflows/release-docker.yml:156-164](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L156-L164)
        *   使用 `docker buildx build` 构建并推送多平台镜像。 [.github/workflows/release-docker.yml:166-179](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L166-L179)

源码出处：
- [.github/workflows/release-docker.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml)

### 复合动作

该项目将可重用的步骤序列封装成复合操作（例如 `.github/actions/setup-docker-buildx/action.yml` [.github/workflows/release-docker.yml:144-148](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L144-L148)、`determine-release-version` [.github/workflows/release-docker.yml:101-104](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L101-L104) 和 `docker-login-ngc` [.github/workflows/release-docker.yml:152-155](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-docker.yml#L152-L155)），以提高发布和暂存工作流程的一致性并减少重复。
