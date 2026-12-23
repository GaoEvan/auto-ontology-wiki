# 4 API 接口与集成

[目录](../../README.md) · [上一章：共享 UI 组件库](./shared-ui.md) · [下一章：Next.js 路由处理程序与 OpenAPI 生成](./nextjs-and-openapi.md)

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.github/workflows/publish-api-docs.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/publish-api-docs.yml)
- [auto_ontology/dal/schema.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py)
- [auto_ontology/server/owners.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/owners.py)
- [docs/openapi/README.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md)
- [docs/openapi/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/auto-ontology-api.json)
- [docs/openapi/backend.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json)
- [frontend/app/api/analytics/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/openapi.ts)
- [frontend/app/api/sso-discovery/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sso-discovery/openapi.ts)
- [frontend/app/api/sso-providers/openapi.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sso-providers/openapi.ts)
- [frontend/lib/openapiSchemas.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/openapiSchemas.ts)
- [mcp/auto_ontology_mcp/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/auto_ontology_mcp/auto-ontology-api.json)

</details>

本页面提供了跨 Auto Ontology 的 HTTP 契约和集成接口的高级概述。它涵盖 Next.js 路由处理程序、FastAPI 后端 OpenAPI 合约、MCP 服务器和智能体技能包。这些组件定义了系统通信边界和外部集成通道。

有关每个主题的详细信息，请参阅相应的子页面：
- [Next.js 路由处理程序与 OpenAPI 生成](./nextjs-and-openapi.md)
- [身份验证、授权与单点登录](./auth-and-sso.md)
- [MCP 服务与智能体技能](./mcp-and-skills.md)

## Next.js 路由处理程序与 OpenAPI 生成

Next.js前端在`frontend/app/api/`[docs/openapi/README.md:15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L15)下公开公共API表面。这些处理程序管理对话、首字母缩略词、标签、SQL 属性、配置、分析和模型 import/export. 合约使用 `frontend/scripts/generate-openapi.ts` [docs/openapi/README.md:39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L39) 编译为 `docs/openapi/auto-ontology-api.json` [docs/openapi/README.md:15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L15) 的 OpenAPI 规范。

代理端点将请求转发到FastAPI并合并来自`docs/openapi/backend.json`[docs/openapi/README.md:42-44](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L42-L44)的模式。前端原生路由和自定义上游处理程序在共同定位的`app/api/**/openapi.ts`文件 [docs/openapi/README.md:45-50](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L45-L50)中定义Zod模式，依赖于`frontend/lib/openapiSchemas.ts`[frontend/lib/openapiSchemas.ts:6-18](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/openapiSchemas.ts#L6-L18)中定义的原语。

详情请参见[Next.js 路由处理程序与 OpenAPI 生成](./nextjs-and-openapi.md)。

源码出处：
- [docs/openapi/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/auto-ontology-api.json)
- [docs/openapi/README.md:13-50](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L13-L50)
- [docs/openapi/backend.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json)
- [frontend/lib/openapiSchemas.ts:6-18](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/openapiSchemas.ts#L6-L18)

## 身份验证、授权与单点登录

身份验证和授权使用“Better Auth”进行会话管理和权限强制执行。代理中间件拦截流量，应用基于用户角色和API/bearer令牌的访问控制矩阵。 OAuth 提供程序流程、SSO 发现 (`/api/sso-discovery`) 和用户解析都集成到应用程序 shell 中。

操作通过`x-auto-ontology-permissions`记录所需的权限，并通过`x-auto-ontology-proxied`[docs/openapi/README.md:28-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L28-L33)记录代理状态。 `ApiToken` 安全方案处理基于令牌的访问 [docs/openapi/auto-ontology-api.json:9-11](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/auto-ontology-api.json#L9-L11)。

详情请参见[身份验证、授权与单点登录](./auth-and-sso.md)。

源码出处：
- [docs/openapi/auto-ontology-api.json:9-11](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/auto-ontology-api.json#L9-L11)
- [docs/openapi/README.md:28-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L28-L33)
- [helm/auto-ontology/values.yaml:70-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L70-L78)

## MCP 服务与智能体技能

`auto-ontology-mcp` 模块运行FastMCP 服务器，公开配置、准备情况检查和聊天执行工具。功能通过模块化技能包 (`skills/`) 进行扩展，包括设置、查询和管理任务以及技能卡和评估指标。

MCP 服务端点通过 Helm Chart值 [helm/auto-ontology/values.yaml:81-82](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L81-L82) 中的 `mcpPublicUrl` 进行配置，确保受众绑定的 OAuth 令牌验证。

详情请参见[MCP 服务与智能体技能](./mcp-and-skills.md)。

源码出处：
- [helm/auto-ontology/values.yaml:81-82](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L81-L82)

### API 表面概述

<p><a href="./figures/api-and-integrations/01.svg?raw=1"><img src="./figures/api-and-integrations/01.svg" alt="API 表面概述（预览，链接到原图）" width="183"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/api-and-integrations/01.svg?raw=1"><img src="./figures/api-and-integrations/01.svg" alt="API 表面概述" width="733"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/api-and-integrations/01.svg?raw=1)

</details>

源码出处：
- [docs/openapi/README.md:21-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L21-L24)
- [docs/openapi/README.md:42-44](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L42-L44)
- [helm/auto-ontology/values.yaml:81-82](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L81-L82)

### OpenAPI 规格生成流程

<p><a href="./figures/api-and-integrations/02.svg?raw=1"><img src="./figures/api-and-integrations/02.svg" alt="OpenAPI 规格生成流程（预览，链接到原图）" width="250"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/api-and-integrations/02.svg?raw=1"><img src="./figures/api-and-integrations/02.svg" alt="OpenAPI 规格生成流程" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/api-and-integrations/02.svg?raw=1)

</details>

源码出处：
- [docs/openapi/README.md:13-59](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/README.md#L13-L59)
- [.github/workflows/publish-api-docs.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.github/workflows/publish-api-docs.yml)

### DAL 表面

数据访问层（DAL）公开`auto_ontology/dal/tests/dal_surface.json`[auto_ontology/dal/tests/dal_surface.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json)中记录的编程入口点，为内部后端消费者建立函数签名契约。

<p><a href="./figures/api-and-integrations/03.svg?raw=1"><img src="./figures/api-and-integrations/03.svg" alt="DAL 表面（预览，链接到原图）" width="264"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/api-and-integrations/03.svg?raw=1"><img src="./figures/api-and-integrations/03.svg" alt="DAL 表面" width="694"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/api-and-integrations/03.svg?raw=1)

</details>

源码出处：
- [auto_ontology/dal/tests/dal_surface.json:2-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json#L2-L69)
