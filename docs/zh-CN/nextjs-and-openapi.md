# 4.1 Next.js 路由处理程序与 OpenAPI 生成

[目录](../../README.md) · [上一章：API 接口与集成](./api-and-integrations.md) · [下一章：身份验证、授权与单点登录](./auth-and-sso.md)

> 英文原文：[Next.js Route Handlers and OpenAPI Generation](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 4.1 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.github/workflows/publish-api-docs.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/publish-api-docs.yml)
- [dev_tools/generate_backend_openapi.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/dev_tools/generate_backend_openapi.py)
- [docs/openapi/README.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md)
- [frontend/app/api/acronyms/[id]/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/acronyms/%5Bid%5D/openapi.ts)
- [frontend/app/api/acronyms/[id]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/acronyms/%5Bid%5D/route.ts)
- [frontend/app/api/acronyms/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/acronyms/openapi.ts)
- [frontend/app/api/acronyms/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/acronyms/route.ts)
- [frontend/app/api/analytics/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/openapi.ts)
- [frontend/app/api/connections/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/connections/route.ts)
- [frontend/app/api/connections/source/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/connections/source/route.ts)
- [frontend/app/api/connections/test/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/connections/test/route.ts)
- [frontend/app/api/conversations/[id]/messages/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/messages/openapi.ts)
- [frontend/app/api/conversations/[id]/messages/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/messages/route.ts)
- [frontend/app/api/conversations/[id]/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/openapi.ts)
- [frontend/app/api/conversations/[id]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/route.ts)
- [frontend/app/api/conversations/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/route.ts)
- [frontend/app/api/custom-analyses/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/custom-analyses/route.ts)
- [frontend/app/api/custom-prompts/[id]/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/custom-prompts/%5Bid%5D/openapi.ts)
- [frontend/app/api/custom-prompts/[id]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/custom-prompts/%5Bid%5D/route.ts)
- [frontend/app/api/custom-prompts/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/custom-prompts/route.ts)
- [frontend/app/api/sso-discovery/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sso-discovery/openapi.ts)
- [frontend/app/api/sso-providers/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sso-providers/openapi.ts)
- [frontend/app/api/zones/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/zones/route.ts)
- [frontend/lib/openapiSchemas.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/openapiSchemas.ts)
- [frontend/lib/prisma.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/prisma.ts)
- [frontend/scripts/generate-openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts)
- [frontend/types/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/openapi.ts)

</details>

本页详细介绍了 Auto Ontology 前端中Next.js 路由处理程序的实现，重点关注它们作为公共 API 边缘的角色以及OpenAPI 规范的自动生成。前端的 `frontend/app/api` 目录包含这些处理程序，它们提供各种功能，包括管理对话、首字母缩略词、标签、SQL 属性、配置、分析和模型 import/export. 一个关键方面是用于定义 API 模式的并置 `openapi.ts` 模式和将这些定义合并到全面的 OpenAPI 规范中的 `frontend/scripts/generate-openapi.ts` 脚本。

源码出处：
- [frontend/scripts/generate-openapi.ts:1-21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L1-L21)
- [docs/openapi/README.md:21-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L21-L24)

## Next.js 路由处理程序作为公共 API 边缘

位于`frontend/app/api/**/route.ts`的Next.js路由处理程序构成了汽车本体的公共API表面。与后端服务直接公开其 API 的传统设置不同，Auto Ontology 中的 Python FastAPI 服务仅限于 ClusterIP，这意味着它们只能在集群内部访问。所有外部 API 请求都通过这些 Next.js 处理程序进行代理。该架构允许前端充当统一网关，在将请求或响应转发到适当的后端服务之前强制执行身份验证、授权并可能转换请求或响应。

Next.js中基于文件的路由确保API路径是确定性的，直接映射到`frontend/app/api`中的目录结构。例如，`frontend/app/api/conversations/[id]/route.ts`对应于`/api/conversations/{id}`端点。

源码出处：
- [frontend/scripts/generate-openapi.ts:8-10](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L8-L10)
- [docs/openapi/README.md:21-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L21-L24)
- [docs/openapi/README.md:43-45](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L43-L45)
- [docs/openapi/README.md:78-79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L78-L79)

### 处理程序实现模式

Next.js 路由处理程序在 `route.ts` 文件中实现为 `export const <HTTP_METHOD>` 函数。这些函数接收 `Request` 和 `NextResponse` 对象，允许它们处理 HTTP 请求并构造响应。

这些处理程序的常见模式是使用`withPermission`或`withPublic`包装器，它们强制执行身份验证和授权。

