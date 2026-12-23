# 2.1 FastAPI 服务与路由

[目录](../../README.md) · [上一章：后端平台（auto_ontology）](./backend.md) · [下一章：数据访问层（DAL）与模式](./data-access.md)

> 英文原文：[FastAPI Server and Routers](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 2.1 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [auto_ontology/dal/custom_analyses.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/custom_analyses.py)
- [auto_ontology/dal/pql_analyses.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pql_analyses.py)
- [auto_ontology/dal/search.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/search.py)
- [auto_ontology/dal/sql_fragments.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/sql_fragments.py)
- [auto_ontology/dal/tests/test_search.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/test_search.py)
- [auto_ontology/server/chat/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/chat/router.py)
- [auto_ontology/server/custom_analyses/service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/custom_analyses/service.py)
- [auto_ontology/server/pql_analyses/service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/pql_analyses/service.py)
- [auto_ontology/server/responses.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/responses.py)
- [auto_ontology/server/rules/service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/rules/service.py)
- [auto_ontology/server/rules/tests/test_service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/rules/tests/test_service.py)
- [auto_ontology/server/search/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/search/router.py)
- [auto_ontology/server/search/service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/search/service.py)
- [auto_ontology/server/search/tests/test_service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/search/tests/test_service.py)
- [auto_ontology/server/tags/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py)
- [auto_ontology/server/tags/tests/test_router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/tests/test_router.py)
- [auto_ontology/server/users/__init__.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/__init__.py)
- [auto_ontology/server/users/tests/test_owners.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/users/tests/test_owners.py)
- [frontend/app/api/tags/[tag_id]/targets/[target_type]/[item_id]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/tags/%5Btag_id%5D/targets/%5Btarget_type%5D/%5Bitem_id%5D/route.ts)
- [frontend/app/api/tags/[tag_id]/targets/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/tags/%5Btag_id%5D/targets/route.ts)
- [frontend/app/api/terms/[term_id]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/terms/%5Bterm_id%5D/route.ts)
- [frontend/lib/owners.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/owners.ts)

</details>

## 目的和范围

本页记录了FastAPI后端服务器架构、入口点约定、路由模块（`chat`、`datasources`、`terms`、`tags`、`rules`、`search`、`zones`、`exploration`、 `model_interchange`、`pql/custom analyses`)、`auto-ontology`仓库 [auto_ontology/server/tags/router.py:1-30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L1-L30)、[auto_ontology/server/model_interchange/router.py:1-25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/router.py#L1-L25)、[auto_ontology/dal/search.py:1-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/search.py#L1-L35)`. The FastAPI application acts as the synchronous and streaming API layer bridging the Next.js frontend, Model Context Protocol (MCP) server, and agent skills to the SQLAlchemy Data Access Layer (DAL) and LangGraph compilation/retrieval pipeline [auto_ontology/server/chat/router.py:5-70](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/chat/router.py#L5-L70)`的响应模型、分页模式和身份标头解析。

源码出处： [auto_ontology/server/tags/router.py:1-30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L1-L30), [auto_ontology/server/model_interchange/router.py:1-25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/router.py#L1-L25), [auto_ontology/dal/search.py:1-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/search.py#L1-L35), [auto_ontology/server/chat/router.py:5-70](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/chat/router.py#L5-L70)

---

## FastAPI 请求生命周期和架构

FastAPI服务器初始化路由模块，将中间件应用于事务边界，通过网关标头解析调用者身份，并将执行委托给服务模块或直接DAL函数 [auto_ontology/server/tags/router.py:165-172](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L165-L172)，[auto_ontology/server/identity.py:1-1](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/identity.py#L1)`。

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
    Client["UserClient"]
    end

    subgraph "CodeEntitySpace"
    FastAPIApp["FastAPIAppInstance"]
    IdentityHeader["resolve_internal_user()"]
    Router["APIRouterTagsRouterTagsRouterPy"]
    Validation["TagCreatePydanticSchema"]
    Service["DomainServiceExportModel"]
    DAL["PostgresDalSearchDal"]
    DB[(PostgresPgvectorDB)]
    end

    Client -->|HTTP 请求 + 身份标头| FastAPIApp
    FastAPIApp --> IdentityHeader
    FastAPIApp --> Router
    Router --> Validation
    Validation --> Service
    Validation --> DAL
    Service --> DAL
    DAL --> DB
```
*图 1：FastAPI 请求生命周期将自然语言概念桥接到`resolve_internal_user()`、`auto_ontology/server/tags/router.py` 和 `postgres_dal` 等代码实体。*

源码出处： [auto_ontology/server/tags/router.py:9-26](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L9-L26), [auto_ontology/server/model_interchange/router.py:9-23](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/router.py#L9-L23), [auto_ontology/server/identity.py:1-1](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/identity.py#L1)

---

## 路由器模块图

后端公开了安装在主 FastAPI 应用程序下的几个特定于域的 `APIRouter` 模块。每个模块都拥有其路由逻辑、验证模型以及与 DAL [auto_ontology/server/tags/router.py:28-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L28-L35)、[auto_ontology/server/responses.py:5-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/responses.py#L5-L17)` 的集成点。

| 域模块 | 路由器文件路径 | 核心运营与目的 |
| --- | --- | --- |
| **标签** | `auto_ontology/server/tags/router.py` | 标签的 CRUD (`/tags`)、列出标签目标 (`/tags/{tag_id}/targets`)、受保护的标签检查 (`PII`) [auto_ontology/server/tags/router.py:53-132](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L53-L132)。 |
| **型号互换** | `auto_ontology/server/model_interchange/router.py` | Native Auto Ontology 和 Apache Ossie YAML 模型导入 (`/model/import`) 和导出 (`/model/export`) [auto_ontology/server/model_interchange/router.py:31-103](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/router.py#L31-L103)。 |
| **搜索** | `auto_ontology/server/search/router.py` | 全局搜索（`/search/global-search`）、排名、标记匹配和同义词救援 [auto_ontology/server/search/service.py:5-70](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/search/service.py#L5-L70)。 |
| **规则** | `auto_ontology/server/rules/router.py` | 规则创建、重播搜索查询以生成目标以及基于规则的自动标记 [auto_ontology/server/rules/service.py:5-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/rules/service.py#L5-L37)。 |
| **聊天** | `auto_ontology/server/chat/router.py` | SSE 流式聊天界面、意图处理和LangGraph管道执行 [auto_ontology/server/chat/router.py:5-70](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/chat/router.py#L5-L70)。 |
| **数据源** | `auto_ontology/server/datasources/router.py` | 连接器注册、连接测试和架构同步 [auto_ontology/server/chat/router.py:87-88](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/chat/router.py#L87-L88)。 |
| **条款和属性** | `auto_ontology/server/terms/router.py` | 术语定义、column/SQL属性、认证管理和语义链接 [auto_ontology/server/responses.py:26-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/responses.py#L26-L64)。 |
| **区域** | `auto_ontology/server/zones/router.py` | 区域配置和硬授权安全边界 [auto_ontology/server/responses.py:53-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/responses.py#L53-L64)。 |
| **探索** | `auto_ontology/server/exploration/router.py` | Sigma.js兼容图探索、路径跳跃、节点expansion/grafting[auto_ontology/server/responses.py:28-52](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/responses.py#L28-L52)。 |
| **分析** | `auto_ontology/server/custom_analyses/router.py`, `pql_analyses/router.py` | 自定义 SQL 分析和预测 KumoRFM/PQL 模型计算 [auto_ontology/server/responses.py:30-49](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/responses.py#L30-L49)。 |

源码出处： [auto_ontology/server/tags/router.py:1-30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L1-L30), [auto_ontology/server/model_interchange/router.py:1-25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/router.py#L1-L25), [auto_ontology/dal/search.py:1-60](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/search.py#L1-L60), [auto_ontology/server/responses.py:5-64](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/responses.py#L5-L64)

---

## 路由器实现细节：标签和受保护实体

标签路由器（`auto_ontology/server/tags/router.py`）演示了此代码库中FastAPI端点的标准实践：输入修剪、Pydantic正文验证、分页处理以及严格执行系统管理的约束（例如保护系统`PII`标签）[auto_ontology/server/tags/router.py:133-163](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L133-L163)、[auto_ontology/server/tags/tests/test_router.py:5-10](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/tests/test_router.py#L5-L10)`。

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
    ProtectedTagRequest["UserDeleteOrRenameTagRequest"]
    end

    subgraph "CodeEntitySpace"
    DeleteEndpoint["delete_tagTagIdRouterPy"]
    UpdateEndpoint["update_tagTagIdRouterPy"]
    ModifiableCheck["_modifiable_tagTagIdRouterPy"]
    DalGet["dalGetTagTagIdDalPy"]
    ProtectedCheck["dalIsProtectedTagTagDalPy"]
    PIIValidation["TagMatchesPIINameValidation"]
    Raise403["HTTPException403ProtectedSystemTag"]
    DalDelete["dalDeleteTagTagIdDalPy"]
    end

    ProtectedTagRequest --> DeleteEndpoint
    ProtectedTagRequest --> UpdateEndpoint
    DeleteEndpoint --> ModifiableCheck
    UpdateEndpoint --> ModifiableCheck
    ModifiableCheck --> DalGet
    DalGet --> ProtectedCheck
    ProtectedCheck --> PIIValidation
    PIIValidation -->|真实| Raise403
    PIIValidation -->|假| DalDelete
```
*图2：将标签操作桥接到`delete_tag()`、`_modifiable_tag()`、`dal.is_protected_tag()`等代码符号的流程图。*

### 标签管理中的关键函数和类

- **`_validated_name(raw: str) -> str`**：修剪空格，验证名称非空，并强制使用 `MAX_TAG_NAME_LENGTH`（25 个字符）。如果验证失败 [auto_ontology/server/tags/router.py:133-149](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L133-L149)，则引发 `HTTPException` 并带有状态代码 `400`。
- **`_modifiable_tag(tag_id: str, action: str) -> None`**：通过 DAL 获取标签，如果丢失则返回 `404`。如果 `dal.is_protected_tag(tag)` 返回 true（e.g.，对于 `PII` 标签），则会引发 `403 Forbidden` 错误 [auto_ontology/server/tags/router.py:152-163](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L152-L163)。
- **`list_tags` & `list_tag_targets`**：使用`skip`和`limit`查询参数实现分页，返回包含`data`、`count`、`total`[auto_ontology/server/tags/router.py:53-131](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L53-L131)的字典结构。

源码出处： [auto_ontology/server/tags/router.py:31-163](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L31-L163), [auto_ontology/server/tags/tests/test_router.py:49-72](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/tests/test_router.py#L49-L72)

---

## 响应模型、分页和身份标头

### 分页标准
使用 FastAPI `Query` 定义 [auto_ontology/server/tags/router.py:19-25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L19-L25):
- 跨路由器列出端点遵循统一的分页模式

`skip`：分页偏移量（默认通过`SKIP_QUERY`配置）。
- `limit`：返回的最大项目数（默认通过`LIMIT_QUERY`配置）。当在特定选择器或批量提取上省略时，它会返回所有匹配行并计算`total = len(rows)`，而不执行额外的计数查询 [auto_ontology/server/tags/router.py:68-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L68-L78)`。

```python
@router.get("/tags", response_model=TagPageResponse)
def list_tags(
    query: str | None = Query(default=None, description="Case-insensitive substring filter on the tag name."),
    skip: int = SKIP_QUERY,
    limit: int | None = LIMIT_QUERY,
) -> dict:
    ...
```
*（来源：`auto_ontology/server/tags/router.py`）*

### 身份标头和审核日志记录
变异请求（例如创建标签或模型）从网关身份标头读取作者身份，而不是信任未经验证的请求正文字段。这可确保由 Next.js 前端代理或 Better Auth 处理的经过身份验证的会话正确归因于审核日志 [auto_ontology/server/tags/router.py:165-172](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L165-L172)。

源码出处： [auto_ontology/server/tags/router.py:15-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L15-L24), [auto_ontology/server/tags/router.py:163-172](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/tags/router.py#L163-L172)

---

## 型号交换路由器和服务

模型交换模块（`auto_ontology/server/model_interchange/router.py`和`service.py`）处理原生Auto Ontology和Apache Ossie格式 [auto_ontology/server/model_interchange/router.py:1-25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/router.py#L1-L25)`的YAML序列化和反序列化。

```mermaid
sequenceDiagram
    participant Client as "NextjsRouteHandler"
    participant Router as "model_interchangeRouterPy"
    participant Service as "model_interchangeServicePy"
    participant DAL as "modelInterchangeDal"

    Client->>Router: POST /model/export (ExportRequest)
    Router->>Service: export_model(request)
    Service->>DAL: fetch_export_rows(database_ids)
    DAL-->>Service: 原始目录和语义行
    Service->>Service: assemble_export_document()
    Service-->>Router: YAML 字符串输出
    Router-->>Client: YamlResponse (application/x-yaml)
```
*图 3：说明从 HTTP 请求到 YAML 文件响应的模型导出数据流的序列图。*

### 模型互换中的错误处理
模型交换路由器将序列化、转换和验证异常包装到结构化 HTTP 响应中：
- `UnknownDatabaseIdsError`：映射到 HTTP `422 Unprocessable Entity` [auto_ontology/server/model_interchange/router.py:45-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/router.py#L45-L46)`。
- `AutoOntologyConversionError`：当模型由于不兼容的指标名称重复或多表术语映射 [auto_ontology/server/model_interchange/router.py:47-51](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/router.py#L47-L51)`而无法表示为 Apache Ossie YAML 时引发。
- `ValidationError`：从 Pydantic 模式验证失败中捕获并格式化 [auto_ontology/server/model_interchange/router.py:89-90](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/router.py#L89-L90)。

源码出处： [auto_ontology/server/model_interchange/router.py:31-103](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/router.py#L31-L103), [auto_ontology/server/model_interchange/service.py:159-184](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/model_interchange/service.py#L159-L184)
