<p align="center">
  <img src="assets/meeplemind-banner.png" alt="MeepleMind" />
</p>

<p align="center">
  <b>桌游选购与规则问答 Agent</b><br/>
  多轮对话里完成「按人数 / 时长 / 预算 / 复杂度选游戏」和「规则书条款级问答」
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-orange?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3.5.7-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/RocketMQ-5.x-D77310?style=flat-square&logo=apacherocketmq&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP-1.1-1f6feb?style=flat-square" />
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square" />
</p>

## 这个项目解决什么问题

桌游（Board Game）的选购和规则查询，比普通商品导购难在三件事：

1. **约束是组合式的**：人数（2 人 / 4 人 / 6 人以上）、时长（30 分钟 / 2 小时）、预算、玩家经验、复杂度，任意组合都会改变推荐结果；
2. **版本与扩展关系复杂**：同一款游戏有基础版、多个扩展、不同印刷版本，规则书之间会互相覆盖、勘误；
3. **规则问答要求「有出处」**：一句「这张卡什么时候能响应」必须能定位到具体规则书章节，而不是让模型自由发挥。

MeepleMind 的目标是把这三件事做成多轮对话：

- **选购推荐**：从对话中抽取约束（人数 / 时长 / 预算 / 复杂度 / 题材）→ 结构化过滤 + 语义召回 → 给出 3~5 个候选，并说明「为什么适合你这桌人」；
- **规则问答**：规则书、FAQ、勘误、扩展说明书入库后，按条款粒度检索 → 回答附带章节引用与版本号；
- **多轮记忆**：这一轮说的「预算 300」「最好能 3 个人玩」在下一轮自动延续，不需要用户重复。

---

## 交互界面

对话页是主要交互入口：左侧会话列表、中间流式回答（Markdown / 表格 / 分节 / 引用）、底部输入区（深度思考开关、Enter 发送、Shift+Enter 换行）。

<p align="center">
  <img src="assets/qa-home.png" width="900" alt="对话首页" /><br/>
  <sub>对话首页：新建 / 历史会话、示例问法、深度思考开关</sub>
</p>

<p align="center">
  <img src="assets/qa-answer.png" width="900" alt="回答页" /><br/>
  <sub>回答页：流式输出、Markdown 表格与分节、引用注释、复制 / 点赞 / 点踩</sub>
</p>

**交互细节**

| 输入区：深度思考开关 + 快捷发送 | 引用块：回答附注口径与来源 |
| :---: | :---: |
| <img src="assets/mm-chat-input.png" width="430" alt="输入区" /> | <img src="assets/mm-chat-citation.png" width="430" alt="引用块" /> |

| 回答底部：分节结论 + 复制 / 赞 / 踩 | 会话列表：多会话管理与搜索 |
| :---: | :---: |
| <img src="assets/mm-chat-actions.png" width="430" alt="回答操作" /> | <img src="assets/mm-chat-sessions.png" width="180" alt="会话列表" /> |

**管理后台**

| 运行数据 | 知识库文档 |
| :---: | :---: |
| <img src="assets/admin-overview.png" width="430" alt="管理后台仪表盘" /> | <img src="assets/admin-knowledge-base.png" width="430" alt="文档管理" /> |

| 入库任务：节点级执行日志 | 意图树：DOMAIN / CATEGORY / TOPIC |
| :---: | :---: |
| <img src="assets/admin-models.png" width="430" alt="入库任务节点日志" /> | <img src="assets/admin-trace.png" width="430" alt="意图树配置" /> |

**设计示意图**（平台内置的文档入库与检索链路）

| 可编排文档入库 Pipeline | 多通道检索：通道层 + 后处理链 |
| :---: | :---: |
| <img src="assets/ingestion-pipeline.png" width="150" alt="入库流水线" /> | <img src="assets/multi-channel-retrieval.png" width="760" alt="多通道检索" /> |

> 界面截图为当前版本控制台实际效果；设计示意图为平台内置的入库与检索链路。桌游领域的选购卡片、规则条款引用页面完成后会替换为领域截图。

## 系统架构

