<!--
SPDX-FileCopyrightText: Copyright (c) 2026, NVIDIA CORPORATION & AFFILIATES.
All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Auto Ontology

> 本文是 NVIDIA Auto Ontology [上游 README](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md) 在提交 `a7d16533f64f5ee053c37bb20e4cf3028fa85c57` 的非官方简体中文译文。内容以英文原文为准。

[Wiki 项目概览](./overview.md) · [英文原文](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/README.md)

[![BEAVER 排行榜第 1 名](https://img.shields.io/badge/BEAVER_leaderboard-%231-76b900)](https://beaverbench.github.io/#leaderboard)
[![BIRD-Interact 排行榜第 2 名](https://img.shields.io/badge/BIRD--Interact_leaderboard-%232-76b900)](https://bird-interact.github.io/)

## 简介

智能体可以检索文档、查询数据库，但能否用于数据分析，取决于结果是否可靠：如果营收数字是错的，再快给出也没有价值。要准确回答问题，智能体需要了解每个业务概念的含义、数据位置、关联关系、计算方法、数据来源，以及这些信息是否可信。本体承载的就是这些上下文：它是一份受治理、可共享的映射，把人们提问时使用的概念与背后的数据连接起来。

NVIDIA Auto Ontology 是一个开源库。它根据现有上下文（模式、元数据、查询历史）起草本体，协调不同系统中的定义，再通过 MCP、CLI 和 API 将本体提供给任意智能体运行框架。它补充已有的语义模型，而 [Apache Ossie](https://ossie.apache.org/) 让这些定义可以在不同系统之间迁移。首个应用场景是结构化数据分析（文本转 SQL）；未来还将扩展到非结构化数据，以及更多以实际数据为依据的智能体分析场景。

名称中的 *Auto* 指的是自动生成初稿。专家的编辑与认证仍必不可少，尤其是当模式和元数据没有记录某些业务逻辑时，例如财务如何确认收入，或者哪些客户算作活跃客户。Auto Ontology 减少了起草工作，让专家把时间用在真正需要判断的地方。

评估本体的价值，要比较同一个智能体使用和不使用本体时的表现：准确率是否提高，工具调用和词元用量是否减少。衡量这种提升需要评测，而好的评测需要领域专家参与：选用用户实际会问的问题，并让熟悉业务的人核验答案。在公开基准测试中，Auto Ontology 在 [BIRD-Interact](https://bird-interact.github.io/) 排名第 2，在 [BEAVER](https://beaverbench.github.io/#leaderboard) 排名第 1。这些基准覆盖两类文本转 SQL 场景：用户输入有歧义的交互式流程，以及大型、结构复杂且不规整的数据库。

Auto Ontology 提供四套工具：

- **构建：** 根据模式、键、查询历史和采样值起草本体，再由专家测试、完善并认证。参见[工作原理](#工作原理)。
- **问答：** 通过 MCP、REST API 或智能体技能向任意智能体提供上下文；每个答案都会附上 SQL 和处理步骤。参见[在智能体中使用](#在智能体中使用)。
- **评测：** 在公开基准或自定义问题集上，将结果与同一个模型不使用本体时的表现比较，衡量准确率的提升。参见[评测](#评测)和 [auto-ontology-eval 仓库](https://github.com/NVIDIA/auto-ontology-eval)。
- **交换：** 使用 [Auto Ontology 转换器](https://github.com/apache/ossie-converters/tree/main/nvidia)，以 Apache Ossie YAML 格式导入和导出定义。参见[互操作性](#互操作性)。

在以下情况下，本体最有价值：

- 问题多样、开放，且存在歧义。
- 数据分散在多个不同来源，定义重叠或相互冲突。
- 概念含义需要在多次运行、多个团队和多个智能体之间复用，并接受统一治理。
- 模型本身或其上下文预算无法容纳完整文档。
- 用户用业务术语提问，需要找到正确的数据来源和粒度。

如果只有一个建模良好的数据源，而且问题集固定，直接使用 SQL 可能就够了。

## 工作原理

Auto Ontology 分两个阶段运行：先生成本体并由人工认证，再由智能体根据本体回答问题。

本体用六种要素分别回答六个问题：

| 问题 | 要素 | 在 Auto Ontology 中的体现 |
| --- | --- | --- |
| 它是什么意思？ | 概念 | 带有描述和同义词的术语，例如*客户*或*发票明细行*。 |
| 数据在哪里？ | 映射 | 列属性把每个术语映射到承载该概念的数据表和列。 |
| 它与什么相连？ | 关系 | 表之间的连接，包括通过桥接表建立的连接；既采用已声明的键，也采用经实际数据验证的推断关系。 |
| 怎么计算？ | 指标 | SQL 属性将经审核的 SQL 归入相应术语（如利润率），便于复用，确保不同答案按同一口径计算。 |
| 数据从哪里来？ | 数据血缘 | 每个术语和属性都关联到源表和源列，每个答案都会返回其 SQL。 |
| 可以使用吗？ | 认证 | 专家认证名称、描述和属性，通过认证的要素会标记为已审核。 |

**构建：** 摄取服务根据源数据库生成初稿，再由人工完善。在 **Settings → Configurations（设置 → 配置）** 中启用语义编译后，编译就会开始。

- **目录摄取：** 读取表、列、键、视图及查询历史；启用个人身份信息（PII）检测时标记 PII；将表和列的嵌入向量存入 pgvector。
- **逐表分析：** 使用 SQL 分析数据值。模型识别候选外键和关联表，编写列描述，并为术语命名。
- **跨表分析：** 将同一模式的多个副本归入术语族；把外键关联到它们引用的术语，只保留经数据验证的推断关系。模型还会为未关联的外键列建立关联，依据查询历史为术语建议 SQL 属性，为桥接表建议 SQL 属性，并描述各列属性。
- **输出：** 本体存储在 Postgres 中，嵌入向量存储在 pgvector 中；可以通过 Ossie YAML 导入和导出本体。
- **认证：** 在 Chat 中提出真实问题，或通过 MCP 调用 `ask_question` 来检验初稿。通过界面或 API 完善术语、描述和 SQL 属性，确认无误后进行认证。修改后会重新生成嵌入向量并持久化。

<p align="center">
<img src="https://raw.githubusercontent.com/NVIDIA/auto-ontology/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/assets/build-lifecycle.png" alt="构建生命周期：生成工具读取输入，专家在认证循环中根据反馈测试并编辑本体" width="800">
</p>

[生成本体的工具流程](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/architecture.md#generate-an-ontology)展示了哪些步骤调用模型，哪些步骤使用 SQL 或规则。

生成结果以图的形式呈现，可以在界面中探索。下面的示例左侧是人员表及其连接，右侧是相应的语义对象及其关系：

<p align="center">
<img src="https://raw.githubusercontent.com/NVIDIA/auto-ontology/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/assets/ontology-graph.jpg" alt="左侧是 Wide World Importers 的表及其连接，右侧是对应的本体术语及其关系" width="800">
</p>

**问答：** 推理模型循环处理每个问题，每次选择一个工具：

- **`retrieve`：** 按语义和名称检索本体中的业务概念、列含义和具名计算。结果包括表和列（附描述与实际存储值）、定义（附 SQL）以及连接路径。信息不足时，模型会继续检索。
- **`run_sql`：** 查看实际存储值或测试查询草稿。运行前，系统根据目录校验表名和列名，并确认查询中的表已由 `retrieve` 返回。
- **`submit`：** 提交最终查询及解释。系统检查并执行查询；如果出错，则将错误返回给模型修正。对“有哪些表？”或“某个术语是什么意思？”这类关于数据本身的问题，智能体以自然语言作答：`retrieve` 使用 `purpose=information` 检索，`submit` 返回不含 SQL 的答案。
- **结果：** 答案附有 SQL 和处理步骤，在 Chat 中还会显示图表。

<p align="center">
<img src="https://raw.githubusercontent.com/NVIDIA/auto-ontology/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/assets/answer-evaluation-loop.png" alt="问答流程：智能体使用检索、运行 SQL、预测和提交工具与本体、数据库和 Kumo 交互，并包含认证和反馈循环" width="800">
</p>

如果模型达到工具调用次数上限，仍没有查询通过检查，智能体会说明现有数据无法回答该问题。[问答工具流程](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/architecture.md#answer-a-question)展示了这个循环、使用的工具及其限制。

在 Chat 中可以用实际数据检验本体：每个答案都显示所用的 SQL；你可以查看结果行、下载 CSV，或以图表形式查看：

<p align="center">
<img src="https://raw.githubusercontent.com/NVIDIA/auto-ontology/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/assets/qa-example.png" alt="Chat 回答哪些产品贡献的营收最高、客户数最多，并展示生成的 SQL 和营收图表" width="550">
</p>

架构：

```mermaid
flowchart LR
  subgraph clients["客户端"]
    direction TB
    ui["浏览器：Web 界面"]
    rest["脚本：使用 API 令牌调用 REST API"]
    mcpc["MCP 客户端：Cursor、Claude Desktop、智能体"]
  end
  mcp["MCP 服务器：只读工具（FastMCP，端口 3003）"]
  fe["Web 应用、身份验证和 API 网关（Next.js，端口 3000）"]
  subgraph private["私有网络"]
    direction TB
    be["后端：文本转 SQL 智能体、目录和本体 API（FastAPI，端口 3001）"]
    ing["摄取与语义编译（FastAPI，端口 3002）"]
    pg[("Postgres + pgvector：应用数据、目录、本体和嵌入向量")]
  end
  src[("源数据库：13 个连接器")]
  models["模型端点：NVIDIA NIM 或 OpenAI 兼容端点（推理、非推理、嵌入、重排序）"]
  vault["Vault（可选）：连接凭据"]
  kumo["KumoRFM（可选）：预测"]
  ui --> fe
  rest --> fe
  mcpc --> mcp
  mcp -- "公共 API" --> fe
  fe --> be
  fe -- "用户、会话和设置" --> pg
  be -- "触发摄取与编译" --> ing
  be --> pg
  ing --> pg
  be -- "运行 SQL" --> src
  ing -- "读取模式和采样值" --> src
  be --> models
  ing --> models
  be -.-> vault
  ing -.-> vault
  be -.-> kumo
```

| 组件 | 技术 | 职责 | 端口 |
| --- | --- | --- | --- |
| 前端 | Next.js、Better Auth、Prisma | 提供聊天、目录、分析和设置的 Web 界面，处理身份验证和基于角色的访问控制（RBAC），并充当公共 API 网关。 | 3000 |
| 后端 | FastAPI（Python 3.12+）、LangChain | 提供文本转 SQL 智能体，以及目录和本体 API。 | 3001 |
| 摄取服务 | FastAPI（Python 3.12+） | 执行摄取与语义编译。 | 3002 |
| MCP 服务器 | FastMCP | 通过公共 API 提供只读智能体工具。 | 3003 |
| Postgres + pgvector | PostgreSQL 17 | 存储目录、本体、应用数据和向量。 | 5432 |
| HashiCorp Vault | 可选 | 存储连接凭据。 | 不适用 |

浏览器和 API 客户端通过端口 3000 上的 Web 应用访问系统；MCP 客户端通过端口 3003 上的 MCP 服务器访问，MCP 服务器调用同一套公共 API。端口 3001 和 3002 仍应保留在私有网络内：除健康检查外，这两个服务对所有非 Web 应用发起的请求均返回 401。所有服务必须用同一个 `AUTH_SECRET` 启动；未设置该值时，后端和摄取服务不会启动。

完整流程及生成本体、回答问题的工具流程图，请参阅 [docs/architecture.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/architecture.md)。

## 评测

[auto-ontology-eval](https://github.com/NVIDIA/auto-ontology-eval) 用于衡量准确率提升：它在 [NeMo Gym](https://github.com/NVIDIA-NeMo/Gym) 上，把同一组固定问题交给同一个模型，分别在有本体和无本体的情况下作答并评分，如上方问答流程图所示。你可以使用 BIRD 等公开基准，也可以使用[自己的问题与标准答案 SQL](https://github.com/NVIDIA/auto-ontology-eval#evaluate-your-own-data)。

## 在智能体中使用

### MCP 服务器

[MCP](https://modelcontextprotocol.io) 服务器向任意 MCP 客户端提供访问本体的只读工具。每位用户通过 Auto Ontology 登录，每次调用都按该用户的权限执行。

| 用途 | 工具 |
| --- | --- |
| 就绪检查 | `check_readiness`：确认当前部署是否具备回答问题的条件。 |
| 术语 | `search_terms`、`get_term`、`get_term_columns`、`get_term_sql_attributes`、`get_sql_attribute`、`describe_table` |
| 问答 | `ask_question`：返回答案、SQL 和结果行。 |

启动服务器并连接到你的部署：

```bash
AUTO_ONTOLOGY_API_URL=http://localhost:3000 \
  uvx --from "git+https://github.com/NVIDIA/auto-ontology.git#subdirectory=mcp" auto-ontology-mcp
```

Cursor（`~/.cursor/mcp.json`）：

```json
{
  "mcpServers": {
    "auto-ontology": { "url": "http://localhost:3003/mcp" }
  }
}
```

Claude Desktop（`claude_desktop_config.json`）使用 [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) 桥接：

```json
{
  "mcpServers": {
    "auto-ontology": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:3003/mcp"]
    }
  }
}
```

修改配置后重启客户端，并在出现提示时登录。登录、配置及故障排除请参阅 [docs/mcp.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md)。

### 智能体技能

以下三个技能指导编程智能体使用 Auto Ontology。请从 [AGENTS.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/AGENTS.md) 开始。

| 技能 | 涵盖内容 |
| --- | --- |
| [`nvidia-ontology-setup`](https://github.com/NVIDIA/auto-ontology/tree/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup) | 安装、连接数据源、执行编译并验证系统就绪。 |
| [`nvidia-ontology-management`](https://github.com/NVIDIA/auto-ontology/tree/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management) | 检查、建模、认证、导入、导出和发布。 |
| [`nvidia-ontology-query`](https://github.com/NVIDIA/auto-ontology/tree/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-query) | 提问并验证 SQL、结果行和答案。 |

### REST API

向 Web 应用所在的源地址发送 `POST /api/chat/completions` 来提问。可在用户菜单的 **API Tokens（API 令牌）** 中创建令牌。响应为服务器发送事件（SSE）流：`result` 事件携带答案，`data: [DONE]` 表示事件流结束。

```bash
curl -N http://localhost:3000/api/chat/completions \
  -H "x-api-key: $AUTO_ONTOLOGY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question": "How many orders shipped last week?"}'
```

```python
import json
import os

import requests

response = requests.post(
    "http://localhost:3000/api/chat/completions",
    headers={"x-api-key": os.environ["AUTO_ONTOLOGY_API_TOKEN"]},
    json={"question": "How many orders shipped last week?"},
    stream=True,
    timeout=900,
)
response.raise_for_status()

for line in response.iter_lines(decode_unicode=True):
    if not line or not line.startswith("data:"):
        continue
    payload = line.removeprefix("data:").strip()
    if payload == "[DONE]":
        break
    event = json.loads(payload)
    if event["type"] == "result":
        print(event["answer"]["response"])
        print(event["answer"]["sql_code"])
    elif event["type"] == "error":
        raise RuntimeError(event["message"])
```

事件类型、多轮会话和网关信任边界请参阅 [docs/conversation-api.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/conversation-api.md)。其他所有操作请查阅 [OpenAPI 规范](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/auto-ontology-api.json)。

## 互操作性

Auto Ontology 兼容用于交换语义模型的开放标准 [Apache Ossie](https://ossie.apache.org/)。Ossie 提供 [Auto Ontology 转换器](https://github.com/apache/ossie-converters/tree/main/nvidia)，用于以 Ossie YAML 格式导入和导出模型定义。可使用 **Settings → Import / Export（设置 → 导入 / 导出）**，或调用 `POST /api/model/import` 与 `POST /api/model/export`。

如果导入时发生冲突（HTTP 409），响应会列出每项冲突及解决方法。完整流程见 [`nvidia-ontology-management` 技能](https://github.com/NVIDIA/auto-ontology/tree/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-management)。

## 连接器与模型

### 数据源

Auto Ontology 支持以下数据源：

- PostgreSQL
- MySQL
- Oracle
- Databricks
- Snowflake
- ClickHouse
- Trino
- Google BigQuery
- Apache Kyuubi
- HeavyDB
- Microsoft Fabric（Warehouse 或 Lakehouse SQL 端点；可选安装）
- DuckDB
- SQLite

在 **Settings → Connections（设置 → 连接）** 中添加连接，或在 `CONNECTION_STRINGS` 中列出。URL 格式、作用域设置和凭据存储请参阅 [docs/connections.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/connections.md)。

### 模型

Auto Ontology 将模型分为四种角色。使用 `nvapi-` 开头的密钥时，各角色默认使用 [build.nvidia.com](https://build.nvidia.com) 上的 NVIDIA NIM 模型：

| 角色 | 默认模型 | 用途 |
| --- | --- | --- |
| `REASONING` | `nvidia/nemotron-3.5-lightning-30b-a3b` | 运行问答智能体、构建本体并检测个人身份信息（PII）。 |
| `NON_REASONING` | `nvidia/nemotron-3.5-lightning-30b-a3b` | 改写追问、规划图表、为预测编写 PQL，并执行交互式分析中的快速处理步骤。 |
| `EMBED` | `nvidia/nemotron-3.5-embed-1b` | 在 pgvector 中为表、列、术语和 SQL 属性建立索引，并将每个问题与之匹配。 |
| `RERANK` | `nvidia/nemotron-3.5-rerank-8b` | 在编译期间为桥接表的每个 SQL 属性确定所属术语；不用于问答。 |

若使用自托管的 NIM 或任何与 OpenAI 兼容的端点，请设置 `<ROLE>_ENDPOINT`、`<ROLE>_API_KEY` 和 `<ROLE>_MODEL`。未设置的字段会回退到 `DEFAULT_MODELS_<FIELD>`，因此最简单的做法是先填好 `DEFAULT_MODELS_*`，仅覆盖有差异的字段；API 密钥还可回退到旧版的 `NVIDIA_API_KEY`。请使用支持结构化输出的模型，并在摄取与查询时使用同一个嵌入模型。[.env.example](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/.env.example) 记录了所有变量。

### 预测

设置 `KUMO_RFM_API_URL`（如端点要求密钥，再设置 `KUMO_RFM_API_KEY`），让智能体连接到 KumoRFM。然后开启默认关闭的功能开关 `kumo_prediction_enabled`：可设置 `KUMO_PREDICTION_ENABLED=true`，也可在 `configurations` 中设置相应记录，后者优先。只设置 URL 不会启用预测。

KumoRFM 在你指定的端点上运行，不属于 Auto Ontology 本身。为了生成答案，智能体会把检索到的表中的数据行发送给该端点，表数上限为 `KUMO_MAX_TABLES`（默认 20）。如果预测超出表数、内存或时间预算，系统会拒绝该请求，而不是截断数据。启用前，请核查实际发送的数据，并完成组织内部的数据审查。

## 快速入门

以下步骤使用 Docker Compose 运行 Auto Ontology，并连接微软的示例销售数据库 Wide World Importers。你需要支持 Compose v2 的 Docker、[uv](https://docs.astral.sh/uv/)，以及在 [build.nvidia.com](https://build.nvidia.com) 获取的 NVIDIA API 密钥（`nvapi-...`）。

1. 克隆仓库并创建 `.env`：

   ```bash
   git clone https://github.com/NVIDIA/auto-ontology.git && cd auto-ontology
   cp .env.example .env
   ```

   然后在 `.env` 中设置以下值：

   ```dotenv
   DEFAULT_MODELS_API_KEY=nvapi-...
   AUTH_SECRET=<a long random string, e.g. from openssl rand -base64 32>
   APP_URL=http://localhost:3000
   POSTGRES_PASSWORD=<a new password>
   CONNECTION_STRINGS=postgresql://postgres:<the same password>@postgres:5432/wideworldimporters
   AUTO_ONTOLOGY_ADMIN_PASSWORD=<a new password>
   PGADMIN_PASSWORD=<a new password>
   ```

   Compose 会将各服务的端口发布到宿主机，包括 Web 应用（3000）、后端（3001）、摄取服务（3002）、pgAdmin（5050）和 Postgres。请在受信任的机器上运行，并在启动前替换所有默认密码。`.env.example` 也为每个模型角色单独设置了 API 密钥：将各处的 `nvapi-your-api-key-here` 替换为自己的密钥，或者删除这些行，让它们回退到 `DEFAULT_MODELS_API_KEY`。

2. 启动 Postgres 并加载示例数据库。初始化脚本位于 auto-ontology-eval，把你设置的 Postgres 密码传给它：

   ```bash
   docker compose up -d --wait postgres
   git clone https://github.com/NVIDIA/auto-ontology-eval.git ../auto-ontology-eval
   (cd ../auto-ontology-eval && uv sync && cp .env.example .env && \
     POSTGRES_PASSWORD='<the same password>' \
     uv run python scripts/seed/seed_wwi.py --database-name wideworldimporters --drop)
   ```

3. 构建并启动其余服务：

   ```bash
   docker compose up -d --build
   ```

4. 打开 <http://localhost:3000>，用 `.env` 中的 `AUTO_ONTOLOGY_ADMIN_EMAIL` 和 `AUTO_ONTOLOGY_ADMIN_PASSWORD` 登录。前往 **Settings → Configurations → Semantic Compilation（设置 → 配置 → 语义编译）**，打开开关。摄取在启动时运行；编译会立即开始，完成后会显示 **Semantic compilation is ready（语义编译已就绪）**。

5. 在 **Chat（聊天）** 中提问：

   > 2015 年 6 月，宾夕法尼亚州的寿司卷造型 U 盘（USB food flash drive - sushi roll）营收是多少？

   智能体将*营收*、*商品*和*州*解析为本体中的术语，沿着它们的关系找到需要的表连接，再运行查询。答案会附上 SQL 和执行步骤，你可以对照源数据核查：

   ```text
   答案：2015 年 6 月，这款寿司卷造型 U 盘在宾夕法尼亚州的营收为 588.80 美元，对应 3 条发票明细。

   SQL:     SELECT SUM(il.extendedprice) AS revenue, COUNT(*) AS invoice_lines
            FROM sales.invoicelines il
            JOIN sales.invoices i             ON il.invoiceid = i.invoiceid
            JOIN warehouse.stockitems si      ON il.stockitemid = si.stockitemid
            JOIN sales.customers c            ON i.customerid = c.customerid
            JOIN application.cities ct        ON c.deliverycityid = ct.cityid
            JOIN application.stateprovinces sp ON ct.stateprovinceid = sp.stateprovinceid
            WHERE si.stockitemname = 'USB food flash drive - sushi roll'
              AND sp.stateprovincename = 'Pennsylvania'
              AND i.invoicedate >= '2015-06-01' AND i.invoicedate < '2015-07-01'

   步骤：   解析术语：发票明细行（营收）、库存商品、州或省、发票
            连接路径：发票明细行 → 发票 → 客户 → 城市 → 州或省
            对照数据验证筛选值，再执行查询
   ```

6. 再试一个现有数据无法回答的问题。Wide World Importers 不含广告数据，因此无法将广告支出映射到现有数据。通过 [MCP](#mcp-服务器) 连接的智能体会先查找问题中的术语，然后请你澄清：

   ```text
   用户：2015 年 6 月，寿司卷造型 U 盘的广告支出回报率是多少？
   智能体：search_terms "ad spend" → 未找到对应术语
   智能体：我可以查到这款商品的营收，但数据里没有广告支出，无法计算广告支出回报率。
           你想改查 2015 年 6 月的营收，还是有记录广告支出的其他数据源需要我连接？
   ```

如果重启后界面加载出来但缺少左侧导航，说明浏览器仍保留旧的会话 Cookie。请清除 `localhost:3000` 的站点数据后重新登录。其他安装问题请参阅[安装技能故障排除指南](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/skills/nvidia-ontology-setup/references/troubleshooting.md)。

## 示例

[Agent Knowledge Foundation 示例](https://github.com/NVIDIA/agent-knowledge-foundation-examples)展示 Auto Ontology 如何与其他 NVIDIA 工具配合，用于优化、检索和预测。

## 参与贡献

欢迎提交错误修复、连接器、文档和示例。提交拉取请求前，请先阅读[贡献指南](https://github.com/NVIDIA/auto-ontology/blob/main/CONTRIBUTING.md)。

如需将智能体平台、应用程序或存储提供方接入 Auto Ontology，请[创建集成请求](https://github.com/NVIDIA/auto-ontology/issues/new?template=integration.yml)。

## 参考资料

| 主题 | 文档 |
| --- | --- |
| 服务、端口及使用 Helm 部署到 Kubernetes | [DEPLOYMENT.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/DEPLOYMENT.md) |
| 架构与流程步骤 | [docs/architecture.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/architecture.md) |
| 连接、作用域和 Vault | [docs/connections.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/connections.md) |
| 身份验证、单点登录和 API 令牌 | [docs/authentication.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/authentication.md) |
| 会话 API | [docs/conversation-api.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/conversation-api.md) |
| MCP 服务器 | [docs/mcp.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/mcp.md) |
| REST API | [docs/openapi/auto-ontology-api.json](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/docs/openapi/auto-ontology-api.json) |

## 许可证

Auto Ontology 采用 [Apache 许可证 2.0 版](./nvidia-readme-LICENSE.txt)。SPDX 标识符：`Apache-2.0`。

上游仓库中由 NVIDIA 编写的每个源文件都带有如下格式的 SPDX 文件头：

```text
SPDX-FileCopyrightText: Copyright (c) 2024-2026, NVIDIA CORPORATION & AFFILIATES.
All rights reserved.
SPDX-License-Identifier: Apache-2.0
```

[`THIRD_PARTY_NOTICES.md`](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/THIRD_PARTY_NOTICES.md) 列出了 Auto Ontology 使用的第三方开源组件，以及它们的上游许可证和项目网址。容器镜像引入的组件另见 [`CONTAINER_THIRD_PARTY_NOTICES.md`](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/CONTAINER_THIRD_PARTY_NOTICES.md)。

## 声明与免责声明

**声明与免责声明：** 本软件会自动检索、访问外部材料或与其交互。检索到的材料不随本软件分发，仅受单独的条款、条件和许可证约束。查找、审阅并遵守所有适用的条款、条件和许可证，以及核实检索到的材料对于你的具体用途而言是否安全、完整和适用，均由你自行负责。本软件按“原样”提供，不附带任何形式的保证。作者不就检索到的任何材料作出陈述或保证，也不对因使用或无法使用本软件或任何检索到的材料而产生的任何损失、损害、责任或法律后果承担责任。使用本软件及检索到的材料，风险由你自行承担。

Auto Ontology 在运行时与以下外部资源交互：

- 你配置的模型端点，默认使用 NVIDIA API 目录（`integrate.api.nvidia.com`、`ai.api.nvidia.com`），受各提供商和模型的条款约束。
- KumoRFM 服务，仅在设置 `KUMO_RFM_API_URL` 后才会交互，受 Kumo 的条款约束。
- 你的源数据库，受你针对这些系统签订的协议约束。

## 安全

请按照 [SECURITY.md](https://github.com/NVIDIA/auto-ontology/blob/a7d16533f64f5ee053c37bb20e4cf3028fa85c57/SECURITY.md) 中的说明报告安全漏洞。
