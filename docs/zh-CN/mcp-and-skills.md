# 4.3 MCP 服务与智能体技能

[目录](../../README.md) · [上一章：身份验证、授权与单点登录](./auth-and-sso.md) · [下一章：构建、部署与运维](./operations.md)

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.github/CODEOWNERS](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/CODEOWNERS)
- [CONTRIBUTING.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CONTRIBUTING.md)
- [docs/mcp.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md)
- [mcp/README.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/README.md)
- [mcp/tests/test_chat.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_chat.py)
- [mcp/tests/test_config.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_config.py)
- [mcp/tests/test_readiness.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_readiness.py)
- [mcp/tests/test_server.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_server.py)
- [skills/nvidia-ontology-management/BENCHMARK.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/BENCHMARK.md)
- [skills/nvidia-ontology-management/SKILL.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/SKILL.md)
- [skills/nvidia-ontology-management/references/write-api.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/references/write-api.md)
- [skills/nvidia-ontology-management/skill-card.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/skill-card.md)
- [skills/nvidia-ontology-management/skill.oms.sig](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/skill.oms.sig)
- [skills/nvidia-ontology-query/BENCHMARK.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/BENCHMARK.md)
- [skills/nvidia-ontology-query/SKILL.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/SKILL.md)
- [skills/nvidia-ontology-query/references/stack.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/references/stack.md)
- [skills/nvidia-ontology-query/skill-card.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/skill-card.md)
- [skills/nvidia-ontology-query/skill.oms.sig](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/skill.oms.sig)
- [skills/nvidia-ontology-setup/BENCHMARK.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/BENCHMARK.md)
- [skills/nvidia-ontology-setup/SKILL.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/SKILL.md)
- [skills/nvidia-ontology-setup/skill-card.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/skill-card.md)
- [skills/nvidia-ontology-setup/skill.oms.sig](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/skill.oms.sig)

</details>

本页详细介绍了 Auto Ontology 的模型上下文协议 (MCP) 服务器 (`auto-ontology-mcp`)、其配置、准备情况检查、聊天工具和 单元测试和集成测试。它还涵盖智能体技能包（`nvidia-ontology-setup`、`nvidia-ontology-query`、`nvidia-ontology-management`）及其技能卡、参考文档和评估基准结果。

## Auto Ontology MCP 服务器架构

`auto-ontology-mcp`服务器是一个FastMCP Python应用程序，它通过模型上下文协议 [docs/mcp.md:7-12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L7-L12)公开自动本体API。它充当公共 Auto Ontology API 的 HTTP 客户端，不维护数据库凭证、模型配置或独立服务凭证 [docs/mcp.md:16-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L16-L17)。相反，权限检查和用户身份验证直接从Next.js前端网关层 [docs/mcp.md:20-27](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L20-L27)继承。

<p><a href="./figures/mcp-and-skills/01.svg?raw=1"><img src="./figures/mcp-and-skills/01.svg" alt="Auto Ontology MCP 服务器架构（链接到原图）" width="512"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/mcp-and-skills/01.svg?raw=1"><img src="./figures/mcp-and-skills/01.svg" alt="Auto Ontology MCP 服务器架构" width="560"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/mcp-and-skills/01.svg?raw=1)

</details>

**图：MCP 服务器请求流程**

源码出处： [docs/mcp.md:16-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L16-L24)

### 安装与配置

