# ADR-0001：选用 Hono 作为后端框架

- 状态：✅ Accepted
- 日期：2026-04-21
- 决策人：jinle

## 背景

mini-im 需要一个 TypeScript 后端框架，承担 REST API + WebSocket + 后续 AI 能力的对外端点。候选：Express、Fastify、Hono、Elysia、NestJS。

## 决策

**选 Hono**。

## 理由


| 维度                       | Express    | Fastify   | **Hono** | Elysia  | NestJS    |
| ------------------------ | ---------- | --------- | -------- | ------- | --------- |
| TS 一等公民                  | ❌ 类型差      | 中         | ✅ 原生 TS  | ✅ 原生 TS | ✅ 但重      |
| 性能                       | 慢          | 快         | 极快       | 极快      | 中         |
| 跨运行时（Node/Bun/Deno/Edge） | Node only  | Node only | ✅ 全部     | Bun 主   | Node only |
| WebSocket                | 第三方        | 插件        | ✅ 内置适配   | ✅ 内置    | 装饰器       |
| 中间件生态                    | 海量但旧       | 不错        | 够用且现代    | 新       | 大但 OO 重   |
| 学习曲线                     | 低（但 API 老） | 中         | 低        | 低       | 高         |
| 2026 年活跃度                | 维护态        | 活跃        | 🔥 爆发    | 活跃      | 活跃        |


**关键决定因素**：

1. **TypeScript 体验**：Hono 是 TS-first 设计，类型推导极好（Path params、validator、env binding 全自动推），Express 类型靠 `@types/express` 打补丁
2. **跨运行时**：Hono 一份代码可在 Node、Bun、Cloudflare Workers、Vercel Edge 上跑，未来如果想搬到 Edge 部署成本极低
3. **Better Auth 一等支持**：另一个核心依赖 Better Auth 的 Hono 集成是官方一等公民
4. **学习价值**：作为前端转后端的人，Hono 的 API 风格（fluent、中间件链、Context 模式）借鉴了现代前端思路，比 Express 的"魔法 req/res 对象"更易理解

## 不选其他的理由

- **Express**：API 设计停留在 2010 年代，类型系统只是"可用"级别，对学习现代后端帮助小
- **Fastify**：很好，但社区惯性偏 Node、Schema-first 略繁，且没有 Hono 的跨运行时优势
- **Elysia**：Bun-first，作为学习项目过早绑定 Bun 风险高（生态、招聘）
- **NestJS**：过重，装饰器 + DI + 模块系统对学习者认知负担大；适合大团队，不适合个人学习

## 风险与缓解

- **风险**：Hono 还在快速迭代，可能有 minor 版本破坏
  - **缓解**：`package.json` 锁定具体小版本，更新时主动 review changelog
- **风险**：中文社区资料少
  - **缓解**：官方文档英文质量极高，结合 AI 翻译/讲解足够

## 影响

- Phase 1 起 backend 全部用 Hono
- Phase 4 部署到 Fly.io 时使用 Hono Node adapter
- 如果 Phase 4 后想体验 Edge 部署，Hono 让这件事几乎零成本