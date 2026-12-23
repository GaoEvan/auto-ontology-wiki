# 3.7 设置与管理

[目录](../../README.md) · [上一章：发现、全局搜索与分析](./discovery-and-search.md) · [下一章：共享 UI 组件库](./shared-ui.md)

> 英文原文：[Settings and Administration](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 3.7 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [frontend/api/connections.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/connections.ts)
- [frontend/api/modelInterchange.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/modelInterchange.ts)
- [frontend/api/settings.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/settings.ts)
- [frontend/api/users.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/users.ts)
- [frontend/api/zones.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/zones.ts)
- [frontend/app/api/model/import/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/model/import/route.ts)
- [frontend/app/api/tags/[tag_id]/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/tags/%5Btag_id%5D/route.ts)
- `frontend/app/settings/agent-settings/page.tsx`
- [frontend/app/settings/connections/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/connections/page.tsx)
- [frontend/app/settings/layout.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/layout.tsx)
- [frontend/app/settings/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/page.tsx)
- `frontend/app/settings/semantic-compilation/SemanticCompilationForm.tsx`
- `frontend/app/settings/semantic-compilation/page.tsx`
- [frontend/app/settings/semantic-input/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/semantic-input/page.tsx)
- [frontend/app/settings/sso/SsoConfigForm.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/sso/SsoConfigForm.tsx)
- [frontend/app/settings/tags/TagsSettingsView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/tags/TagsSettingsView.tsx)
- [frontend/app/settings/users/EditUserModal.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/users/EditUserModal.tsx)
- [frontend/app/settings/users/UsersManager.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/users/UsersManager.tsx)
- [frontend/common/NavRail.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/NavRail.tsx)
- [frontend/common/Toast.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/Toast.tsx)
- [frontend/components/chatPage/DynamicTable.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/chatPage/DynamicTable.tsx)
- [frontend/components/connectionsPage/ConnectionInfoCard.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/connectionsPage/ConnectionInfoCard.tsx)
- [frontend/components/connectionsPage/ConnectionsInfoCardView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/connectionsPage/ConnectionsInfoCardView.tsx)
- [frontend/components/connectionsPage/ConnectionsView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/connectionsPage/ConnectionsView.tsx)
- [frontend/components/connectionsPage/steps/ConnectionConnectStep.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/connectionsPage/steps/ConnectionConnectStep.tsx)
- [frontend/components/connectionsPage/steps/ConnectionSelectDataStep.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/connectionsPage/steps/ConnectionSelectDataStep.tsx)
- [frontend/components/connectionsPage/steps/ConnectionTypeStep.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/connectionsPage/steps/ConnectionTypeStep.tsx)
- [frontend/components/settings/SettingsNav.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/settings/SettingsNav.tsx)
- [frontend/components/settings/SettingsPanelLayout.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/settings/SettingsPanelLayout.tsx)
- [frontend/constants/tags.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/constants/tags.ts)
- [frontend/enums/connection.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/connection.ts)
- [frontend/enums/modelInterchange.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/modelInterchange.ts)
- [frontend/lib/tagAuthors.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/tagAuthors.ts)
- [frontend/lib/tags.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/tags.ts)
- [frontend/types/auth.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/auth.ts)
- [frontend/types/connection.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/connection.ts)
- [frontend/types/modelInterchange.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/modelInterchange.ts)
- [frontend/types/tags.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/tags.ts)
- [frontend/types/zones.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/zones.ts)

</details>

本页面详细介绍了 Auto Ontology Next.js 前端应用程序 [frontend/components/settings/SettingsNav.tsx:59](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/settings/SettingsNav.tsx#L59) 中可用的设置导航和管理面板。这些面板允许管理员配置数据连接、管理区域、标签、规则、PII 检测、语义编译参数、代理设置、用户、SSO 选项和模型 import/export 操作。

## 设置导航

设置部分可通过导航栏访问。导航项根据配置标志动态呈现，例如是否通过环境变量（`CONNECTION_STRINGS`）管理连接。

`SettingsNav` 组件 [frontend/components/settings/SettingsNav.tsx:59-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/settings/SettingsNav.tsx#L59-L92) 基于 `connectionsEnvManaged` 属性 [frontend/components/settings/SettingsNav.tsx:54](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/settings/SettingsNav.tsx#L54) 渲染这些链接。

```mermaid
graph TD
    A["SettingsPage"] --> B{"readConnectionsEnvSource"};
    B -- "envManaged = true" --> C["重定向至/settings/zones"];
    B -- "envManaged = 假" --> D["重定向至/settings/connections"];
    D --> E["SettingsNavconnectionsEnvManaged=假"];
    C --> F["SettingsNavconnectionsEnvManaged=真"];
    E --> G["连接导航项目"];
    E --> H["区域导航项目"];
    F --> H;
    H --> I["标签 导航项目"];
    I --> J["规则导航项目"];
    J --> K["PII 设置导航项"];
    K --> L["语义输入导航项"];
    L --> M["用户导航项目"];
    M --> N["单点登录导航项"];
    N --> O["语义编译导航项"];
    O --> P["代理设置导航项"];
    P --> Q["导入/导出导航项目"];
```
**图：设置页面导航流程**

`SettingsPage`入口点 [frontend/app/settings/page.tsx:14-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/page.tsx#L14-L17)评估`readConnectionsEnvSource()`[frontend/app/settings/page.tsx:6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/page.tsx#L6)以决定是否路由到`/settings/zones`或`/settings/connections`。

源码出处：
- [frontend/app/settings/page.tsx:5-17](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/page.tsx#L5-L17)
- [frontend/components/settings/SettingsNav.tsx:12-37](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/settings/SettingsNav.tsx#L12-L37)
- [frontend/components/settings/SettingsNav.tsx:59-92](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/settings/SettingsNav.tsx#L59-L92)

## 连接

连接面板允许管理员将数据存储连接到平台。 `ConnectionType` [frontend/enums/connection.ts:6-15](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/connection.ts#L6-L15) 中列举了支持的数据库连接类型，`ConnectionParams` [frontend/types/connection.ts:91-98](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/connection.ts#L91-L98) 中定义了结构化连接参数。

`ConnectionsView` 组件 [frontend/components/connectionsPage/ConnectionsView.tsx:28-212](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/connectionsPage/ConnectionsView.tsx#L28-L212) 通过 TanStack 查询获取连接，并处理创建、编辑、删除和 SSO 联合切换 [frontend/components/connectionsPage/ConnectionsView.tsx:73-101](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/connectionsPage/ConnectionsView.tsx#L73-L101)。

### 连接管理流程

```mermaid
graph TD
    A["ConnectionsView"] --> B{"useQuery connectionQueries.list()"};
    B -- "数据：连接" --> C["ConnectionsInfoCardView"];
    B -- "没有数据" --> D["EmptyState 无连接"];
    C --> E["ConnectionInfoCard"];
    D -- "Create" --> F["handleCreateConnection"];
    E -- "Edit" --> G["handleEditConnection"];
    E -- "Remove" --> H["handleDeleteRequest"];
    E -- "SSO 切换" --> I["handleSsoFederationChange"];

    F --> J["ConnectionModal"];
    G --> J;
    J -- "Confirm" --> K["handleConnectionModalConfirm"];
    K --> L["invalidateConnectionList"];

    H --> M["ConfirmModal"];
    M -- "Confirm" --> N["handleDeleteConfirm"];
    N --> O["connectionsApi.delete"];
    O -- "Success" --> P["patchConnections"];

    I --> R["乐观补丁"];
    R --> S["connectionsApi.setSsoFederation"];
    S -- "Error" --> U["恢复补丁"];
```
**图：连接管理数据流**

*   **API 交互**：`connectionsApi` [frontend/api/connections.ts:16-61](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/connections.ts#L16-L61) 包装用于列出、测试、创建、更新、切换 SSO 联合 (`setSsoFederation`) 和删除连接的端点。
*   **表单渲染**：`ConnectionConnectStep`[frontend/components/connectionsPage/steps/ConnectionConnectStep.tsx:35-46](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/connectionsPage/steps/ConnectionConnectStep.tsx#L35-L46)基于`CONNECTION_FIELDS`[frontend/enums/connection.ts:88-188](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/connection.ts#L88-L188)渲染动态字段，支持秘密屏蔽、密钥文件上传和布尔标志。

源码出处：
- [frontend/components/connectionsPage/ConnectionsView.tsx:28-212](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/connectionsPage/ConnectionsView.tsx#L28-L212)
- [frontend/enums/connection.ts:6-188](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/connection.ts#L6-L188)
- [frontend/api/connections.ts:16-61](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/connections.ts#L16-L61)
- [frontend/types/connection.ts:91-104](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/connection.ts#L91-L104)

## 区域

区域面板允许管理员在数据目录中配置数据库、模式和表的逻辑分组。区域使用模式工作流程和树选择器来定义访问控制和语义编译的边界。

源码出处：
- [frontend/app/settings/zones/page.tsx:1-827](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/zones/page.tsx#L1-L827)
- [frontend/api/zones.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/zones.ts)

## 标签

标签面板管理整个数据目录中使用的标签词汇表。 `TagsSettingsView` [frontend/app/settings/tags/TagsSettingsView.tsx:34-165](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/tags/TagsSettingsView.tsx#L34-L165) 支持无限滚动、去抖动搜索 [frontend/app/settings/tags/TagsSettingsView.tsx:108](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/tags/TagsSettingsView.tsx#L108) 和作者分辨率 [frontend/app/settings/tags/TagsSettingsView.tsx:74-89](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/tags/TagsSettingsView.tsx#L74-L89)。

### 标签管理流程

```mermaid
graph TD
    A["TagsSettingsView"] --> B{"useInfiniteList fetchTagsPage"};
    B -- "数据：标签" --> C["标签表"];
    C -- "Create/Rename" --> H["ModalCreateNewItem"];
    H -- "Confirm" --> I["tagsApi.create/更新"];
    I --> M["invalidateTagVocabulary"];
    C -- "Delete" --> N["ConfirmModal"];
    N -- "Confirm" --> P["tagsApi.delete"];
    P --> M;
```
**图：标签管理数据流**

源码出处：
- [frontend/app/settings/tags/TagsSettingsView.tsx:34-165](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/tags/TagsSettingsView.tsx#L34-L165)
- [frontend/api/tags.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/tags.ts)
- [frontend/lib/queries/tags.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/lib/queries/tags.ts)

## 规则

规则面板管理从搜索条件和发现过滤器派生的自动标记规则。管理员可以重命名规则，通过`RuleInformationModal`检查规则详细信息，以及删除规则以及是否保留以前应用的标签的选项。

源码出处：
- [frontend/app/settings/rules/page.tsx:92-157](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/rules/page.tsx#L92-L157)
- [frontend/api/rules.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/rules.ts)

## PII 设置

PII 设置面板提供切换控件，用于跨目录属性自动检测个人身份信息 (PII)。配置更改通过`piiDetectionApi`[frontend/api/settings.ts:101-110](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/settings.ts#L101-L110)同步。

源码出处：
- `frontend/app/settings/pii/page.tsx`
- [frontend/api/settings.ts:101-110](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/settings.ts#L101-L110)

## 语义编译

语义编译面板允许管理员触发和监控语义编译过程。它与 `semanticCompilationApi` [frontend/api/settings.ts:69-88](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/settings.ts#L69-L88) 交互以检查编译状态、重置模型或触发手动编译运行。

源码出处：
- `frontend/app/settings/semantic-compilation/page.tsx`
- [frontend/api/settings.ts:69-88](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/settings.ts#L69-L88)

## 代理设置

代理设置面板控制实例范围的自然语言查询执行参数，例如用于结果图表的`visualizationApi`切换 [frontend/api/settings.ts:113-119](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/settings.ts#L113-L119)和用于查询超时的`sqlQueryTimeoutApi`[frontend/api/settings.ts:122-128](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/settings.ts#L122-L128)。

源码出处：
- `frontend/app/settings/agent-settings/page.tsx`
- [frontend/api/settings.ts:112-128](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/settings.ts#L112-L128)

## 用户

用户面板管理用户帐户、角色（`Role.Admin`等）、邀请、密码重置和用户删除。 `UsersManager` 组件 [frontend/app/settings/users/UsersManager.tsx:50-185](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/users/UsersManager.tsx#L50-L185) 协调用户列表和更新。

### 用户管理流程

```mermaid
graph TD
    A["UsersManager"] --> B{"usersApi.list()"};
    B -- "数据：用户" --> C["用户表"];
    C -- "编辑用户" --> F["EditUserModal"];
    F --> H["usersApi.update"];
    H -- "Success" --> I["invalidateOwners"];
    C -- "邀请用户" --> J["InviteUserModal"];
    J --> K["invitationsApi.create"];
```
**图：用户管理数据流**

源码出处：
- [frontend/app/settings/users/UsersManager.tsx:50-185](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/users/UsersManager.tsx#L50-L185)
- [frontend/api/users.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/users.ts)

## 单点登录 (SSO)

SSO 配置面板使用 OIDC/OAuth 参数配置与外部身份提供商的集成，从而实现无缝身份验证和用户配置。

源码出处：
- [frontend/app/settings/sso/SsoConfigForm.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/sso/SsoConfigForm.tsx)

## 模型的导入/导出

导入/导出面板使管理员能够备份或迁移语义定义。导出将模型序列化为可下载文件，而导入则通过后端交换 API [frontend/api/modelInterchange.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/modelInterchange.ts) 处理上传的模型文件。

源码出处：
- [frontend/app/settings/import-export/page.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/settings/import-export/page.tsx)
- [frontend/api/modelInterchange.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/modelInterchange.ts)
