# 3 前端应用

[目录](../../README.md) · [上一章：个人身份信息（PII）检测与标记规则](./pii.md) · [下一章：应用框架、路由与数据获取](./app-shell.md)

> 英文原文：[Frontend Application](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 3 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [frontend/Dockerfile](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/Dockerfile)
- [frontend/app/api/health/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/health/route.ts)
- [frontend/next.config.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/next.config.ts)
- [frontend/package.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json)
- [frontend/pnpm-lock.yaml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/pnpm-lock.yaml)

</details>

Auto Ontology的前端是一个使用React 19（`frontend/package.json:37`，`frontend/package.json:39`）构建的Next.js 16应用程序。它提供与后端服务交互的用户界面，提供自然语言聊天、数据目录探索、语义层管理和管理设置等功能。此页面提供了应用程序结构的高级概述，包括其布局、路由机制、数据获取策略、共享 UI 组件和关键功能页面。专门的子页面中提供了每个区域的详细说明。

该应用程序利用现代网络技术来提供响应式和交互式体验。它使用 `pnpm` 进行包管理 [frontend/package.json:6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L6)，使用 `tailwindcss` 进行样式设置 [frontend/package.json:56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L56)，使用 `TanStack Query` 进行高效的数据获取和缓存 [frontend/package.json:29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L29)。

源码出处：
* [frontend/package.json:6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L6)
* [frontend/package.json:29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L29)
* [frontend/package.json:37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L37)
* [frontend/package.json:39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L39)
* [frontend/package.json:56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L56)

## 应用程序布局和路由

核心应用程序布局在`frontend/app/layout.tsx`[frontend/app/layout.tsx:87-130](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L87-L130)中定义。这个`RootLayout`组件建立了整体结构，包括导航栏（`NavRail`）[frontend/app/layout.tsx:117](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L117)和应用程序顶栏（`AppTopBar`）[frontend/app/layout.tsx:115](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L115)。路由由Next.js处理，不同的路径渲染特定的功能组件。应用程序镶边根据用户会话状态和当前路径 [frontend/app/layout.tsx:96-97](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L96-L97)有条件地呈现。

详情请参见[应用框架、路由与数据获取](./app-shell.md)。

源码出处：
* [frontend/app/layout.tsx:87-130](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L87-L130)
* [frontend/app/layout.tsx:96-97](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L96-L97)
* [frontend/app/layout.tsx:115](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L115)
* [frontend/app/layout.tsx:117](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L117)

## 数据获取和状态管理

前端的数据获取主要使用`TanStack Query`[frontend/package.json:29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L29)进行管理。 `RootLayout` 预取共享数据，例如词汇标签、区域和连接，以确保这些公共列表在页面加载后立即可用 [frontend/app/layout.tsx:76-84](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L76-L84)。这种预取机制与`HydrationBoundary`[frontend/app/layout.tsx:113](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L113)相结合，确保数据在客户端得到水化。 API 客户端模块和自定义挂钩抽象数据获取逻辑。前端通过代理请求 [frontend/next.config.ts:11-15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/next.config.ts#L11-L15) 的专用 Next.js 路由处理程序与 Python 后端通信。

详情请参见[应用框架、路由与数据获取](./app-shell.md)。

源码出处：
* [frontend/package.json:29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L29)
* [frontend/app/layout.tsx:76-84](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L76-L84)
* [frontend/app/layout.tsx:113](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L113)
* [frontend/next.config.ts:11-15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/next.config.ts#L11-L15)

## 共享 UI 组件

该应用程序维护着位于`frontend/common`的共享UI组件库。这些原语（例如 `Button`、`Table`、`Modals`、`Popover`、`Icons`、`ProgressBar`、`FileUpload`、`EmptyState` 和 `Toast`）可确保设计和功能的一致性。样式约定使用 `tailwindcss` [frontend/package.json:56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L56) 和全局样式表 (`globals.css`) [frontend/app/layout.tsx:25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L25)。该应用程序还集成了 `@nvidia/foundations-react-core` [frontend/package.json:25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L25) 作为基本 UI 元素。

详情请参见[共享 UI 组件库](./shared-ui.md)。

源码出处：
* [frontend/package.json:25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L25)
* [frontend/package.json:56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L56)
* [frontend/app/layout.tsx:25](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L25)

## 专题页面

前端分为几个关键功能区域，每个区域都解决汽车本体平台的特定方面：

### 聊天体验
该部分提供自然语言聊天界面，允许用户与语义层进行交互。它包括用于流式传输聊天响应、显示思考步骤和呈现结果图表的组件。

详情请参见[聊天体验](./chat.md)。

### 数据目录工作区
数据目录工作区允许用户浏览和管理数据源。它具有延迟加载数据树、专注于特定路径的机制以及用于合并目录节点的实用程序。

详情请参见[数据目录工作区](./catalog-workspace.md)。

### 术语、属性与 SinglePageComposer
该领域侧重于定义和管理语义层。它利用基于部分的编写器框架来编辑术语、列属性和 SQL 属性，支持认证工作流程和延迟补丁保存。

详情请参见[术语、属性与 SinglePageComposer](./terms-and-attributes.md)。

### 图探索
图形探索功能提供了用于理解数据和语义关系的可视化界面。它使用`Sigma.js`[frontend/package.json:41](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L41)来渲染交互式图形，支持节点扩展、悬停卡和路径可视化。

详情请参见[图探索](./graph-exploration.md)。

源码出处：
* [frontend/package.json:41](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L41)

### 发现、全局搜索与分析
此部分包括全局搜索功能、用于细化搜索结果的发现过滤器以及用于分析的仪表板。

详情请参见[发现、全局搜索与分析](./discovery-and-search.md)。

### 设置与管理
设置和管理区域提供用于管理平台各个方面的界面，包括连接、区域、标签、规则、PII 设置、语义编译、代理设置、用户管理、SSO 配置和模型 import/export.

详情请参见[设置与管理](./settings.md)。

## 前端应用架构

图：《前端组件与代码实体映射》
```mermaid
graph TD
    NextApp["Next.js 应用"] --> RootLayout["RootLayout (frontend/app/layout.tsx)"]
    RootLayout --> QueryProvider["QueryProvider"]
    RootLayout --> AppTopBar["AppTopBar"]
    RootLayout --> NavRail["NavRail"]
    RootLayout --> FeaturePages["专题页面 (frontend/app/**)"]

    QueryProvider --> TanStackQuery["TanStack查询(frontend/package.json)"]
    TanStackQuery --> TagPrefetch["tagQueries.vocabulary"]
    TanStackQuery --> ZonePrefetch["zoneQueries.list"]
    TanStackQuery --> ConnPrefetch["connectionQueries.list"]

    FeaturePages --> ChatView["聊天体验"]
    FeaturePages --> DataWorkspaceView["数据目录工作区"]
    FeaturePages --> TermsView["术语、属性、作曲家"]
    FeaturePages --> GraphCanvas["图探索 (sigma)"]
    FeaturePages --> GlobalSearch["发现和全球搜索"]
    FeaturePages --> SettingsPanels["设置和管理"]
```
源码出处：
* [frontend/app/layout.tsx:87-130](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L87-L130)
* [frontend/package.json:29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/package.json#L29)

## 前后端交互

图：“从自然语言请求到代码执行实体的数据流”
```mermaid
graph TD
    User["用户自然语言输入"] --> FrontendApp["前端 UI（Next.js 应用程序）"]
    FrontendApp --> RouteHandler["Next.js 路由处理程序 (frontend/app/api/**)"]
    RouteHandler --> AuthMiddleware["Better Auth和权限中间件"]
    AuthMiddleware --> FastAPIBackend["FastAPI 后端服务"]
    FastAPIBackend --> DAL["数据访问层 (auto_ontology.dal)"]
    DAL --> PostgresDB["PostgreSQL 数据库 (pgvector)"]

    FastAPIBackend -- "返回响应" --> RouteHandler
    RouteHandler -- "JSON 负载" --> FrontendApp
    FrontendApp -- "渲染结果" --> User
```
源码出处：
* [frontend/next.config.ts:11-15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/next.config.ts#L11-L15)
* [frontend/app/api/health/route.ts:27-34](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/health/route.ts#L27-L34)
