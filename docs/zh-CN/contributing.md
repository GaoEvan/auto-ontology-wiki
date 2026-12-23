# 1.2 仓库布局与贡献流程

[目录](../../README.md) · [上一章：快速入门与本地开发](./getting-started.md) · [下一章：后端平台（auto_ontology）](./backend.md)

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.coderabbit.yaml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.coderabbit.yaml)
- [.cursor/rules/frontend-formatting.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.cursor/rules/frontend-formatting.md)
- [.github/CODEOWNERS](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/CODEOWNERS)
- [AGENTS.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/AGENTS.md)
- [CLAUDE.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md)
- [CONTRIBUTING.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CONTRIBUTING.md)
- [frontend/CLAUDE.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/CLAUDE.md)
- [skills/nvidia-ontology-management/BENCHMARK.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/BENCHMARK.md)
- [skills/nvidia-ontology-management/skill-card.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/skill-card.md)
- [skills/nvidia-ontology-management/skill.oms.sig](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/skill.oms.sig)
- [skills/nvidia-ontology-query/BENCHMARK.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/BENCHMARK.md)
- [skills/nvidia-ontology-query/skill-card.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/skill-card.md)
- [skills/nvidia-ontology-query/skill.oms.sig](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/skill.oms.sig)
- [skills/nvidia-ontology-setup/BENCHMARK.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/BENCHMARK.md)
- [skills/nvidia-ontology-setup/skill-card.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/skill-card.md)
- [skills/nvidia-ontology-setup/skill.oms.sig](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/skill.oms.sig)

</details>

## 目的和范围

本页面定义了`NVIDIA/auto-ontology`仓库的结构布局，详细介绍了其核心包（`auto_ontology`、`frontend`、`mcp`、`helm`、`skills`）、工程约定、`CLAUDE.md`和`AGENTS.md`的约束以及审核和贡献工作流程由持续集成和代码所有者强制执行。

