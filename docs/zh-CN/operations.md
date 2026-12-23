# 5 构建、部署与运维

[目录](../../README.md) · [上一章：MCP 服务与智能体技能](./mcp-and-skills.md) · [下一章：依赖管理与打包](./dependencies.md)

> 英文原文：[Build, Deployment and Operations](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 5 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.github/actions/determine-release-version/action.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/determine-release-version/action.yml)
- [.github/actions/docker-login-ngc/action.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/docker-login-ngc/action.yml)
- [.github/workflows/release-all.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/release-all.yml)
- [DEPLOYMENT.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/DEPLOYMENT.md)
- [THIRD_PARTY_NOTICES.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/THIRD_PARTY_NOTICES.md)
- [dev_tools/README.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/README.md)
- [dev_tools/release_helm_chart.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/release_helm_chart.py)
- [frontend/THIRD_PARTY_NOTICES.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/THIRD_PARTY_NOTICES.md)
- [helm/auto-ontology/templates/NOTES.txt](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/templates/NOTES.txt)
- [mcp/THIRD_PARTY_NOTICES.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/THIRD_PARTY_NOTICES.md)
- [pyproject.toml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml)
- [uv.lock](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/uv.lock)

</details>

本页提供了如何构建、打包和部署 Auto Ontology 项目的高级概述。它涵盖依赖管理、持续集成和持续部署 (CI/CD) 管道、容器化以及使用 Helm Chart的 Kubernetes 部署。有关每个主题的详细信息，请参阅链接的子页面。

## 依赖管理与打包

