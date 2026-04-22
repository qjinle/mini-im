# mini-im

> 一个前端工程师的 AI 全栈转型工程 —— 用 6 个月，从「会写 React」到「能做出上线的 AI 群助手」。

[Build in Public](#)
[Status](docs/roadmap.md)

## 这是什么

`mini-im` 既是一个**学习项目**，也是一个**最终产品**。它会随着 6 个月的学习计划逐阶段演进：


| 阶段      | 时长    | 形态                | 学到什么                                |
| ------- | ----- | ----------------- | ----------------------------------- |
| Phase 0 | 1 周   | 空仓库 + 学习节奏        | 工具链 + Notion + 学习方法论                |
| Phase 1 | 5-6 周 | 本地可跑的 mini IM toy | TS 后端工程化、WebSocket、IM 数据建模          |
| Phase 2 | 5-6 周 | mini IM + AI bot  | LLM API、流式 UI、RAG、prompt 工程         |
| Phase 3 | 7-8 周 | mini IM + Agent   | Agent loop、MCP、tool use、multi-agent |
| Phase 4 | 4-5 周 | 上线的飞书 AI 助手       | 飞书开放平台、产品化、上线运维                     |


完整计划：[docs/roadmap.md](docs/roadmap.md)

## 当前进展

- **Phase 0：准备期**（进行中）
- Phase 1：Mini IM 后端筑基
- Phase 2：AI 能力接入
- Phase 3：Agent 系统进阶
- Phase 4：产品化 + 上线

每周更新 → [Notion 学习 Workspace](https://www.notion.so/34a4eb5a5e5481f185e2f7eac598193c)

## 技术栈

- **语言**：TypeScript（端到端）
- **后端**：Hono + Drizzle ORM + Better Auth + Postgres + Redis
- **前端**：React 19 + Vite + Tailwind v4 + shadcn/ui + Vercel AI SDK
- **AI**：DeepSeek（主）+ Claude/OpenAI（备）
- **Agent**：手搓 → MCP → Mastra/LangGraph
- **部署**：本地 docker compose → Fly.io + Vercel
- **平台**（Phase 4）：飞书自建应用

详细决策见 [docs/adr/](docs/adr/)。

## 目录结构

```
mini-im/
├── docs/
│   ├── roadmap.md          # 完整 6 月学习计划
│   ├── phases/             # 每阶段详细周计划
│   ├── adr/                # 架构决策记录
│   └── retros/             # 月度复盘归档
├── apps/                   # 应用代码（Phase 1 开始填）
│   ├── server/             # Hono 后端
│   └── web/                # React 前端
├── packages/               # 共享代码（types, utils）
└── docker-compose.yml      # 本地一键起服务
```

## 关于「Build in Public」

这个仓库从第一天就公开。目的不是炫耀进度，而是：

1. **强迫自己写得能给人看**——压力即动力
2. **过程即作品**——commits、ADR、踩坑记录本身就是简历
3. **欢迎指正**——issue / PR 永远开放

## License

MIT