```mermaid
flowchart TB
    subgraph Client["客户端"]
        WEB["React 18 控制台<br/>对话 / 知识库 / 意图树 / 入库任务 / 链路追踪"]
    end

    subgraph Access["接入层"]
        API["REST + SSE 流式<br/>Sa-Token 鉴权 · 全局限流排队 · 会话管理"]
    end

    subgraph Chat["对话流水线（固定编排，可扩展节点）"]
        C1["记忆加载"] --> C2["问题改写 / 子问题拆解"]
        C2 --> C3["树形意图识别"]
        C3 --> C4["多通道检索 + MCP 工具"]
        C4 --> C5["Prompt 组装"]
        C5 --> C6["LLM 流式生成"]
    end

    subgraph Ingestion["文档入库"]
        G1["可编排 Pipeline<br/>Fetcher → Parser → Enhancer → Chunker → Enricher → Indexer"]
        G2["知识库分块链路<br/>RocketMQ 事务消息异步执行"]
    end

    subgraph AIInfra["模型基础设施"]
        MI["Chat / Embedding / Rerank 客户端<br/>优先级路由 · 三态熔断 · 首包探测 · 自动降级"]
    end

    subgraph Storage["存储与中间件"]
        PG[("PostgreSQL + pgvector<br/>业务表 + 向量表")]
        RD[("Redis<br/>缓存 / 限流 / 幂等 / 摘要锁")]
        MQ[("RocketMQ<br/>分块任务 事务消息")]
        S3[("S3 兼容存储<br/>原始文档")]
    end

    WEB --> API --> C1
    C4 --> MI
    C6 --> MI
    G1 --> PG
    G2 --> MQ --> G1
    C1 --> PG
    C4 --> PG
    C4 --> RD
    G1 --> S3
    API --> RD
```

**模块划分（Maven 多模块）**

| 模块 | 职责 |
| --- | --- |
| `framework` | 共享基础设施：统一响应 / 异常、雪花 ID、幂等注解、RocketMQ 生产者与**事务消息回查**、Trace 上下文、SSE 封装 |
| `infra-ai` | AI 基础设施：Chat / Embedding / Rerank 客户端抽象、**模型路由 + 三态熔断 + 首包探测**、Token 估算 |
| `bootstrap` | 主应用：知识库、可编排入库、RAG 对话主链路、意图树、MCP 集成、管理后台 API |
| `mcp-server` | 独立 MCP Server（Streamable HTTP），暴露 Tool 供主应用调用 |
| `frontend` | React 18 + Vite 控制台：对话页 + 管理后台 |

---

## 技术栈

| 层 | 选型 |
| --- | --- |
| 后端 | Java 17、Spring Boot **3.5.7**（未使用 Spring AI，模型调用为自研 OpenAI 兼容 HTTP 客户端） |
| 关系库 / 向量库 | **PostgreSQL** + **pgvector**（`vector(1536)` + HNSW 索引，余弦距离）；Milvus 为可选实现（`rag.vector.type`） |
| ORM | MyBatis-Plus 3.5.14 |
| 消息 | RocketMQ（事务消息 + 消费者），用于文档分块异步化与反馈落库 |
| 缓存 / 锁 | Redis + Redisson（缓存、公平排队限流、幂等、摘要锁） |
| 鉴权 | Sa-Token 1.43（`Authorization` 头） |
| 文档解析 | Apache Tika 3.2.3 + 自研 Markdown Parser |
| Agent 协议 | MCP Java SDK 1.1.2（客户端 + 独立 MCP Server） |
| 对象存储 | S3 兼容（AWS SDK v2），本地可用 RustFS |
| 前端 | React 18 + TypeScript + Vite 5 + Tailwind + Radix UI（shadcn 风格）+ Zustand + Recharts |

**运行时的模型候选**（`application.yaml` 中全部可配置，支持优先级降级）：

- Chat：`qwen-plus` → 本地 `qwen3`（Ollama）→ `qwen3-max`（支持深度思考）→ `glm-4.7` → `gpt-5.4`
- Embedding：`Qwen3-Embedding-8B` → 本地 `qwen3-embedding` → `text-embedding-3-large`（统一 1536 维）
- Rerank：`qwen3-rerank` → `noop` 兜底

