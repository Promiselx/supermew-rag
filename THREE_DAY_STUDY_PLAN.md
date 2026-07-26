# SuperMew 三天压缩学习计划

项目目录：`D:\code\agent\projectfirst\SuperMew`

目标：把原来的三周计划压缩成三天，优先掌握“项目怎么跑、数据怎么进库、问题怎么检索、Agent 怎么流式回答”这条主线。

## 三天总安排

### 第 1 天：跑通项目 + 理解整体架构

学习目标：
- 确认项目运行方式和核心服务。
- 上传 2-3 个测试文档。
- 观察 Milvus、PostgreSQL、Redis 分别存了什么。
- 能用 2 分钟讲清楚项目整体架构。

重点文件：
- `backend/app.py`
- `backend/api/router.py`
- `backend/api/routes/documents.py`
- `backend/api/routes/chat.py`
- `backend/api/resources.py`
- `backend/db/models.py`
- `backend/indexing/document_loader.py`
- `backend/indexing/milvus_writer.py`
- `backend/indexing/parent_chunk_store.py`
- `docker-compose.yml`

当天产出：
- 一张系统架构图。
- 一段 2 分钟项目介绍。

### 第 2 天：掌握文档处理和检索核心

学习目标：
- 读懂三级分块：L1/L2/L3 的父子关系。
- 读懂 dense embedding 和 Milvus 原生 BM25。
- 读懂 hybrid search、RRF、dense fallback、auto-merge、rerank。
- 修改一次 `chunk_size`、`top_k`、`rrf_k`，观察检索结果变化。

重点文件：
- `backend/indexing/document_loader.py`
- `backend/indexing/embedding.py`
- `backend/indexing/milvus_client.py`
- `backend/rag/utils.py`
- `backend/rag/pipeline.py`
- `backend/tools/knowledge.py`

当天产出：
- 一张“文档上传入库流程图”。
- 一张“用户提问检索流程图”。

建议实验：
- 修改 `backend/api/resources.py` 里 `DocumentLoader` 初始化参数，或临时在本地脚本里创建不同 `chunk_size` 的 loader。
- 修改 `backend/rag/utils.py` 中 `retrieve_documents(query, top_k=5)` 的调用参数，或通过工具调用路径观察 `top_k` 对结果数量的影响。
- 修改 `backend/indexing/milvus_client.py` 中 `hybrid_retrieve(..., rrf_k=60)`，对比 RRF 排序变化。

### 第 3 天：掌握 Agent、流式输出和会话记忆

学习目标：
- 读懂 Agent 创建、工具绑定和系统提示词。
- 理解普通聊天 `/chat` 和流式聊天 `/chat/stream` 的差异。
- 理解 `asyncio.Queue` 如何把 RAG step 和 token 同时推给前端。
- 理解会话记忆：当前仓库不是“超过 50 条才摘要”，而是每轮都会更新 `persistent_note`，并只把最近 6 条消息 + 持久笔记放进上下文。

重点文件：
- `backend/chat/runtime.py`
- `backend/chat/service.py`
- `backend/chat/streaming.py`
- `backend/chat/storage.py`
- `backend/tools/knowledge.py`
- `backend/api/routes/chat.py`

当天产出：
- 能讲清楚“为什么系统能边检索、边展示、边生成”。

## 第 1 天学习内容

### 1. 先建立整体心智模型

SuperMew 是一个 RAG Agent 项目：

- 前端：Vue 3 + Vite，构建后由 FastAPI 静态托管。
- 后端：FastAPI，提供登录、文档上传、聊天、会话管理等 API。
- 文档处理：上传文件后解析 PDF/Word/Excel/HTML，做三级分块。
- 向量库：L3 叶子块写入 Milvus，支持 dense 向量 + BM25 sparse 向量混合检索。
- 关系库：PostgreSQL 保存用户、会话、聊天消息、L1/L2 父级分块。
- 缓存：Redis 缓存会话消息、会话列表、父级分块。
- Agent：LangChain Agent 根据问题决定是否调用知识库检索工具，然后生成回答。
- 流式输出：后端通过 SSE 把 RAG step、标题、token、trace 推给前端。

### 2. 第 1 天阅读顺序

按这个顺序读，不要一上来钻进算法细节：

1. `docker-compose.yml`
   - 看清楚有哪些服务：`postgres`、`redis`、`etcd`、`minio`、`standalone`、`attu`。
   - 注意端口：PostgreSQL 映射到宿主机 `15432`，Redis 是 `6379`，Milvus 是 `19530`，Attu 是 `8080`。

2. `backend/app.py`
   - 看 FastAPI 应用如何创建。
   - 看是否挂载前端静态资源。
   - 看启动时是否初始化数据库表。