源码出处：
- [frontend/scripts/generate-openapi.ts:10-11](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L10-L11)
- [frontend/scripts/generate-openapi.ts:148-163](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L148-L163)
- [frontend/app/api/conversations/[id]/messages/route.ts:18-21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/messages/route.ts#L18-L21)
- [frontend/app/api/conversations/[id]/route.ts:18-21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/route.ts#L18-L21)
- [frontend/app/api/conversations/route.ts:14-14](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/route.ts#L14)
- [frontend/app/api/conversations/route.ts:28-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/route.ts#L28)
- [frontend/app/api/acronyms/route.ts:14-14](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/acronyms/route.ts#L14)
- [frontend/app/api/acronyms/route.ts:34-34](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/acronyms/route.ts#L34)

#### Prisma 支持的处理程序

许多仅前端路由通过 Prisma 直接与 PostgreSQL 数据库交互。 `frontend/lib/prisma.ts`中提供的`getPrisma()`函数为数据库操作提供单例Prisma客户端实例。这些处理程序对对话、首字母缩略词和自定义提示等实体执行 CRUD 操作。

例如，对话处理程序管理用户对话：
- `GET /api/conversations`：列出经过身份验证的用户的所有对话 [frontend/app/api/conversations/route.ts:14-22](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/route.ts#L14-L22)
- `POST /api/conversations`：创建新对话 [frontend/app/api/conversations/route.ts:28-36](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/route.ts#L28-L36)
- `GET /api/conversations/{id}`：获取特定对话及其消息[frontend/app/api/conversations/[id]/route.ts:18-38](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/route.ts#L18-L38)
- `PATCH /api/conversations/{id}`：重命名对话[frontend/app/api/conversations/[id]/route.ts:41-62](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/route.ts#L41-L62)
- `DELETE /api/conversations/{id}`：删除对话[frontend/app/api/conversations/[id]/route.ts:68-79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/route.ts#L68-L79)
- `POST /api/conversations/{id}/messages`：将消息附加到对话[frontend/app/api/conversations/[id]/messages/route.ts:18-52](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/messages/route.ts#L18-L52)

源码出处：
- [frontend/lib/prisma.ts:39-45](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/prisma.ts#L39-L45)
- [frontend/app/api/conversations/[id]/messages/route.ts:18-52](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/messages/route.ts#L18-L52)
- [frontend/app/api/conversations/[id]/route.ts:18-79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/%5Bid%5D/route.ts#L18-L79)
- [frontend/app/api/conversations/route.ts:14-36](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/route.ts#L14-L36)

#### 代理处理程序

许多处理程序通过 `proxyToBackend` 等实用程序充当内部 FastAPI 后端服务的代理。当处理程序调用`proxyToBackend`时，它将传入的请求路径名逐字转发到后端。诸如 `frontend/app/api/custom-analyses/route.ts` 之类的处理程序说明了这种模式。

源码出处：
- [frontend/app/api/custom-analyses/route.ts:5-12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/custom-analyses/route.ts#L5-L12)
- [docs/openapi/README.md:43-45](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L43-L45)

### Next.js 路由处理程序数据流

下图说明了从客户端请求通过Next.js路由处理程序到 Prisma 或后端服务的数据流，将自然语言概念映射到`getPrisma()`和`proxyToBackend`等代码实体。

```mermaid
graph TD
    ClientRequest["客户端 HTTP 请求"] --> RouteHandler["Next.js 路由处理程序 (frontend/app/api/**/route.ts)"];
    RouteHandler --> AuthCheck["withPermission / withPublic (frontend/auth/with-auth.ts)"];

    AuthCheck -->|Prisma实体路线| PrismaHandler["棱镜搬运工 (frontend/app/api/conversations/route.ts)"];
    PrismaHandler --> GetPrisma["getPrisma() (frontend/lib/prisma.ts)"];
    GetPrisma --> PostgresDB["PostgreSQL 数据库"];

    AuthCheck -->|后端代理路由| ProxyHandler["代理处理程序 (frontend/app/api/custom-analyses/route.ts)"];
    ProxyHandler --> ProxyUtil["proxyToBackend (frontend/auth/proxy-backend.ts)"];
    ProxyUtil --> FastAPIBackend["内部FastAPI后端服务"];

    PostgresDB --> RouteHandler;
    FastAPIBackend --> RouteHandler;
    RouteHandler --> ClientResponse["NextResponse / HTTP 响应"];

    style ClientRequest fill:none,stroke:#333,stroke-width:2px;
    style ClientResponse fill:none,stroke:#333,stroke-width:2px;
    style PostgresDB fill:none,stroke:#333,stroke-width:2px;
    style FastAPIBackend fill:none,stroke:#333,stroke-width:2px;
```
**图：Next.js 路由处理程序数据流**

源码出处：
- [frontend/app/api/conversations/route.ts:14-36](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/conversations/route.ts#L14-L36)
- [frontend/lib/prisma.ts:39-45](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/prisma.ts#L39-L45)
- [frontend/app/api/custom-analyses/route.ts:5-12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/custom-analyses/route.ts#L5-L12)
- [docs/openapi/README.md:43-47](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L43-L47)

## OpenAPI一代

Auto Ontology公共API的OpenAPI规范由`frontend/scripts/generate-openapi.ts`脚本自动生成。该脚本至关重要，因为 Next.js 路由处理程序是实际的 API 边缘，而后端 FastAPI 服务是内部的。生成的规范`docs/openapi/auto-ontology-api.json`提交到仓库并用于文档和客户端生成。

源码出处：
- [frontend/scripts/generate-openapi.ts:6-21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L6-L21)
- [docs/openapi/README.md:13-15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L13-L15)
- [docs/openapi/README.md:21-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L21-L24)

### `generate-openapi.ts` 脚本执行

`frontend/scripts/generate-openapi.ts`脚本执行以下步骤：
1. **收集操作**：它使用`ts-morph`来解析`frontend/app/api`内的所有`route.ts`文件。对于每个文件，它标识导出的 HTTP 方法（`GET`、`POST`、`PUT`、`PATCH`、`DELETE`、`HEAD`、`OPTIONS`）[frontend/scripts/generate-openapi.ts:165-169](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L165-L169)。
2. **确定路由路径**：将文件路径（e.g.、`frontend/app/api/terms/[term_id]/route.ts`）转换为`/api/terms/{term_id}`[frontend/scripts/generate-openapi.ts:59-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L59-L67)等URL路径。
3. **提取权限**：它读取`withPermission({...})`或`withPublic`包装器以确定所需的权限，并将它们存储在`x-auto-ontology-permissions`扩展 [frontend/scripts/generate-openapi.ts:69-81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L69-L81)、[docs/openapi/README.md:28-31](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L28-L31)下。
4. **识别代理状态**：它检查处理程序是否调用`proxyToBackend`或执行自定义上游获取（`${PYTHON_API_URL}`），记录`x-auto-ontology-proxied`和`x-auto-ontology-upstream`[frontend/scripts/generate-openapi.ts:110-124](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L110-L124)，[docs/openapi/README.md:33-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L33-L35)。
5. **合并架构**：代理处理程序合并来自 `docs/openapi/backend.json` 的架构，而 custom/Prisma 路由依赖于共同定位的 `openapi.ts` 文件 [docs/openapi/README.md:43-51](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L43-L51)。
6. **生成输出**：脚本将所有收集到的信息编译为`docs/openapi/auto-ontology-api.json`，并将版本复制到MCP服务器包 [frontend/scripts/generate-openapi.ts:54-56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L54-L56)。

源码出处：
- [frontend/scripts/generate-openapi.ts:23-169](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L23-L169)
- [docs/openapi/README.md:37-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L37-L54)

### OpenAPI生成过程

下图说明了 `frontend/scripts/generate-openapi.ts`、后端规范和生成的输出工件之间的交互。

```mermaid
graph TD
    RouteFiles["frontend/app/api/**/route.ts"] --> TsMorphParser["ts-morph AST 解析器 (frontend/scripts/generate-openapi.ts)"];
    CustomOpenApiFiles["frontend/app/api/**/openapi.ts"] --> ZodReader["Zod 模式阅读器 (frontend/types/openapi.ts)"];
    BackendJson["docs/openapi/backend.json"] --> BackendReader["后端规格阅读器"];

    TsMorphParser --> SpecBuilder["OpenAPI 规格生成器"];
    ZodReader --> SpecBuilder;
    BackendReader --> SpecBuilder;

    SpecBuilder --> OutputApiJson["docs/openapi/auto-ontology-api.json"];
    OutputApiJson --> McpCopy["mcp/auto_ontology_mcp/auto-ontology-api.json"];
    OutputApiJson --> RedocBuild["Redocly CLI (.github/workflows/publish-api-docs.yml)"];

    style RouteFiles fill:none,stroke:#333,stroke-width:2px;
    style OutputApiJson fill:none,stroke:#333,stroke-width:2px;
    style BackendJson fill:none,stroke:#333,stroke-width:2px;
```
**图：OpenAPI规格生成过程**

源码出处：
- [frontend/scripts/generate-openapi.ts:54-56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/scripts/generate-openapi.ts#L54-L56)
- [docs/openapi/README.md:37-54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L37-L54)
- [.github/workflows/publish-api-docs.yml:58-62](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/publish-api-docs.yml#L58-L62)

### 约定和限制

生成的OpenAPI规范遵循几个严格的约定：
* **蛇形案例**：API 使用 `snake_case` 表示路径段、参数、请求正文和响应字段。动态路径文件夹遵循 snake_case 命名（e.g.、`frontend/app/api/terms/[term_id]/route.ts`）[docs/openapi/README.md:73-79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L73-L79)。
* **`x-auto-ontology-*`扩展**：`x-auto-ontology-permissions`、`x-auto-ontology-source`、`x-auto-ontology-proxied`和`x-auto-ontology-upstream`等自定义字段提供深度集成上下文 [docs/openapi/README.md:28-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L28-L35)。

已知的限制包括：
* 当前在基本规范 [docs/openapi/README.md:96-97](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L96-L97) 中没有声明 `servers` 块。
* 模式通常带有 `additionalProperties: true`，以通过灵活的后端响应 [docs/openapi/README.md:98-103](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L98-L103) 来防止严格的验证问题。

源码出处：
- [docs/openapi/README.md:73-103](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L73-L103)
