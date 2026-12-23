# 3.3 数据目录工作区

[目录](../../README.md) · [上一章：聊天体验](./chat.md) · [下一章：术语、属性与 SinglePageComposer](./terms-and-attributes.md)

> 英文原文：[Data Catalog Workspace](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 3.3 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [frontend/api/datasources.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/datasources.ts)
- [frontend/api/types.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/types.ts)
- [frontend/app/data/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/data/page.tsx)
- [frontend/components/dataPage/DataTree.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/dataPage/DataTree.tsx)
- [frontend/components/dataPage/DataWorkspaceView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/dataPage/DataWorkspaceView.tsx)
- [frontend/lib/data/catalog-branch-loaded.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/catalog-branch-loaded.ts)
- [frontend/lib/data/catalog-ids.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/catalog-ids.ts)
- [frontend/lib/data/data-catalog-path.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/data-catalog-path.ts)
- [frontend/lib/data/datasource-tree-merge.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/datasource-tree-merge.ts)
- [frontend/lib/data/tree-focus-page.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/tree-focus-page.ts)
- [frontend/types/datasources.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/datasources.ts)

</details>

数据目录工作区提供了一个交互式分层界面，用于导航、检查和编辑企业数据库元数据（数据库、模式、表和列）。它通过延迟加载、状态持久性、不可变树合并和目标节点修补，将高级用户导航与底层后端持久性联系起来。

---

## 1. 工作空间架构和`DataWorkspaceView`

工作区的根编排组件是 `DataWorkspaceView` (`[frontend/components/dataPage/DataWorkspaceView.tsx:101](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/dataPage/DataWorkspaceView.tsx#L101)`)，托管在 Next.js 应用程序路由器布局 (`[frontend/app/data/page.tsx:9-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/data/page.tsx#L9-L28)`) 内。它维护全局数据库状态，解析 URL 搜索参数以确定当前 `focus` 路径 (`[frontend/components/dataPage/DataWorkspaceView.tsx:109-111](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/dataPage/DataWorkspaceView.tsx#L109-L111)`)，处理窗口焦点上的错误恢复 (`[frontend/components/dataPage/DataWorkspaceView.tsx:163-168](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/dataPage/DataWorkspaceView.tsx#L163-L168)`)，并驱动面包屑生成 (`[frontend/components/dataPage/DataWorkspaceView.tsx:45-84](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/dataPage/DataWorkspaceView.tsx#L45-L84)`)。

标题：工作空间初始化和焦点分辨率
```mermaid
graph TD
    BrowserURLState["浏览器 URL 状态"] --> QueryParam["URLSearchParams 焦点"]
    QueryParam --> DataWorkspaceView["DataWorkspaceView.tsx"]
    DataWorkspaceView --> getDBs["datasources.getDBs()"]
    getDBs --> resolveNode["resolveTreeNode()"]
    resolveNode --> buildPage["buildTreeFocusPageFormat()"]
    buildPage --> SinglePageView["SinglePageView"]

    style DataWorkspaceView fill:none,stroke:#333,stroke-width:2px
    style resolveNode fill:none,stroke:#333,stroke-width:2px
    style buildPage fill:none,stroke:#333,stroke-width:2px
```

*图1：`DataWorkspaceView`初始化和焦点分辨率数据流。*

源码出处： `[frontend/components/dataPage/DataWorkspaceView.tsx:45-168](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/dataPage/DataWorkspaceView.tsx#L45-L168)`, `[frontend/app/data/page.tsx:9-28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/data/page.tsx#L9-L28)`

---

## 2. 延迟加载和焦点路径路由

为了避免在初始加载期间出现详尽的有效负载大小，当用户通过 `focus` 查询参数扩展树或深层链接时，数据目录会延迟加载数据库节点。

### 焦点路径解析和分支检查
系统使用 `isCatalogBranchLoadedForFocus` (`[frontend/lib/data/catalog-branch-loaded.ts:12-38](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/catalog-branch-loaded.ts#L12-L38)`) 验证请求的树枝是否已加载。如果子架构、表或列丢失，`datasources` (`[frontend/api/datasources.ts:31-120]`) 中的异步获取器会根据需要填充分支。

函数 `resolveTreeNode` (`[frontend/lib/data/tree-focus-page.ts:54-86](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/tree-focus-page.ts#L54-L86)`) 根据本地 `Database[]` 数组解析 `focusId` 字符串（管道分隔的标识符，例如 `dbId|schemaId|tableId|columnId`），返回一个可区分的联合 `TreeResolved` (`[frontend/lib/data/tree-focus-page.ts:26-38](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/tree-focus-page.ts#L26-L38)`)，表示 `NONE`， `LOADING`、`DB`、`SCHEMA`、`TABLE` 或 `COLUMN`。

标题：延迟加载分支评估和树合并
```mermaid
graph TD
    URLFocusParam["URL 焦点参数"] --> BranchCheck["isCatalogBranchLoadedForFocus()"]
    BranchCheck -- "分支加载" --> ResolveNode["resolveTreeNode()"]
    BranchCheck -- "分支缺失" --> FetchTables["datasources.getTablesForSchema()"]
    FetchTables --> MergeTables["mergeTablesIntoSchema()"]
    ResolveNode --> BuildPage["buildTreeFocusPageFormat()"]

    style BranchCheck fill:none,stroke:#333,stroke-width:2px
    style ResolveNode fill:none,stroke:#333,stroke-width:2px
    style FetchTables fill:none,stroke:#333,stroke-width:2px
    style MergeTables fill:none,stroke:#333,stroke-width:2px
```

*图2：延迟加载分支评估和树合并流程。*

源码出处： `[frontend/lib/data/catalog-branch-loaded.ts:12-38](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/catalog-branch-loaded.ts#L12-L38)`, `[frontend/lib/data/tree-focus-page.ts:26-86](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/tree-focus-page.ts#L26-L86)`, `[frontend/api/datasources.ts:31-120](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/datasources.ts#L31-L120)`

---

## 3. 树合并实用程序和状态不变性

当异步数据从架构、表或列获取返回时，客户端会更新分层状态，而不会触发全树重新渲染或丢失现有元数据。这是由位于 `datasource-tree-merge.ts` (`[frontend/lib/data/datasource-tree-merge.ts:7-160](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/datasource-tree-merge.ts#L7-L160)`) 中的纯合并实用程序处理的。

主要功能包括：
- `mergeSchemasIntoDatabase` (`[frontend/lib/data/datasource-tree-merge.ts:7-15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/datasource-tree-merge.ts#L7-L15)`)：使用新获取的模式更新目标数据库。
- `mergeTablesIntoSchema` (`[frontend/lib/data/datasource-tree-merge.ts:17-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/datasource-tree-merge.ts#L17-L37)`)：遍历数据库以定位模式 ID 并更新其表数组。
- `mergeColumnsIntoTable` (`[frontend/lib/data/datasource-tree-merge.ts:40-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/datasource-tree-merge.ts#L40-L66)`)：将列定义更新到特定的表节点。
- `mergeDatabaseCatalog` (`[frontend/lib/data/datasource-tree-merge.ts:144-160](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/datasource-tree-merge.ts#L144-L160)`)：跨多个数据库执行深度结构合并，在附加新实体的同时保留丰富的现有节点属性。

源码出处： `[frontend/lib/data/datasource-tree-merge.ts:7-160](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/datasource-tree-merge.ts#L7-L160)`

---

## 4.目录节点修补和API集成

用户可以直接在工作区中修改目录属性（例如描述、示例值和认证标志）。这些突变流经 `datasources.updateNode` (`[frontend/api/datasources.ts:117-120](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/datasources.ts#L117-L120)`)，后者使用 `NodePatch` 负载 (`[frontend/api/types.ts:40-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/types.ts#L40-L46)`) 向 `/nodes/{nodeId}` 端点发出 `PATCH` 请求。

标题：目录节点补丁突变和树更新
```mermaid
graph TD
    ComposerUI["SinglePageComposer UI 编辑"] --> UpdateNode["datasources.updateNode()"]
    UpdateNode --> PatchEndpoint["PATCH /nodes/:id"]
    PatchEndpoint --> PatchTree["patchNodeInTree()"]
    PatchTree --> StateUpdate["React State 更新的不可变路径"]

    style UpdateNode fill:none,stroke:#333,stroke-width:2px
    style PatchEndpoint fill:none,stroke:#333,stroke-width:2px
    style PatchTree fill:none,stroke:#333,stroke-width:2px
```

*图 3：目录节点补丁突变和树更新生命周期。*

在本地，`patchNodeInTree` (`[frontend/lib/data/datasource-tree-merge.ts:168-211](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/datasource-tree-merge.ts#L168-L211)`) 通过仅克隆从根到节点的特定分支路径，将补丁应用到目标节点，保持不受影响的兄弟分支引用相等，以获得最佳的 React 重新渲染性能。

源码出处： `[frontend/api/datasources.ts:117-120](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/datasources.ts#L117-L120)`, `[frontend/api/types.ts:40-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/types.ts#L40-L46)`, `[frontend/lib/data/datasource-tree-merge.ts:168-239](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/data/datasource-tree-merge.ts#L168-L239)`