3. `backend/api/router.py`
   - 看路由如何汇总。
   - 建立 API 模块边界。

4. `backend/api/routes/documents.py`
   - 看上传入口 `/documents/upload` 和 `/documents/upload/async`。
   - 重点理解 `_process_upload_job`：保存文件、清理同名旧数据、解析分块、父块入 PostgreSQL、叶子块入 Milvus。

5. `backend/db/models.py`
   - 看 PostgreSQL 里有哪些表：`users`、`chat_sessions`、`chat_messages`、`parent_chunks`。
   - 重点看 `ParentChunk`，它保存 L1/L2 父级分块。

6. `backend/indexing/document_loader.py`
   - 今天只理解它做了三级分块，不需要深入参数调优。
   - 记住：L1 最大、L2 中等、L3 最小；L3 用于检索，L1/L2 用于后续 auto-merge 补上下文。

7. `backend/indexing/milvus_writer.py`
   - 看 L3 文本如何被 embedding，然后插入 Milvus。

8. `backend/indexing/parent_chunk_store.py`
   - 看 L1/L2 如何写 PostgreSQL，并同步写 Redis 缓存。

9. `backend/api/routes/chat.py`
   - 看 `/chat` 和 `/chat/stream` 两个入口。
   - 今天只需要知道：前者一次性返回，后者 SSE 流式返回。

### 3. 上传 2-3 个测试文档

你已经跑通项目，可以直接用页面上传。建议准备三类文件：

- 一个短 PDF：验证 PDF 解析和页码。
- 一个 Word 文档：验证 docx loader。
- 一个 Excel 文档：验证表格类内容。

上传后观察页面上的上传任务状态。如果使用 API 文档，可访问：

- `http://127.0.0.1:8000/docs`
- 上传接口：`POST /documents/upload/async`
- 文档列表：`GET /documents`

### 4. 观察三个存储分别放了什么

#### PostgreSQL：业务数据和父级分块

进入容器：

```powershell
docker exec -it supermew-postgres psql -U postgres -d langchain_app
```

常用查询：

```sql
\dt
select id, username, role, created_at from users;
select session_id, user_id, updated_at, metadata_json from chat_sessions order by updated_at desc limit 5;
select message_type, left(content, 80), rag_trace is not null as has_trace from chat_messages order by id desc limit 10;
select filename, chunk_level, count(*) from parent_chunks group by filename, chunk_level order by filename, chunk_level;
select chunk_id, parent_chunk_id, root_chunk_id, chunk_level, page_number, left(text, 120) from parent_chunks limit 5;
```

你应该看到：
- `parent_chunks` 只保存 L1/L2，不保存 L3。
- `chat_messages` 保存用户和 AI 消息，AI 消息可能带 `rag_trace`。
- `chat_sessions.metadata_json` 保存标题和 `persistent_note`。

#### Redis：缓存数据

进入 Redis：

```powershell
docker exec -it supermew-redis redis-cli
```

常用命令：

```redis
keys supermew:*
type supermew:chat_sessions:<用户名>
get supermew:chat_sessions:<用户名>
get supermew:chat_messages:<用户名>:<session_id>
get supermew:parent_chunk:<chunk_id>
```

如果前缀不同，以 `.env` 里的 `REDIS_KEY_PREFIX` 为准。

你应该看到：
- 会话列表缓存：`chat_sessions:<user_id>`。
- 会话消息缓存：`chat_messages:<user_id>:<session_id>`。
- 父级分块缓存：`parent_chunk:<chunk_id>`。

#### Milvus：叶子分块和向量

最直观方式是打开 Attu：

```text
http://127.0.0.1:8080
```

连接地址通常是：

```text
standalone:19530
```

如果用宿主机工具连接，使用：

```text
127.0.0.1:19530
```

重点看 collection，默认名来自 `.env` 的 `MILVUS_COLLECTION`，代码默认是 `embeddings_collection`。

你应该看到字段：
- `dense_embedding`
- `sparse_embedding`
- `text`
- `filename`
- `page_number`
- `chunk_id`
- `parent_chunk_id`
- `root_chunk_id`
- `chunk_level`

你应该确认：
- Milvus 主要保存 L3 叶子块。
- `dense_embedding` 用于语义检索。
- `sparse_embedding` 由 Milvus BM25 function 根据 `text` 生成，用于关键词检索。

### 5. 第 1 天系统架构图

