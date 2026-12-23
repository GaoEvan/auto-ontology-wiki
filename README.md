# Auto Ontology 中文 Wiki

本仓库是 [DeepWiki 上的 NVIDIA/auto-ontology Wiki](https://deepwiki.com/NVIDIA/auto-ontology) 的非官方简体中文翻译。Auto Ontology 是由 [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) 提供的开源语义层与上下文平台，用于连接企业关系数据和自然语言转 SQL 的智能体工作流。

译文按原目录分章，保留代码、命令、API 路径和配置标识；Mermaid 图中的说明性文字已尽量中文化。这是基于 DeepWiki 正文的机器翻译整理稿，不是 NVIDIA 的官方文档。DeepWiki 及上游代码可能更新；配置与行为以对应源码为准。

## 目录

- [1 项目概览](docs/zh-CN/overview.md)
  - [1.1 快速入门与本地开发](docs/zh-CN/getting-started.md)
  - [1.2 仓库布局与贡献流程](docs/zh-CN/contributing.md)
- [2 后端平台（auto_ontology）](docs/zh-CN/backend.md)
  - [2.1 FastAPI 服务与路由](docs/zh-CN/fastapi.md)
  - [2.2 数据访问层（DAL）与模式](docs/zh-CN/data-access.md)
  - [2.3 目录摄取与连接器](docs/zh-CN/ingestion.md)
  - [2.4 语义层编译](docs/zh-CN/semantic-compilation.md)
  - [2.5 文本转 SQL 检索流程](docs/zh-CN/text-to-sql.md)
    - [2.5.1 智能体与图节点](docs/zh-CN/agents-and-nodes.md)
    - [2.5.2 交互式澄清与实体解析](docs/zh-CN/entity-resolution.md)
    - [2.5.3 可视化、KumoRFM 与分析](docs/zh-CN/visualization-and-analyses.md)
  - [2.6 个人身份信息（PII）检测与标记规则](docs/zh-CN/pii.md)
- [3 前端应用](docs/zh-CN/frontend.md)
  - [3.1 应用框架、路由与数据获取](docs/zh-CN/app-shell.md)
  - [3.2 聊天体验](docs/zh-CN/chat.md)
  - [3.3 数据目录工作区](docs/zh-CN/catalog-workspace.md)
  - [3.4 术语、属性与 SinglePageComposer](docs/zh-CN/terms-and-attributes.md)
  - [3.5 图探索](docs/zh-CN/graph-exploration.md)
  - [3.6 发现、全局搜索与分析](docs/zh-CN/discovery-and-search.md)
  - [3.7 设置与管理](docs/zh-CN/settings.md)
  - [3.8 共享 UI 组件库](docs/zh-CN/shared-ui.md)
- [4 API 接口与集成](docs/zh-CN/api-and-integrations.md)
  - [4.1 Next.js 路由处理程序与 OpenAPI 生成](docs/zh-CN/nextjs-and-openapi.md)
  - [4.2 身份验证、授权与单点登录](docs/zh-CN/auth-and-sso.md)
  - [4.3 MCP 服务与智能体技能](docs/zh-CN/mcp-and-skills.md)
- [5 构建、部署与运维](docs/zh-CN/operations.md)
  - [5.1 依赖管理与打包](docs/zh-CN/dependencies.md)
  - [5.2 CI/CD 流水线](docs/zh-CN/ci-cd.md)
  - [5.3 容器、Helm 与迁移](docs/zh-CN/containers-and-helm.md)
- [6 术语表](docs/zh-CN/glossary.md)

## 来源

- 英文 Wiki：[DeepWiki · NVIDIA/auto-ontology](https://deepwiki.com/NVIDIA/auto-ontology)
- 源码：[NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)（整理时用于定位引文的[代码快照](https://github.com/NVIDIA/auto-ontology/tree/a7d16533f64f5ee053c37bb20e4cf3028fa85c57)；不能定位的原始引文保留为文本。）
- 上游代码许可证：[Apache License 2.0](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/LICENSE)
