# 2.5.3 可视化、KumoRFM 与分析

[目录](../../README.md) · [上一章：交互式澄清与实体解析](./entity-resolution.md) · [下一章：个人身份信息（PII）检测与标记规则](./pii.md)

> 英文原文：[Visualization, KumoRFM and Analyses](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 2.5.3 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [alembic/versions/47ffb7499dfa_trigram_index_on_tag_name_for_global_.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/alembic/versions/47ffb7499dfa_trigram_index_on_tag_name_for_global_.py)
- [auto_ontology/dal/custom_analyses.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/custom_analyses.py)
- [auto_ontology/dal/pql_analyses.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pql_analyses.py)
- [auto_ontology/dal/rules.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/rules.py)
- [auto_ontology/dal/sql_fragments.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/sql_fragments.py)
- [auto_ontology/server/custom_analyses/service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/custom_analyses/service.py)
- [auto_ontology/server/datasources/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/datasources/router.py)
- [auto_ontology/server/pql_analyses/service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/pql_analyses/service.py)
- [auto_ontology/server/rules/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/rules/router.py)
- [auto_ontology/server/rules/tests/test_router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/rules/tests/test_router.py)
- [auto_ontology/server/terms/router.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/terms/router.py)
- [frontend/api/analyses.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/analyses.ts)
- [frontend/api/pqlAnalyses.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/pqlAnalyses.ts)
- [frontend/api/requests.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/requests.ts)
- [frontend/app/api/pql-analyses/route.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/app/api/pql-analyses/route.ts)
- [frontend/components/analysisPage/AnalysisView.tsx](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analysisPage/AnalysisView.tsx)
- [frontend/types/analysis.ts](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/types/analysis.ts)

</details>

## 目的和范围
本页详细介绍了 SQL 和预测查询语言 (PQL) 分析的实现、从数据库查询结果生成图表、自定义分析管理以及 Auto Ontology 平台中供应的 `kumorfm` 预测引擎的集成。

---

## 自定义分析架构
自定义分析允许用户针对目录保存、验证和执行任意 SQL 查询。前端通过 `AnalysisView` [frontend/components/analysisPage/AnalysisView.tsx:58-186](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analysisPage/AnalysisView.tsx#L58-L186) 公开此功能，并通过 `analyses` API 客户端模块 [frontend/api/analyses.ts:29-48](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/analyses.ts#L29-L48) 与后端通信。

后端提供用于列出、创建、更新和验证自定义 SQL 查询的端点（`custom_analyses/service.py` 和 [auto_ontology/server/datasources/router.py:151-186](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/datasources/router.py#L151-L186)）。在持久化之前，使用验证例程根据目录模式检查 SQL 表达式。

```mermaid
graph TD
    subgraph "自然语言和 UI 空间"
        UI["AnalysisView.tsx"]
    end

    subgraph "API 客户端空间"
        AC["api/analyses.ts"]
        REQ["api/requests.ts"]
    end

    subgraph "后端路线及服务空间"
        DR["server/datasources/router.py"]
        CA_SVC["server/custom_analyses/service.py"]
    end

    subgraph "数据访问空间"
        CA_DAL["dal/custom_analyses.py"]
    end

    UI -->|致电| AC
    AC -->|HTTP 客户端| REQ
    REQ -->|"/api/custom-analyses"| DR
    DR -->|Validates/Lists| CA_SVC
    CA_SVC -->|查询存储| CA_DAL

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*图 1：将自然语言接口桥接到自定义分析中的代码实体*

源码出处： [frontend/components/analysisPage/AnalysisView.tsx:58-186](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analysisPage/AnalysisView.tsx#L58-L186), [frontend/api/analyses.ts:29-48](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/analyses.ts#L29-L48), [frontend/api/requests.ts:77-115](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/requests.ts#L77-L115), [auto_ontology/server/datasources/router.py:151-186](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/datasources/router.py#L151-L186)

---

## 预测KumoRFM和PQL分析
除了传统的 SQL 分析之外，该平台还支持预测查询语言 (PQL) 分析。 PQL 表达式通过`pqlAnalyses` [frontend/api/pqlAnalyses.ts:28-40](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/pqlAnalyses.ts#L28-L40) 进行管理，并由 PQL 分析服务层（`auto_ontology/server/pql_analyses/service.py`）和数据访问层（`auto_ontology/dal/pql_analyses.py`）进行处理。

这些分析利用供应的 `kumorfm` 机器学习和图形预测轮 (`vendor/wheels/kumorfm-2.29.0-...whl`) 来执行预测关系特征建模查询。

```mermaid
graph TD
    subgraph "客户端界面空间"
        PQL_FE["frontend/api/pqlAnalyses.ts"]
    end

    subgraph "服务器端点空间"
        PQL_RT["server/datasources/router.py"]
    end

    subgraph "服务与DAL空间"
        PQL_SVC["server/pql_analyses/service.py"]
        PQL_DAL["dal/pql_analyses.py"]
    end

    subgraph "预测引擎空间"
        KUMO["kumorfm 套件轮"]
    end

    PQL_FE -->|HTTP 请求| PQL_RT
    PQL_RT -->|服务派遣| PQL_SVC
    PQL_SVC -->|坚持| PQL_DAL
    PQL_SVC -->|执行模型| KUMO

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*图 2：用于 PQL 和 KumoRFM 预测的自然语言编码实体空间*

源码出处： [frontend/api/pqlAnalyses.ts:28-40](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/api/pqlAnalyses.ts#L28-L40), [auto_ontology/server/datasources/router.py:151-186](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/datasources/router.py#L151-L186)

---

## 图表生成和可视化
查询和分析结果在前端界面中转化为可视化图表。渲染管道使用专门的 UI 组件（例如 `SqlBlock` 和 `SqlEditor` [frontend/components/analysisPage/AnalysisView.tsx:20](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analysisPage/AnalysisView.tsx#L20)）来检查和渲染结构化表格输出或图形表示，具体取决于后端端点返回的执行负载。

源码出处： [frontend/components/analysisPage/AnalysisView.tsx:1-186](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/frontend/components/analysisPage/AnalysisView.tsx#L1-L186)