该项目使用 `uv` 进行 Python 依赖项管理，使用 `pnpm` 进行 JavaScript 依赖项管理。 Python 依赖项在主后端的 `pyproject.toml` [pyproject.toml:5-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L5-L64) 和 MCP 服务器的 `mcp/pyproject.toml` 中定义。锁定文件 `uv.lock` [uv.lock:1-90](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/uv.lock#L1-L90) 和 `mcp/uv.lock` 固定所有传递依赖项的精确版本，以保证可重现的构建。约束和覆盖处理安全漏洞和版本限制 [pyproject.toml:86-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L86-L92)，而第三方通知 (`THIRD_PARTY_NOTICES.md` [THIRD_PARTY_NOTICES.md:7-63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/THIRD_PARTY_NOTICES.md#L7-L63)) 记录上游合规性。

### 依赖管理映射
```mermaid
graph TD
  subgraph NaturalLanguage["自然语言空间"]
    A["Python 包定义"]
    B["锁定传递版本"]
    C["合规性与许可"]
  end
  subgraph CodeSpace["代码实体空间"]
    D["pyproject.toml"]
    E["uv.lock"]
    F["THIRD_PARTY_NOTICES.md"]
  end
  A --> D
  B --> E
  C --> F
```
源码出处： [pyproject.toml:5-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L5-L64), [uv.lock:1-90](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/uv.lock#L1-L90), [pyproject.toml:86-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L86-L92), [THIRD_PARTY_NOTICES.md:7-63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/THIRD_PARTY_NOTICES.md#L7-L63)

详情请参见[依赖管理与打包](./dependencies.md)。

源码出处：
- [uv.lock:1-90](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/uv.lock#L1-L90)
- [pyproject.toml:5-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L5-L64)
- [pyproject.toml:86-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/pyproject.toml#L86-L92)
- [THIRD_PARTY_NOTICES.md:7-63](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/THIRD_PARTY_NOTICES.md#L7-L63)

## CI/CD 流水线

该项目利用GitHub Actions 进行持续集成和交付。 `release-all.yml` `release-all.yml:1-72` 等工作流程编排多组件构建和发布。可重用逻辑封装在复合操作中，包括`determine-release-version`[.github/actions/determine-release-version/action.yml:1-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/determine-release-version/action.yml#L1-L54)和`docker-login-ngc`[.github/actions/docker-login-ngc/action.yml:1-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/docker-login-ngc/action.yml#L1-L28)，确保一致的标记和安全的注册表身份验证。

### CI/CD 管道映射
```mermaid
graph TD
  subgraph NaturalLanguage["自然语言空间"]
    G["发布编排"]
    H["版本解析器操作"]
    I["NGC 注册登录"]
    J["Helm Chart打包器"]
  end
  subgraph CodeSpace["代码实体空间"]
    K["release-all.yml"]
    L[".github/actions/determine-release-version/action.yml"]
    M[".github/actions/docker-login-ngc/action.yml"]
    N["dev_tools/release_helm_chart.py"]
  end
  G --> K
  H --> L
  I --> M
  J --> N
```
源码出处： `release-all.yml:1-72`, [.github/actions/determine-release-version/action.yml:1-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/determine-release-version/action.yml#L1-L54), [.github/actions/docker-login-ngc/action.yml:1-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/docker-login-ngc/action.yml#L1-L28), [dev_tools/release_helm_chart.py:1-55](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/release_helm_chart.py#L1-L55)

详情请参见[CI/CD 流水线](./ci-cd.md)。

源码出处：
- `release-all.yml:1-72`
- [.github/actions/determine-release-version/action.yml:1-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/determine-release-version/action.yml#L1-L54)
- [.github/actions/docker-login-ngc/action.yml:1-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/actions/docker-login-ngc/action.yml#L1-L28)
- [dev_tools/release_helm_chart.py:1-55](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/release_helm_chart.py#L1-L55)

## 容器、Helm 与迁移

应用程序组件使用 Docker 进行容器化（`Dockerfile`、`frontend/Dockerfile`）。本地开发环境通过 `dev_tools/setup_env.sh` [dev_tools/README.md:15-83](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/README.md#L15-L83) 进行管理，提供带有 Postgres、pgAdmin 和摄取服务的容器化拓扑。对于 Kubernetes，该项目在 `helm/auto-ontology/` [dev_tools/README.md:147-148](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/README.md#L147-L148) 下提供了 Helm Chart，并通过 `dev_tools/release_helm_chart.py` [dev_tools/release_helm_chart.py:1-55](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/release_helm_chart.py#L1-L55) 自动发布图表。数据库架构和迁移由 Alembic 和 Prisma 管理。

### 部署流程到登台

暂存环境使用 GitOps 模型，其中容器映像和 Helm Chart被推送到 `nvcr.io/nvstaging`，然后自动更新到部署配置仓库。

#### 分阶段部署架构
```mermaid
flowchart LR
  subgraph GitHub["GitHub - NVIDIA/auto-ontology（源+构建）"]
    A[staging-publish-image.yml<br/>backend/ingestion image]
    F[staging-publish-frontend.yml<br/>frontend image]
    C[staging-publish-chart.yml<br/>Helm chart]
  end
  NVCR[(nvcr.io/nvidia/auto-ontology)]
  subgraph GitLab["GitLab - auto-ontology/auto-ontology-demo-deploy（部署）"]
    R[ci/roll-stg.sh<br/>nightly schedule]
    V[deployment/stg/values.yaml<br/>umbrella Helm chart]
    W[build-wwi-seed<br/>seed image]
  end
  ARGO[ArgoCD on pdx04]
  A --> NVCR
  F --> NVCR
  C --> NVCR
  W --> NVCR
  NVCR -->|解析最新的 stg.* 摘要| R
  R -->|编辑+推送主| V
  V -->|自动同步 ~3 分钟| ARGO
```
源码出处： [DEPLOYMENT.md:59-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/DEPLOYMENT.md#L59-L69)

详情请参见[容器、Helm 与迁移](./containers-and-helm.md)。

源码出处：
- [dev_tools/README.md:15-148](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/README.md#L15-L148)
- [dev_tools/release_helm_chart.py:1-55](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/release_helm_chart.py#L1-L55)
- [DEPLOYMENT.md:59-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/DEPLOYMENT.md#L59-L69)
