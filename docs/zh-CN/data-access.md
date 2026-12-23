# 2.2 数据访问层（DAL）与模式

[目录](../../README.md) · [上一章：FastAPI 服务与路由](./fastapi.md) · [下一章：目录摄取与连接器](./ingestion.md)

<details>
<summary>相关源文件</summary>

生成本页时参考了以下源文件：

- [alembic/versions/b3aed65e49b7_add_pii_processed_to_attributes.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/alembic/versions/b3aed65e49b7_add_pii_processed_to_attributes.py)
- [alembic/versions/e4850fd803d6_add_user_groups.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/alembic/versions/e4850fd803d6_add_user_groups.py)
- [alembic/versions/f3a91c0e5b27_add_owner_id.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/alembic/versions/f3a91c0e5b27_add_owner_id.py)
- [auto_ontology/catalog/store/db.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/catalog/store/db.py)
- [auto_ontology/dal/__init__.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/__init__.py)
- [auto_ontology/dal/groups.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/groups.py)
- [auto_ontology/dal/pii.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py)
- [auto_ontology/dal/schema.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py)
- [auto_ontology/dal/sql_attributes.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/sql_attributes.py)
- [auto_ontology/dal/tags.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py)
- [auto_ontology/dal/terms.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/terms.py)
- [auto_ontology/dal/tests/dal_surface.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json)
- [auto_ontology/dal/tests/golden/dal_reads.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/golden/dal_reads.json)
- [auto_ontology/dal/tests/test_rules.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/test_rules.py)
- [auto_ontology/dal/tests/test_sql_attributes.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/test_sql_attributes.py)
- [auto_ontology/dal/tests/test_tags.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/test_tags.py)
- [auto_ontology/infra/tests/test_frontend_schema_qualified.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/infra/tests/test_frontend_schema_qualified.py)
- [auto_ontology/pii_detection/service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/service.py)
- [auto_ontology/pii_detection/tests/test_service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/pii_detection/tests/test_service.py)
- [auto_ontology/server/__main__.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/__main__.py)
- [auto_ontology/server/owners.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/owners.py)
- [auto_ontology/server/sql_attributes/service.py](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/server/sql_attributes/service.py)
- [docs/openapi/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/auto-ontology-api.json)
- [docs/openapi/backend.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/backend.json)
- [mcp/auto_ontology_mcp/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/mcp/auto_ontology_mcp/auto-ontology-api.json)

</details>

数据访问层（DAL） 为 `auto_ontology` 后端提供持久性、会话管理、事务安全和结构模式定义。它通过将查询封装在基于 SQLAlchemy 核心和 ORM 原语之上构建的类型化 Python 模块中，将业务逻辑和 HTTP 路由处理程序与直接原始 SQL 操作解耦。

---

## 1. 会话和事务管理

会话管理和连接池是集中的，以确保跨目录摄取、语义编译和 API 操作的线程安全查询执行和 ACID 合规性。主要会话处理程序和事务上下文管理器在`auto_ontology/dal/session.py`中实现。

关键部件包括：
- `store()`：返回活动数据库会话存储实例 [auto_ontology/dal/tags.py:73-73](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L73)。
- `write_transaction()`：上下文管理器，将写入操作范围限定为原子数据库事务，成功时自动提交或异常时回滚 [auto_ontology/dal/pii.py:13-13](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L13)。
- `IN_QUERY_BATCH`：一个常量阈值（通常与查询参数限制匹配），用于在批量`IN (...)`操作期间对大型集合（例如目录列或PII目标）进行分块，防止数据库驱动程序绑定参数溢出 [auto_ontology/dal/pii.py:13-13](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L13)。

<p><a href="./figures/data-access/01.svg?raw=1"><img src="./figures/data-access/01.svg" alt="1. 会话和事务管理（预览，链接到原图）" width="202"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/data-access/01.svg?raw=1"><img src="./figures/data-access/01.svg" alt="1. 会话和事务管理" width="560"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/data-access/01.svg?raw=1)

</details>

*来源：`auto_ontology/dal/tags.py:73-74`、`auto_ontology/dal/pii.py:13-13`*

---

## 2. DAL 模块和公共表面 (`dal_surface.json`)

DAL 被划分为专门的功能模块。他们的公共合约通过`auto_ontology/dal/tests/dal_surface.json`正式声明和验证。此 JSON 文档将功能域映射到其导出的 Python 函数、签名和预期返回类型。

