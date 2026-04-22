# Phase 4：产品化 + 上线

> 时长：4-5 周（约 125 小时）
> 目标：把 mini-im v3 包装成一个真实可用的飞书 AI 群助手，上线、推广、沉淀

---

## 这个阶段的定位

Phase 1-3 你做的是**学习项目**——本地 docker 跑跑、自己玩玩。Phase 4 是把它**变成产品**：

- 别人能装、能用、能给反馈
- 有落地页、有文档
- 真的部署在生产
- 你能拿这个项目去面试、写简历、对外讲

**心态切换是这阶段最大的挑战**：从"我学到了什么"切换到"用户能用什么"。

> **核心心法**：截止时间是产品的灵魂。给自己设一个硬截止（如"第 5 周周末必须发布"），剩下都做减法。

## 产物（最终交付）

- ✅ 飞书自建应用，他人扫码可安装
- ✅ Bot 在飞书群里被 @ 能完成 mini-im v3 的全部能力
- ✅ 落地页 + 文档站
- ✅ 5-8 篇深度技术博客（Notion）
- ✅ 1 个 demo 视频
- ✅ 至少 3 个外部用户用过 + 反馈
- ✅ 一份 6 个月完整复盘

---

## Week 1-2：飞书集成（约 50h）

### 学习目标

- 能完整跑通飞书自建应用从创建 → 配置 → 接收事件 → 回复消息的全链路
- 理解飞书消息卡片 schema，能设计 Agent 进度展示卡片
- 把 mini-im v3 的 IM core 抽象成 platform-agnostic，新增飞书 adapter

### 知识点

#### 飞书自建应用的几种形态

| 形态 | 适用 | 选择 |
|------|------|------|
| **企业自建应用** | 单一企业内部使用 | mini-im 选这个 |
| **商店应用** | 上架飞书应用市场 | 需审核，门槛高 |
| **ISV 应用** | 服务商，可被多企业安装 | 商业化阶段才考虑 |

#### 事件接收两种模式

| 模式 | 优势 | 劣势 |
|------|------|------|
| **Webhook (HTTP 回调)** | 部署简单，serverless 友好 | 需公网可达、要处理签名验证 |
| **长连接** | 不用公网，开发体验好 | 需要长连接客户端 |

