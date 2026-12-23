# 3.6 发现、全局搜索与分析

[目录](../../README.md) · [上一章：图探索](./graph-exploration.md) · [下一章：设置与管理](./settings.md)

> 英文原文：[Discovery, Global Search and Analytics](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 3.6 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [frontend/api/analytics.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/analytics.ts)
- [frontend/api/search.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/search.ts)
- [frontend/app/analytics/layout.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/analytics/layout.tsx)
- [frontend/app/analytics/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/analytics/page.tsx)
- [frontend/app/api/analytics/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/route.ts)
- [frontend/app/discovery/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/discovery/page.tsx)
- [frontend/common/GlobalSearch.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx)
- [frontend/common/GlobalSearchResults.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchResults.tsx)
- [frontend/common/GlobalSearchTabs.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchTabs.tsx)
- [frontend/components/analyticsPage/AnalyticsView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx)
- [frontend/components/analyticsPage/index.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/index.ts)
- [frontend/components/discoveryPage/DiscoveryView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryView.tsx)
- [frontend/components/discoveryPage/index.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/index.ts)
- [frontend/constants/search.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/constants/search.ts)
- [frontend/enums/search.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/search.ts)
- [frontend/lib/searchTokens.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/searchTokens.ts)
- [frontend/prisma/schema.prisma](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma/schema.prisma)
- [frontend/types/analytics.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/analytics.ts)
- [frontend/types/search.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/search.ts)

</details>

本页详细介绍了自动本体应用程序中全局搜索功能、发现过滤器和分析仪表板的实现。它涵盖了用于搜索和过滤的前端 UI 组件、后端搜索服务、规则应用程序和分析报告功能。

## 全局搜索 UI

全局搜索UI为用户提供了一个模态界面，可以在自动本体语义层中的各种实体之间进行搜索。它包括搜索输入、按对象类型过滤结果的选项卡 (`SearchObjectType` [frontend/enums/search.ts:6-23](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/search.ts#L6-L23)) 以及搜索结果的显示区域。

### 实施细节

全局搜索模式的主要组成部分是`GlobalSearchModal`[frontend/common/GlobalSearch.tsx:158-164](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L158-L164)。该组件管理搜索查询、选定的选项卡，并使用 `searchApi` [frontend/common/GlobalSearch.tsx:12-13](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L12-L13) 显示结果。

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["自然语言空间"]
        A["UserSearchQueryInput"] --> B["DebouncedSearchTerm"]
    end
    subgraph CodeEntitySpace ["代码实体空间"]
        B --> C["GlobalSearchModal (frontend/common/GlobalSearch.tsx:158)"]
        C --> D["searchApi.globalSearchCount (frontend/common/GlobalSearch.tsx:199)"]
        C --> E["searchApi.globalSearch (frontend/common/GlobalSearch.tsx:184)"]
        E --> F["GlobalSearchResults (frontend/common/GlobalSearchResults.tsx:157)"]
        F --> G["hrefForGlobalSearchItem (frontend/common/GlobalSearchResults.tsx:43)"]
    end
```
**全局搜索模态组件流程**
源码出处： [frontend/common/GlobalSearch.tsx:12-13](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L12-L13), [frontend/common/GlobalSearch.tsx:34](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L34), [frontend/common/GlobalSearch.tsx:158-164](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L158-L164), [frontend/common/GlobalSearch.tsx:184-185](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L184-L185), [frontend/common/GlobalSearch.tsx:199-200](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L199-L200), [frontend/common/GlobalSearchResults.tsx:43-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchResults.tsx#L43-L69), [frontend/common/GlobalSearchResults.tsx:157](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchResults.tsx#L157)

- **搜索输入**：`SearchInput`组件 [frontend/common/GlobalSearch.tsx:26](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L26)处理搜索查询的用户输入。
- **去抖搜索**：`useDebouncedValue` 钩子 [frontend/common/GlobalSearch.tsx:34](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L34) 用于去抖搜索查询，防止用户键入时过多的 API 调用。延迟 1 秒 [frontend/common/GlobalSearch.tsx:168](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L168)后才会触发搜索。
- **搜索选项卡**：`GlobalSearchTabs` [frontend/common/GlobalSearchTabs.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchTabs.tsx) 显示不同对象类型的选项卡（e.g.、“全部”、“术语”、“表格”）。它显示每个类别的计数，通过 `searchApi.globalSearchCount` [frontend/common/GlobalSearch.tsx:199-203](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L199-L203) 获取。
- **搜索结果**： `GlobalSearchResults` [frontend/common/GlobalSearchResults.tsx:157](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchResults.tsx#L157) 呈现匹配项的列表。它突出显示项目名称和描述中的搜索词 [frontend/common/GlobalSearchResults.tsx:106-129](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchResults.tsx#L106-L129)。
- **导航**：当用户点击搜索结果时，`hrefForGlobalSearchItem`[frontend/common/GlobalSearchResults.tsx:43-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchResults.tsx#L43-L69)根据其`SearchObjectType`[frontend/enums/search.ts:6-23](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/search.ts#L6-L23)构造相应的URL以导航到所选项目的详细信息页面。

### 数据流

1. 用户输入`SearchInput`[frontend/common/GlobalSearch.tsx:26](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L26)。
2. `GlobalSearchModal` 中的`query` 状态更新 [frontend/common/GlobalSearch.tsx:160](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L160)。
3. `debouncedQuery` 在 1000 毫秒延迟后通过 `useDebouncedValue` [frontend/common/GlobalSearch.tsx:34](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L34)、[frontend/common/GlobalSearch.tsx:168](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L168) 更新。
4. 如果 `debouncedQuery` 满足最小长度要求 (`GLOBAL_SEARCH_MIN_QUERY_LENGTH` [frontend/common/GlobalSearch.tsx:30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L30))，`useEffect` [frontend/common/GlobalSearch.tsx:180-193](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L180-L193) 会针对所选选项卡触发 `searchApi.globalSearch` [frontend/common/GlobalSearch.tsx:184-185](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L184-L185)，针对所有选项卡触发 `searchApi.globalSearchCount` [frontend/common/GlobalSearch.tsx:199-200](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L199-L200)。
5. 后端返回搜索结果并统计匹配`GlobalSearchRequest`规格 [frontend/types/search.ts:63-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/search.ts#L63-L67)的数量。
6. `GlobalSearchResults` [frontend/common/GlobalSearchResults.tsx:157](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchResults.tsx#L157) 和 `GlobalSearchTabs` [frontend/common/GlobalSearchTabs.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchTabs.tsx) 使用新数据更新。

源码出处： [frontend/common/GlobalSearch.tsx:26-34](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L26-L34), [frontend/common/GlobalSearch.tsx:158-193](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L158-L193), [frontend/common/GlobalSearch.tsx:195-203](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L195-L203), [frontend/common/GlobalSearchResults.tsx:43-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchResults.tsx#L43-L69), [frontend/common/GlobalSearchResults.tsx:157](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchResults.tsx#L157), [frontend/types/search.ts:63-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/search.ts#L63-L67)

## 发现页面

发现页面 (`/discovery`) 提供了带有持久过滤器的高级搜索界面以及保存搜索规则的功能。它允许用户应用更精细的过滤器并管理基于规则的标记，从而扩展了全局搜索功能。

### 实施细节

`DiscoveryView` 组件 [frontend/components/discoveryPage/DiscoveryView.tsx:179](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryView.tsx#L179) 是 Discovery 页面的主入口点。它管理搜索查询、过滤并显示结果。

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["自然语言空间"]
        A["AdvancedSearchQueryInput"] --> B["DiscoveryFiltersSelection"]
    end
    subgraph CodeEntitySpace ["代码实体空间"]
        B --> C["DiscoveryView (frontend/components/discoveryPage/DiscoveryView.tsx:179)"]
        C --> D["DiscoveryFiltersPanel (frontend/components/discoveryPage/DiscoveryFiltersPanel.tsx)"]
        C --> E["discoveryRequest (frontend/components/discoveryPage/DiscoveryView.tsx:53)"]
        E --> F["searchApi.globalSearch (frontend/api/search.ts)"]
        C --> G["RuleTagPopover (frontend/common/RuleTagPopover.tsx)"]
        G --> H["rulesApi.createRule (frontend/api/rules.ts)"]
    end
```
**发现页面组件流程**
源码出处： [frontend/components/discoveryPage/DiscoveryView.tsx:53](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryView.tsx#L53), [frontend/components/discoveryPage/DiscoveryView.tsx:179](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryView.tsx#L179), [frontend/components/discoveryPage/DiscoveryFiltersPanel.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryFiltersPanel.tsx), [frontend/common/RuleTagPopover.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/RuleTagPopover.tsx)

- **初始查询**：页面可以从 URL 搜索参数（`?q=`）接收`initialQuery`和移交令牌（`?n=`）[frontend/app/discovery/page.tsx:21-32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/discovery/page.tsx#L21-L32)，从而允许使用预填充的搜索结果打开。
- **过滤器面板**：`DiscoveryFiltersPanel` 允许用户使用 `GlobalSearchFilters` [frontend/types/search.ts:38-61](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/search.ts#L38-L61) 中定义的各种条件（例如对象类型、标签和数据源）细化搜索。
- **搜索执行**：与全局搜索模式不同，发现页面在执行应用操作时（而不是在去抖时）显式触发搜索。这可确保所有过滤器更改一起应用。
- **规则标记**：“发现”页面允许用户使用 `RuleTagPopover` [frontend/common/RuleTagPopover.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/RuleTagPopover.tsx) 根据当前搜索条件将标签应用于搜索结果。此功能与 `rulesApi.createRule` 交互以将搜索保存为规则。

### 数据流

1. 用户导航到`/discovery`，可能会使用`initialQuery`和`handoverId`[frontend/app/discovery/page.tsx:21-32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/discovery/page.tsx#L21-L32)。
2. `DiscoveryView`初始化`query`和`filters`状态 [frontend/common/GlobalSearch.tsx:160](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearch.tsx#L160)、[frontend/components/discoveryPage/DiscoveryView.tsx:180-181](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryView.tsx#L180-L181)。
3. 用户在`DiscoveryFiltersPanel`[frontend/components/discoveryPage/DiscoveryView.tsx:43](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryView.tsx#L43)中修改搜索词或过滤器。
4. 应用过滤器通过`discoveryRequest`[frontend/components/discoveryPage/DiscoveryView.tsx:53-76](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryView.tsx#L53-L76)更新应用的搜索状态。
5. `searchApi.globalSearch` 使用已编译的`GlobalSearchRequest` 参数 [frontend/types/search.ts:63-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/search.ts#L63-L67) 进行调用。
6. 结果通过 `GlobalSearchResults` [frontend/components/discoveryPage/DiscoveryView.tsx:114-119](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryView.tsx#L114-L119) 呈现。
7. 用户可以创建规则来标记与当前搜索条件匹配的项目。

源码出处： [frontend/app/discovery/page.tsx:21-32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/discovery/page.tsx#L21-L32), [frontend/components/discoveryPage/DiscoveryView.tsx:43-76](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryView.tsx#L43-L76), [frontend/components/discoveryPage/DiscoveryView.tsx:179-184](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/discoveryPage/DiscoveryView.tsx#L179-L184), [frontend/common/GlobalSearchResults.tsx:157](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/GlobalSearchResults.tsx#L157), [frontend/types/search.ts:63-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/search.ts#L63-L67)

## 分析仪表板

分析仪表板提供对对话历史记录的深入了解，包括提出的问题、用户信息、推理和生成的 SQL。

### 实施细节

`AnalyticsView`组件 [frontend/components/analyticsPage/AnalyticsView.tsx:79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L79)负责以表格格式显示分析数据。

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["自然语言空间"]
        A["UserConversationHistoryRequests"] --> B["AnalyticsTableDataExport"]
    end
    subgraph CodeEntitySpace ["代码实体空间"]
        B --> C["AnalyticsView (frontend/components/analyticsPage/AnalyticsView.tsx:79)"]
        C --> D["analyticsApi.list (frontend/api/analytics.ts:14)"]
        D --> E["NextJS 路由处理程序 (frontend/app/api/analytics/route.ts:21)"]
        E --> F["Prisma 客户端 (frontend/prisma/schema.prisma:88)"]
        F --> G["DatabaseTable conversation_analytics"]
        C --> H["TableComponent (frontend/common/Table.tsx)"]
    end
```
**分析仪表板数据流**
源码出处： [frontend/components/analyticsPage/AnalyticsView.tsx:79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L79), [frontend/api/analytics.ts:14](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/analytics.ts#L14), [frontend/app/api/analytics/route.ts:21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/route.ts#L21), [frontend/prisma/schema.prisma:88-102](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma/schema.prisma#L88-L102), [frontend/common/Table.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Table.tsx)

- **数据获取**：`AnalyticsView`使用`analyticsApi.list`[frontend/api/analytics.ts:14-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/analytics.ts#L14-L17)获取对话分析数据。此 API 调用使用带有参数 `skip` 和 `limit` 的 `usePagination` 钩子 [frontend/components/analyticsPage/AnalyticsView.tsx:88](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L88) 进行分页。
- **Next.js 路由处理程序**：`frontend/app/api/analytics/route.ts` [frontend/app/api/analytics/route.ts:21-48](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/route.ts#L21-L48) 中的`GET` 处理程序提供分析数据。
    - 它使用 Prisma 查询 `conversationAnalytics` 表（`ConversationAnalytics` 模型）[frontend/prisma/schema.prisma:88-102](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma/schema.prisma#L88-L102)，通过`ANALYTICS_DAYS`（30 天）[frontend/app/api/analytics/route.ts:12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/route.ts#L12)、[frontend/app/api/analytics/route.ts:29-30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/route.ts#L29-L30) 的固定跟踪窗口进行过滤。
    - 它与 `User` 模型结合来解析显示名称和角色 [frontend/app/api/analytics/route.ts:34-45](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/route.ts#L34-L45)。
    - 处理程序需要通过 `withPermission` [frontend/app/api/analytics/route.ts:21](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/route.ts#L21) 获得 `analytics:read` 权限。
- **表格显示**：获取的数据（`ConversationAnalytics`[frontend/types/analytics.ts:7-16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/analytics.ts#L7-L16)）显示在带有预定义列（`COLUMNS`[frontend/components/analyticsPage/AnalyticsView.tsx:26-77](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L26-L77)）的`Table`组件 [frontend/components/analyticsPage/AnalyticsView.tsx:194-199](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L194-L199)中。
- **CSV 下载**：用户可以将分析数据下载为 CSV 文件。 `handleDownload` 函数 [frontend/components/analyticsPage/AnalyticsView.tsx:145-155](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L145-L155) 对 `analyticsApi.list` 进行 API 调用（无需分页）以检索所有记录并将其导出为 CSV blob [frontend/components/analyticsPage/AnalyticsView.tsx:115-143](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L115-L143)。

源码出处： [frontend/api/analytics.ts:14-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/analytics.ts#L14-L17), [frontend/app/api/analytics/route.ts:12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/route.ts#L12), [frontend/app/api/analytics/route.ts:21-48](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/analytics/route.ts#L21-L48), [frontend/components/analyticsPage/AnalyticsView.tsx:26-77](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L26-L77), [frontend/components/analyticsPage/AnalyticsView.tsx:79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L79), [frontend/components/analyticsPage/AnalyticsView.tsx:88](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L88), [frontend/components/analyticsPage/AnalyticsView.tsx:115-155](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L115-L155), [frontend/components/analyticsPage/AnalyticsView.tsx:194-199](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analyticsPage/AnalyticsView.tsx#L194-L199), [frontend/prisma/schema.prisma:88-102](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/prisma/schema.prisma#L88-L102), [frontend/types/analytics.ts:7-16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/analytics.ts#L7-L16)