### 主要 DAL 模块
- **`attributes.py`**：处理语义属性、`ColumnAttribute`、`SqlAttribute`、连接路径、桥接表和语义外键（`merge_column_attribute`、`find_join_path`、`merge_semantic_fk`）[auto_ontology/dal/tests/dal_surface.json:3-18](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json#L3-L18)。
- **`datasources.py`**：管理表格元数据、架构 ID、列上下文、表发现和目录节点修补（`apply_metadata_batch`、`fetch_tables_for_schema`、`patch_catalog_node`）[auto_ontology/dal/tests/dal_surface.json:46-78](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json#L46-L78)。
- **`tags.py`**：实现标签 CRUD 操作、不区分大小写的唯一约束以及跨术语、表、列和属性的标签定位（`create_tag`、`attach_tag`、`fetch_tags_map`）[auto_ontology/dal/tags.py:5-42](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L5-L42)。
- **`exploration.py`**：为探索接口（`fetch_data_exploration_graph`、`fetch_semantic_exploration_graph`）[auto_ontology/dal/tests/dal_surface.json:79-85](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json#L79-L85)提供图遍历和邻域节点。
- **`custom_analyses.py`**：处理自定义PQL/KumoRFM分析定义和SQL边缘映射（`list_custom_analyses`、`get_custom_analysis_by_id`）[auto_ontology/dal/tests/dal_surface.json:28-45](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tests/dal_surface.json#L28-L45)。

<p><a href="./figures/data-access/02.svg?raw=1"><img src="./figures/data-access/02.svg" alt="主要 DAL 模块（预览，链接到原图）" width="234"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/data-access/02.svg?raw=1"><img src="./figures/data-access/02.svg" alt="主要 DAL 模块" width="662"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/data-access/02.svg?raw=1)

</details>

*来源：`auto_ontology/pii_detection/service.py:107-127`、`auto_ontology/dal/tags.py:5-42`、`auto_ontology/dal/schema.py:1-60`*

<p><a href="./figures/data-access/03.svg?raw=1"><img src="./figures/data-access/03.svg" alt="主要 DAL 模块（图 2）（预览，链接到原图）" width="320"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/data-access/03.svg?raw=1"><img src="./figures/data-access/03.svg" alt="主要 DAL 模块（图 2）" width="880"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/data-access/03.svg?raw=1)

</details>

*来源：`auto_ontology/dal/tests/dal_surface.json:3-85`、`auto_ontology/dal/tags.py:5-42`*

---

## 3.目录商店架构和关系

底层数据库模式对多租户企业数据目录进行建模，使用 SQLAlchemy Core (`auto_ontology/dal/schema.py`) 将物理数据库模式映射到逻辑语义层。

### 关键模式构造
- **命名约定**：通过`NAMING_CONVENTION`进行全局管理，以确保跨部署 [auto_ontology/dal/schema.py:76-82](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L76-L82)稳定的外键、唯一约束、检查键和索引名称。
- **标识符 (`_id`)**：定义为通过 `(gen_random_uuid())::text` 默认的 `Text` 主键，以防止 URL 路由和向量存储键 [auto_ontology/dal/schema.py:103-107](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/schema.py#L103-L107) 中的 string/UUID 转换问题。
- **`tag` & `tag_target`**：`tag` 表存储标签元数据，其中标签名称通过 `uq_tag_name_lower` [auto_ontology/dal/tags.py:9-10](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L9-L10) 强制执行不区分大小写。 `tag_target` 表以多态方式将标签链接到术语、表、列、列属性和 SQL 属性 [auto_ontology/dal/tags.py:106-121](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/tags.py#L106-L121)。
- **`catalog_column`**：表示提取的数据库列，通过`pii_processed`标志 [auto_ontology/dal/pii.py:41-47](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L41-L47)跟踪摄取状态。
- **属性链接（`column__has_attribute`、`sql_attribute__sql`）**：将物理目录实体连接到逻辑语义属性 [auto_ontology/dal/pii.py:68-121](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/auto_ontology/dal/pii.py#L68-L121)。

<p><a href="./figures/data-access/04.svg?raw=1"><img src="./figures/data-access/04.svg" alt="关键模式构造（预览，链接到原图）" width="300"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/data-access/04.svg?raw=1"><img src="./figures/data-access/04.svg" alt="关键模式构造" width="779"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/data-access/04.svg?raw=1)

</details>

*来源：`auto_ontology/dal/tags.py:48-121`、`auto_ontology/dal/pii.py:53-127`、`auto_ontology/dal/schema.py:76-107`*

---

## 4. 蒸馏器迁移和状态演化

数据库模式版本控制通过 Alembic 进行管理。迁移脚本驻留在`alembic/versions/`下，为架构升级建立严格的历史依赖关系。

### 迁移部署和检查
- **Helm 集成**：部署 Helm Chart引用了 `helm/auto-ontology/values.yaml` (`alembicRevision: b3aed65e49b7`) [helm/auto-ontology/values.yaml:137-137](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L137) 中的特定 Alembic 修订版。
- **初始化容器**：后端 Pod 使用 `wait-for-catalog-schema` 初始化容器，该容器会阻止启动，直到 `public.alembic_version` 与预期修订版匹配，从而防止架构迁移作业和 API 服务器副本 [helm/auto-ontology/values.yaml:133-136](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/helm/auto-ontology/values.yaml#L133-L136) 之间的竞争条件。
- **增量更新**：诸如`b3aed65e49b7_add_pii_processed_to_attributes.py`、`f3a91c0e5b27_add_owner_id.py`和`e4850fd803d6_add_user_groups.py`之类的迁移引入了状态列和安全结构，以支持多租户所有权和增量处理扫描。

<p><a href="./figures/data-access/05.svg?raw=1"><img src="./figures/data-access/05.svg" alt="迁移部署和检查（预览，链接到原图）" width="247"></a></p>

<details>
<summary>放大查看</summary>

<p><a href="./figures/data-access/05.svg?raw=1"><img src="./figures/data-access/05.svg" alt="迁移部署和检查" width="560"></a></p>

[单独打开 SVG，用浏览器缩放](./figures/data-access/05.svg?raw=1)

</details>

*来源：`helm/auto-ontology/values.yaml:132-137`、`alembic/versions/b3aed65e49b7_add_pii_processed_to_attributes.py:1-25`*

---

## 源码出处
- `auto_ontology/dal/tags.py:5-121`
- `auto_ontology/dal/pii.py:13-127`
- `auto_ontology/dal/tests/dal_surface.json:3-85`
- `auto_ontology/dal/schema.py:76-107`
- `auto_ontology/pii_detection/service.py:107-127`
- `helm/auto-ontology/values.yaml:132-137`
- `alembic/versions/b3aed65e49b7_add_pii_processed_to_attributes.py:1-25`
