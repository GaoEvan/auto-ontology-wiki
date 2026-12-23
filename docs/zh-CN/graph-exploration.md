# 3.5 图探索

[目录](../../README.md) · [上一章：术语、属性与 SinglePageComposer](./terms-and-attributes.md) · [下一章：发现、全局搜索与分析](./discovery-and-search.md)

> 英文原文：[Graph Exploration](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 3.5 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [auto_ontology/dal/exploration.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/exploration.py)
- [auto_ontology/dal/tests/test_exploration.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/test_exploration.py)
- [auto_ontology/server/exploration/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/exploration/router.py)
- [frontend/api/exploration.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/exploration.ts)
- [frontend/app/exploration/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/exploration/page.tsx)
- [frontend/common/DataTreeSelect/DataTreeSelect.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/DataTreeSelect/DataTreeSelect.tsx)
- [frontend/common/PropertyRow.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/PropertyRow.tsx)
- `frontend/common/SearchInput.tsx`
- [frontend/components/chatPage/FormattedContent.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/FormattedContent.tsx)
- [frontend/components/chatPage/MessageBubble.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/MessageBubble.tsx)
- [frontend/components/dataPage/catalog-node-utils.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/dataPage/catalog-node-utils.ts)
- [frontend/components/dataPage/get-table-type.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/dataPage/get-table-type.ts)
- `frontend/components/explorationPage/DatabaseFilter.tsx`
- [frontend/components/explorationPage/ExplorationData.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationData.tsx)
- [frontend/components/explorationPage/ExplorationLoader.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationLoader.tsx)
- [frontend/components/explorationPage/ExplorationView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx)
- [frontend/components/explorationPage/HoverNodeCard.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/HoverNodeCard.tsx)
- [frontend/components/explorationPage/graph/GraphCanvas.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/GraphCanvas.tsx)
- [frontend/components/explorationPage/graph/ZoomControls.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/ZoomControls.tsx)
- [frontend/components/explorationPage/graph/nodeTypeColors.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/nodeTypeColors.ts)
- [frontend/components/explorationPage/index.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/index.ts)
- [frontend/enums/certification.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/certification.ts)
- [frontend/enums/exploration.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/exploration.ts)
- [frontend/lib/certification.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/certification.ts)
- [frontend/lib/formatMessageContent.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/formatMessageContent.ts)
- [frontend/public/exploration-loader.svg](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/public/exploration-loader.svg)
- [frontend/types/exploration.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/exploration.ts)

</details>

## 目的和范围

图形探索页面在企业数据结构和语义本体上提供了交互式、WebGL加速的可视化层。它使技术用户和数据工程师能够检查表、视图、列、SQL 表达式和语义术语 (`Term`) 之间的结构依赖性。主要实现位于`frontend/components/explorationPage/ExplorationView.tsx`[frontend/components/explorationPage/ExplorationView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx)，它利用`GraphCanvas.tsx`[frontend/components/explorationPage/graph/GraphCanvas.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/GraphCanvas.tsx)包装的Sigma.js库来管理节点扩展、折叠、悬停检查和多跳语义路径跟踪。

---

## 1. 探索架构和数据流

图形探索模块在Next.js客户端React组件和`auto_ontology/server/exploration/router.py`[auto_ontology/server/exploration/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/exploration/router.py)中定义的FastAPI后端端点之间进行协调。客户端通过`explorationApi`[frontend/api/exploration.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/exploration.ts)方法获取初始图拓扑，例如`getDataExplorationGraph`和`getSemanticExplorationGraph`[frontend/api/exploration.ts:39-142](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/exploration.ts#L39-L142)。

`ExplorationView.tsx` 中的状态机跟踪图形层（`ExplorationLayer.Data` 与 `ExplorationLayer.Semantic`）、活动扩展、选择过滤器 (`DatabaseFilter.tsx`) 和悬停状态。当用户与节点交互时，应用程序通过粒度端点（e.g.、`getTableExplorationDetails`、`getTermExplorationDetails`）触发增量获取，并使用`GraphController`接口 [frontend/components/explorationPage/ExplorationView.tsx:1-57](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L1-L57)将新节点和边移植到Sigma图实例中。

### 图：自然语言空间到代码实体空间（探索数据管道）

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["自然语言与语义空间"]
        Term["语义术语/领域概念"]
        Table["企业表/数据视图"]
    end

    subgraph FrontendCodeSpace ["前端组件和 API 空间"]
        View["ExplorationView.tsx"]
        Api["explorationApi (frontend/api/exploration.ts)"]
        Canvas["GraphCanvas.tsx（Sigma.js包装）"]
    end

    subgraph BackendCodeSpace ["后端FastAPI和DAL空间"]
        Router["auto_ontology/server/exploration/router.py"]
        Dal["auto_ontology/dal/exploration.py"]
        DB[(Postgres / pgvector)]
    end

    Term -->|触发点击| View
    Table -->|触发点击| View
    View -->|调用方法| Api
    Api -->|HTTP GET /exploration/...| Router
    Router -->|调用查询函数| Dal
    Dal -->|执行SQL/Vector查询| DB
    DB -->|返回图 DTO| Dal
    Dal -->|返回 DataGraphNodeDto / SemanticGraphNodeDto| Router
    Router -->|JSON 响应| Api
    Api -->|转换 DTO| View
    View -->|调用GraphController| Canvas

    style NaturalLanguageSpace fill:#f5f5f5,stroke:#333,stroke-width:1px
    style FrontendCodeSpace fill:#f5f5f5,stroke:#333,stroke-width:1px
    style BackendCodeSpace fill:#f5f5f5,stroke:#333,stroke-width:1px
```
源码出处：
- [frontend/components/explorationPage/ExplorationView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx)
- [frontend/api/exploration.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/exploration.ts)
- [auto_ontology/server/exploration/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/exploration/router.py)
- [auto_ontology/dal/exploration.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/exploration.py)

---

## 2. Sigma.js GraphCanvas 和 WebGL 渲染

图形渲染性能是通过`GraphCanvas.tsx`[frontend/components/explorationPage/graph/GraphCanvas.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/GraphCanvas.tsx)实现的，它将Sigma.js与D3力导向模拟（`d3-force`）[frontend/components/explorationPage/graph/GraphCanvas.tsx:11-12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/GraphCanvas.tsx#L11-L12)集成在一起。

### 关键渲染类和着色器
*   **`NodeCircleBorderProgram`**：组合`NodeCircleProgram`和`@sigma/node-border`的`NodeBorderProgram`[frontend/components/explorationPage/graph/GraphCanvas.tsx:52-65](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/GraphCanvas.tsx#L52-L65)。它使用节点的类型强调色 (`NODE_TYPE_ACCENT_COLOR`) 在柔和填充圆盘 (`NODE_TYPE_COLOR_LIGHT` / `NODE_TYPE_COLOR_DARK`) [frontend/components/explorationPage/graph/GraphCanvas.tsx:40-130](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/GraphCanvas.tsx#L40-L130) 上绘制固定像素宽度的轮廓 (`NODE_BORDER_WIDTH = 2`)。
*   **`NoopNodeProgram`**：替换 Sigma 的默认悬停重绘程序 [frontend/components/explorationPage/graph/GraphCanvas.tsx:80-100](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/GraphCanvas.tsx#L80-L100)。标准 Sigma 行为会重新绘制顶部 WebGL 层上的悬停节点，否则这会掩盖居中的文本标签。 `NoopNodeProgram` 抑制二次绘制以保持字幕连续可见。
*   **`GraphController`**：公开的句柄为图形突变提供命令式控制，包括`addExpansion`、`collapseExpansion`、`highlightPath`，以及与`ZoomControls.tsx`[frontend/components/explorationPage/graph/ZoomControls.tsx:16-53](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/ZoomControls.tsx#L16-L53)一起管理的相机转换。

### 图：自然语言空间到代码实体空间（渲染和强制管道）

```mermaid
graph TD
    subgraph UIInteraction ["用户UI交互空间"]
        ClickEvent["用户点击/缩放事件"]
    end

    subgraph ControllerSpace ["图控制器和状态空间"]
        ZoomCtrl["ZoomControls.tsx (animatedReset / animatedZoom)"]
        GraphCtrl["GraphController 接口 (addExpansion / collapseExpansion)"]
    end

    subgraph RenderingSpace ["Sigma.js 渲染和D3物理空间"]
        Canvas["GraphCanvas.tsx"]
        CompoundProg["NodeCircleBorderProgram（西格玛复合着色器）"]
        Sim["d3-力 (forceSimulation / forceManyBody / forceLink)"]
    end

    ClickEvent --> ZoomCtrl
    ClickEvent --> GraphCtrl
    ZoomCtrl -->|调用相机API| Canvas
    GraphCtrl -->|更新笔迹图| Canvas
    Canvas --> CompoundProg
    Canvas --> Sim

    style UIInteraction fill:#f5f5f5,stroke:#333,stroke-width:1px
    style ControllerSpace fill:#f5f5f5,stroke:#333,stroke-width:1px
    style RenderingSpace fill:#f5f5f5,stroke:#333,stroke-width:1px
```
源码出处：
- [frontend/components/explorationPage/graph/GraphCanvas.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/GraphCanvas.tsx)
- [frontend/components/explorationPage/graph/ZoomControls.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/graph/ZoomControls.tsx)

---

## 3. 节点扩展、嫁接与限制

当用户点击探索节点时，`ExplorationView.tsx`根据节点实体类型（Term、Table、Column、ColumnAttribute、Sql、Schema）[frontend/components/explorationPage/ExplorationView.tsx:1-138](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L1-L138)执行特定的扩展策略。

### 扩展功能和限制
为了防止密集连接的数据库模式上的浏览器内存耗尽和画布泛滥，硬约束应用于所有扩展有效负载：
*   **表和视图**：`COLUMN_EXPAND_LIMIT = 40` [frontend/components/explorationPage/ExplorationView.tsx:98](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L98)、`TERM_EXPAND_LIMIT = 20` [frontend/components/explorationPage/ExplorationView.tsx:99](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L99) 和 `TABLE_SQL_EXPAND_LIMIT = 20` [frontend/components/explorationPage/ExplorationView.tsx:106](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L106)。
*   **术语**：`TERM_TABLE_EXPAND_LIMIT = 20`、`TERM_RELATED_TERMS_EXPAND_LIMIT = 20`、`TERM_COLUMN_ATTRIBUTE_EXPAND_LIMIT = 40` 和 `TERM_SQL_ATTRIBUTE_EXPAND_LIMIT = 40` [frontend/components/explorationPage/ExplorationView.tsx:109-119](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L109-L119)。
*   **架构和列**：`SCHEMA_TABLE_EXPAND_LIMIT = 80`、`COLUMN_ATTRIBUTE_COLUMN_EXPAND_LIMIT = 40`，以及由后端扫描 [frontend/components/explorationPage/ExplorationView.tsx:125-135](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L125-L135) 覆盖的引用列。

通过扩展添加的节点与原始 ID (`originId`) 相关联。图形控制器按源对节点进行引用计数，允许多个扩展共存并确保折叠子树仅删除其临时后代。

源码出处：
- [frontend/components/explorationPage/ExplorationView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx)

---

## 4. 悬停卡和活动细节面板

图实体支持两层检查：
1.  **悬停检查 (`HoverNodeCard.tsx`)**：当光标进入节点的边界半径时立即出现。通过启用 `pointer-events-none` 的屏幕坐标 (`style={{ left: x, top: y }}`) 定位，它可以快速显示元数据、实体类型和关系计数，而不会阻塞图形 pan/zoom 操作。
2.  **活动细节面板（`ActiveDataCard.tsx`、`ActiveTermCard.tsx`、`ActiveExpansionCard.tsx`）**：选择节点时渲染。对于数据节点，`ActiveDataCard` 提供到数据目录工作区、ID 和描述的属性行、表类型 (`getTableType`)、区域 (`ZonesRow`) 以及列、SQL 查询和相关表 [frontend/components/explorationPage/ExplorationData.tsx:73-174](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationData.tsx#L73-L174) 的聚合计数的深层链接。

源码出处：
- [frontend/components/explorationPage/ExplorationData.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationData.tsx)
- [frontend/types/exploration.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/exploration.ts)

---

## 5. 语义链接路径和瞬态节点嫁接

当研究两个语义术语之间的关系时，用户可以通过`expandSemanticConnection`[frontend/components/explorationPage/ExplorationView.tsx:1-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L1-L69)检查连接它们的底层数据路径。

### 链接路径分辨率
1.  **API检索**：调用`explorationApi.getSemanticLinkPath(termId, otherTermId)`，返回一个`ExplorationLinkPathDto`，其中包含`ExplorationLinkPathHopDto`跳的有序列表（e.g.，`Term -> Table -> Column -> ColumnAttribute -> Term`）[frontend/api/exploration.ts:76-79](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/exploration.ts#L76-L79)，[frontend/types/exploration.ts:141-158](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/exploration.ts#L141-L158)。
2.  **瞬态嫁接**：中间表、列和属性跳节点在唯一的起源前缀下嫁接到图上：
    `LINK_PATH_ORIGIN_PREFIX = '__link_path__:'` [frontend/components/explorationPage/ExplorationView.tsx:67-68](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L67-L68) 与 `linkPathOriginId(edgeId)` [frontend/components/explorationPage/ExplorationView.tsx:68](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L68) 组合。
3.  **图 ID 唯一性**：帮助器`pathNodeGraphId(node)`确保列和属性节点接收不同的前缀（`column:`、`attribute:`），以防止独立表 [frontend/components/explorationPage/ExplorationView.tsx:88-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L88-L92)之间发生冲突。
4.  **路径突出显示**：`controller.highlightPath()`在视觉上强调遍历序列，随后在折叠边缘或重置选择 [frontend/components/explorationPage/ExplorationView.tsx:1-138](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx#L1-L138)时清除该序列。

源码出处：
- [frontend/components/explorationPage/ExplorationView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx)
- [frontend/api/exploration.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/exploration.ts)
- [frontend/types/exploration.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/exploration.ts)
