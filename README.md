# PayScope 智能技术支持助手

面向模拟支付平台的规则咨询与故障排查，构建结合产品文档、业务记录和运行日志的 Agentic RAG 应用。支持多步自主调查、缺失条件追问、跨轮续查与运行轨迹回查。

## 核心能力

- **Agent 编排与多源检索**：手写 Agent Loop，根据工具返回结果选择后续查询，结合 pgvector 文档检索、SQLite 业务快照和 JSONL 日志。
- **工具安全与运行控制**：通过 JSON Schema 校验参数，使用字段白名单、绑定参数和只读连接限制查询，结合查询去重与调用预算控制运行开销。
- **多轮状态管理**：保存账户、环境和业务编号，通过显式追问补齐条件，使用检查点恢复调查；账户或环境变更时清理旧编号。
- **运行轨迹与评测**：记录模型请求、工具调用和查询结果，支持 SSE 订阅与历史回放。通过答案断言、证据匹配和模拟用户验证多轮调查流程。

## 系统架构

```text
React 工作台 ── HTTP / SSE ── FastAPI
                               │
                         Agent Workflow
                         ├─ 聊天模型
                         ├─ 文档检索 ── PostgreSQL / pgvector
                         ├─ 业务查询 ── SQLite 快照
                         ├─ 日志查询 ── JSONL
                         └─ 会话事件 ── sessions.sqlite
```

## 典型排查流程

用户询问支付成功后为何没有收到通知。助手根据已知条件追问账户和环境，查询支付及关联事件，再根据事件编号查询 Webhook 投递记录和尝试日志。结合产品文档中的重试规则，说明已确认的事实和仍无法确认的原因。

## 技术栈

Python、FastAPI、OpenAI 兼容 API、Function Calling、PostgreSQL、pgvector、SQLite、React、TypeScript、SSE、Docker Compose。

## 快速开始

准备 Docker Desktop、聊天模型 API 密钥和配套数据包 `flowpay-dataset-v1.zip` 或 `.tar.gz`。

```bash
cp .env.example .env
```

在 `.env` 中填写 `FLOWPAY_MODEL_API_KEY` 和 `FLOWPAY_DATASET_ROOT`。数据包可填压缩文件路径，启动时自动解包。

```bash
STAGE=s4 make up
```

打开 http://127.0.0.1:5173/ ，后端接口位于 http://127.0.0.1:8000/ 。

启动流程会准备 PostgreSQL 知识库、启动 Ollama 并核对嵌入模型版本。查询向量与知识库向量须使用同一模型空间。

```bash
make logs     # 查看服务日志
make down     # 停止服务并保留数据卷
```

可在 `.env` 中通过 `FLOWPAY_MODEL_BASE_URL` 和 `FLOWPAY_MODEL_NAME` 切换聊天模型。

## 自动化评测

评测覆盖 300 道测试题、6 类场景，包含单点检索、跨文档、多跳、时效版本、跨数据源和工具诊断。

评测脚本为每题创建独立会话，执行工作流并读取事件，检查答案断言、文档证据和业务记录，使用模拟用户完成多轮交互。逐题结果和 Markdown 报告写入 `var/benchmark/` 下的独立目录。

在已准备本地 Python 环境、数据集和服务后运行

```bash
make benchmark STAGES=s4 PER_TYPE=0
```

`PER_TYPE` 控制每类取题数量，设为 0 表示全量。评测会调用配置的聊天模型。

## 项目结构

```text
backend/src/flowpay/
  workflows/s4.py   多轮调查编排与条件管理
  core/             模型、工具、检索、事件与运行管理
  bootstrap.py      依赖装配
frontend/src/       会话工作台与运行轨迹
scripts/benchmark/  评测执行、评分与报告
scripts/ingestion/  知识导入
backend/configs/    服务与知识配置
```
