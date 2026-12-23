# 6 术语表

[目录](../../README.md) · [上一章：容器、Helm 与迁移](./containers-and-helm.md)

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [.env.example](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example)
- [.gitignore](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.gitignore)
- [.vscode/launch.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.vscode/launch.json)
- [README.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md)
- [auto_ontology/dal/schema.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py)
- [auto_ontology/server/owners.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/owners.py)
- [docker-compose.yml](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml)
- [docs/openapi/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/auto-ontology-api.json)
- [docs/openapi/backend.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json)
- [frontend/api/sqlAttributes.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/sqlAttributes.ts)
- [frontend/api/terms.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/terms.ts)
- [frontend/common/SinglePageComposer.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx)
- [frontend/components/termsPage/TermsView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx)
- [frontend/enums/datasources.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/datasources.ts)
- [frontend/types/composer-section.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts)
- [frontend/types/terms.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts)
- [mcp/auto_ontology_mcp/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/auto_ontology_mcp/auto-ontology-api.json)

</details>

此页面提供了 Auto Ontology 项目中使用的代码库特定术语的定义，以及每个术语的代码指针和技术上下文。

## 语义层
语义层是 Auto Ontology 的核心概念，代表原始企业数据的抽象层。它定义了业务友好的术语、属性和关系，使自然语言查询能够转换为可执行的 SQL。该层由摄取的元数据构建并编译成知识图。
源码出处： [README.md:36](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L36), [README.md:38-39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L38-L39)