```mermaid
flowchart LR
    U["用户浏览器"] --> FE["Vue 前端<br/>静态资源 / SSE 客户端"]
    FE --> API["FastAPI 后端<br/>backend/app.py"]

    API --> Auth["认证与权限<br/>auth routes + JWT"]
    API --> DocAPI["文档 API<br/>documents.py"]
    API --> ChatAPI["聊天 API<br/>chat.py"]

    DocAPI --> Loader["DocumentLoader<br/>PDF/Word/Excel/HTML 解析<br/>L1/L2/L3 三级分块"]
    Loader --> ParentStore["ParentChunkStore<br/>L1/L2 父级分块"]
    Loader --> Writer["MilvusWriter<br/>L3 叶子块向量化"]

    ParentStore --> PG["PostgreSQL<br/>users / sessions / messages / parent_chunks"]
    ParentStore --> Redis["Redis<br/>会话与父块缓存"]
    Writer --> Embed["EmbeddingService<br/>dense embedding"]
    Writer --> Milvus["Milvus<br/>dense vector + BM25 sparse vector"]

    ChatAPI --> Agent["LangChain Agent<br/>runtime.py"]
    Agent --> Tool["search_knowledge_base 工具"]
    Tool --> RAG["RAG Pipeline<br/>hybrid retrieve / auto-merge / rerank"]
    RAG --> Milvus
    RAG --> ParentStore
    Agent --> ChatStore["ConversationStorage"]
    ChatStore --> PG
    ChatStore --> Redis

    ChatAPI --> SSE["StreamingResponse / SSE<br/>content + rag_step + trace"]
    SSE --> FE
```

### 6. 第 1 天要能讲清楚的数据流

#### 文档上传入库主线

1. 管理员通过前端或 API 上传文档。
2. `documents.py` 保存文件，并清理同名旧文档的数据。
3. `DocumentLoader` 解析文档文本，按页做三级分块。
4. L1/L2 是父级上下文块，写入 PostgreSQL 的 `parent_chunks`，同时写 Redis 缓存。
5. L3 是叶子检索块，调用 `EmbeddingService` 生成 dense embedding。
6. `MilvusWriter` 把 L3 的文本、元数据、dense embedding 插入 Milvus。
7. Milvus 根据 `text` 字段自动生成 BM25 sparse vector，后续支持 hybrid search。

#### 用户提问主线

1. 用户在前端提问。
2. `/chat` 一次性返回，`/chat/stream` 流式返回。
3. Agent 判断是否调用 `search_knowledge_base`。
4. 知识库工具进入 RAG pipeline，从 Milvus 召回 L3 叶子块。
5. 检索阶段使用 dense embedding + BM25 hybrid search，并用 RRF 融合排序。
6. 如果多个 L3 命中同一个父块，会从 PostgreSQL/Redis 取 L2/L1 做 auto-merge，补充上下文。
7. Agent 基于检索结果生成回答，并按来源编号引用。
8. 会话消息保存到 PostgreSQL，并缓存到 Redis。

### 7. 两分钟项目介绍稿

这个项目是一个基于 FastAPI、Vue、Milvus、PostgreSQL 和 Redis 的 RAG Agent 系统。用户可以上传 PDF、Word、Excel 或 HTML 文档，系统会在后端解析文档内容，并做三级分块。较大的 L1、L2 分块作为父级上下文保存到 PostgreSQL，同时缓存到 Redis；最小的 L3 叶子分块会生成 dense embedding，然后写入 Milvus。

检索时，系统不是只做普通向量搜索，而是使用 Milvus 的 hybrid search：一边用 dense embedding 做语义匹配，一边用 Milvus 原生 BM25 做关键词匹配，再通过 RRF 做融合排序。召回 L3 叶子块后，如果多个叶子块属于同一个父块，系统还会自动合并到 L2 或 L1，给模型更完整的上下文。

聊天部分使用 LangChain Agent。Agent 收到用户问题后，会根据系统提示决定是否调用知识库检索工具。普通接口 `/chat` 会等完整回答生成后一次性返回；流式接口 `/chat/stream` 使用 SSE，一边把 RAG 检索步骤推给前端，一边把模型生成的 token 推给前端，所以用户能看到“正在检索、正在判断、正在生成”的实时过程。

数据层分工也比较清晰：Milvus 存可检索的 L3 向量和文本，PostgreSQL 存用户、会话、聊天记录和父级分块，Redis 做热点缓存。整体上，这个项目的核心价值是把文档入库、混合检索、Agent 工具调用、流式输出和会话记忆串成了一条完整的企业知识库问答链路。

### 8. 第 1 天检查清单

- [ ] 能说出 FastAPI、Vue、Milvus、PostgreSQL、Redis 各自负责什么。
- [ ] 已上传 2-3 个测试文档。
- [ ] 在 PostgreSQL 里查过 `parent_chunks`、`chat_sessions`、`chat_messages`。
- [ ] 在 Redis 里看过会话缓存或父块缓存。
- [ ] 在 Attu 里看过 Milvus collection 和字段。
- [ ] 能画出上面的系统架构图。
- [ ] 能完整讲完 2 分钟项目介绍。

