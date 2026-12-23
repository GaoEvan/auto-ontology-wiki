# 2.4 语义层编译

[目录](../../README.md) · [上一章：目录摄取与连接器](./ingestion.md) · [下一章：文本转 SQL 检索流程](./text-to-sql.md)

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

本文档详细介绍了`auto-ontology`内语义层编译子系统的架构、数据流和执行机制。语义编译将原始关系数据库的目录元数据（表、列、类型、约束）与高级业务抽象（术语、列属性与 SQL 属性、语义外键、桥接表和向量嵌入）连接起来。编译流程处理摄取期间提取的元数据，应用确定性分析和 LLM 驱动的元数据补全，处理 PII 传播，并将向量表示同步到`pgvector`。

---

## 1. 语义编译架构与数据摄取流程

语义编译周期通过后台调度程序或按需管理界面进行协调。编译服务协调连接器提取、目录写入、PII 检测、分析和嵌入生成。

<p><a href="./figures/semantic-compilation/01.svg?raw=1"><img src="./figures/semantic-compilation/01.svg" alt="操作空间和代码库实体之间的管道映射。（链接到原图）" width="590"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/semantic-compilation/01.svg?raw=1"><img src="./figures/semantic-compilation/01.svg" alt="操作空间和代码库实体之间的管道映射。" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/semantic-compilation/01.svg?raw=1)

</details>

*图 1：操作空间和代码库实体之间的管道映射。*

源码出处： [auto_ontology/semantic/visit_enter.py:104-127](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L104-L127), [auto_ontology/dal/terms.py:31-35](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/terms.py#L31-L35)

---

## 2. 确定性处理与列剖析

在推断语义属性和外键之前，确定性分析过程会检查表数据以计算统计信息、唯一性约束、样本值和检测到的日期格式。

### 列剖析执行与类型解包
分析引擎使用与驱动程序无关的限定 (`connector.qualify`) 对连接的数据库执行聚合探测。特定于驱动程序的输出（例如 numpy 类型、小数和日期）通过 `_json_ready_sample` 进行标准化，以确保可串行化。

<p><a href="./figures/semantic-compilation/02.svg?raw=1"><img src="./figures/semantic-compilation/02.svg" alt="确定性分析过程。（链接到原图）" width="590"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/semantic-compilation/02.svg?raw=1"><img src="./figures/semantic-compilation/02.svg" alt="确定性分析过程。" width="727"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/semantic-compilation/02.svg?raw=1)

</details>

*图 2：确定性分析过程。*

* **类型展开：** NumPy 标量、小数和 date/time 对象转换为原生 Python 类型以进行序列化和存储 [auto_ontology/semantic/tests/test_visit_enter.py:66-72](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/tests/test_visit_enter.py#L66-L72)。
* **标识符限定：** 数据库特定的引用处理包含空格或多级命名空间 [auto_ontology/semantic/tests/test_visit_enter.py:96-143](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/tests/test_visit_enter.py#L96-L143)的表名。

源码出处： [auto_ontology/semantic/tests/test_visit_enter.py:1-179](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/tests/test_visit_enter.py#L1-L179), [auto_ontology/semantic/visit_enter.py:52-102](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L52-L102)

---

## 3. 属性编译、语义外键与桥接表

语义编译解决目录列和业务术语之间的关系：
1. **列属性（`ColumnAttribute`）：**物理数据库列到语义概念 [auto_ontology/semantic/visit_enter.py:24-30](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L24-L30)的直接投影。
2. **SQL 属性 (`SqlAttribute`)：** 通过链接到基本列 [auto_ontology/server/sql_attributes/service.py:110-134](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L110-L134) 的 SQL 查询定义的计算表达式或派生指标。
3. **语义外键：** 跨模式连接表的推断或显式定义的关系联接，而不严格依赖物理外键约束 [auto_ontology/semantic/visit_enter.py:39](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L39)。
4. **桥接表：** 在模式遍历期间识别的中间映射表，用于解决多对多关系 [auto_ontology/semantic/visit_enter.py:26](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L26)。

源码出处： [auto_ontology/semantic/visit_enter.py:24-40](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/semantic/visit_enter.py#L24-L40), [auto_ontology/server/sql_attributes/service.py:109-134](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L109-L134)

---

## 4. 嵌入生成和向量存储同步

一旦表格元数据和语义属性被编译，文本块就会被批处理并嵌入到`pgvector`中进行基于向量的检索。

<p><a href="./figures/semantic-compilation/03.svg?raw=1"><img src="./figures/semantic-compilation/03.svg" alt="嵌入和向量存储持久化流程。（链接到原图）" width="512"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/semantic-compilation/03.svg?raw=1"><img src="./figures/semantic-compilation/03.svg" alt="嵌入和向量存储持久化流程。" width="560"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/semantic-compilation/03.svg?raw=1)

</details>

*图 3：嵌入和向量存储持久化流程。*

* **分批流式处理：**为了防止大型模式消耗过多的内存，系统分批生成嵌入向量，并将结果写入向量数据库或更新现有记录 [auto_ontology/server/sql_attributes/service.py:136-151](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L136-L151)。
* **向量存储集成：** 向量数据库客户端同步术语、列属性和 SQL 属性的文档表示，以支持语义文本转 SQL 检索 [auto_ontology/server/sql_attributes/service.py:47-48](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L47-L48)。

源码出处： [auto_ontology/server/sql_attributes/service.py:136-151](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py#L136-L151)

---

## 5. PII 传播和标记规则集成

在摄取扫描期间执行自动 PII 检测，分析列元数据并应用安全分类标签。

<p><a href="./figures/semantic-compilation/04.svg?raw=1"><img src="./figures/semantic-compilation/04.svg" alt="PII 标记和属性传播流程。（链接到原图）" width="590"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/semantic-compilation/04.svg?raw=1"><img src="./figures/semantic-compilation/04.svg" alt="PII 标记和属性传播流程。" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/semantic-compilation/04.svg?raw=1)

</details>

*图 4：PII 标记和属性传播流程。*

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