---

## 核心设计

> 以下机制均可在本仓库代码中定位；桌游领域层复用这些能力。

### 1. 可编排文档入库 Pipeline（6 类节点）

规则书、FAQ、勘误是异构文档，解析/清洗/分块策略差异大，所以把入库拆成**可编排的节点链**，而不是写死一个 `parse → chunk → embed`：

```
Fetcher（Local / HTTP / S3 / 飞书）
  → Parser（Tika，支持 PDF / Word / Excel / PPT / Markdown / 图片）
  → Enhancer（文档级 LLM 增强：上下文、关键词、问题生成）
  → Chunker（固定长度 / 结构感知，切分后立即向量化）
  → Enricher（片段级 LLM 增强：关键词、摘要、元数据）
  → Indexer（写入向量表）
```

引擎负责：**环检测**、推断唯一入口节点、按 `nextNodeId` 链式执行、按 `condition` 条件跳过、**逐节点落库执行日志**（状态 / 耗时 / 输出摘要），排查问题时能直接看到「卡在哪个节点、输出了什么」。

### 2. 入库异步化：RocketMQ 事务消息 + 原子落库

知识库文档的「分块 + 向量化」是耗时操作，放在 HTTP 请求里会超时，因此走**事务消息**：

1. 发送 half 消息 → 执行本地事务（文档状态 `PENDING → RUNNING`，带状态 CAS 防重复触发）→ 提交 / 回滚；
2. Broker 回查时，`TransactionChecker` 查库确认文档是否真的 `RUNNING`；
3. 消费端按 Extract → Chunk → Embed → Persist 四阶段执行；
4. **DB 分块与向量写入在同一事务内「先删后插」**，避免出现「有分块没向量」的中间态；失败置 `FAILED` 并记录错误。

### 3. 多通道检索：条件触发 + 并行 + 去重 + Rerank

不是「一次向量检索就完事」，而是两路召回按置信度**条件组合**：

| 通道 | 触发条件 | 作用 |
| --- | --- | --- |
| `IntentDirectedSearchChannel` | 意图识别有高分结果（≥ 0.4） | 只在该意图对应的知识库里检索，**精度优先** |
| `VectorGlobalSearchChannel` | 意图缺失 / 置信度低（< 0.6） | 全知识库兜底检索，**召回优先** |

两路用线程池**并行执行**，结果进入后处理链：`DeduplicationPostProcessor`（按 chunk 去重、保留最高分）→ `RerankPostProcessor`（调用 `qwen3-rerank` 精排）→ 截断 topK。通道和处理器都是接口 + Spring Bean，新增一路召回（例如关键词召回）只需实现 `SearchChannel`。

```java
// 新增通道只需实现接口并注册为 Bean
public interface SearchChannel {
    String getName();
    int getPriority();
    boolean isEnabled(SearchContext context);
    SearchChannelResult search(SearchContext context);
}
```

### 4. 树形意图 + 置信度不足主动澄清

意图不是平铺的标签，而是 `DOMAIN → CATEGORY → TOPIC` 三级树（存 `t_intent_node`，Redis 缓存）。分类时把**全部叶子节点**（ID / 描述 / 示例）一次性交给 LLM 打分：

- 阈值 `0.35`、最多保留 3 个意图，超出时按分数分配；
- top1 与 top2 的分数比落在灰色区间（0.65 ~ 0.8）时，再让 LLM 二次确认；确认歧义就**先给用户澄清选项**而不是瞎猜；
- 每个意图节点可以覆盖 `topK`、系统 Prompt 片段、MCP 参数提取 Prompt，实现「同一次对话里，不同意图用不同检索策略和提示词」。

### 5. 模型引擎：优先级路由 + 三态熔断 + 首包探测