## 术语
术语是语义层的基本构建块。它代表一个业务概念或实体，例如“客户”或“收入”。术语可以具有关联的 `ColumnAttribute` 和 `SqlAttribute` 条目。
源码出处： [frontend/types/terms.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts), [frontend/components/termsPage/TermsView.tsx:47](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx#L47)

## ColumnAttribute
`ColumnAttribute` 是来自与术语关联的数据源的特定列。它描述了数据库表中的特定列如何与语义术语相关。
源码出处： [docs/openapi/backend.json:99-241](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json#L99-L241), [frontend/types/terms.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts), [frontend/components/termsPage/TermsView.tsx:47](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx#L47)

## SqlAttribute
`SqlAttribute` 是与术语关联的派生属性，由 SQL 表达式而不是直接列定义。这允许复杂的语义定义，例如聚合指标。
源码出处： [frontend/types/terms.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts), [frontend/components/termsPage/TermsView.tsx:47](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx#L47)

## 区域
区域是一种逻辑分组机制，用于组织和控制对数据和语义实体的访问，允许管理员定义数据可见性和使用的边界。
源码出处： [frontend/common/SinglePageComposer.tsx:67-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L67-L78), [frontend/types/terms.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts)

## 标签/受保护标签
标签用于标记 Auto Ontology 中的实体，例如术语、列属性（ColumnAttribute）、SQL 属性（SqlAttribute）、表和列。 “受保护标签”是系统管理的标签，例如“PII”（个人身份信息），用户无法删除或重命名它以保持完整性。
源码出处： [auto_ontology/dal/tags.py:81-86](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L81-L86), [auto_ontology/dal/tags.py:106-121](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L106-L121)

## 认证状态
认证状态指示语义实体（术语、ColumnAttribute、SqlAttribute）的可信度和验证级别。它可以帮助用户了解数据的可靠性。
源码出处： [frontend/enums/certification.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/certification.ts), [frontend/common/SinglePageComposer.tsx:20-26](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L20-L26), [frontend/components/termsPage/TermsView.tsx:32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx#L32)

## 页面区块类型（ComposerSectionKind）
`ComposerSectionKind` 是前端的 `SinglePageComposer` 组件中使用的枚举，用于定义详情页各区块可展示的内容类型。
源码出处： [frontend/enums/datasources.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/datasources.ts), [frontend/common/SinglePageComposer.tsx:12](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L12), [frontend/common/SinglePageComposer.tsx:157-172](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L157-L172)

## focusId
`focusId` 是前端中使用的 URL 参数，用于标识数据目录或术语视图中当前选定的实体，支持深度链接和上下文保留。
源码出处： [frontend/common/SinglePageComposer.tsx:131](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L131), [frontend/components/termsPage/TermsView.tsx:56-80](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/termsPage/TermsView.tsx#L56-L80)

## 探索层
探索层是指图形探索功能中可用的视图，特别是“数据”和“语义”层，可以实现实体之间关系的可视化。
源码出处： [frontend/enums/exploration.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/exploration.ts)

## 图节点扩展与接入
在图探索中，“扩展”是指显示选定节点周围的相关节点和边，而“接入”是将这些获取的元素附加到现有图画布的过程。
源码出处： [frontend/components/explorationPage/ExplorationView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx)

## 路径跳转
路径跳转表示图探索界面中两个实体之间发现的路径中的中间节点，连接语义术语或表。
源码出处： [frontend/components/explorationPage/ExplorationView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/explorationPage/ExplorationView.tsx)

## 模型端点三元组
模型端点三元组是 NVIDIA NIM 模型的配置集，由端点 URL、API 密钥和模型名称组成，用于推理、嵌入和重新排名。
源码出处： [README.md:69-87](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L69-L87), [.env.example:21-26](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L21-L26)

## 互动澄清
交互式澄清是文本转 SQL 流程的一项功能，系统会提出后续问题来优化查询、解决歧义或确认意图。
源码出处： [.env.example:88-117](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L88-L117)

## 实时数据库探测
实时数据库探测是针对实时数据库执行的一组预执行检查，以捕获潜在问题，例如模型虚构的字面量、无效的 JSONB 键路径或不正确的连接路径。
源码出处： [.env.example:119-137](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L119-L137)

## KumoRFM
KumoRFM是一种预测分析功能，用于客户细分或相关分析建模，集成到平台的可视化功能中。
源码出处： [docs/openapi/backend.json:9506](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json#L9506)

## PQL 分析
PQL 分析使用预测查询语言（Predictive Query Language，PQL）来描述预测任务，是平台高级分析功能的一部分。
源码出处： [docs/openapi/backend.json:9506](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json#L9506)

## 自定义分析
自定义分析使用户能够在平台内定义和执行任意分析脚本或查询，以生成定制报告。
源码出处： [auto_ontology/dal/tests/dal_surface.json:28-45](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json#L28-L45)

## MCP
MCP（多云平台/模型上下文协议）是 Auto Ontology 用于向外部智能体运行框架公开其功能和语义上下文的集成框架。
源码出处： [README.md:9](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L9), [README.md:16](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L16), [README.md:43](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L43)

## Better Auth
Better Auth 是 Auto Ontology 用于管理用户会话、访问控制矩阵和 SSO 流程的身份验证和授权中间件。
源码出处： [README.md:40](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L40), [README.md:49](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L49)

## DAL 公开接口
DAL（数据访问层）的公开接口指 `auto_ontology.dal` 模块对外提供的 API 契约，通过`dal_surface.json`记录以定义数据库操作。
源码出处： [auto_ontology/dal/tests/dal_surface.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json)

## 规则重新应用
规则重播是一种机制，用于管理在元数据同步期间如何重新应用自动标记或 PII 检测规则，以防止与手动编辑发生冲突。
源码出处： [auto_ontology/dal/tags.py:36-41](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L36-L41)

## pgvector
`pgvector`是PostgreSQL扩展，提供向量相似性搜索功能，Auto Ontology 利用它来存储和查询嵌入向量。
源码出处： [README.md:52](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L52), [docker-compose.yml:7](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L7)

## 定期摄取任务
定期摄取任务由摄取服务按计划执行：连接数据源、提取元数据并更新目录存储。
源码出处： [.env.example:64-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L64-L66), [auto_ontology/ingestion_service/ingest.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py)

## 语义编译
语义编译将原始目录元数据、术语和关系转换为结构化语义模型，生成嵌入和语义外键。
源码出处： [README.md:9](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md#L9), `auto_ontology/semantic_compiler/compiler.py`

### 自然语言到代码实体映射

<p><a href="./figures/glossary/01.svg?raw=1"><img src="./figures/glossary/01.svg" alt="自然语言到代码实体映射（链接到原图）" width="590"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/glossary/01.svg?raw=1"><img src="./figures/glossary/01.svg" alt="自然语言到代码实体映射" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/glossary/01.svg?raw=1)

</details>

源码出处： [docs/openapi/backend.json:36-98](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json#L36-L98), [frontend/types/terms.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/terms.ts), [docs/openapi/backend.json:99-241](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json#L99-L241), [frontend/types/composer-section.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts), [frontend/enums/certification.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/certification.ts), [.env.example:88-117](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L88-L117), [.env.example:119-137](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L119-L137), [auto_ontology/dal/tests/dal_surface.json:28-45](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json#L28-L45), [auto_ontology/ingestion_service/ingest.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/ingestion_service/ingest.py), [.env.example:64-66](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example#L64-L66), `auto_ontology/semantic_compiler/compiler.py`, [docker-compose.yml:6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docker-compose.yml#L6)

### 前端页面区块类型

<p><a href="./figures/glossary/02.svg?raw=1"><img src="./figures/glossary/02.svg" alt="SinglePageComposer 分区类型与源码映射（链接到原图）" width="700"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/glossary/02.svg?raw=1"><img src="./figures/glossary/02.svg" alt="SinglePageComposer 分区类型与源码映射" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/glossary/02.svg?raw=1)

</details>

源码出处： [frontend/enums/datasources.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/enums/datasources.ts), [frontend/common/SinglePageComposer.tsx:157-172](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/common/SinglePageComposer.tsx#L157-L172), [frontend/types/composer-section.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/composer-section.ts)
