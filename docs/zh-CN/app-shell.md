# 3.1 应用框架、路由与数据获取

[目录](../../README.md) · [上一章：前端应用](./frontend.md) · [下一章：聊天体验](./chat.md)

> 英文原文：[App Shell, Routing and Data Fetching](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 3.1 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [auto_ontology/server/search/constants.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/search/constants.py)
- [frontend/app/analysis/layout.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/analysis/layout.tsx)
- [frontend/app/analysis/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/analysis/page.tsx)
- [frontend/app/api/datasources/dbs/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/datasources/dbs/route.ts)
- [frontend/app/chat/layout.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/chat/layout.tsx)
- [frontend/app/data/layout.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/data/layout.tsx)
- [frontend/app/settings/zones/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/zones/page.tsx)
- [frontend/auth/proxy-backend.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/proxy-backend.ts)
- [frontend/common/RuleTagPopover.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/RuleTagPopover.tsx)
- [frontend/common/globalSearchMeta.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/globalSearchMeta.ts)
- [frontend/components/ResultChart/ChartToolbar.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/ResultChart/ChartToolbar.tsx)
- [frontend/components/ResultChart/ResultChartCarousel.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/ResultChart/ResultChartCarousel.tsx)
- [frontend/components/analysisPage/index.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analysisPage/index.ts)
- [frontend/components/discoveryPage/DataFilter.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DataFilter.tsx)
- [frontend/components/discoveryPage/DiscoveryFiltersPanel.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryFiltersPanel.tsx)
- [frontend/contexts/BreadcrumbContext.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/contexts/BreadcrumbContext.tsx)
- [frontend/lib/queries/connections.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/connections.ts)
- [frontend/lib/queries/tags.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/tags.ts)
- [frontend/lib/queries/zones.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/zones.ts)

</details>

## 目的和范围
本页记录了 Next.js 16 应用程序 shell 的架构、路由布局、通过 TanStack 查询进行的客户端数据预取和水合作用、类型化 API 客户端模块、自定义分页挂钩 (`useInfiniteList`) 以及将请求转发到 Python FastAPI 后端的后端代理机制。

---

## 1. RootLayout和App Chrome架构
应用程序布局由 `frontend/app/layout.tsx` 中的 `RootLayout` 锚定。它验证用户会话、注入全局字体、配置 `TooltipProvider`，并根据身份验证状态和路径名排除（例如登录和 OAuth 回调路由）有条件地呈现应用程序镶边（`NavRail`、`AppTopBar` 和 `BreadcrumbProvider`）。

```mermaid
graph TD
    RootLayout["RootLayout(frontend/app/layout.tsx)"] --> CheckSession["getCurrentSession()"]
    CheckSession --> Authenticated{Session Valid & Not Login Path?}
    Authenticated -->|是的| AppChrome["渲染应用程序 Chrome & HydrationBoundary"]
    Authenticated -->|No| PlainView["渲染原始子项 (Login/OAuth)"]

    AppChrome --> QueryProvider["QueryProvider"]
    QueryProvider --> TooltipProvider["TooltipProvider"]
    TooltipProvider --> HydrationBoundary["HydrationBoundary(prefetchSharedData)"]
    HydrationBoundary --> BreadcrumbProvider["BreadcrumbProvider"]
    BreadcrumbProvider --> AppTopBar["AppTopBar"]
    BreadcrumbProvider --> NavRail["NavRail"]
    BreadcrumbProvider --> MainContent["主要内容区"]

    %% 源码出处：["frontend/app/layout.tsx:27-130"]
```
源码出处： [[frontend/app/layout.tsx:27-130](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L27-L130)]

---

## 2. 路由和面包屑管理
客户端导航状态和面包屑路径通过`frontend/contexts/BreadcrumbContext.tsx`中的`BreadcrumbContext`进行管理。提供程序挂钩`usePathname`，根据预定义的路由字典（`SECTION_LABELS`和`SETTINGS_SECTION_LABELS`）自动解析当前路由层次结构，维护设置和操作视图的嵌套路径段。

该机制将概念导航路径（自然语言空间）与特定代码实体和函数联系起来：

```mermaid
graph TD
    UserNav["用户导航路径 (e.g., /settings/zones)"] --> UsePathname["usePathname()"]
    UsePathname --> CrumbsFunc["crumbsForPath(pathname)"]
    CrumbsFunc --> SectionFunc["sectionForPath(path)"]
    SectionFunc --> SectionLookup["SECTION_LABELS & SETTINGS_SECTION_LABELS 字典"]
    SectionLookup --> BreadcrumbContextComp["BreadcrumbContext.Provider状态更新"]
    BreadcrumbContextComp --> UseBreadcrumbs["useBreadcrumbs() 和 useBreadcrumbTrail() 钩子"]

    %% 源码出处：["frontend/contexts/BreadcrumbContext.tsx:19-131"]
```
源码出处： [[frontend/contexts/BreadcrumbContext.tsx:19-131](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/contexts/BreadcrumbContext.tsx#L19-L131)]

---

## 3. TanStack查询预取和水化
为了消除瀑布并确保共享部署状态在客户端渲染时立即可用， `RootLayout` 调用 `prefetchSharedData` [frontend/app/layout.tsx:76-85](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L76-L85) 播种 `QueryClient` 通过全球词汇 `tagQueries.vocabulary()` [frontend/lib/queries/tags.ts:51-56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/tags.ts#L51-L56)，区域权限通过 `zoneQueries.list()` [frontend/lib/queries/zones.ts:29-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/zones.ts#L29-L37)，以及连接元数据通过 `connectionQueries.list()` [frontend/lib/queries/connections.ts:20-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/connections.ts#L20-L28).

```mermaid
graph TD
    PrefetchFunction["prefetchSharedData(userId)"] --> InitClient["新QueryClient()"]
    InitClient --> PrefetchTags["queryClient.prefetchQuery(tagQueries.vocabulary())"]
    InitClient --> PrefetchZones["queryClient.prefetchQuery(zoneQueries.list(userId))"]
    PrefetchConns["queryClient.prefetchQuery(connectionQueries.list())"] --> InitClient

    PrefetchTags --> DehydrateState["dehydrate(queryClient)"]
    PrefetchZones --> DehydrateState
    PrefetchConns --> DehydrateState

    DehydrateState --> HydrationBoundary["HydrationBoundary状态注入"]

    %% 源码出处：["frontend/app/layout.tsx:76-85", "frontend/lib/queries/tags.ts:51-56", "frontend/lib/queries/zones.ts:29-37", "frontend/lib/queries/connections.ts:20-28"]
```
源码出处： [[frontend/app/layout.tsx:76-85](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L76-L85)], [[frontend/lib/queries/tags.ts:51-56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/tags.ts#L51-L56)], [[frontend/lib/queries/zones.ts:29-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/zones.ts#L29-L37)], [[frontend/lib/queries/connections.ts:20-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/connections.ts#L20-L28)]

---

## 4. API 客户端模块和后端代理
前端客户端通过结构化 API 模块（e.g.、`promptsApi`、`acronymsApi`、`frontend/api/settings.ts` 中的`semanticCompilationApi`）和Next.js 路由处理程序（通过 `proxyToBackend` (`frontend/auth/proxy-backend.ts`) 将执行委托给 Python 后端）与后端服务进行交互。

该转换层将传入的 HTTP 请求映射到后端端点，同时安全地注入身份标头并执行严格的缓存控制策略 (`PROXY_CACHE_CONTROL`)。

```mermaid
graph TD
    ClientModule["API 模块调用 (e.g., tagsApi.create)"] --> NextRouteHandler["Next.js 路线处理程序"]
    NextRouteHandler --> AuthGuard["withPermission() 包装"]
    AuthGuard --> ProxyFunction["proxyToBackend(请求, { userId })"]

    ProxyFunction --> BuildHeaders["buildInternalIdentityHeaders(userId)"]
    BuildHeaders --> UpstreamFetch["fetch(PYTHON_API_URL + 路径名 + 搜索)"]
    UpstreamFetch --> ReturnResponse["使用 PROXY_CACHE_CONTROL"]

    %% 源码出处：["frontend/auth/proxy-backend.ts:44-69", "frontend/lib/internalIdentity.ts"]
```
源码出处： [[frontend/auth/proxy-backend.ts:44-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/proxy-backend.ts#L44-L69)]

---

## 返回响应

5. 数据获取钩子：`useInfiniteList`
无限滚动和分页数据检索由 `useInfiniteList` 钩子 (`frontend/hooks/useInfiniteList.ts`) 驱动。它通过 `itemKey` 管理游标跳过、重复数据删除，并通过请求排序引用（`requestRef` 和 `inFlightRef`）管理竞争条件缓解。

```mermaid
graph TD
    HookCall["useInfiniteList（fetchPage，选项）"] --> InitState["初始化EMPTY_STATE"]
    HookCall --> LoadTrigger["loadMore() 或 reload() 调用"]

    LoadTrigger --> IncRequest["增量 requestRef.current"]
    IncRequest --> SetInFlight["inFlightRef.current = true"]
    SetInFlight --> FetchWindow["fetchPage（跳过，pageSize）"]

    FetchWindow --> CheckRequestId{requestId === requestRef.current?}
    CheckRequestId -->|No| DiscardResponse["丢弃迟到的回复"]
    CheckRequestId -->|是的| ClearInFlight["inFlightRef.current = 假"]

    ClearInFlight --> HasError{Page has error?}
    HasError -->|是的| HandleError["更新错误状态，保留现有项目"]
    HasError -->|No| AppendItems["追加（prev.items，page.items，itemKey）"]
    AppendItems --> UpdateState["setState 新物品及总计"]

    %% 源码出处：["frontend/hooks/useInfiniteList.ts:115-179"]
```
源码出处： [[frontend/hooks/useInfiniteList.ts:115-179](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/hooks/useInfiniteList.ts#L115-L179)]

---

## 6. 配置标志和状态对齐
全局实例设置（例如不同值探测、PII 检测和 SQL 查询超时）存储在前端的 `configurations` 表 (`frontend/prisma/schema.prisma`) 中，并由 Next.js 前端 (`frontend/lib/configurations.ts`) 同步读取，并由 Python 摄取服务 (`auto_ontology/infra/feature_flags.py`) 异步读取。

```mermaid
graph TD
    SettingsUI["设置页面切换操作"] --> PrismaWrite["Prisma 插入 frontend.configurations"]
    PrismaWrite --> DBTable["数据库表：frontend.configurations"]

    DBTable --> NextReader["Next.js读者：readOptInFlag / isPiiDetectionEnabled()"]
    DBTable --> PythonReader["Python 阅读器：read_configuration_flag()，来自 psycopg"]

    NextReader --> FeatureGating["前端功能控制"]
    PythonReader --> BackendGating["后端摄取/代理门控"]

    %% 源码出处：["frontend/prisma/schema.prisma:68-75", "frontend/lib/configurations.ts:33-44", "auto_ontology/infra/feature_flags.py:59-92"]
```
源码出处： [[frontend/prisma/schema.prisma:68-75](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma/schema.prisma#L68-L75)], [[frontend/lib/configurations.ts:33-44](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/configurations.ts#L33-L44)], [[auto_ontology/infra/feature_flags.py:59-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/infra/feature_flags.py#L59-L92)]
