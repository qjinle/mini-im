# Phase 3：Agent 系统进阶

> 时长：7-8 周（约 200 小时）
> 目标：把 Phase 2 那个"听话的 bot"升级成一个真正能 plan、能 act、能 reflect 的 Agent 系统

---

## 这个阶段的定位

Phase 2 的 bot 是"反射弧式 AI"——你 @它，它调一个 LLM，可能用 1-2 个 tool，吐回答。**用户讲完一句话才能动，单步任务**。

Phase 3 要的 Agent 是另一个物种：
- 你说"帮我跟进这个客户三天"，它能自己规划 → 拆解 → 隔几个小时主动执行 → 失败重试 → 总结回报
- 你说"分析这个群本月所有关于 X 的讨论 + 关联 GitHub PR + 输出周报"，它能自己 plan、调多个工具、组装结果
- 它知道什么时候该问你确认（人在回路）

**这是整个 6 个月技术含金量最高的阶段**，也是 2026 年最稀缺的工程能力。

> **核心心法**：先手搓一遍，再用框架。手搓让你看到"框架到底帮你做了什么"。

## 产物：mini-im v3

- bot 能完成至少 3 种复杂任务（多步、跨工具）
- 通过 MCP 接入至少 3 个真实工具（calendar、web search、github）
- 至少 1 个长任务跑通（≥5 分钟，期间用户能查进度、能取消）
- Multi-agent pipeline 跑通（如 planner + researcher + writer + critic）
- Agent 状态可视化（能看到每个 agent 当前在干啥）
- 完整的 Human-in-the-loop 机制（关键操作需用户确认）

---

## Week 1-2：Agent 架构原理 + 手搓（约 50h）

### 学习目标

- 能从代码层讲清楚 Agent loop 是什么、ReAct 是什么、为什么需要 reflection
- 能不依赖任何 framework 写出一个 50-100 行的可用 agent
- 理解 5 种主流 agent pattern 和适用场景

### 必读（这周读，比写代码还重要）

按顺序读完，每篇做 Notion 笔记：