源码出处： [CLAUDE.md:7-13](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L7-L13), [AGENTS.md:7-16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/AGENTS.md#L7-L16)

---

## 软件包与模块分布图

该仓库分为不同的子目录，分隔 Python 后端、Next.js 前端、模型上下文协议 (MCP) 服务器、Kubernetes 配置和智能体技能包。

<p><a href="./figures/contributing/01.svg?raw=1"><img src="./figures/contributing/01.svg" alt="将系统子系统链接到源目录和执行边界的高级包映射。（链接到原图）" width="700"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/contributing/01.svg?raw=1"><img src="./figures/contributing/01.svg" alt="将系统子系统链接到源目录和执行边界的高级包映射。" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/contributing/01.svg?raw=1)

</details>

*图 1：将系统子系统链接到源目录和执行边界的高级包映射。*

源码出处： [CLAUDE.md:7-13](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L7-L13), [AGENTS.md:7-32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/AGENTS.md#L7-L32)

---

## 编码约定和强制标准

Auto Ontology 在 Python 后端和 Next.js 前端强制执行严格的编码规则和架构模式。

### 后端标准 (`auto_ontology`)
* **数据访问层：** 所有查询均使用 SQLAlchemy Core 执行（无 ORM）； `auto_ontology/dal/schema.py` 充当模式 [CLAUDE.md:33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L33) 的单一事实来源。
* **迁移：** 数据库模式变更必须经过 Alembic 修订 (`uv run alembic revision --autogenerate -m "..."`) [CLAUDE.md:33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L33)。禁止手动编辑应用的迁移 [CLAUDE.md:33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L33)。
* **API 路由：** 所有路由都位于 `/api/` 前缀下，在 `auto_ontology/server/datasources/router.py` 等模块中实现，并在 `service.py` [CLAUDE.md:36](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L36) 中处理编排。
* **类型安全和处理程序：** 所有函数签名 [CLAUDE.md:37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L37) 都需要类型提示。异常处理程序使用普通的 `def` 而不是 `async def` [CLAUDE.md:38](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L38)。
* **检查和格式化：** 通过 `ruff check` 和 `ruff format` [CLAUDE.md:34](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L34) 强制执行。

### 前端标准 (`frontend`)
* **框架：** Next.js 16（React 19，TypeScript严格模式）[frontend/CLAUDE.md:11](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/CLAUDE.md#L11)；[frontend/CLAUDE.md:16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/CLAUDE.md#L16)。
* **API通信：** HTTP调用必须通过`frontend/api/requests.ts`中的集中包装器，而不是直接`axios`或`fetch`调用 [frontend/CLAUDE.md:17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/CLAUDE.md#L17)。
* **样式和组件：** Tailwind CSS 4 专用；禁止使用内联样式和单独的组件 CSS 文件 [frontend/CLAUDE.md:15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/CLAUDE.md#L15)。组件被写成箭头函数 [frontend/CLAUDE.md:14](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/CLAUDE.md#L14)。
* **格式化：** Prettier 格式化通过 CI 检查 [frontend/CLAUDE.md:12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/CLAUDE.md#L12) 进行验证。

<p><a href="./figures/contributing/02.svg?raw=1"><img src="./figures/contributing/02.svg" alt="验证流程展示了从本地执行到代码验证的质量关卡。（链接到原图）" width="590"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/contributing/02.svg?raw=1"><img src="./figures/contributing/02.svg" alt="验证流程展示了从本地执行到代码验证的质量关卡。" width="723"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/contributing/02.svg?raw=1)

</details>

*图 2：验证流程展示了从本地执行到代码验证的质量关卡。*

源码出处： [CLAUDE.md:31-39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L31-L39), [frontend/CLAUDE.md:9-18](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/CLAUDE.md#L9-L18)

---

## 访问控制和治理 (`CODEOWNERS`)

仓库访问控制、审查要求和合并权限由 `.github/CODEOWNERS` 管理。

* **全局代码所有者：** 自动向全局所有者组请求仓库范围的代码审查 [.github/CODEOWNERS:5-12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/CODEOWNERS#L5-L12)：
  * `@yuvalshkolar` [.github/CODEOWNERS:12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/CODEOWNERS#L12)
  * `@tomer-levin-nv` [.github/CODEOWNERS:12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/CODEOWNERS#L12)
  * `@liavnave` [.github/CODEOWNERS:12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/CODEOWNERS#L12)
  * `@liofnv` [.github/CODEOWNERS:12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/CODEOWNERS#L12)
* **合并策略：** 主分支规则集要求至少一项批准审查*和*来自代码所有者 [.github/CODEOWNERS:6-7](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/CODEOWNERS#L6-L7)的明确签字。作者无法批准自己的拉取请求 [.github/CODEOWNERS:8-9](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/CODEOWNERS#L8-L9)。

源码出处： [.github/CODEOWNERS:1-12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/CODEOWNERS#L1-L12)

---

## 贡献和审查自动化

贡献生命周期依赖于提交前在本地运行的测试、持续集成检查和自动化 AI 代码审查配置。

### 外部贡献政策
根据`CONTRIBUTING.md`，该项目目前不接受外部贡献；从维护团队外部提交的问题和 PR 不会被审查或合并 [CONTRIBUTING.md:9-13](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CONTRIBUTING.md#L9-L13)。

### 提交前的本地检查命令
在打开拉取请求之前，维护人员运行与 CI 门匹配的本地验证脚本 [CLAUDE.md:52-60](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L52-L60)：

| 验证目标 | 命令 | 目的 |
| --- | --- | --- |
| **后端 Linting** | `uv run ruff check auto_ontology/ && uv run ruff format --check auto_ontology/` | 验证 Python 样式和格式规则 [CLAUDE.md:57](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L57) |
| **后端测试** | `uv run pytest auto_ontology dev_tools -q` | 执行 pytest 套件 [CLAUDE.md:58](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L58) |
| **OpenAPI 漂移** | `uv run python -m dev_tools.generate_backend_openapi` | 防止 `docs/openapi/` [CLAUDE.md:59](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L59) 中过时的 OpenAPI 规格 |
| **前端套件** | `cd frontend && npx prettier --check . && pnpm lint && pnpm build` | 验证 Prettier 格式、ESLint 规则和生产版本 [CLAUDE.md:60](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L60) |

### CodeRabbit 配置
自动代码审查是通过 `.coderabbit.yaml` 配置的，利用 `chill` 审查配置文件 [.coderabbit.yaml:23](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.coderabbit.yaml#L23)。 CodeRabbit绕过冗余的linter检查（因为`ruff`和`prettier`在CI中运行），并专注于设计模式、模式完整性、数据安全性以及对`CLAUDE.md`[.coderabbit.yaml:8-18](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.coderabbit.yaml#L8-L18)中指定的规则的遵守。

源码出处： [CONTRIBUTING.md:9-31](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CONTRIBUTING.md#L9-L31), [CLAUDE.md:52-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CLAUDE.md#L52-L66), [.coderabbit.yaml:6-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.coderabbit.yaml#L6-L35)
