# 2.4 语义层编译

[目录](../../README.md) · [上一章：目录摄取与连接器](./ingestion.md) · [下一章：文本转 SQL 检索流程](./text-to-sql.md)

> 英文原文：[Semantic Layer Compilation](https://deepwiki.com/NVIDIA/auto-ontology)（DeepWiki 目录第 2.4 节）。

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [alembic/versions/f3a91c0e5b27_add_owner_id.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/alembic/versions/f3a91c0e5b27_add_owner_id.py)
- [auto_ontology/dal/sql_attributes.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/sql_attributes.py)
- [auto_ontology/dal/terms.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/terms.py)
- [auto_ontology/dal/tests/golden/dal_reads.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/golden/dal_reads.json)
- [auto_ontology/semantic/tests/test_visit_enter.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/tests/test_visit_enter.py)
- [auto_ontology/semantic/visit_enter.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py)
- [auto_ontology/server/sql_attributes/service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py)

</details>

## 目的和范围

本文档详细介绍了`auto-ontology`内语义层编译子系统的架构、数据流和执行机制。语义编译将原始关系数据库目录（表、列、类型、约束）与高级业务抽象（术语、column/SQL属性、语义外键、桥接表和向量嵌入）连接起来。编译管道处理摄取期间提取的元数据，应用确定性分析和 LLM 驱动的丰富通道，处理 PII 传播，并将矢量表示同步到`pgvector`。

---

## 1. 编译管道架构和摄取流程

语义编译周期通过后台调度程序或按需管理界面进行协调。编译服务协调连接器提取、目录写入、PII 检测、分析和嵌入生成。

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["自然语言空间"]
        A["目录摄取和源数据库"] --> B["语义编译通行证"]
        B --> C["PII 检测和标记"]
        C --> D["矢量嵌入和 pgvector 同步"]
    end

    subgraph CodeEntitySpace ["代码实体空间"]
        E["auto_ontology/semantic/visit_enter.py:process_table"] --> F["auto_ontology/dal/terms.py:upsert_table_term"]
        F --> G["auto_ontology/semantic/visit_enter.py:_step"]
        G --> H["auto_ontology/utils/embedding:embed_docs_into_vdb"]
        H --> I["auto_ontology/vdb:get_semantic_vdb"]
    end

    A ==> E
    B ==> F
    C ==> G
    D ==> H
    H ==> I

    style NaturalLanguageSpace fill:none
    style CodeEntitySpace fill:none
```
*图 1：操作空间和代码库实体之间的管道映射。*

源码出处： [auto_ontology/semantic/visit_enter.py:104-127](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L104-L127), [auto_ontology/dal/terms.py:31-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/terms.py#L31-L35)

---

## 2. 确定性传递和列分析

在推断语义属性和外键之前，确定性分析过程会检查表数据以计算统计信息、唯一性约束、样本值和检测到的日期格式。

### 分析执行和类型展开
分析引擎使用与驱动程序无关的限定 (`connector.qualify`) 对连接的数据库执行聚合探测。特定于驱动程序的输出（例如 numpy 类型、小数和日期）通过 `_json_ready_sample` 进行标准化，以确保可串行化。

```mermaid
graph TD
    subgraph ProfilingFlow ["分析通道流程"]
        P1["process_table"] --> P2["calculate_columns_profiling"]
        P2 --> P3["_json_ready_sample"]
        P2 --> P4["_distinct_values_if_low_cardinality"]
        P3 --> P5["存储色谱柱配置文件和样品"]
        P4 --> P5
    end

    style ProfilingFlow fill:none
```
*图 2：确定性分析过程。*

* **类型展开：** NumPy 标量、小数和 date/time 对象转换为原生 Python 类型以进行序列化和存储 [auto_ontology/semantic/tests/test_visit_enter.py:66-72](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/tests/test_visit_enter.py#L66-L72)。
* **标识符限定：** 数据库特定的引用处理包含空格或多级命名空间 [auto_ontology/semantic/tests/test_visit_enter.py:96-143](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/tests/test_visit_enter.py#L96-L143)的表名。

源码出处： [auto_ontology/semantic/tests/test_visit_enter.py:1-179](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/tests/test_visit_enter.py#L1-L179), [auto_ontology/semantic/visit_enter.py:52-102](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L52-L102)

---

## 3. 属性编译、语义 FK 和桥接表

语义编译解决目录列和业务术语之间的关系：
1. **列属性（`ColumnAttribute`）：**物理数据库列到语义概念 [auto_ontology/semantic/visit_enter.py:24-30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L24-L30)的直接投影。
2. **SQL 属性 (`SqlAttribute`)：** 通过链接到基本列 [auto_ontology/server/sql_attributes/service.py:110-134](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L110-L134) 的 SQL 查询定义的计算表达式或派生指标。
3. **语义外键：** 跨模式连接表的推断或显式定义的关系联接，而不严格依赖物理外键约束 [auto_ontology/semantic/visit_enter.py:39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L39)。
4. **桥接表：** 在模式遍历期间识别的中间映射表，用于解决多对多关系 [auto_ontology/semantic/visit_enter.py:26](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L26)。

源码出处： [auto_ontology/semantic/visit_enter.py:24-40](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L24-L40), [auto_ontology/server/sql_attributes/service.py:109-134](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L109-L134)

---

## 4. 嵌入生成和矢量存储同步

一旦表格元数据和语义属性被编译，文本块就会被批处理并嵌入到`pgvector`中进行基于向量的检索。

```mermaid
graph TD
    subgraph VectorSync ["矢量同步"]
        V1["_embed_sql_attribute"] --> V2["fetch_sql_attribute_docs"]
        V2 --> V3["embed_docs_into_vdb"]
        V3 --> V4["get_semantic_vdb"]
        V4 --> V5["pgvector持久性"]
    end

    style VectorSync fill:none
```
*图 3：嵌入和向量存储持久化流程。*

* **流块：**为了防止大型模式消耗过多的内存，嵌入生成流块并将它们更新插入矢量数据库 [auto_ontology/server/sql_attributes/service.py:136-151](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L136-L151)。
* **矢量存储集成：** 矢量数据库客户端同步术语、列属性和 SQL 属性的文档表示，以支持语义文本转 SQL 检索 [auto_ontology/server/sql_attributes/service.py:47-48](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L47-L48)。

源码出处： [auto_ontology/server/sql_attributes/service.py:136-151](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L136-L151)

---

## 5. PII 传播和标记规则集成

在摄取扫描期间执行自动 PII 检测，分析列元数据并应用安全分类标签。

```mermaid
graph TD
    subgraph PIISpace ["PII 检测和传播"]
        PI1["realign_sql_attribute_pii"] --> PI2["get_tag_by_name"]
        PI2 --> PI3["_embed_sql_attribute"]
    end

    subgraph CodeEntities ["代码实体"]
        CE1["auto_ontology/dal/pii.py:realign_sql_attribute_pii"] --> CE2["auto_ontology/server/sql_attributes/service.py:_embed_sql_attribute"]
        CE2 --> CE3["auto_ontology/utils/embedding:embed_docs_into_vdb"]
    end

    PI1 ==> CE1
    PI3 ==> CE2

    style PIISpace fill:none
    style CodeEntities fill:none
```
*图 4：PII 标记和属性传播管道。*

* **属性传播：** 应用于物理列的标签会自动级联到派生属性和 PII 重新调整通道 [auto_ontology/server/sql_attributes/service.py:23](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L23)。
* **存储集成：** 重新对齐会触发对关联元数据实体和嵌入表示 [auto_ontology/dal/sql_attributes.py:31-32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/sql_attributes.py#L31-L32)的更新。

源码出处： [auto_ontology/server/sql_attributes/service.py:23](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L23), [auto_ontology/dal/sql_attributes.py:31-32](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/sql_attributes.py#L31-L32)

---

## 6. 管理和 UI 控制

可以通过前端管理面板和后端服务路由来监控和切换语义编译状态和配置。

| 组件/文件 | 角色与功能 |
| :--- | :--- |
| `auto_ontology/server/sql_attributes/service.py` | 协调语义属性的 SQL 验证、连接器解析、节点持久性和 VDB 嵌入生命周期。 |
| `auto_ontology/semantic/visit_enter.py` | 实现每表分类法编译、FK 检测、术语创建和列属性分析。 |

源码出处： [auto_ontology/server/sql_attributes/service.py:5-10](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L5-L10), [auto_ontology/semantic/visit_enter.py:5-6](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L5-L6)
