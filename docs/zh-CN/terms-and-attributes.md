# 3.4 术语、属性与 SinglePageComposer

[目录](../../README.md) · [上一章：数据目录工作区](./catalog-workspace.md) · [下一章：图探索](./graph-exploration.md)

> 英文原文：[Terms, Attributes and SinglePageComposer](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 3.4 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [auto_ontology/dal/datasources.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/datasources.py)
- [auto_ontology/dal/owners.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/owners.py)
- [auto_ontology/dal/tests/test_golden.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/test_golden.py)
- [auto_ontology/server/sql_attributes/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/router.py)
- [frontend/api/sqlAttributes.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/sqlAttributes.ts)
- [frontend/api/terms.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/terms.ts)
- [frontend/app/api/nodes/[node_id]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/nodes/%5Bnode_id%5D/route.ts)
- [frontend/app/api/sql-attributes/[attr_id]/description-suggestion/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sql-attributes/%5Battr_id%5D/description-suggestion/route.ts)
- [frontend/app/api/sql-attributes/[attr_id]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sql-attributes/%5Battr_id%5D/route.ts)
- [frontend/app/api/sql-attributes/validate/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sql-attributes/validate/route.ts)
- [frontend/common/Breadcrumbs.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Breadcrumbs.tsx)
- [frontend/common/CertificationBadge.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/CertificationBadge.tsx)
- [frontend/common/CertificationSelect.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/CertificationSelect.tsx)
- [frontend/common/OwnerLabel.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/OwnerLabel.tsx)
- [frontend/common/SinglePageComposer.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx)
- [frontend/common/SinglePageView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageView.tsx)
- [frontend/common/SqlBlock.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SqlBlock.tsx)
- [frontend/common/Table.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Table.tsx)
- [frontend/components/termsPage/TermsView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx)
- [frontend/enums/datasources.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/datasources.ts)
- [frontend/types/composer-section.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts)
- [frontend/types/table.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/table.ts)
- [frontend/types/terms.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts)

</details>

本页详细介绍了用于管理“术语”、“列属性”和“SQL 属性”的前端组件架构、数据流和 API 绑定。该系统的核心是基于部分的编写器框架 (`SinglePageComposer`) [frontend/common/SinglePageComposer.tsx:7-139](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L7-L139)，它标准化了跨目录和语义实体的渲染、编辑状态、认证控制和延迟补丁持久性。

---

## 1. SinglePageComposer 框架和截面类型

`SinglePageComposer` 组件 [frontend/common/SinglePageComposer.tsx:100-155](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L100-L155) 充当结构化细节视图的多态引擎。它使用一组类型化的 `ComposerSection` 定义 [frontend/types/composer-section.ts:204-215](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts#L204-L215) 并呈现一个由标题、可选 left/right 面板 [frontend/common/SinglePageComposer.tsx:106-107](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L106-L107) 和垂直堆叠部分组成的布局。

### 部分种类和接口

部分的类型由`ComposerSectionKind`[frontend/enums/datasources.ts:28-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/datasources.ts#L28-L46)枚举，将自然语言概念映射到具体的React渲染块：
* `TEXT_CARD`：渲染文本块，支持编辑和AI驱动的描述建议 [frontend/types/composer-section.ts:14-23](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts#L14-L23)。
* `TAG_LIST`：处理纯字符串集合（e.g.、同义词或样本值）[frontend/types/composer-section.ts:25-36](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts#L25-L36)。
* `INFO_GRID`：显示标签值键对 [frontend/types/composer-section.ts:38-43](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts#L38-L43)。
* `DATA_TABLE`：使用 `Table` [frontend/common/Table.tsx:59-191](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Table.tsx#L59-L191) 渲染表格网格，支持行选择和单元格格式（`ComposerColumnType.TEXT`、`TAGS`、`CERTIFICATION`）[frontend/types/composer-section.ts:45-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts#L45-L92)。
* `ENTITY_TAGS`：通过碎片删除和内联添加来管理关系标签 [frontend/types/composer-section.ts:146-164](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts#L146-L164)。
* `SQL_BLOCK`：使用 `SqlBlock` [frontend/common/SinglePageComposer.tsx:32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L32) 呈现语法突出显示的 SQL 表达式。
* `OWNER`：通过`OwnersSelect`[frontend/common/SinglePageComposer.tsx:38](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L38)和`OwnerLabel`[frontend/common/SinglePageComposer.tsx:37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L37)管理user/group所有权分配。

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["TermDetailsPage"]
        B["DescriptionCard"]
        C["SynonymsList"]
        D["ColumnAttributesTable"]
    end

    subgraph "CodeEntitySpace"
        E["SinglePageComposer / frontend/common/SinglePageComposer.tsx:7-139"]
        F["ComposerTextCardSection / frontend/types/composer-section.ts:14-23"]
        G["ComposerTagListSection / frontend/types/composer-section.ts:25-36"]
        H["ComposerDataTableSection / frontend/types/composer-section.ts:80-92"]
    end

    A --> E
    B --> F
    C --> G
    D --> H

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#ccf,stroke:#333,stroke-width:2px
    style F fill:#ccf,stroke:#333,stroke-width:2px
    style G fill:#ccf,stroke:#333,stroke-width:2px
    style H fill:#ccf,stroke:#333,stroke-width:2px
```
**图 1：将自然语言实体映射到 Composer 组件**

源码出处：
- [frontend/common/SinglePageComposer.tsx:7-139](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L7-L139)
- [frontend/types/composer-section.ts:14-215](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts#L14-L215)
- [frontend/enums/datasources.ts:28-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/datasources.ts#L28-L46)
- [frontend/common/Table.tsx:59-191](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Table.tsx#L59-L191)

---

## 2. TermsView和页面构成

`TermsView` 组件 [frontend/components/termsPage/TermsView.tsx:6-48](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx#L6-L48) 管理分页术语列表 (`TermCard`) [frontend/components/termsPage/TermsView.tsx:119-184](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx#L119-L184) 以及单个术语、列属性和 SQL 属性详细信息页面。

### 面包屑路径和焦点路由

当用户导航到特定记录或子属性时，`termFocusTrail` 会构建上下文感知的面包屑层次结构 [frontend/components/termsPage/TermsView.tsx:56-80](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx#L56-L80)。 `SinglePageView` 包装器管理异步数据加载 [frontend/common/SinglePageView.tsx:44-62](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageView.tsx#L44-L62) 并将渲染委托给 `SinglePageComposer`。

```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["UserSelectsTermListCard"]
        B["ViewTermDetailWithAttributes"]
    end

    subgraph "CodeEntitySpace"
        C["TermsView / frontend/components/termsPage/TermsView.tsx:6-48"]
        D["termFocusTrail / frontend/components/termsPage/TermsView.tsx:56-80"]
        E["SinglePageView / frontend/common/SinglePageView.tsx:44-62"]
        F["SinglePageComposer / frontend/common/SinglePageComposer.tsx:100-155"]
    end

    A --> C
    C --> D
    D --> E
    E --> F

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#ccf,stroke:#333,stroke-width:2px
    style D fill:#ccf,stroke:#333,stroke-width:2px
    style E fill:#ccf,stroke:#333,stroke-width:2px
    style F fill:#ccf,stroke:#333,stroke-width:2px
```
**图 2：TermsView 导航和合成流程**

源码出处：
- [frontend/components/termsPage/TermsView.tsx:6-80](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx#L6-L80)
- [frontend/common/SinglePageView.tsx:44-62](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageView.tsx#L44-L62)
- [frontend/common/SinglePageComposer.tsx:100-155](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L100-L155)

---

## 3.列和SQL属性编辑

属性表示业务术语和物理数据库结构或语义 SQL 表达式之间的联系。

### 数据契约和API集成

* **列属性 (`ColumnAttribute`)**：表示通过 `HAS_ATTRIBUTE` 映射到术语或通过 `SEMANTIC_FK` [frontend/types/terms.ts:77-96](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts#L77-L96) 引用的列。通过`termsApi.updateColumnAttribute`[frontend/api/terms.ts:101-109](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/terms.ts#L101-L109)编辑。
* **SQL 属性 (`SqlAttribute`)**：表示由 SQL 表达式 [frontend/types/terms.ts:97-111](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts#L97-L111) 定义的虚拟计算指标。通过 `sqlAttributesApi` [frontend/api/sqlAttributes.ts:50-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/sqlAttributes.ts#L50-L67) 和代理路由 [frontend/app/api/sql-attributes/[attr_id]/route.ts:11-30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sql-attributes/%5Battr_id%5D/route.ts#L11-L30) 进行管理。

| 属性类型 | 主要API模块 | 关键端点/方法 | 授权/许可 |
| :--- | :--- | :--- | :--- |
| **列属性** | `frontend/api/terms.ts` [frontend/api/terms.ts:90-112](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/terms.ts#L90-L112) | `getColumnAttributes`, `updateColumnAttribute` | 目录阅读/编辑 |
| **SQL 属性** | `frontend/api/sqlAttributes.ts` [frontend/api/sqlAttributes.ts:50-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/sqlAttributes.ts#L50-L67) | `get`, `validate`, `create`, `update`, `patch`, `delete` | `withPermission({ catalog: ['edit'] })` [frontend/app/api/sql-attributes/[attr_id]/route.ts:17-29](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sql-attributes/%5Battr_id%5D/route.ts#L17-L29) |

源码出处：
- [frontend/types/terms.ts:77-111](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts#L77-L111)
- [frontend/api/terms.ts:90-112](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/terms.ts#L90-L112)
- [frontend/api/sqlAttributes.ts:50-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/sqlAttributes.ts#L50-L67)
- [frontend/app/api/sql-attributes/[attr_id]/route.ts:11-30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/sql-attributes/%5Battr_id%5D/route.ts#L11-L30)

---

## 4. 认证和延期补丁保存

该框架使用延迟补丁机制将 UI 表单输入与后端持久性分离。

### 认证状态管理

认证状态跟踪字段或实体是`Pending Approval`还是`Certified`[frontend/common/CertificationSelect.tsx:52-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/CertificationSelect.tsx#L52-L66)。 `CertificationSelect`组件管理本地挂起的旋转器状态并异步调用`onChange`回调 [frontend/common/CertificationSelect.tsx:29-50](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/CertificationSelect.tsx#L29-L50)。服务器端重新计算保证更新属性的认证会自动汇总以重新计算父术语的聚合认证状态 [frontend/types/terms.ts:34-41](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts#L34-L41)。

### 延迟批量保存

当在`SinglePageComposer`内编辑字段时，更改会在本地以`Record<string, ComposerEditValue>`[frontend/common/SinglePageComposer.tsx:42](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L42)；[frontend/common/SinglePageComposer.tsx:115-117](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L115-L117)的形式进行。仅当用户通过 `onPatchEdits` 回调明确确认时才会发生持久化，从而实现跨部分的批量更新并减少往返开销。

源码出处：
- [frontend/common/CertificationSelect.tsx:29-100](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/CertificationSelect.tsx#L29-L100)
- [frontend/types/terms.ts:34-41](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts#L34-L41)
- [frontend/common/SinglePageComposer.tsx:42](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L42)；[frontend/common/SinglePageComposer.tsx:115-117](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L115-L117)