| # | 资料 | 时长 |
|---|------|------|
| 1 | [Anthropic - Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) **再读一次** | 1.5h |
| 2 | [Lilian Weng - LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/) | 2h |
| 3 | [ReAct 论文](https://arxiv.org/abs/2210.03629) (扫读 abstract + intro + 案例图) | 1h |
| 4 | [Cognition - Don't Build Multi-Agents](https://cognition.ai/blog/dont-build-multi-agents) | 1h |
| 5 | [Anthropic - How we built our multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system) | 2h |

### 知识点

#### Agent Loop 本质

```
while not done:
    response = llm(messages, tools=tools)
    if response.tool_calls:
        for call in response.tool_calls:
            result = execute_tool(call)
            messages.append(tool_result(result))
    else:
        return response.content
```

就这么简单。剩下的复杂度都来自于：
- **何时停止**（max_iterations、达成目标判定、用户取消）
- **失败如何处理**（tool 报错、LLM 幻觉、超时）
- **如何节省成本**（重要的 context 缓存、不重要的丢弃）
- **如何 debug**（每步推理都要 trace）

#### 5 种 agent pattern（来自 Anthropic 那篇）

| Pattern | 适用 | mini-im 用例 |
|---------|------|-------------|
| **Prompt chaining** | 任务可线性拆解 | "搜索 → 总结 → 翻译" |
| **Routing** | 输入有不同类型，分发到不同处理 | 不同意图的提问走不同 prompt |
| **Parallelization** | 子任务可并行 | 同时搜索 5 个不同关键词 |
| **Orchestrator-workers** | 主 LLM 拆任务 + 派发给 worker LLM | Phase 3 后期重头戏 |
| **Evaluator-optimizer** | 生成 + 评估 + 改写循环 | 周报写作类任务 |

#### Reflection / Self-critique

每步执行后让 LLM 评估"我是否完成目标？还需做什么？"——成本翻倍但质量大幅提升。

**关键**：reflection 用便宜模型 + 用大模型执行（成本控制）。

#### Termination 策略

防止 agent 死循环或烧钱：
- **硬上限**：max_iterations = 10
- **token 预算**：累计 tokens > 50000 强制停
- **Time budget**：单任务超过 5 分钟停
- **目标判定**：让 LLM 输出 `done: true/false`

### 项目实战 checklist

- [ ] `packages/agent-core`：纯手写，**不用任何 agent framework**
- [ ] `Agent` 类：构造时传入 model、tools、system prompt、max_iterations
- [ ] `run(task)` 方法：内部跑完整 loop，返回最终结果 + 中间步骤数组
- [ ] `Tool` 接口：`{ name, description, parameters: ZodSchema, execute(args) }`
- [ ] 给 Phase 2 的 3 个 tool 套上 Tool 接口
- [ ] 接入 5-7 个新 tool（消息搜索、群成员管理、文件读写、HTTP fetch、时间计算等）
- [ ] Reflection：每步后用 `deepseek-chat` (便宜) 评估，决定是否继续
- [ ] Tracing：把 `[task, step, llm_input, llm_output, tool_calls, tool_results]` 全部入库（用 SQLite 也行）
- [ ] Web 端 trace viewer：选一个 task ID 能看到完整执行树（很简单的树形 UI）
- [ ] 实战任务 1：bot 能完成"搜集本群关于 'X' 的所有讨论 → 总结 → 发到当前群"
- [ ] 实战任务 2：bot 能完成"对比这两个群的活跃度（消息数 / 用户数 / 高频词）→ 给 markdown 报告"

### 博客草稿主题

- 《手搓一个 Agent：50 行代码 + 一些重要的"为什么"》
- 《Reflection 让 Agent 质量翻倍但成本翻倍：怎么权衡》

---

## Week 3-4：MCP 协议 + Tool 集成（约 50h）

### 学习目标

- 能完整讲清楚 MCP 协议的设计（Server / Client / Resource / Tool / Prompt）
- 能用 TypeScript SDK 写出可对外发布的 MCP server
- 能给 mini-im 的 agent 接入 3 个真实外部工具

### 为什么 MCP 现在重要

[Model Context Protocol](https://modelcontextprotocol.io/) 是 Anthropic 2024 年底推出的协议，2025 年成为 LLM 工具集成的事实标准（Cursor、Claude Code、Windsurf、ChatGPT 全部支持）。

**关键意义**：你写一个 MCP server，可以同时给 Cursor、Claude Code、你的 mini-im 用，工具生态可复用。

> 2026 年掌握 MCP 是 Agent 工程师的"基本功"，类似 2015 年掌握 REST API。

### 知识点

#### MCP 三大核心概念

| 概念 | 是什么 | 例子 |
|------|--------|------|
| **Tool** | LLM 可调用的能动作 | "搜索 GitHub issues"、"创建日历事件" |
| **Resource** | LLM 可读取的内容 | "这个文件的内容"、"这个表格的数据" |
| **Prompt** | 预设的可参数化 prompt | "Summarize this PR" |

#### Transport

- **Stdio**：本地进程，最简单，Cursor/Claude Code 都是用这个
- **HTTP + SSE**：跨网络，远程 MCP server 用
- **Streamable HTTP**：2025 新规范，逐步取代 SSE

mini-im 用 stdio 开发，HTTP 部署。

#### MCP TypeScript SDK 基本用法

```ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { z } from 'zod'

const server = new McpServer({ name: 'mini-im-tools', version: '0.1.0' })

server.tool(
  'search_messages',
  'Search messages in a group by semantic query',
  { groupId: z.string(), query: z.string(), topK: z.number().optional() },
  async ({ groupId, query, topK = 5 }) => {
    const results = await semanticSearch(groupId, query, topK)
    return { content: [{ type: 'text', text: JSON.stringify(results) }] }
  }
)
```

#### 工具调用安全

- **权限分级**：read-only tool（搜索）vs write tool（发消息、改日历）
- **Human confirmation**：write 类 tool 必须用户确认
- **Sandbox**：能执行任意代码的 tool 必须放沙箱（Docker、firecracker、WebAssembly）
- **Rate limiting**：防止 agent 死循环烧钱

### 项目实战 checklist

- [ ] 装 [`@modelcontextprotocol/sdk`](https://www.npmjs.com/package/@modelcontextprotocol/sdk)
- [ ] 用 [MCP Inspector](https://modelcontextprotocol.io/legacy/tools/inspector) 调试（**强烈推荐，否则 debug 很痛苦**）
- [ ] **自写 MCP server 1**：`mcp-mini-im-tools`（暴露 mini-im 内部能力——搜消息、群成员、bot 发消息）
- [ ] **自写 MCP server 2**：`mcp-web-search`（接 [Tavily](https://tavily.com/) 或 [Brave Search API](https://brave.com/search/api/) 免费版）
- [ ] **自写 MCP server 3**：`mcp-github`（用 GitHub REST API 查 issue/PR/commit）
- [ ] **接现成 MCP server**：装 [filesystem MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) 或 [time MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/time)
- [ ] mini-im agent 改造：用 MCP client 接入上述 servers，统一工具发现、调用
- [ ] 工具分级：标记每个 tool 为 `read` 或 `write`
- [ ] Human-in-the-loop：write tool 调用前在 IM 里发 confirmation card 给用户，用户点击确认才执行
- [ ] **额外挑战**：把 `mcp-mini-im-tools` 发布到 npm，让别的 LLM 客户端（Cursor、Claude Code）能装来用——你 mini-im 反而成了"被消费的 MCP 服务"

### 推荐资料

| 资料 | 重要性 |
|------|--------|
| [MCP 官方文档](https://modelcontextprotocol.io/) | ⭐⭐⭐⭐⭐ |
| [TS SDK GitHub](https://github.com/modelcontextprotocol/typescript-sdk) | ⭐⭐⭐⭐⭐ |
| [Anthropic - MCP 介绍博客](https://www.anthropic.com/news/model-context-protocol) | ⭐⭐⭐⭐ |
| [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) | ⭐⭐⭐ 学别人怎么写 |

### 博客草稿主题

- 《MCP 是 LLM 时代的 REST API：写一个 MCP server 我学到了什么》
- 《为什么 write 类 tool 必须 human-in-the-loop》

---

## Week 5-6：异步长任务 + Job queue（约 50h）

### 学习目标

- 能设计一个能跑几小时甚至几天的 agent 任务系统
- 理解长任务 agent 的特殊挑战（state 持久化、断点恢复、用户中途交互）
- 能用 BullMQ 写出生产可用的 job 系统

### 为什么这周很关键

90% 的 Agent demo 都是"短任务"——用户问，agent 几秒钟到几分钟内回答。**真正有商业价值的 agent 是长任务**：
- "帮我跟进这个客户三天，每天总结他的反馈"
- "每周一上午 9 点把上周项目进度生成周报发到群里"
- "持续监控这个 GitHub repo，有新 issue 就自动分诊"

长任务带来的工程挑战是质变的，不是量变。

### 知识点

#### Job Queue 模型

```
[Producer (API/agent)] → [Queue (Redis)] → [Worker (BullMQ)] → [Job execution]
                                                  ↓
                                          [Progress / completion → IM 推送]
```

#### BullMQ 核心概念

- **Queue**：任务队列，按 name 分组
- **Worker**：消费 job 的进程
- **Job**：单次任务，含 data、opts、progress
- **Repeatable**：定时任务（cron）
- **Flow**：父子 job 依赖

#### Job 状态机

```
waiting → active → completed
              ↓
            failed → (retry 机会) → active 或 永久 failed
              ↓
            stalled (worker 挂了) → 自动复活
```

#### 长任务 Agent 特殊挑战

| 挑战 | 解决 |
|------|------|
| Worker 重启后任务怎么续 | Job 状态全部入 PG，每步执行后 checkpoint |
| 用户中途要查进度 | Agent 在 IM 群里能被 @ 查询 "进度如何" |
| 用户要取消 | 在群里 @bot "取消任务 X"，标记 job → worker 检查 abort flag |
| 几小时后 LLM API 涨价/降级 | Job 重启时重新加载配置 |
| Context 太长 | 长任务必然 context 爆炸，需要总结+遗忘机制 |

#### Repeatable jobs（cron 风格）

BullMQ 支持原生 cron：
```ts
queue.add('weekly-report', data, { repeat: { pattern: '0 9 * * MON' } })
```

### 项目实战 checklist

- [ ] 装 BullMQ + 配 Redis
- [ ] `apps/server/jobs/`：每个 job 类型一个文件（agent-task、weekly-report、monitor-repo）
- [ ] 数据建模：`agent_jobs` 表（id、type、status、user_id、group_id、payload、checkpoint、result、created_at）
- [ ] Agent 长任务模板：每个 LLM 调用 + tool 调用前都 `await job.updateProgress({ step, ... })`
- [ ] Checkpointing：每 N 步保存状态到 `agent_jobs.checkpoint`
- [ ] Cancellation：worker 内每步检查 `job.data.cancelled` flag
- [ ] IM 集成：bot 接收新 job → 在群里发"任务已创建（ID xxx）"卡片
- [ ] 进度推送：worker `updateProgress` 时通过 Pub/Sub 推到 IM，更新群里的卡片
- [ ] **实战任务 A（一次性长任务）**：用户 @bot "帮我深度分析这个群最近 30 天的讨论主题，输出 markdown 报告"，agent 跑 5-10 分钟，期间持续推进度
- [ ] **实战任务 B（定时任务）**：用户 @bot "每周一上午 9 点把上周群活跃度报告发到这个群"，BullMQ repeatable
- [ ] **实战任务 C（监控任务）**：用户 @bot "盯着 [我的 GitHub repo]，新 issue 就 @我"，agent 每 30min 轮询 GitHub MCP server
- [ ] 简单 Dashboard：列出所有进行中的 agent jobs + 状态 + 控制按钮（取消/暂停）
- [ ] 错误监控：失败的 job 进 dead-letter queue，发通知给开发者（你自己）

### 推荐资料

| 资料 | 重要性 |
|------|--------|
| [BullMQ 官方文档](https://docs.bullmq.io/) | ⭐⭐⭐⭐⭐ |
| [BullMQ - Patterns](https://docs.bullmq.io/patterns/manually-fetching-jobs) | ⭐⭐⭐⭐ |
| [Anthropic Claude Code 怎么做长任务](https://www.anthropic.com/engineering/swe-bench-sonnet) | ⭐⭐⭐ 借鉴思路 |

### 博客草稿主题

- 《长任务 Agent 的 5 个工程难题》
- 《用 BullMQ 给你的 Agent 装上"持久心跳"》

---

## Week 7-8：Multi-agent orchestration + 框架对比（约 50h）

### 学习目标

- 能讲清楚 multi-agent 的几种 pattern 和各自的坑
- 能写出至少一个 multi-agent pipeline，对比 vs 单 agent 的质量提升
- 体验 Mastra / LangGraph 框架，对比手搓

### 重要警告

> 在写之前**必读** [Cognition - Don't Build Multi-Agents](https://cognition.ai/blog/dont-build-multi-agents)。
> 大多数"multi-agent"系统不如一个好 single-agent。Multi-agent 适用场景比想象的窄。

适合 multi-agent 的标志：
- 子任务高度独立（可并行）
- 子任务需要不同的 context（避免 token 浪费）
- 有清晰的 critic/judge 角色
- 单 agent 跑超过 30 步效果就崩

不适合的标志：
- 任务可顺序完成（用 prompt chaining 即可）
- 子 agent 之间需要频繁同步（开销大于收益）

### 知识点

#### 主流 orchestration patterns

```
1. Hierarchical (Orchestrator-Workers)
       Planner LLM
      /     |      \
  Worker1 Worker2 Worker3
            ↓
        Aggregator LLM

2. Sequential Pipeline
   Researcher → Outliner → Writer → Critic → Editor

3. Parallel + Aggregator
   [Agent A] ─┐
   [Agent B] ─┼─→ Aggregator
   [Agent C] ─┘

4. Debate / Adversarial
   Agent A ↔ Agent B（互相挑战）→ Judge
```

#### 主流 TS Agent 框架（2026 现状）

| 框架 | 立场 | 上手 | 适合 |
|------|------|------|------|
| **Mastra** | TS-first、轻量、模块化 | 易 | mini-im 主选 |
| **LangGraph (TS)** | LangChain 出品，graph-based | 中 | 复杂 stateful workflow |
| **Vercel AI SDK** | 一直在加 agent 能力 | 易 | 简单 agent |
| **Pydantic AI** | Python only | - | 不考虑 |
| **Inngest Agent Kit** | 整合 Inngest 队列 | 中 | 已用 Inngest 的人 |

mini-im 选 Mastra 重写一遍 + 部分场景用手搓比较。

### 项目实战 checklist

- [ ] 完成 Multi-agent 周报系统（用手搓版）：
  - **Planner agent**：拆解"周报"为子任务清单
  - **Researcher agent**：并行调用 mini-im RAG + GitHub MCP + Calendar MCP，拉取一周内容
  - **Writer agent**：用搜集的素材写一份草稿
  - **Critic agent**：对草稿评分 + 给改进意见
  - **Reviser agent**：根据 critic 意见改进
  - 输出最终 markdown 周报到 IM
- [ ] 用 Mastra 重构上面的 pipeline
- [ ] 对比报告（写到 Notion）：代码量、可读性、debug 体验、性能、成本
- [ ] 各 agent 状态可视化：一个简单 web 页面，能看到每个 agent 当前在哪一步、用了多少 token
- [ ] 至少一个跑通的"Debate pattern"案例：让两个 agent 持有不同立场对某个群讨论的话题做总结，由 judge agent 整合
- [ ] 探索可选：[OpenAI Agents SDK](https://openai.github.io/openai-agents-js/) 试用并对比

### 推荐资料

| 资料 | 重要性 |
|------|--------|
| [Cognition - Don't Build Multi-Agents](https://cognition.ai/blog/dont-build-multi-agents) | ⭐⭐⭐⭐⭐ 必读 |
| [Anthropic - Multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system) | ⭐⭐⭐⭐⭐ 必读 |
| [Mastra Docs](https://mastra.ai/docs) | ⭐⭐⭐⭐ |
| [LangGraph (JS) Docs](https://langchain-ai.github.io/langgraphjs/) | ⭐⭐⭐ 选学 |
| [Lilian Weng - Agent post 复读](https://lilianweng.github.io/posts/2023-06-23-agent/) | ⭐⭐⭐ |

### 博客草稿主题

- 《手搓 vs Mastra：构建 Multi-Agent 系统的几种姿势》
- 《Multi-Agent 不是银弹：什么时候该用、什么时候别用》

---

## Phase 3 强制验收（6 项必须全绿才能进 Phase 4）

- [ ] **功能 1**：mini-im bot 能完成至少 3 种**多步**复杂任务（每个任务至少调用 5+ 次 LLM、3+ 个 tool）
- [ ] **功能 2**：通过 MCP 接入至少 3 个真实工具（不是 mock）
- [ ] **功能 3**：至少 1 个长任务（>5 分钟）跑通，用户能查进度、能取消
- [ ] **功能 4**：至少 1 个 Multi-agent pipeline 跑通（能讲清楚选 multi-agent 的理由）
- [ ] **功能 5**：Human-in-the-loop 完整链路（write tool 调用前必须用户确认）
- [ ] **认知**：能用一段话讲清楚以下 4 件事
  1. Agent loop 的本质（5 行代码能写出来）
  2. MCP 解决了什么问题
  3. 长任务 Agent 比短任务难在哪
  4. Multi-agent 适合 / 不适合什么场景
- [ ] **沉淀**：完成 4-5 篇博客草稿（Notion）+ Phase 3 月度复盘 ×2

## 容易踩的坑

1. **Agent 死循环**——必须有 max_iterations / token budget / time budget 三重限制
2. **Tool hallucination**——LLM 编造不存在的 tool 名或参数 → 严格 Zod schema validation + 返回 "tool not found" 让 LLM 重试
3. **MCP server 调试痛苦**——一定要用 [MCP Inspector](https://modelcontextprotocol.io/legacy/tools/inspector)，否则就是日志驱动开发，效率极低
4. **长任务 state 丢失**——worker 重启 = 任务白跑。**必须**有 checkpoint
5. **框架"魔法"看不懂**——Mastra/LangGraph 都有不少抽象，没手搓过直接用框架，遇到问题就懵。**手搓在前**
6. **Multi-agent 滥用**——什么任务都 multi-agent → 成本翻倍 + 效果不如单 agent。先问"为什么不能 single agent？"
7. **缺少 trace**——agent 出问题时找不到原因。每步都要可追溯（写日志 + 入库）
8. **成本失控**——agent 跑一晚上花几百块 → 必须有 token 预算 + 实时成本监控
9. **过度迷信 reasoning model**——deepseek-reasoner / o1 类模型不是万能，简单任务用 chat model 更快更便宜

## 完成后

写两篇深度博客（Phase 3 比 1/2 学到的东西多得多，值得多写），然后开始 Phase 4。

进入 [Phase 4：产品化 + 上线](./phase-4-launch.md)。
