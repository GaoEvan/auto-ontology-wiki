# 3.1 应用框架、路由与数据获取

[目录](../../README.md) · [上一章：前端应用](./frontend.md) · [下一章：聊天体验](./chat.md)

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
本页记录了 Next.js 16 应用外壳的架构、路由布局、通过 TanStack Query 预取数据并在客户端恢复查询缓存（Hydration）、类型化 API 客户端模块、自定义分页 Hook (`useInfiniteList`) 以及将请求转发到 Python FastAPI 后端的后端代理机制。

---

## 1. RootLayout 与应用外壳
应用程序布局由 `frontend/app/layout.tsx` 中的 `RootLayout` 锚定。它验证用户会话、注入全局字体、配置 `TooltipProvider`，并根据身份验证状态和路径名排除（例如登录和 OAuth 回调路由）有条件地呈现应用程序镶边（`NavRail`、`AppTopBar` 和 `BreadcrumbProvider`）。

<p><a href="./figures/app-shell/01.svg?raw=1"><img src="./figures/app-shell/01.svg" alt="1. RootLayout 与应用外壳（链接到原图）" width="440"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/app-shell/01.svg?raw=1"><img src="./figures/app-shell/01.svg" alt="1. RootLayout 与应用外壳" width="719"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/app-shell/01.svg?raw=1)

</details>

源码出处： [[frontend/app/layout.tsx:27-130](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L27-L130)]

---

## 2. 路由和面包屑管理
客户端导航状态和面包屑路径通过`frontend/contexts/BreadcrumbContext.tsx`中的`BreadcrumbContext`进行管理。提供程序挂钩`usePathname`，根据预定义的路由字典（`SECTION_LABELS`和`SETTINGS_SECTION_LABELS`）自动解析当前路由层次结构，维护设置和操作视图的嵌套路径段。

该机制将概念导航路径（自然语言空间）与特定代码实体和函数联系起来：

<p><a href="./figures/app-shell/02.svg?raw=1"><img src="./figures/app-shell/02.svg" alt="2. 路由和面包屑管理（链接到原图）" width="512"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/app-shell/02.svg?raw=1"><img src="./figures/app-shell/02.svg" alt="2. 路由和面包屑管理" width="560"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/app-shell/02.svg?raw=1)

</details>

源码出处： [[frontend/contexts/BreadcrumbContext.tsx:19-131](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/contexts/BreadcrumbContext.tsx#L19-L131)]

---

## 3. TanStack Query：预取与客户端缓存恢复
为了消除瀑布并确保共享部署状态在客户端渲染时立即可用， `RootLayout` 调用 `prefetchSharedData` [frontend/app/layout.tsx:76-85](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L76-L85) 播种 `QueryClient` 通过全球词汇 `tagQueries.vocabulary()` [frontend/lib/queries/tags.ts:51-56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/tags.ts#L51-L56)，区域权限通过 `zoneQueries.list()` [frontend/lib/queries/zones.ts:29-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/zones.ts#L29-L37)，以及连接元数据通过 `connectionQueries.list()` [frontend/lib/queries/connections.ts:20-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/connections.ts#L20-L28).

<p><a href="./figures/app-shell/03.svg?raw=1"><img src="./figures/app-shell/03.svg" alt="3. TanStack Query：预取与客户端缓存恢复（链接到原图）" width="700"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/app-shell/03.svg?raw=1"><img src="./figures/app-shell/03.svg" alt="3. TanStack Query：预取与客户端缓存恢复" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/app-shell/03.svg?raw=1)

</details>

源码出处： [[frontend/app/layout.tsx:76-85](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/layout.tsx#L76-L85)], [[frontend/lib/queries/tags.ts:51-56](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/tags.ts#L51-L56)], [[frontend/lib/queries/zones.ts:29-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/zones.ts#L29-L37)], [[frontend/lib/queries/connections.ts:20-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/connections.ts#L20-L28)]

---

## 4. API 客户端模块和后端代理
前端客户端通过结构化 API 模块（e.g.、`promptsApi`、`acronymsApi`、`frontend/api/settings.ts` 中的`semanticCompilationApi`）和Next.js 路由处理程序（通过 `proxyToBackend` (`frontend/auth/proxy-backend.ts`) 将执行委托给 Python 后端）与后端服务进行交互。

该转换层将传入的 HTTP 请求映射到后端端点，同时安全地注入身份请求头并执行严格的缓存控制策略 (`PROXY_CACHE_CONTROL`)。

<p><a href="./figures/app-shell/04.svg?raw=1"><img src="./figures/app-shell/04.svg" alt="4. API 客户端模块和后端代理（链接到原图）" width="512"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/app-shell/04.svg?raw=1"><img src="./figures/app-shell/04.svg" alt="4. API 客户端模块和后端代理" width="560"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/app-shell/04.svg?raw=1)

</details>

源码出处： [[frontend/auth/proxy-backend.ts:44-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/auth/proxy-backend.ts#L44-L69)]

---

## 5. 数据获取 Hook：`useInfiniteList`

5. 数据获取钩子：`useInfiniteList`
无限滚动和分页数据检索由 `useInfiniteList` 钩子 (`frontend/hooks/useInfiniteList.ts`) 驱动。它通过 `itemKey` 管理游标跳过、重复数据删除，并通过请求排序引用（`requestRef` 和 `inFlightRef`）管理竞争条件缓解。

<p><a href="./figures/app-shell/05.svg?raw=1"><img src="./figures/app-shell/05.svg" alt="useInfiniteList 分页请求、去重与状态合并（链接到原图）" width="484"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/app-shell/05.svg?raw=1"><img src="./figures/app-shell/05.svg" alt="useInfiniteList 分页请求、去重与状态合并" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/app-shell/05.svg?raw=1)

</details>

源码出处： [[frontend/hooks/useInfiniteList.ts:115-179](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/hooks/useInfiniteList.ts#L115-L179)]

---

## 6. 配置标志和状态对齐
全局实例设置（例如不同值探测、PII 检测和 SQL 查询超时）存储在前端的 `configurations` 表 (`frontend/prisma/schema.prisma`) 中，并由 Next.js 前端 (`frontend/lib/configurations.ts`) 同步读取，并由 Python 摄取服务 (`auto_ontology/infra/feature_flags.py`) 异步读取。

<p><a href="./figures/app-shell/06.svg?raw=1"><img src="./figures/app-shell/06.svg" alt="6. 配置标志和状态对齐（链接到原图）" width="590"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/app-shell/06.svg?raw=1"><img src="./figures/app-shell/06.svg" alt="6. 配置标志和状态对齐" width="704"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/app-shell/06.svg?raw=1)

</details>

源码出处： [[frontend/prisma/schema.prisma:68-75](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma/schema.prisma#L68-L75)], [[frontend/lib/configurations.ts:33-44](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/configurations.ts#L33-L44)], [[auto_ontology/infra/feature_flags.py:59-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/infra/feature_flags.py#L59-L92)]
