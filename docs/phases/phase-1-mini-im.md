# Phase 1：Mini IM 后端筑基

> 时长：5-6 周（约 150 小时）
> 目标：从 0 做出一个本地 docker 能跑的 mini IM，建立完整后端工程能力

---

## 为什么这个阶段最重

这是整个 6 个月最重的阶段——补齐你的后端短板。Phase 2/3/4 所有 AI 工作都会立在这个地基上。地基没打好，后面的 AI agent 就是空中楼阁。

**评估你"够不够好"的标准**：阶段结束时，能独立讲清楚一个完整 Web 系统从浏览器到数据库的每一层在做什么。

## 产物：mini-im v1

一个本地 docker compose 一键起的简易 IM：

- 多用户注册登录
- 创建群聊、加入群聊
- 实时消息（WebSocket）、消息历史、未读数、已读回执
- 在线状态、断线重连、消息不丢不乱序
- 一个简陋但能用的 React 前端
- 部署到 Fly.io，他人可访问

> **特意保留的扩展点**：User 表预留 `kind: 'human' | 'bot'` 字段，为 Phase 2 的 `@bot` 铺路。

---

## Week 1-2：TypeScript 后端工程化（约 50h）

### 学习目标

- 能独立设计一个 TS 后端项目结构（不靠脚手架）
- 能写出类型安全、有错误处理、有测试覆盖的 API
- 能在 docker compose 里把后端服务、数据库、Redis 编排起来

### 知识点

#### TS 工程化（不是语法层面）

- `tsconfig.json` 选型：`strict`、`moduleResolution: bundler`、`target: ES2022`
- ESM 优先（`"type": "module"`）
- Zod 做运行时校验 + 类型推导（一份 schema 既校验又出类型）
- 类型安全的环境变量（`@t3-oss/env-core` 或自己用 Zod 包一层）

#### Hono 全套

- 路由组织：用 `app.route('/users', userRouter)` 拆分
- Middleware 链：logger、cors、auth、error handler
- Context (`c`)：怎么挂业务上下文（如 `c.set('user', user)`）
- 内置 validator：用 `@hono/zod-validator` 做请求校验
- 错误处理：自定义 `HTTPException` + 全局 `onError`

#### Drizzle ORM

- Schema 设计：`pgTable` + `relations`
- Migrations：`drizzle-kit generate` + `migrate`
- 关系查询：`with` 用法、N+1 避免
- 事务：`db.transaction(async (tx) => ...)`
- Prepared statements 性能优化（先了解，不强求实战）

#### 鉴权（Better Auth）

- 邮箱+密码注册登录
- Session 管理（数据库 session 而非 JWT，避免 revoke 困难）
- Cookie 配置（HttpOnly / Secure / SameSite）
- 与 Drizzle 集成（schema 共生成）
- 客户端 SDK 在前端的用法

#### 工程基础设施

- Pino 日志：structured logging、log level、redaction（脱敏密码）
- Vitest：单元 + 集成测试
- supertest 风格的 HTTP 测试（Hono 直接 `app.request()` 即可，无需 supertest）
- GitHub Actions：lint + typecheck + test 三件套

### 项目实战 checklist

- `pnpm-workspace.yaml` 设好，`apps/server` 创建
- `tsconfig.json` 严格模式 + `moduleResolution: bundler`
- `docker-compose.yml`：app（dev mode）+ postgres + redis
- Drizzle schema：`users` 表（含 `kind: 'human' | 'bot'` 字段，**关键扩展点**）
- Better Auth 接入：注册 / 登录 / 登出 / `/me` 接口
- Pino 日志输出到 stdout（生产）+ pretty（开发）
- 错误处理统一：`HTTPException` + 全局 `onError`
- Vitest 配置 + 至少 5 个测试用例（覆盖鉴权关键路径）
- GitHub Actions：push 触发 lint + typecheck + test

### 推荐资料


