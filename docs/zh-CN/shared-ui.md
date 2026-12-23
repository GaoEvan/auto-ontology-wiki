# 3.8 共享 UI 组件库

[目录](../../README.md) · [上一章：设置与管理](./settings.md) · [下一章：API 接口与集成](./api-and-integrations.md)

> 英文原文：[Shared UI Component Library](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 3.8 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [frontend/app/api/model/export/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/model/export/route.ts)
- [frontend/app/chat/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/chat/page.tsx)
- [frontend/app/globals.css](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/globals.css)
- [frontend/app/settings/import-export/ImportExportView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/ImportExportView.tsx)
- [frontend/app/settings/import-export/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/page.tsx)
- [frontend/common/Button/Button.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/Button.tsx)
- [frontend/common/Button/CopyButton.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/CopyButton.tsx)
- [frontend/common/Button/index.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/index.ts)
- [frontend/common/EmptyState/EmptyState.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/EmptyState/EmptyState.tsx)
- [frontend/common/FileUpload/FileUpload.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/FileUpload/FileUpload.tsx)
- [frontend/common/FileUpload/index.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/FileUpload/index.ts)
- `frontend/common/Label.tsx`
- [frontend/common/Popover.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Popover.tsx)
- [frontend/common/PopoverMenu.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/PopoverMenu.tsx)
- [frontend/common/ProgressBar/ProgressBar.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/ProgressBar/ProgressBar.tsx)
- [frontend/common/ProgressBar/index.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/ProgressBar/index.ts)
- [frontend/common/Skeleton.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Skeleton.tsx)
- [frontend/common/TagInput.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/TagInput.tsx)
- [frontend/common/icons/Icon.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/icons/Icon.tsx)
- [frontend/common/icons/svg/certification.svg](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/icons/svg/certification.svg)
- [frontend/common/icons/svg/download.svg](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/icons/svg/download.svg)
- [frontend/common/modal/ColumnAttributesModal.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/ColumnAttributesModal.tsx)
- [frontend/common/modal/ConfirmModal.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/ConfirmModal.tsx)
- [frontend/common/modal/DataDetailsModal.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/DataDetailsModal.tsx)
- [frontend/common/modal/ModalCreateNewItem.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/ModalCreateNewItem.tsx)
- [frontend/common/modal/ModalWithSteps.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/ModalWithSteps.tsx)
- [frontend/common/modal/RelationshipsModal.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/RelationshipsModal.tsx)
- [frontend/common/modal/SqlAttributesModal.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/SqlAttributesModal.tsx)
- [frontend/components/apiTokensPage/ApiTokensView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/apiTokensPage/ApiTokensView.tsx)
- [frontend/components/chatPage/SemanticNotReady.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/SemanticNotReady.tsx)
- [frontend/components/explorationPage/ExplorationSemantic.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationSemantic.tsx)
- [frontend/components/settings/ColorPicker.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/settings/ColorPicker.tsx)
- [frontend/enums/button.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/button.ts)
- [frontend/enums/popover.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/popover.ts)
- [frontend/enums/progressBar.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/progressBar.ts)
- [frontend/hooks/usePagination.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/hooks/usePagination.ts)
- [frontend/lib/useSmoothProgress.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/useSmoothProgress.ts)

</details>

本页详细介绍了位于`frontend/common`的共享UI组件库。该库提供了一组可重用的 React 组件和样式约定，以确保整个 Auto Ontology 前端应用程序具有一致的外观和感觉。它包括 `Button`、`Table`、`Modals`、`Popover`、`Icons`、`ProgressBar`、`FileUpload`、`EmptyState` 和 `Toast` 等原语，以及全局样式定义`globals.css`。

## 样式和`globals.css`约定

前端应用程序使用 Tailwind CSS 实现实用优先的样式，并辅以 `frontend/app/globals.css` [frontend/app/globals.css:8-9](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/globals.css#L8-L9) 中定义的自定义 CSS。该全局样式表定义了主题变量、关键帧动画和第三方组件的覆盖，以与应用程序的设计语言保持一致。

### 主题变量

`globals.css`中的`@theme`块定义了常见颜色的CSS变量，例如`--color-foreground`、`--color-heading`、`--color-body`、`--color-secondary`和`--color-disabled`[frontend/app/globals.css:10-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/globals.css#L10-L24)。这些变量在整个应用程序中使用，以保持一致的调色板，并通过 `@media (prefers-color-scheme: dark)` [frontend/app/globals.css:49-53](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/globals.css#L49-L53) 应用特定的深色模式覆盖。

### 动画

`progress-indeterminate` 关键帧动画被定义为与 `ProgressBar` 组件一起使用，为正在进行的进程 [frontend/app/globals.css:26-33](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/globals.css#L26-L33) 提供视觉指示器。

### 第三方组件覆盖

`globals.css` 还包括针对第三方组件的特定样式调整，例如 `@nvidia/foundations-react-core Spinner` 和 `Pagination` 组件。这些调整确保这些组件与应用程序的设计无缝集成，包括用于分页的自定义箭头字形 [frontend/app/globals.css:55-189](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/globals.css#L55-L189)。

### 基本样式

基础层规则确保所有带有 `role='button'` 的可点击按钮和元素默认都有 `cursor: pointer`，除非它们被禁用 [frontend/app/globals.css:42-47](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/globals.css#L42-L47)。这减少了重复应用 `cursor-pointer` 类的需要。

源码出处：
- [frontend/app/globals.css:1-240](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/globals.css#L1-L240)

## 按钮

`Button` 组件 [frontend/common/Button/Button.tsx:71-115](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/Button.tsx#L71-L115) 是一个基本的 UI 元素，提供各种主题、大小和状态。它被实现为一个 `forwardRef` 组件，允许它接受对底层 HTML 按钮元素的引用。

### 主题

`ButtonTheme`枚举定义了一系列视觉样式，包括`Primary`、`Secondary`、`Outline`、`Danger`、`Minimal`和`Icon`主题。每个主题都有一组相应的 Tailwind CSS 类，定义在 `themeClasses` [frontend/common/Button/Button.tsx:9-32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/Button.tsx#L9-L32) 中。

### 尺寸

`Size` 枚举指定按钮尺寸：`SMALL`、`REGULAR` 和 `LARGE`。这些大小映射到 `sizeClasses` [frontend/common/Button/Button.tsx:34-38](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/Button.tsx#L34-L38) 中的特定高度和字体大小类别。

### 道具

`ButtonProps`类型 [frontend/common/Button/Button.tsx:59-69](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/Button.tsx#L59-L69)允许自定义按钮的外观和行为，包括：
- `theme`：视觉风格（e.g.、`ButtonTheme.Primary`）。
- `size`：物理尺寸（e.g.、`Size.REGULAR`）。
- `loading`：布尔值，表示加载状态，禁用按钮。
- `iconPosition`：图标的放置（`left` 或 `right`）。
- `iconOnly`：仅包含图标的按钮的布尔值。
- `noPadding`：布尔值以删除默认填充。
- `rounded`：布尔值以应用全圆角。
- `full`：布尔值，使按钮采用全宽。
- `shadow`：应用阴影的布尔值。
- `disabled`：标准 HTML 按钮禁用属性。

### 实施细节

`Button` 组件根据提供的 props 动态构造其 `className`，结合主题、大小、填充和其他实用类 [frontend/common/Button/Button.tsx:99-111](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/Button.tsx#L99-L111)。它还处理 `disabled` 状态，该状态可以由 `disabled` 属性或 `loading` 属性 [frontend/common/Button/Button.tsx:97](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/Button.tsx#L97) 触发。

`Button` 组件与 `CopyButton` 和 `SelectButton` 一起从 `frontend/common/Button/index.ts` [frontend/common/Button/index.ts:5-7](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/index.ts#L5-L7) 导出。

源码出处：
- [frontend/common/Button/Button.tsx:1-118](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/Button.tsx#L1-L118)
- [frontend/common/Button/index.ts:1-7](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Button/index.ts#L1-L7)

## 表

`Table`组件 [frontend/components/apiTokensPage/ApiTokensView.tsx:15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/apiTokensPage/ApiTokensView.tsx#L15)用于显示表格数据。它是一个通用组件，接受 `TableColumn` 定义和数据项的数组。用法跨越视图（如 `ApiTokensView` [frontend/components/apiTokensPage/ApiTokensView.tsx:125-197](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/apiTokensPage/ApiTokensView.tsx#L125-L197)）和模态组件（如 `DataDetailsModal` [frontend/common/modal/DataDetailsModal.tsx:180-214](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/DataDetailsModal.tsx#L180-L214)）。

### `TableColumn` 定义

`TableColumn`类型定义了每列的结构和渲染，包括：
- `key`：列的唯一标识符。
- `header`：表头显示的内容。
- `truncate`：布尔值，用于截断列中的文本。
- `width`：列的 Tailwind CSS 宽度类。
- `nowrap`：布尔值以防止文本换行。
- `cell`：接收数据项并返回ReactNode以渲染该单元格的函数。

源码出处：
- [frontend/components/apiTokensPage/ApiTokensView.tsx:125-197](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/apiTokensPage/ApiTokensView.tsx#L125-L197)
- [frontend/common/modal/DataDetailsModal.tsx:123-175](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/DataDetailsModal.tsx#L123-L175)

## 莫代尔

该应用程序使用 `Modal`、`ConfirmModal` 以及专门的组合包装器（如 `ModalCreateNewItem` [frontend/common/modal/ModalCreateNewItem.tsx:31-42](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/ModalCreateNewItem.tsx#L31-L42)、`DataDetailsModal` [frontend/common/modal/DataDetailsModal.tsx:46-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/DataDetailsModal.tsx#L46) 和 `SqlAttributesModal` [frontend/common/modal/SqlAttributesModal.tsx:47-47](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/SqlAttributesModal.tsx#L47)）来显示覆盖对话框。

```mermaid
graph TD
    UserConcept["用户覆盖对话框请求"] --> ModalComponent["莫代尔 (frontend/common/modal/Modal.tsx)"]
    ModalComponent --> ModalCreateNewItem["ModalCreateNewItem (frontend/common/modal/ModalCreateNewItem.tsx)"]
    ModalComponent --> DataDetailsModal["DataDetailsModal (frontend/common/modal/DataDetailsModal.tsx)"]
    ModalComponent --> SqlAttributesModal["SqlAttributesModal (frontend/common/modal/SqlAttributesModal.tsx)"]
    ModalComponent --> ConfirmModal["ConfirmModal (frontend/common/modal/ConfirmModal.tsx)"]
```
**图：模态组件架构**

### `Modal` 和特殊情态动词
- `ModalCreateNewItem`：包裹`Modal`，以提供带有主要和可选辅助操作按钮 (`secondaryAction`) [frontend/common/modal/ModalCreateNewItem.tsx:31-85](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/ModalCreateNewItem.tsx#L31-L85) 的结构化表单。
- `DataDetailsModal`：获取并显示与目标表或视图 [frontend/common/modal/DataDetailsModal.tsx:46-217](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/DataDetailsModal.tsx#L46-L217)关联的表格数据或queries/terms。
- `SqlAttributesModal`：利用`useInfiniteList`和`InfiniteScroll`在模态布局 [frontend/common/modal/SqlAttributesModal.tsx:47-138](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/SqlAttributesModal.tsx#L47-L138)中呈现特定术语的SQL属性。

源码出处：
- [frontend/common/modal/ModalCreateNewItem.tsx:1-85](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/ModalCreateNewItem.tsx#L1-L85)
- [frontend/common/modal/DataDetailsModal.tsx:1-271](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/DataDetailsModal.tsx#L1-L271)
- [frontend/common/modal/SqlAttributesModal.tsx:1-139](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/modal/SqlAttributesModal.tsx#L1-L139)

## 弹出框

`Popover` 组件提供了一个出现在其他内容之上的小覆盖层，通常由 UI 元素触发。

### `PopoverMenu`

`PopoverMenu` 组件 [frontend/common/PopoverMenu.tsx:36-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/PopoverMenu.tsx#L36-L67) 构建于 `Popover` 之上，用于显示操作列表。它需要一个`PopoverMenuItem`对象数组，每个对象都有一个`label`，可选的`icon`，`onClick`处理程序，以及`danger`或`disabled`状态 [frontend/common/PopoverMenu.tsx:12-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/PopoverMenu.tsx#L12-L17)。它还支持可选的 `header` 用于菜单项 [frontend/common/PopoverMenu.tsx:28](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/PopoverMenu.tsx#L28) 上方的非交互式内容。

源码出处：
- [frontend/common/PopoverMenu.tsx:1-67](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/PopoverMenu.tsx#L1-L67)
- [frontend/common/Popover.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Popover.tsx)

## 图标

`Icon` 组件 [frontend/common/icons/Icon.tsx:132-135](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/icons/Icon.tsx#L132-L135) 是在整个应用程序中渲染 SVG 图标的集中方式。

### `IconName`枚举

`IconName`枚举 [frontend/common/icons/Icon.tsx:46-85](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/icons/Icon.tsx#L46-L85)列出了所有可用的图标，将描述性名称映射到其相应的SVG组件（e.g.、`NvidiaLogo`、`Database`、`Settings`、`Trash`、`Plus`、 `Download`、`Upload`) [frontend/common/icons/Icon.tsx:87-126](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/icons/Icon.tsx#L87-L126)。

### 用法

要使用图标，您需要导入 `Icon` 组件，并将所需的 `IconName` 作为 `name` 属性 [frontend/common/icons/Icon.tsx:132-135](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/icons/Icon.tsx#L132-L135) 传递。可以直接传递其他 SVG 属性来自定义图标的外观。

```mermaid
graph TD
    UserQuery["请求的图标概念"] --> IconNameEnum["IconName (frontend/common/icons/Icon.tsx)"]
    IconNameEnum --> IconsRecord["图标 记录查找 (frontend/common/icons/Icon.tsx)"]
    IconsRecord --> SvgFile["SVG 资源文件 (frontend/common/icons/svg/)"]
    SvgFile --> RenderedElement["<Icon name={IconName.NvidiaLogo} />"]
```
**图：图标组件数据流**

源码出处：
- [frontend/common/icons/Icon.tsx:1-135](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/icons/Icon.tsx#L1-L135)

## ProgressBar

`ProgressBar` 组件提供有关地理空间或表格数据摄取、模型导出和后端处理步骤的视觉反馈。它支持确定和不确定状态，利用`useSmoothProgress`实现平滑的状态转换 [frontend/app/settings/import-export/ImportExportView.tsx:80-81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/ImportExportView.tsx#L80-L81)。

源码出处：
- [frontend/common/ProgressBar/ProgressBar.tsx:1-77](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/ProgressBar/ProgressBar.tsx#L1-L77)
- [frontend/lib/useSmoothProgress.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/useSmoothProgress.ts)
- [frontend/app/settings/import-export/ImportExportView.tsx:80-81](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/ImportExportView.tsx#L80-L81)

## FileUpload

`FileUpload`组件提供了选择和上传文件的用户界面，例如`ImportExportView`[frontend/app/settings/import-export/ImportExportView.tsx:11](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/ImportExportView.tsx#L11)中的YAML配置文件。它支持文件验证回调（`validateFile`）和文件类型约束（`accept`）[frontend/app/settings/import-export/ImportExportView.tsx:65-68](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/ImportExportView.tsx#L65-L68)。

源码出处：
- [frontend/common/FileUpload/FileUpload.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/FileUpload/FileUpload.tsx)
- [frontend/app/settings/import-export/ImportExportView.tsx:11](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/ImportExportView.tsx#L11)
- [frontend/app/settings/import-export/ImportExportView.tsx:65-68](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/ImportExportView.tsx#L65-L68)

## EmptyState

`EmptyState` 组件 [frontend/common/EmptyState/EmptyState.tsx:67-121](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/EmptyState/EmptyState.tsx#L67-L121) 用于在没有数据可显示或某个部分为空时通知用户。它提供了清晰的视觉消息，并且可以包括可选的操作按钮。

### 变种

`EmptyStateVariant`枚举为空状态定义了不同的视觉样式，例如`Dashed`、`Borderless`、`Inline`和`Welcome`[frontend/common/EmptyState/EmptyState.tsx:39-65](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/EmptyState/EmptyState.tsx#L39-L65)。

### 使用示例

`SemanticNotReady` 组件将 `EmptyState` 与 `Welcome` 变体和自定义 `NvidiaLogo` 插图结合使用，以在尚未计算语义层 [frontend/components/chatPage/SemanticNotReady.tsx:13-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/SemanticNotReady.tsx#L13-L24) 时阻止聊天交互。

源码出处：
- [frontend/common/EmptyState/EmptyState.tsx:1-121](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/EmptyState/EmptyState.tsx#L1-L121)
- [frontend/components/chatPage/SemanticNotReady.tsx:1-24](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/SemanticNotReady.tsx#L1-L24)

## 吐司

`Toast` 组件向用户提供瞬态、无中断的消息（e.g.、模型导出或 API 令牌管理等异步操作后的成功或错误通知）[frontend/app/settings/import-export/ImportExportView.tsx:16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/ImportExportView.tsx#L16)。

源码出处：
- [frontend/common/Toast.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Toast.tsx)
- [frontend/app/settings/import-export/ImportExportView.tsx:16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/ImportExportView.tsx#L16)
