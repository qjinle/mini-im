# 6 个月学习路线图

> 起始日期：2026-04（Phase 0）
> 预计完成：2026-10（Phase 4 上线）
> 总时长：23-26 周（约 6 个月）
> 时间预算：在职 25-30 小时/周

---

## 终态愿景（Phase 4 完成时）

一个**独立维护、上线可用、开源**的 **飞书 AI 群助手**，具备：

- `@bot` 召唤后能完成复杂任务（QA、群消息总结、提醒、跨工具操作）
- 通过 MCP 协议接入多种工具，工具集可由用户自行扩展
- 支持异步长任务 + 实时反馈（"正在处理…" → 几分钟后甩结果）
- 基于群历史消息的 RAG 问答
- 完整产品形态：落地页 + 安装文档 + 配置 UI，他人能装能用
- 1 个 demo 视频

## 4 条设计哲学

1. **项目驱动，不要课程驱动**——每阶段产出 GitHub 上能晾出来的东西
2. **现代栈，不学过气技术**——2026 年学 Express/Webpack 是浪费生命
3. **垂直贯通 > 横向铺开**——一个项目做透，胜过十个 demo 烂尾
4. **AI 当导师，不当代笔**——核心架构必须自己写，否则掌握度归零

> 注：之前有第 5 条「写作即学习」（Notion 周记 + 阶段博客），后来被剔除——发现一旦把"写"列为强制项就会变成维护负担，反而挤占学习时间。重要决策仍然写 ADR（轻量），其他自由发挥。

## 4 阶段总览


| 阶段          | 时长    | 主题           | 核心产出                                           | 详细                             |
| ----------- | ----- | ------------ | ---------------------------------------------- | ------------------------------ |
| **Phase 0** | 3-5 天 | 工具链 + 账号准备   | 学习仓库 + 工具链就绪 + Hello World                     | [→](phases/phase-0-prep.md)    |
| **Phase 1** | 5-6 周 | Mini IM 后端筑基 | `mini-im v1`：本地 docker 可跑的 IM toy              | [→](phases/phase-1-mini-im.md) |
| **Phase 2** | 5-6 周 | AI 能力接入      | `mini-im v2`：@bot 能 RAG 问答 + 流式                | [→](phases/phase-2-ai.md)      |
| **Phase 3** | 7-8 周 | Agent 系统进阶   | `mini-im v3`：手搓 Agent + MCP + 异步 + multi-agent | [→](phases/phase-3-agent.md)   |
| **Phase 4** | 4-5 周 | 产品化 + 上线     | 上线的飞书 AI 群助手 + 5-8 篇博客                         | [→](phases/phase-4-launch.md)  |


> Phase 2/3/4 的详细计划已经写完，但越远的内容越易失效。**进入每个 Phase 前应基于上一阶段实际情况重新校准一遍**。

## 技术栈最终选型

```
前端:   React 19 + Vite + Tailwind v4 + shadcn/ui + Vercel AI SDK
后端:   TypeScript + Hono + Drizzle ORM + Better Auth
存储:   Postgres (业务数据) + pgvector (向量) + Redis (在线状态/队列)
AI:     DeepSeek (主) + Claude/OpenAI (备) + Vercel AI SDK 统一封装
Agent:  Phase 3 前期手搓 → 后期对比引入 Mastra 或 LangGraph
工具协议: MCP (Model Context Protocol) + 自写 MCP servers
异步:   BullMQ (Redis-based job queue)
部署:   docker-compose (本地学习) → Fly.io (长跑服务) + Vercel (落地页)
平台:   飞书开放平台（Phase 4 自建应用）
监控:   Pino (日志) + Sentry (错误) + 简单自研 dashboard
评测:   Promptfoo + 自写 eval harness
```

辅助语言：Python 仅在需要做 embedding 实验、数据分析时按需用，**不强制学**。

## 关键决策记录

- [ADR-0001：选用 Hono 不选 Express](adr/0001-use-hono.md)
- [ADR-0002：选用 Better Auth 不选 NextAuth/Lucia](adr/0002-use-better-auth.md)
- [ADR-0003：Phase 4 选飞书而非 Discord/Slack](adr/0003-feishu-as-target-platform.md)

后续每个重要技术分叉都会写一篇 ADR，长期是最有价值的产出之一。

## 时间表（粗）


| 周次     | 阶段        | 关键里程碑                                  |
| ------ | --------- | -------------------------------------- |
| W1     | Phase 0   | 仓库 + 工具链 + Hello World                |
| W2-3   | Phase 1.1 | TS 后端工程化（Hono + Drizzle + Better Auth） |
| W4-5   | Phase 1.2 | IM 核心机制（WebSocket + 消息模型）              |
| W6-7   | Phase 1.3 | 前端 + 端到端 + 部署 → **mini-im v1**         |
| W8-13  | Phase 2   | AI 能力 → **mini-im v2**                 |
| W14-21 | Phase 3   | Agent 系统 → **mini-im v3**              |
| W22-26 | Phase 4   | 产品化 + 上线                               |


## 学习节奏

唯一硬约束：**每周至少 commit 一次**（哪怕只是改一行 ADR）。

除此以外没有强制节奏——没有周报、没有月度复盘、没有博客打卡。每阶段结束后**可选**写一份简短复盘（< 1 小时）放到 `docs/retros/phase-X.md`，不写也行。

## 输出物清单（6 个月后应得到的东西）

- ✅ 1 个公开 GitHub repo（mini-im），含完整提交历史
- ✅ 1 个上线运行的飞书 AI 助手（他人可安装使用）
- ✅ 至少 5 篇 ADR 架构决策记录
- ✅ 1 个 demo 视频
- ⭕ （可选）阶段复盘 + 总结博客——想写就写，不想写不勉强

## 失败标准（什么算放弃 / 偏航）

- ⚠️ 连续 2 周无 commit
- ⚠️ 阶段验收没过就硬推下一阶段
- ⚠️ 把 80% 时间花在看视频/读文章而不是写代码

出现以上情况，停下来想想怎么校准。