- **路由**：候选模型按「默认模型 → 优先级 → ID」排序，支持按能力过滤（深度思考模型）；
- **熔断**：每个模型独立维护 `CLOSED / OPEN / HALF_OPEN`，连续失败 2 次打开、冷却 30 秒后半开放一个探测请求；
- **降级**：某个模型失败自动切下一个，业务层无感；
- **首包探测**：流式输出先进入缓冲区，等到**首包**（正文或思考内容）才提交给前端；超时（60 秒）/ 报错 / 空内容就取消并换模型——用户不会看到失败模型的半截回答。

### 6. 会话记忆：滑出窗口的旧对话压成摘要

多轮对话不能把所有历史都塞进 Prompt，也不能直接丢掉：

- 保留最近 **4 轮**原文（8 条消息，切掉开头孤立的 assistant 消息）；
- 用户消息累计超过 5 轮后，**异步**把「滑出窗口的旧消息」压缩成 ≤ 200 字的**话题摘要**，存 PostgreSQL（`t_conversation_summary`），并作为 system message 注入；
- 摘要只记录「聊了什么话题、形成了什么约束/结论」，不记录具体答案，避免误导后续回答；
- 同一会话的摘要用 Redisson 锁串行，防止并发重复压缩。

### 7. MCP：知识检索与业务工具融合

- `mcp-server` 是一个独立的 MCP Server（Streamable HTTP），暴露 `sales_query` / `ticket_query` / `weather_query` 三个 Tool 作为示例；
- 主应用启动时按配置连接 MCP Server、拉取 Tool 列表并注册到 `McpToolRegistry`；
- 当意图类型为 `MCP` 时：LLM 按 Tool 的 JSON Schema 从用户问题里**提取参数** → 调用工具 → 结果按模板格式化为「相关数据」，与知识库的「相关文档」一起拼进同一次生成。

> 桌游领域可以直接复用这条链路：把「价格 / 库存 / 玩家人数 / BGG 评分」做成 MCP Tool，选购推荐时与规则知识库一起用。

---

## 快速开始

**外部依赖**

| 依赖 | 用途 | 默认地址 |
| --- | --- | --- |
| JDK 17 + Maven Wrapper | 后端 | `./mvnw` |
| PostgreSQL + pgvector | 业务表 + 向量表 | `127.0.0.1:5432/ragent` |
| Redis | 缓存 / 限流 / 幂等 / 摘要锁 | `127.0.0.1:6379` |
| RocketMQ（NameServer + Broker） | 分块事务消息 | `127.0.0.1:9876` |
| S3 兼容存储（RustFS / MinIO） | 原始文档存储 | `http://localhost:9000` |
| 模型 API Key | Chat / Embedding / Rerank | `BAILIAN_API_KEY`、`SILICONFLOW_API_KEY` 等，或本地 Ollama |

**启动步骤**

```bash
# 1) 中间件（仓库自带 RocketMQ / Milvus 的 compose，PG 与 Redis 需自备）
docker compose -f resources/docker/rocketmq-stack-5.2.0.compose.yaml up -d

# 2) 初始化数据库（需要先 CREATE EXTENSION vector）
psql -U postgres -d ragent -f resources/database/schema_pg.sql
psql -U postgres -d ragent -f resources/database/init_data_pg.sql

# 3) 配置模型 Key（或改用本地 Ollama）
export BAILIAN_API_KEY=sk-xxx
export SILICONFLOW_API_KEY=sk-xxx

# 4) 启动后端（9090，context-path=/api/ragent）
./mvnw -pl framework,infra-ai -am install
./mvnw -pl bootstrap spring-boot:run

# 5) 启动 MCP Server（可选，9099）
./mvnw -pl mcp-server spring-boot:run

# 6) 启动前端（5173，/api 代理到 9090）
cd frontend && npm install && npm run dev
```

默认管理员账号：`admin / admin`（见 `resources/database/init_data_pg.sql`）。

首次使用流程：登录 → 新建知识库 → 上传文档 → **手动触发「开始分块」** → 配置意图树 → 开始对话。

---

## 目录结构

