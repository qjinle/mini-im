# Phase 2：AI 能力接入

> 时长：5-6 周（约 150 小时）
> 目标：在 mini-im v1 基础上长出 AI 能力，从"调一次 LLM"升级到"@bot 能基于群历史 RAG 问答 + 流式 + 工具调用可视化"

---

## 这个阶段的定位

Phase 1 你做出了一个**没有灵魂的 IM**。Phase 2 是给它装灵魂——但这个灵魂还很笨：它能听懂、能回答、能查群历史、能调几个简单工具，但**不会规划、不会自己想办法**。后者是 Phase 3 的事。

> **核心心法**：把 AI 能力当成"另一个特殊用户"接入 IM，而不是"在 IM 外加一个 AI 模块"。这个心智模型决定了 Phase 4 飞书集成有多痛苦。

## 产物：mini-im v2

- `@bot` 触发流式回复，打字机效果
- bot 能回答"上周大家讨论 X 得到的结论是什么"（基于本群历史 RAG）
- bot 能调用 3-5 个基础工具：当前时间、群成员列表、消息搜索、（占位的）日历查询、（占位的）网页搜索
- 工具调用过程在前端可视化（Cursor/Claude Code 风格的折叠展开）
- 一套基础 Eval 框架，能跑回归
- 多 LLM provider 抽象层（DeepSeek 主，Claude/OpenAI 备）

---

## Week 1-2：LLM API 全面掌握 + bot 接入（约 50h）

### 学习目标

- 能熟练使用 Vercel AI SDK 完成同步 / 流式 / 结构化输出 / tool calling
- 理解流式协议在 IM 场景的特殊性（不是 SSE，是要塞进 WebSocket）
- 写出一层"LLM provider 抽象"，未来切换模型零成本

### 知识点

#### LLM API 三种调用模式


| 模式                | API                               | 用途                            |
| ----------------- | --------------------------------- | ----------------------------- |
| Completion (text) | `generateText`                    | 一次性出全文，简单场景                   |
| Streaming         | `streamText`                      | IM 必须用，否则用户会觉得"慢"             |
| Structured output | `generateObject` / `streamObject` | 让 LLM 输出 JSON，受 Zod schema 约束 |
| Tool use          | `streamText({ tools })`           | LLM 决定调什么工具、传什么参数             |


#### 三家 API 关键差异

- **DeepSeek**：100% OpenAI 兼容，便宜、快、中文好；推荐 `deepseek-chat` (V3) 和 `deepseek-reasoner` (R1)
- **Anthropic**：Messages API 设计最好，prompt caching 极香，工具调用最稳；本地调试用
- **OpenAI**：Responses API 是新一代，比 Chat Completions API 更适合 agent 场景

#### Vercel AI SDK 核心

```ts
import { streamText } from 'ai'
import { createDeepSeek } from '@ai-sdk/deepseek'

const deepseek = createDeepSeek({ apiKey: process.env.DEEPSEEK_API_KEY })

const result = streamText({
  model: deepseek('deepseek-chat'),
  messages,
  tools: { /* ... */ },
})

for await (const chunk of result.textStream) {
  // 推送到 WebSocket
}
```

#### IM 场景的流式怎么塞 WebSocket

经典坑：HTTP SSE 是单向流，IM 场景下你要把 LLM 流式 chunk **再次广播**到所有相关 WebSocket 客户端。模式：

```
[LLM stream] → [server 累积+分包] → [Redis Pub/Sub] → [所有 WS 实例] → [客户端]
```

每个 chunk 包装成你的 message 协议（设计一个 `message.streaming` 类型），客户端按 message id 累加显示。

#### Tool use 基础

- Tool schema 用 Zod 定义（同时是参数验证 + 类型推导）
- LLM 决定要不要调、调哪个、传什么参数
- Server 执行后把结果塞回 messages，LLM 继续推理
- 多轮 tool calling 直到 LLM 觉得"完成"

#### Token 计数 + 成本

- `tiktoken` 包做 token 计数
- 每次调用记录 prompt/completion tokens 入库
- 简单 dashboard：本月花了多少钱

### 项目实战 checklist