mini-im 选 **长连接**（用 [`@larksuiteoapi/node-sdk`](https://github.com/larksuite/node-sdk) 的 `Client.eventDispatcher`），原因：开发期不用 ngrok 之类的隧道工具，体验更顺。

#### 飞书消息卡片（重磅）

飞书的卡片消息是它最大的产品优势之一，[文档](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/feishu-cards/card-overview)，可以做：
- 多列布局
- 按钮、表单输入
- 折叠展开
- 实时更新（同一卡片可以"流式"修改内容）

**Agent 场景的最佳实践**：每次 tool calling、每个长任务进度，都用一张可更新的卡片表达。看起来像 Cursor 在 IDE 里展示 tool 调用的样子，但是在 IM 里。

#### Adapter 模式

```
[飞书事件] → [Feishu Adapter] → [mini-im core (platform-agnostic)] → [Agent 输出] → [Feishu Card Renderer]
```

mini-im core 不应该知道"飞书"这个词。所有飞书特异性都在 `apps/feishu-bot` 里。这样将来加 Slack adapter / Discord adapter / 自家 Web UI 都不动 core。

### 项目实战 checklist

- [ ] 飞书开发者后台配好自建应用（Phase 0 应该已经认证完了）
- [ ] 应用权限申请：`im:message`（收发消息）、`im:chat`（群信息）、`im:chat.access_event`（事件接收）等
- [ ] `apps/feishu-bot/`：新 app
  - 用长连接 SDK 接事件
  - 收到 `im.message.receive_v1` 事件 → 抽取 group_id / sender_id / content / mentions
  - 适配为 mini-im core 的 Message 格式 → 调 core 处理
  - core 返回 → 转成飞书卡片 → 调 SDK 发送/更新
- [ ] **重构 mini-im core**：抽离出 `packages/im-core`，提供 platform-agnostic API
  - `core.handleMessage(message)` 返回 `AsyncIterable<AgentEvent>`
  - AgentEvent 包括：`text_chunk` / `tool_call_start` / `tool_call_end` / `final_result` / `error`
- [ ] 设计 3 种核心飞书卡片：
  - **Tool calling 进度卡片**（动态更新）
  - **最终结果卡片**（含引用源、操作按钮）
  - **错误/确认卡片**（用于 human-in-the-loop）
- [ ] 接入飞书文档作为 MCP tool（写一个 `mcp-feishu-doc` server）
- [ ] 接入飞书多维表格作为 MCP tool（可选，加分项）
- [ ] @bot 在飞书群里跑通 Phase 3 的 3 种复杂任务

### 推荐资料

| 资料 | 重要性 |
|------|--------|
| [飞书开发文档总览](https://open.feishu.cn/document/home/index) | ⭐⭐⭐⭐⭐ |
| [飞书 Node SDK GitHub](https://github.com/larksuite/node-sdk) | ⭐⭐⭐⭐⭐ |
| [飞书消息卡片设计指南](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/feishu-cards/card-overview) | ⭐⭐⭐⭐⭐ |
| [飞书卡片在线搭建工具](https://open.feishu.cn/cardkit) | ⭐⭐⭐⭐ 极强 |
| [飞书事件订阅文档](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/events/receive) | ⭐⭐⭐⭐ |
| [飞书 OpenAPI 调试台](https://open.feishu.cn/api-explorer) | ⭐⭐⭐ |

### 博客草稿主题

- 《飞书机器人开发实战：从 0 到 @bot 真的回复》
- 《用飞书卡片表达 Agent 进度：比纯文本好 10 倍的体验》

---

## Week 3：产品化（约 25h）

### 学习目标

- 能从"工程师视角"切换到"用户视角"——别人凭什么用你的东西
- 能搭一个看着不丢人的落地页 + 文档站
- 设计完整的"用户首次使用"流程

### 知识点

#### 落地页该有什么

不要造轮子，抄成熟模板。一个 AI 产品落地页的标配：
- **Hero**：一句话讲清你是什么 + 一张 demo 图/gif
- **Features**：3-6 个核心能力，配 icon
- **How it works**：3-5 步流程
- **Demo / Showcase**：截图或视频
- **Pricing**（可选）：免费 / 自部署
- **CTA**：怎么开始用、怎么贡献、链接到 GitHub
- **Footer**：作者、协议、社交链接

#### 文档站工具对比

| 工具 | 优势 | 劣势 |
|------|------|------|
| [Astro Starlight](https://starlight.astro.build/) | 极快、TS、可定制、免费 | 需要自部署 |
| [Mintlify](https://mintlify.com/) | UI 最美、open source 项目免费 | SaaS、自定义略少 |
| [Nextra](https://nextra.site/) | Next.js 用户上手快 | 重 |
| [VitePress](https://vitepress.dev/) | Vue 系生态 | TS 支持一般 |

mini-im 推荐 **Astro Starlight**：免费、自托管、设计好、性能极好。

#### "首次使用"流程设计

用户从落地页 → 真正用上 bot 之间的最小步骤：
1. 点 "Get Started"
2. 看到飞书安装链接 + 一个简短视频
3. 安装到自己的飞书工作台
4. 在群里 @ 这个 bot 一句话
5. bot 回复 "Hi, 我是 xxx, 试试 @我 + '帮我总结这个群最近的讨论'"

每多一步，流失率翻倍。

### 项目实战 checklist

- [ ] `apps/landing/`：用 Astro + Tailwind + 一个免费模板（如 [Astrowind](https://astrowind.vercel.app/)）
  - Hero 一句话：例如 "你的飞书群多了一个会思考的伙伴"
  - 3 个核心能力 + 截图
  - "How to install" 三步走 + 视频
  - GitHub 链接 + 开源标识
- [ ] `apps/docs/`：Astro Starlight，目录至少：
  - Quickstart
  - Installation（飞书侧 + 自部署侧）
  - Configuration（接入哪些 MCP tools）
  - Architecture（你 mini-im 的整体设计，简化版）
  - FAQ
- [ ] 设计 LOGO（用 [Looka](https://looka.com/) 或 ChatGPT 出图）
- [ ] 准备 OG image（社交分享时的预览图）
- [ ] 改名：Phase 4 时给最终产品取一个真正的名字（不再叫 mini-im）
  - 候选：FeishuMate、LarkPilot、群智、飞知、AskFeishu...
- [ ] mini-im 仓库 README 翻新：从"学习项目"升级为"产品 + 学习历程"双叙事
- [ ] 录一个 60 秒的 demo gif（用 [Kap](https://getkap.co/) 或 [LICEcap](https://www.cockos.com/licecap/)）

### 推荐资料

| 资料 | 重要性 |
|------|--------|
| [Astro Starlight Docs](https://starlight.astro.build/getting-started/) | ⭐⭐⭐⭐⭐ |
| [Astrowind 模板](https://astrowind.vercel.app/) | ⭐⭐⭐⭐ |
| [Tailwind UI 落地页样例](https://tailwindui.com/templates) | ⭐⭐⭐⭐ |
| [Marc Lou - 怎么做 SaaS 落地页](https://shipfa.st/) | ⭐⭐⭐ 思路参考 |

---

## Week 4：上线 + 运维（约 30h）

### 学习目标

- 能把整个系统部署到生产环境（不再是本地 docker）
- 会基础的生产监控（错误、性能、成本）
- 能从用户反馈里识别"必须修"和"可以拖"的优先级

### 知识点

#### 部署架构（推荐）

```
[飞书云] ←长连接→ [Fly.io: feishu-bot worker]
                           ↓
                  [Fly.io: api server (Hono)]
                           ↓
       ┌───────────────────┼───────────────────┐
       ↓                   ↓                   ↓
[Fly Postgres + pgvector]  [Upstash Redis]   [DeepSeek API]
       ↑
       └─ [Fly: BullMQ worker]
                           
[Vercel: landing] + [Vercel: docs]
```

#### 关键运维点

- **环境变量**：用 Fly Secrets，不要塞进 docker image
- **日志**：Pino → stdout → Fly logs；重要错误另发 Sentry
- **监控**：UptimeRobot 检查 `/health`；Sentry 接所有 exceptions
- **备份**：Fly Postgres 自动每日备份（开起来）
- **成本告警**：每月初看一次账单（Fly + DeepSeek + 各种 SaaS）
- **Secrets 轮换**：API key 每 3-6 个月换一次（建议但不强制）

#### 邀请测试

不要追求"一上线就 100 用户"，目标是**3-5 个深度用户**：
- 你自己的 1-2 个工作群
- 朋友的 1-2 个学习/兴趣群
- 一个开源相关的群（最容易给真实反馈）

### 项目实战 checklist

- [ ] Fly.io 注册 + 安装 [`flyctl`](https://fly.io/docs/flyctl/)
- [ ] `fly launch` 给后端 + bot worker
- [ ] Fly Postgres 创建（带 pgvector）
- [ ] Upstash Redis 或 Fly Redis
- [ ] 所有 secrets 配进 Fly Secrets
- [ ] 写 health check 接口 `/health`，UptimeRobot 5 分钟一次
- [ ] Sentry 集成（前后端都接）
- [ ] Vercel 部署 landing + docs
- [ ] 域名（可选，用 Cloudflare Registry 买便宜的）
- [ ] 自己的工作群里安装 + 用一周
- [ ] 邀请 3-5 个朋友安装试用，用一份 Notion 收集反馈
- [ ] 修第一波 bug + 加第一波小功能（基于真实反馈）
- [ ] 至少跑过一次"用户反馈 → 修复 → 部署 → 通知"完整循环

### 推荐资料

| 资料 | 重要性 |
|------|--------|
| [Fly.io Docs](https://fly.io/docs/) | ⭐⭐⭐⭐⭐ |
| [Fly Postgres](https://fly.io/docs/postgres/) | ⭐⭐⭐⭐ |
| [Sentry Node.js Quickstart](https://docs.sentry.io/platforms/node/) | ⭐⭐⭐⭐ |
| [The 12-Factor App](https://12factor.net/) | ⭐⭐⭐ 跨时代经典 |

---

## Week 5：沉淀输出（约 20h）

> 这周不写代码（或只修紧急 bug），全部用来沉淀。这周做不好，前 5 个月效益打 5 折。

### 任务

#### 1. 整理 5-8 篇深度博客（10h）

把 Notion 里 5 个月攒下的笔记整理成成型博客。**推荐主题清单**（任选 5-8 个写完即可）：

- [ ] 《我从前端到 AI 全栈的 6 个月：时间表、工具栈、踩坑、反思》（必写，作为总结篇）
- [ ] 《从 0 写一个 mini IM：那些非显而易见的设计权衡》
- [ ] 《WebSocket + Redis Pub/Sub：IM 实时消息的最简实现》
- [ ] 《Better Auth vs NextAuth：在 Hono 项目里的实战对比》
- [ ] 《IM 场景的 RAG：为什么不能直接抄文档 RAG 的套路》
- [ ] 《手搓一个 50 行的 Agent：理解了再用框架》
- [ ] 《MCP 协议实战：把飞书变成 LLM 的工具集》
- [ ] 《长任务 Agent：BullMQ + checkpoint + cancel 完整方案》
- [ ] 《Multi-Agent 不是银弹：什么时候用、什么时候别用》
- [ ] 《飞书机器人开发踩坑全记录》
- [ ] 《一份 AI 产品的最小生产部署：Fly.io + Vercel + Sentry》

#### 2. 录 demo 视频（5h）

- 5-10 分钟，screen recording + 简单旁白
- 结构：1 分钟 intro → 3 分钟功能演示 → 2 分钟架构讲解 → 1 分钟开源/联系信息
- 工具：[OBS](https://obsproject.com/) 或 [ScreenStudio](https://screen.studio/)（macOS）
- 上传：YouTube + B 站

#### 3. 发布到合适社区（5h）

- **GitHub**：把 README 改成产品视角（不再是学习历程视角），加 demo gif
- **即刻**：发产品介绍 + demo 视频
- **V2EX**：「分享创造」节点
- **HackerNews**：Show HN（英文 README + 英文 demo 视频）
- **飞书社区**：飞书机器人开发讨论区
- **微信公众号**（如果有）：发那篇"6 个月反思总结"

#### 4. 写最终 6 个月复盘（写完就毕业）

放到 GitHub `docs/retros/2026-10-final-retro.md`。结构建议：

- 时间表 vs 实际：哪些超前、哪些拖延、为什么
- 最有 ROI 的 3 件事
- 最浪费时间的 3 件事
- 6 个月里"如果重来一次会怎样"
- 学到的东西排序：最值得 / 一般 / 不值得
- 接下来 6 个月的方向

---

## Phase 4 强制验收

- [ ] 产品在飞书工作台里可安装 + 真实可用
- [ ] 至少 3 个外部真实用户使用过 + 留下反馈
- [ ] 落地页 + 文档站上线，可公网访问
- [ ] 至少 5 篇博客全部写完（草稿在 Notion 即可，发不发自定）
- [ ] 1 个 demo 视频上传公开平台（YouTube 或 B 站）
- [ ] 6 个月最终复盘写完
- [ ] GitHub README 升级为"产品 + 学习历程"双叙事
- [ ] 至少在 1 个外部社区发布过项目

## 容易踩的坑

1. **完美主义陷阱**——总想再优化一下再发布 → **设硬截止时间**
2. **沉迷新功能**——用户已经在用了，你还在加新功能而不是修 bug → **只修反馈出来的 bug，新功能列 backlog**
3. **博客拖延症**——总想"等再深入一点再写" → **写糙没事、写出来就行**，发布与否再说
4. **demo 视频反复重录**——录 5 分钟视频结果花 8 小时 → **一遍过**，差不多就行
5. **发布前的过度紧张**——"还有 bug 怎么办" → 任何上线产品都有 bug，关键是反馈循环要快
6. **过度社交回报期待**——发 HN/即刻 没人理 → 大概率没人理，这是常态，不要因此沮丧
7. **Fly.io 配置坑**：长连接服务一定要用合适的 region（亚洲建议 `nrt`/`hkg`/`sin`）；带 PG 的 app 用 `auto_stop_machines = false`
8. **飞书审核**：商店上架审核慢，用自建应用避开

## 完成后

恭喜，你完成了 6 个月的转型工程。

最后一件事：**把这个 GitHub repo + 博客 + demo 整理成一份"作品集"**，放到你的简历首页 / 个人站首页 / GitHub profile README。这是你 6 个月最大的资产。

接下来的方向，可以基于"6 个月最终复盘"决定——继续深耕某个方向（如 Agent infra / MCP 生态 / 国产 LLM 应用），还是去找一份 AI 全栈岗位。