```
ragent-main/
├── bootstrap/                 # 主应用（业务 + API）
│   └── src/main/java/com/nageoffer/ai/ragent/
│       ├── ingestion/         # 可编排入库：engine / node / strategy / task
│       ├── knowledge/         # 知识库、文档、分块、MQ 消费、定时刷新
│       ├── rag/               # 对话主链路：intent / rewrite / retrieve / mcp / memory / trace / eval
│       ├── core/              # 文档解析（Tika）与分块策略
│       ├── admin/ user/       # 仪表盘、用户与权限
│       └── resources/
│           ├── database/      # schema_pg.sql / init_data_pg.sql
│           ├── prompt/        # 改写 / 意图 / 摘要 / 标题 / MCP 提参 等 Prompt 模板
│           └── lua/           # 限流排队原子脚本
├── framework/                 # 统一响应/异常、雪花 ID、幂等、MQ 事务消息、Trace、SSE
├── infra-ai/                  # Chat/Embedding/Rerank 客户端、模型路由与熔断、首包探测
├── mcp-server/                # 独立 MCP Server（3 个示例 Tool）
├── frontend/                  # React 18 控制台（对话页 + 管理后台）
├── docs/                      # 架构与设计文档
├── resources/                 # docker compose、数据库脚本、示例文档
└── assets/                    # README 截图与示意图
```

---

## 完成度与 Roadmap

### ✅ 已具备（代码可验证）

- [x] 多轮对话：SSE 流式、深度思考（`reasoning_content` 透出）、Markdown/代码渲染、引用与分节
- [x] 知识库：上传 / URL / S3 / 飞书来源，Tika 解析，两种分块策略，定时 URL 刷新
- [x] 可编排入库 Pipeline：6 类节点、条件分支、环检测、节点级执行日志
- [x] 入库异步化：RocketMQ 事务消息（half + 回查 + 消费者），DB 与向量同事务落库
- [x] 多通道检索：意图定向 + 向量全局，并行、去重、Rerank
- [x] 树形意图（三级）、置信度澄清、节点级 topK / Prompt 覆盖
- [x] 模型引擎：优先级路由、三态熔断、自动降级、流式首包探测
- [x] MCP：独立 MCP Server + 客户端注册 + LLM 参数提取 + 结果融合
- [x] 会话记忆：窗口保留 + 超阈值异步摘要（≤200 字）
- [x] 全链路 Trace、管理后台仪表盘、分布式公平排队限流、点赞点踩

### 🚧 进行中（桌游领域改造）

- [ ] **桌游知识库**：规则书 / FAQ / 勘误 / 扩展说明书的分层入库与**版本元数据**（游戏、版本、扩展、章节）
- [ ] **选购推荐**：约束抽取（人数 / 时长 / 预算 / 复杂度）→ 结构化过滤 + 语义召回 → 候选 + 推荐理由
- [ ] **规则问答**：条款级检索与引用（章节号 + 页码），同游戏多版本冲突时按版本过滤
- [ ] **桌游 MCP Tool**：价格 / 库存 / 玩家人数 / 评分查询
- [ ] **领域评测集**：选购推荐 Top-K 命中、规则问答引用准确率（当前仓库只有评测数据接口，指标计算待补）

### 📋 规划

- [ ] Agent 多步编排（ReAct / Skills）：当前是固定流水线 + MCP 单次调用，尚无多轮 think→act→observe
- [ ] 关键词 / BM25 召回通道（接口已预留 `SearchChannelType.KEYWORD_ES`）
- [ ] 入库失败自动重试与断点续传（当前失败置 FAILED，需手动重跑）
- [ ] 桌游领域 Prompt 与意图树种子数据（一键导入）

---

## 项目来源与许可

- 本项目构建于开源 RAG 平台 **Ragent**（Apache License 2.0，<https://github.com/nageoffer/ragent>）之上，感谢原作者与贡献者；平台层的对话流水线、检索、入库、模型路由等能力源于该项目。
- 本仓库在此基础上完成桌游领域的设计与扩展（领域知识库、选购推荐、规则问答、领域 MCP 工具、评测集），并保留上游 `LICENSE`、版权声明与 `README.ragent-upstream.md`。
- 本仓库代码同样以 **Apache-2.0** 发布，欢迎参考。
- 模型 API Key、数据库口令等敏感配置均通过环境变量注入，仓库内不含任何真实密钥。