- 在 `users` 表插入一个 bot 类型用户（`kind='bot'`，name 叫 "@assistant"）
- `packages/llm`：抽象 LLM provider 层（接口 + DeepSeek/Anthropic/OpenAI 三个实现）
- 监听消息事件：当消息含 `@assistant` mention 时触发 bot 处理流程
- Bot 流式回复：streamText → 按 chunk 通过 Redis Pub/Sub 广播 → 客户端追加显示
- 设计新消息类型 `message.streaming` + `message.finalized`，前端做合并
- 实现 3 个基础 tool：`get_current_time`、`list_group_members`、`search_messages_by_keyword`
- 前端：tool calling 期间显示 "🔧 正在调用 search_messages_by_keyword..."
- Token 用量记录到 `llm_usage` 表
- 写一个 `pnpm cost` 命令，输出本周/本月花费

### 推荐资料


| 资料                                                                                                | 重要性       |
| ------------------------------------------------------------------------------------------------- | --------- |
| [Vercel AI SDK Docs](https://ai-sdk.dev/)                                                         | ⭐⭐⭐⭐⭐ 通读  |
| [Anthropic Messages API](https://docs.anthropic.com/en/api/messages)                              | ⭐⭐⭐⭐      |
| [DeepSeek API 文档](https://api-docs.deepseek.com/)                                                 | ⭐⭐⭐⭐      |
| [OpenAI Responses API 介绍](https://platform.openai.com/docs/api-reference/responses)               | ⭐⭐⭐ 了解新趋势 |
| [Anthropic - Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) | ⭐⭐⭐ 省钱大杀器 |


### 博客草稿主题

- 《在 WebSocket 里塞 LLM 流式：和 HTTP SSE 的差别》
- 《一次封装跑遍三家 LLM：抽象层应该薄到什么程度》

---

## Week 3-4：RAG 实战——群消息 RAG（约 50h）

### 学习目标

- 理解 RAG 不是"把文档塞进 prompt"，而是一套召回 → 重排 → 拼接 → 生成的工程
- 能在真实场景下选 chunking 策略和 retrieval 方案（不是抄 demo）
- 能用工程指标（Recall@K、人评）评估 RAG 质量

### 知识点

#### Embedding 选型


| 模型                              | 维度   | 中文质量 | 部署     |
| ------------------------------- | ---- | ---- | ------ |
| OpenAI `text-embedding-3-small` | 1536 | 好    | 调 API  |
| OpenAI `text-embedding-3-large` | 3072 | 更好但贵 | 调 API  |
| BGE-M3 (智源)                     | 1024 | 中文极好 | 本地或 HF |
| Jina Embeddings v3              | 1024 | 平衡   | 调 API  |
| Cohere embed-multilingual-v3    | 1024 | 多语好  | 调 API  |


> 建议：开发阶段用 OpenAI `text-embedding-3-small`（调试快），生产可换 BGE-M3 本地（成本低 + 中文好）

#### pgvector 基础

```sql
CREATE EXTENSION vector;

ALTER TABLE messages ADD COLUMN embedding vector(1536);
CREATE INDEX ON messages USING hnsw (embedding vector_cosine_ops);
```

- HNSW 索引：召回快，建索引慢，适合读多写少
- IVFFlat 索引：建索引快，召回略慢，适合写多
- mini-im 选 HNSW

#### Chunking 策略（IM 场景特殊）

不要用通用文档的 chunking（按字符/句子），IM 有天然语义边界：


| 策略                  | 适用            | 权衡                  |
| ------------------- | ------------- | ------------------- |
| 单条消息                | 短消息群、QA 场景    | 上下文丢失               |
| 时间窗口（如 30min）       | 讨论性群          | 跨主题混杂               |
| 对话轮次（连续 N 条 + 间隔切分） | **推荐**，最像人类记忆 | 实现略复杂               |
| 按话题聚类               | 高级场景          | 需要先做 topic modeling |


mini-im 选"对话轮次"：连续消息间隔 < 5 分钟视为一轮，每轮作为一个 chunk。

#### Hybrid Search

纯语义检索容易"模糊匹配"，纯关键词容易"漏召回"。Hybrid = 语义 + BM25：

- pgvector 出 top 50（语义）
- Postgres 全文检索 (`tsvector`) 出 top 50（关键词）
- 用 RRF (Reciprocal Rank Fusion) 合并 → top 20
- 可选：用 LLM 或 [Cohere Rerank](https://cohere.com/rerank) 再 rerank 出 top 5

#### Context window 管理

- LLM 不是 context 越多越好，"中间遗忘"问题严重
- 召回的 chunks 不超过 5-10 条
- 总 prompt 控制在 model context 的 50% 以内（留余量给 reasoning）

#### 评估指标

- **Recall@K**：人工标注 100 条 query + 期望召回，跑批看 top K 命中率
- **人评**：找 3-5 个朋友盲评，每个回复打 1-5 分

### 项目实战 checklist

- 装 pgvector 到 docker-compose（用 `pgvector/pgvector:pg16` 镜像）
- `messages` 表加 `embedding vector(1024)` 列（用 BGE-M3 或者 small 1536 都行，确定后不要改）
- BullMQ async worker：新消息 → embed → 入库
- Backfill 脚本：给历史消息批量 embed（注意限流）
- 实现 `search_messages_semantic` tool（pgvector 余弦相似度查询）
- 实现 `search_messages_keyword` tool（PG 全文检索 `to_tsvector`）
- Hybrid search：组合 + RRF
- 对话轮次 chunking：写一个独立 service `conversation-chunker.ts`
- @bot "总结昨天大家聊了什么" → 时间窗 + 检索 + LLM 总结
- @bot "上次讨论 X 的结论" → embed query + hybrid search + 总结
- 前端 bot 回复时显示"引用了哪几条消息"（点击跳转到该消息）
- 标注 30-50 条 RAG 测试用例 + 写跑批脚本算 Recall@5
- 写 Notion 笔记：本项目最终用的 chunking / embedding / re-rank 方案 + 选型理由

### 推荐资料


| 资料                                                                                                                    | 重要性            |
| --------------------------------------------------------------------------------------------------------------------- | -------------- |
| [pgvector README](https://github.com/pgvector/pgvector)                                                               | ⭐⭐⭐⭐⭐          |
| [Anthropic - Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)                               | ⭐⭐⭐⭐ 顶级 RAG 论文 |
| [Vercel AI SDK - RAG Guide](https://ai-sdk.dev/cookbook/guides/rag-chatbot)                                           | ⭐⭐⭐⭐           |
| [Lilian Weng - Hallucinations](https://lilianweng.github.io/) 系列                                                      | ⭐⭐⭐            |
| [OpenAI cookbook - Embedding wikipedia](https://cookbook.openai.com/examples/embedding_wikipedia_articles_for_search) | ⭐⭐⭐            |


### 博客草稿主题

- 《IM 场景的 RAG：为什么不能直接抄文档 RAG 的套路》
- 《Hybrid Search 实战：30% 召回率到 75% 我做了什么》

---

## Week 5-6：Prompt 工程 + Eval + Generative UI（约 50h）

### 学习目标

- 能写出有结构、可维护、可版本化的 prompt
- 建立"先写 eval 再调 prompt"的工程习惯（防止"看起来变好了"陷阱）
- 体验 Generative UI——LLM 直接驱动 UI 渲染

### 知识点

#### Prompt 工程的工程化

不要把 prompt 当成"魔法咒语"，把它当成"代码"对待：

- 版本控制（不要写在 ts 字符串里，用 `.md` 或 `.txt` 文件，便于 review）
- 模板化（用 `{{variable}}` 插值）
- 可测试（每个 prompt 配一组测试用例）
- 分层组织：System prompt（人格 + 全局约束） / Tool descriptions / Few-shot examples / User input

#### 几个高 ROI 模式

- **CoT (Chain of Thought)**：复杂推理前先让 LLM "Think step by step"
- **Self-critique**：生成后再让 LLM 自评一遍
- **Few-shot**：给 2-3 个 input/output 例子，效果远胜空 zero-shot
- **结构化输出 + 解析**：让 LLM 输出 JSON 而非自由文本，前端可可靠解析
- **角色 conditioning**：System prompt 第一行明确"你是一个 XX，你的目标是 YY"

#### Eval 框架对比


| 工具                                               | 类型            | 上手  | 适合           |
| ------------------------------------------------ | ------------- | --- | ------------ |
| [Promptfoo](https://www.promptfoo.dev/)          | 命令行 + YAML 配置 | 极易  | mini-im 起步   |
| [Braintrust](https://www.braintrust.dev/)        | SaaS + SDK    | 易   | 需要协作         |
| [LangSmith](https://www.langchain.com/langsmith) | SaaS          | 中   | LangChain 用户 |
| 自实现                                              | TS + Vitest   | 自由  | 超定制需求        |


mini-im 选 Promptfoo + Vitest snapshot 双轨：

- Promptfoo 跑 prompt-level eval（"这个 prompt 在 50 个 case 上的通过率"）
- Vitest 跑 system-level eval（"完整 RAG 链路对 30 个标注问题的 Recall@5"）

#### Generative UI

[Vercel AI SDK 的 streamUI](https://ai-sdk.dev/docs/ai-sdk-rsc/streaming-react-components)：LLM 决定渲染什么 React 组件 + 传什么 props。

例：用户 @bot "帮我列个 todo"，bot 输出：

```json
{ "type": "todo_card", "props": { "items": [...] } }
```

前端就渲染成可勾选的 todo 卡片，而非纯文本。

> Phase 4 飞书的卡片消息也是同一个心智模型。这里先在 Web 端练手。

### 项目实战 checklist

- `packages/prompts/`：每个 prompt 一个 `.md` 文件，附带 metadata header（版本、作者、最后修改）
- System prompt 设计：定义 bot 人格、能力边界、安全约束、tool 使用指南
- 加 CoT：复杂查询前先让 bot 写 "我打算分几步：1... 2... 3..."
- 加 self-critique：bot 回答后再用一次 LLM 调用 grade（5 分制），低于 3 分重答
- 装 Promptfoo + 写 20-30 个 prompt-level test cases
- Vitest eval suite：30 个 RAG 问题 + 期望关键词，跑批算通过率
- Generative UI 实战：bot 回复支持 `card`、`todo`、`comparison_table` 三种特殊渲染
- 简版 token dashboard：每天/每模型/每用户花费图表
- 跑一次完整 baseline eval，记录数字到 Notion（"Phase 2 验收 baseline: prompt eval 18/30, RAG Recall@5 22/30"）

### 推荐资料


| 资料                                                                                                                          | 重要性                 |
| --------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| [Anthropic - Prompt Engineering Overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) | ⭐⭐⭐⭐⭐               |
| [OpenAI - Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)                             | ⭐⭐⭐⭐                |
| [Promptfoo Docs](https://www.promptfoo.dev/docs/intro/)                                                                     | ⭐⭐⭐⭐                |
| [Hamel Husain - Eval blog 系列](https://hamel.dev/blog/posts/evals/)                                                          | ⭐⭐⭐⭐⭐ 业界最实用 eval 经验 |
| [Vercel AI SDK - Generative UI](https://ai-sdk.dev/docs/ai-sdk-rsc/streaming-react-components)                              | ⭐⭐⭐                 |


### 博客草稿主题

- 《Eval 是 prompt 工程的 IDE：没有 eval 就是在黑盒调参》
- 《把 prompt 当代码管：版本、测试、code review》

---

## Phase 2 强制验收（5 项必须全绿才能进 Phase 3）

- **功能 1**：@bot 触发流式回复，打字机体验流畅，多客户端同步显示
- **功能 2**：bot 能回答 "上周/昨天我们讨论了什么" 并附带消息引用
- **功能 3**：至少 3 个 tool 接入，前端 tool calling 过程可视
- **质量**：Eval suite baseline 数字记录在 Notion，且数字 > 50%（不要求高，要求**有数字**）
- **认知**：能用一段话讲清楚以下三件事
  1. 为什么 IM 流式不能直接用 SSE
  2. Hybrid search 和单纯语义检索的差别
  3. Eval 在 LLM 工程里为什么必须有
- **沉淀**：完成 3-4 篇博客草稿（Notion）+ Phase 2 月度复盘

## 容易踩的坑

1. **Embedding 维度选错**——pgvector 列建好后，换 embedding 模型要重建表，痛苦。**确定一个就别换**
2. **流式 chunk 分包乱**——WebSocket 不保证 chunk 顺序到达？其实保证，但 Redis Pub/Sub 要小心。每个 chunk 带 `seq` 字段
3. **Embedding 实时入库压力**——消息洪峰时 embedding API 限流，整个系统卡死。**必须用 BullMQ 异步**
4. **Prompt 越长越好的错觉**——超过 8K tokens 后 LLM 注意力急剧下降，召回 5 条 chunks 上限就够
5. **DeepSeek 的"reasoning content"**——`deepseek-reasoner` 返回里有 `reasoning_content` 字段，前端要单独处理（折叠展示）
6. **没建立 eval 就开始调 prompt**——你以为越调越好，其实某个 case 变好了另外两个 case 变差了
7. **直接用真实 LLM 跑 eval 巨贵**——可以用便宜小模型跑 80%，用大模型抽样跑 20%
8. **忘记 token 用量监控**——某天发现一个月花了几百块才发现某处死循环

## 完成后

写一篇 Phase 2 复盘博客（Notion），开始细化 Phase 3 的执行细节（如果还需要细化）。

进入 [Phase 3：Agent 系统进阶](./phase-3-agent.md)。