MCP 服务器独立打包在 `mcp/` 目录 [mcp/pyproject.toml:5-6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/pyproject.toml#L5-L6) 下，具有最小的依赖占用空间（`fastmcp`、`httpx`、`pydantic`、`python-dotenv`）[mcp/pyproject.toml:19-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/pyproject.toml#L19-L24)。它可以通过 `uvx` 直接从仓库源调用：

```sh
uvx --from "git+https://github.com/NVIDIA/auto-ontology.git#subdirectory=mcp" auto-ontology-mcp
```
[docs/mcp.md:44-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L44-L46)

唯一需要的配置变量是 `AUTO_ONTOLOGY_API_URL`，指向公共部署 URL [docs/mcp.md:37-38](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L37-L38)（e.g.、`http://localhost:3000` 对于本地 Docker 堆栈 [docs/mcp.md:110-111](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L110-L111)）。

源码出处： [docs/mcp.md:37-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L37-L46), [docs/mcp.md:110-111](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L110-L111), [mcp/pyproject.toml:5-6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/pyproject.toml#L5-L6), [mcp/pyproject.toml:19-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/pyproject.toml#L19-L24)

### 身份验证和以指定用户身份操作

MCP服务器依赖Auto Ontology作为其授权服务器 [docs/mcp.md:81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L81)。客户端自行注册 Auto Ontology，无需预先配置客户端 ID 或密钥 [docs/mcp.md:82-85](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L82-L85)。

当客户端连接到`/mcp`端点 [docs/mcp.md:59-65](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L59-L65)时，它通过标准OAuth重定向 [docs/mcp.md:71-74](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L71-L74)处理用户登录。通过查询 Auto Ontology 的 OAuth UserInfo 端点 [docs/mcp.md:92-93](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L92-L93)，验证令牌过期、撤销状态和会话有效性 [docs/mcp.md:93-95](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L93-L95)，对每个请求评估不透明承载令牌。令牌原封不动地向上游转发，确保通过 MCP 服务器执行的操作严格按照经过身份验证的用户 [mcp/tests/test_server.py:204-213](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_server.py#L204-L213) 的权限执行。

源码出处： [docs/mcp.md:59-65](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L59-L65), [docs/mcp.md:71-75](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L71-L75), [docs/mcp.md:81-95](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L81-L95), [mcp/tests/test_server.py:204-213](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_server.py#L204-L213)

## MCP 工具和自然语言映射

MCP 服务器公开了一组在 `mcp/auto_ontology_mcp/tools.py` [skills/nvidia-ontology-query/SKILL.md:54-56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/SKILL.md#L54-L56) 中定义的精选只读工具。这些工具将自然语言提示映射到后端网关上的特定 API 端点。

<p><a href="./figures/mcp-and-skills/02.svg?raw=1"><img src="./figures/mcp-and-skills/02.svg" alt="MCP 工具和自然语言映射（链接到原图）" width="700"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/mcp-and-skills/02.svg?raw=1"><img src="./figures/mcp-and-skills/02.svg" alt="MCP 工具和自然语言映射" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/mcp-and-skills/02.svg?raw=1)

</details>

**图表：核心 MCP 工具的自然语言到代码实体映射**

源码出处： [docs/mcp.md:131-139](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L131-L139), [docs/mcp.md:151-156](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L151-L156)

### MCP 对外提供的工具

服务器发布了以下精选阅读工具 [docs/mcp.md:129-140](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L129-L140)：

| 工具名称 | 目的/后端交互 |
| --- | --- |
| `ask_question` | 执行 `POST /api/chat/completions` 以运行完整文本转 SQL 代理，返回结构化答案、SQL 和行（上限为 100 行）[docs/mcp.md:131](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L131)、[docs/mcp.md:151-159](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L151-L159)。 |
| `check_answerable` | 通过 `POST /api/question-entity-coverage` [docs/mcp.md:132](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L132) 在执行查询前进行覆盖评估。 |
| `check_readiness` | 验证编译的语义层和实时数据库连接 [docs/mcp.md:132](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L132)、[skills/nvidia-ontology-query/SKILL.md:61](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/SKILL.md#L61)。 |
| `search_terms` | 通过 `GET /api/terms` [docs/mcp.md:134](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L134) 搜索业务术语表。 |
| `get_term` | 通过 `GET /api/terms/{term_id}` [docs/mcp.md:135](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L135) 检索单个术语元数据。 |
| `get_term_columns` | 通过 `GET /api/terms/{term_id}/column-attributes` [docs/mcp.md:136](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L136) 将术语映射到物理列。 |
| `get_term_sql_attributes` | 检索术语 [docs/mcp.md:137](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L137) 的派生 SQL 属性。 |
| `get_sql_attribute` | 通过`GET /api/sql-attributes/{sql_attribute_id}`[docs/mcp.md:138](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L138)获取一个SQL属性表达式。 |
| `describe_table` | 通过 `GET /api/exploration/tables/{table_id}/details` [docs/mcp.md:139](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L139) 组合表列、相关术语和 SQL 属性。 |

源码出处： [docs/mcp.md:129-140](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L129-L140), [docs/mcp.md:151-159](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L151-L159), [skills/nvidia-ontology-query/SKILL.md:61](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/SKILL.md#L61)

<p><a href="./figures/mcp-and-skills/03.svg?raw=1"><img src="./figures/mcp-and-skills/03.svg" alt="MCP 对外提供的工具（链接到原图）" width="590"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/mcp-and-skills/03.svg?raw=1"><img src="./figures/mcp-and-skills/03.svg" alt="MCP 对外提供的工具" width="814"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/mcp-and-skills/03.svg?raw=1)

</details>

**图：语义探索工具映射**

源码出处： [docs/mcp.md:136-139](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md#L136-L139)

### 测试套件

`mcp/tests/`下的MCP测试套件验证服务器合规性和行为：
*   `test_server.py`：验证工具过滤（`CURATED`加上手写的`ask_question`和`check_readiness`）、描述存在、模式输出属性（`answer`、`sql`、`rows`）、服务器握手version/icon序列化和令牌转发 [mcp/tests/test_server.py:62-213](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_server.py#L62-L213)。
*   `test_readiness.py`：练习`check_readiness`场景。
*   `test_chat.py`：验证聊天流和错误处理。
*   `test_config.py`：验证配置解析和环境默认值。

源码出处： [mcp/tests/test_server.py:62-213](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_server.py#L62-L213), [mcp/tests/test_readiness.py:1-1](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_readiness.py#L1), [mcp/tests/test_chat.py:1-1](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_chat.py#L1), [mcp/tests/test_config.py:1-1](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/tests/test_config.py#L1)

## 智能体技能包

Auto Ontology 提供了三个结构化智能体技能包，旨在指导开发人员和 AI 工具交互。每个包都包含一个 `SKILL.md` 文件、元数据 `skill-card.md` 和严格的基准遥测 (`BENCHMARK.md`)。

### 1. `nvidia-ontology-setup`

*   **目的：** 通过 Helm（官方方法）、Docker Compose、开发人员工作流程（`--dev`、`--ds`）和 MCP 附件 [skills/nvidia-ontology-setup/SKILL.md:3-6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/SKILL.md#L3-L6) 进行安装、启动和故障排除。
*   **关键工作流程：** 在执行安装序列 [skills/nvidia-ontology-setup/SKILL.md:45-57](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/SKILL.md#L45-L57) 之前提示输入目标基础架构、NVIDIA NIM 密钥 (`DEFAULT_MODELS_API_KEY`)、引导管理凭据和数据库连接字符串。
*   **评估：** 在隔离的 Kubernetes 沙盒 Pod 中针对无技能基准测试了 10 个评估任务，证明了正确性和有效性的显着提升 [skills/nvidia-ontology-setup/skill-card.md:51-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/skill-card.md#L51-L78)。

源码出处： [skills/nvidia-ontology-setup/SKILL.md:3-6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/SKILL.md#L3-L6), [skills/nvidia-ontology-setup/SKILL.md:45-57](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/SKILL.md#L45-L57), [skills/nvidia-ontology-setup/skill-card.md:51-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/skill-card.md#L51-L78)

### 2. `nvidia-ontology-query`

*   **目的：** 查询 Auto Ontology，验证语义层覆盖范围，并验证生成的 SQL、行计数、截断标志和自然语言回答 [skills/nvidia-ontology-query/SKILL.md:3-6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/SKILL.md#L3-L6)。
*   **关键工作流程：** 按照序列 `check_readiness` $\rightarrow$ `search_terms` $\rightarrow$ `check_answerable` $\rightarrow$ `ask_question` 强制执行 MCP 优先读取操作，并使用经过身份验证的 Next.js REST 网关(`/api/chat/completions`) 作为后备 [skills/nvidia-ontology-query/SKILL.md:54-65](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/SKILL.md#L54-L65)。
*   **评估：** 以 13 项积极任务为基准，克劳德代码实现 100.0% 正确率（较基线提升 +52.3 点）[skills/nvidia-ontology-query/skill-card.md:21-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/skill-card.md#L21-L78)。

源码出处： [skills/nvidia-ontology-query/SKILL.md:3-6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/SKILL.md#L3-L6), [skills/nvidia-ontology-query/SKILL.md:54-65](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/SKILL.md#L54-L65), [skills/nvidia-ontology-query/skill-card.md:21-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query/skill-card.md#L21-L78)

### 3. `nvidia-ontology-management`

*   **用途：** 语义模型创作、模式属性编辑、批量 import/export（`POST /api/model/export`、`POST /api/model/import`）和受监管的发布 [skills/nvidia-ontology-management/SKILL.md:3-5](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/SKILL.md#L3-L5)。
*   **关键工作流程：** 对 MCP 工具实施只读限制，同时通过具有 `catalog:edit` 权限、验证检查 (`POST /api/sql-attributes/validate`) 和编译跟踪 (`GET /api/semantic-compilation/status`) [skills/nvidia-ontology-management/SKILL.md:42-89](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/SKILL.md#L42-L89) 的Next.js 网关路由写入操作。
*   **评估：** 使用 Claude Code 和 Codex 对 13 项任务进行评估，显示正确性大幅提升（Claude Code +70.8 分）[skills/nvidia-ontology-management/skill-card.md:21-79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/skill-card.md#L21-L79)。

源码出处： [skills/nvidia-ontology-management/SKILL.md:3-5](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/SKILL.md#L3-L5), [skills/nvidia-ontology-management/SKILL.md:42-89](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/SKILL.md#L42-L89), [skills/nvidia-ontology-management/skill-card.md:21-79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management/skill-card.md#L21-L79)