| 资料                                                                        | 重要性          |
| ------------------------------------------------------------------------- | ------------ |
| [Hono 官方文档](https://hono.dev/docs/)                                       | ⭐⭐⭐⭐⭐ 通读一遍   |
| [Drizzle 官方教程](https://orm.drizzle.team/docs/get-started-postgresql)      | ⭐⭐⭐⭐⭐        |
| [Better Auth 官方 docs](https://www.better-auth.com/docs/introduction)      | ⭐⭐⭐⭐         |
| [Total TypeScript - Pro Essentials](https://www.totaltypescript.com/)     | ⭐⭐⭐ 选学，TS 进阶 |
| [Vercel AI SDK examples](https://github.com/vercel/ai/tree/main/examples) | ⭐⭐⭐ 看代码组织风格  |


### 博客草稿主题

写到 Notion 学习笔记，不发布也行：

- 《为什么我从 Express 切换到 Hono》
- 《Better Auth vs NextAuth：一次实战对比》

---

## Week 3-4：IM 核心机制（约 50h）

### 学习目标

- 理解 WebSocket 协议和 HTTP 长轮询的区别、各自适用场景
- 能设计一个支持多人群聊、消息有序、不丢的简化 IM 协议
- 能用 Redis Pub/Sub 实现"跨实例广播"（即使本地只跑 1 实例也用上，养成习惯）

### 知识点

#### WebSocket 协议

- 握手过程：HTTP Upgrade
- Frame 类型：text / binary / ping / pong / close
- 心跳保活：客户端 30s ping / 服务端超时关闭
- Close code 含义（4000-4999 自定义）
- Hono WebSocket 集成：`@hono/node-ws` 或 Bun 原生

#### IM 数据建模

```typescript
users         (id, kind: 'human'|'bot', name, ...)
groups        (id, name, type: 'direct'|'group', ...)
memberships   (group_id, user_id, role, joined_at)
messages      (id: snowflake, group_id, sender_id, type, content, created_at)
mentions      (message_id, mentioned_user_id)
read_states   (group_id, user_id, last_read_message_id)
```

#### 消息协议设计

```typescript
type Message = {
  id: string           // snowflake，全局有序
  type: 'text' | 'system' | 'mention' | 'reply' | 'card'  // card 为 Phase 4 飞书铺路
  groupId: string
  senderId: string
  content: any         // 不同 type 不同 schema
  replyTo?: string
  mentions?: string[]
  createdAt: number
  version: 1           // 协议版本号，未来升级用
}
```

#### Redis 用法

- Pub/Sub：跨 WS 实例广播消息
- SET + TTL：在线状态（user:{id}:online，TTL 60s，心跳续期）
- Hash：缓存群成员列表

#### 消息有序 & 不丢

- 用 Snowflake ID 而不是数据库自增（分布式友好 + 时间有序）
- At-least-once delivery + 客户端按 message id 去重
- 客户端发消息带 `clientMsgId`（UUID），服务端回 ACK 时带回，前端去重

#### 已读回执 / 未读数

- 简化方案：每个用户维护"在每个群最后读到哪条消息"（`last_read_message_id`）
- 未读数 = 比 last_read_message_id 大的消息数
- 不做"每条消息显示谁读了"（那是企业 IM 的复杂度）

### 项目实战 checklist

- WebSocket 端点 `/ws`：连接时 cookie/token 鉴权
- 心跳机制：客户端 30s ping，服务端 60s 超时关闭
- REST API：发消息、拉历史（分页 cursor-based）、创建群、加入群、未读数
- Redis Pub/Sub：消息发出 → 写库 → 发到 channel → 所有相关 WS 推送
- 在线状态：心跳更新 Redis SET，断开清理
- Snowflake ID 生成器（自己实现一遍，理解原理）
- 集成测试：模拟 2 个 WS client，A 发消息 B 收到
- 文档：写一份 `docs/protocols/message-v1.md` 描述协议

### 推荐资料


| 资料                                                                           | 重要性                  |
| ---------------------------------------------------------------------------- | -------------------- |
| [Discord Engineering Blog](https://discord.com/category/engineering)（架构演进系列） | ⭐⭐⭐⭐                 |
| [Slack Engineering - Real-time messaging](https://slack.engineering/)        | ⭐⭐⭐⭐                 |
| [WebSocket 协议 RFC 6455](https://www.rfc-editor.org/rfc/rfc6455)（精读 5.x 节）    | ⭐⭐⭐                  |
| ⚠️ **不要看微信/QQ 的设计案例**                                                        | 几亿 DAU 的复杂度，对学习只有副作用 |


### 博客草稿主题

- 《我用 WebSocket 实现一个 IM 学到的事》
- 《Snowflake ID：为什么 IM 不该用数据库自增 ID》

---

## Week 5-6：前端 + 端到端 + 部署（约 50h）

### 学习目标

- 能写一个有"实时感"的 React 前端（Optimistic UI、流畅状态切换）
- 能把整个系统部署到公网，让别人能访问
- 能讲清楚整个数据从浏览器到 PG 的链路

> 如果你已经熟悉 React 19 / Vite / shadcn，可以压缩到 3-4 天。

### 知识点

#### React 19 新特性

- `useOptimistic`：发消息时立即显示"发送中..."，失败回滚（IM 必备）
- Actions / `useActionState`：表单处理新范式
- Server Components（**先了解，本项目不用**，因为我们走 SPA + REST）

#### 前端工程

- Vite 5 配置：环境变量、代理、构建
- Tailwind v4 + shadcn/ui：现代 UI 组件库套路
- Zustand：轻量状态管理（消息列表、当前会话、连接状态）

#### WebSocket Client 封装

需要一个能用的 WS client 类，处理：

- 连接 / 重连（指数退避）
- 鉴权（cookie 自动带，或显式带 token）
- 消息缓冲（断线期间累积待发消息）
- 状态机：disconnected → connecting → connected → reconnecting

#### 前后端类型共享

- 后端：`packages/types` 导出所有 message/event 类型
- 前端：直接 `import type { Message } from '@miniim/types'`
- 不用手写 API schema、不用 codegen

#### 部署

- 前端：Vercel（拖一下就好）
- 后端：Fly.io（需要长连接服务，serverless 不行）
- 数据库：Fly Postgres 或 Neon
- Redis：Fly Redis 或 Upstash
- 域名：可以暂不买，用 fly.dev 子域

### 项目实战 checklist

- `apps/web` 创建，Vite + React 19 + Tailwind v4 + shadcn
- 路由：登录 / 注册 / 群列表 / 聊天窗口
- 聊天窗口：消息列表（虚拟滚动可选）、输入框、Optimistic UI
- WS client 封装：自动重连、状态指示、未读补偿
- 在线状态徽标：群成员侧边栏显示在线/离线
- **3 浏览器 e2e 测试**：3 个 chrome/firefox 窗口登录不同账号，互发 50 条不丢不乱序
- 部署：Fly.io 后端 + Vercel 前端，可公网访问
- UptimeRobot 监控：5 分钟一次健康检查

### 推荐资料


| 资料                                                                  | 重要性      |
| ------------------------------------------------------------------- | -------- |
| [React 19 官方 changelog](https://react.dev/blog/2024/12/05/react-19) | ⭐⭐⭐⭐     |
| [shadcn/ui 文档](https://ui.shadcn.com/)                              | ⭐⭐⭐⭐ 直接抄 |
| [Fly.io WebSocket 部署文档](https://fly.io/docs/networking/)            | ⭐⭐⭐      |
| [Vite 配置文档](https://vite.dev/)                                      | ⭐⭐⭐      |


---

## Phase 1 强制验收（6 项必须全绿才能进 Phase 2）

- **功能 1**：3 个浏览器登录同一群，1 分钟内互发 50 条消息，零丢失零乱序
- **功能 2**：断网 30 秒后重连，未读消息能补回
- **质量**：CI 全绿，关键路径测试覆盖
- **运维**：部署的服务连续稳定跑 24 小时（UptimeRobot 验证）
- **认知**：能用一段话向他人讲清楚以下三件事
  1. WebSocket 鉴权怎么做的（cookie / token / 握手时校验）
  2. 消息有序性怎么保证的（Snowflake + 客户端按 id 去重）
  3. Pub/Sub 解决了什么问题（为多实例消息广播）
- **沉淀**：完成 2-3 篇博客草稿（Notion）+ Phase 1 月度复盘

## 容易踩的坑

1. **过早抽象**——前两周不要建 `packages/shared`，等 Week 5 真的需要前后端共享类型时再建
2. **沉迷"完美架构"**——这是个学习项目，能跑能验证就行，不要纠结"是否符合 DDD/hexagonal"
3. **直接抄 Discord 架构**——你不需要 sharded gateway / message broker / Cassandra，那是几亿 DAU 的事
4. **测试洁癖**——核心路径有测试就够，不强求 100% 覆盖率
5. **WebSocket 调试痛苦**——chrome devtools Network → WS 标签页可以看 frame，[Postman 也支持 WS](https://learning.postman.com/docs/sending-requests/websocket/websocket/)
6. **本地 IPv6/IPv4 混乱**——docker 内 PG 连接用 `host.docker.internal` 或 docker network；本地直连用 `127.0.0.1` 不要 `localhost`
7. **不写消息协议文档**——3 周后自己都忘了，必须写 `docs/protocols/message-v1.md`

## 完成后

写一篇 Phase 1 复盘博客（Notion），然后开始细化 Phase 2 的详细周计划。

进入 Phase 2：AI 能力接入（待写）。