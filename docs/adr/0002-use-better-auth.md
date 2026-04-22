# ADR-0002：选用 Better Auth 作为认证方案

- 状态：✅ Accepted
- 日期：2026-04-21
- 决策人：jinle

## 背景

mini-im 需要处理：邮箱/密码注册登录、Session 管理、未来的飞书 OAuth、bot 用户类型支持。需要选一个认证库，避免自己踩 CSRF / Session fixation / Token rotation 等安全坑。

候选：NextAuth (Auth.js)、Lucia、Better Auth、自己手写。

## 决策

**选 Better Auth**。

## 理由

### 关键约束：必须与 Hono + Drizzle 良好集成


| 维度            | NextAuth (Auth.js)    | Lucia        | **Better Auth**        | 自己手写 |
| ------------- | --------------------- | ------------ | ---------------------- | ---- |
| Hono 支持       | ⚠️ 需要 hack            | 框架无关         | ✅ **官方一等公民**           | N/A  |
| Drizzle 集成    | 一般                    | 中            | ✅ 一等支持                 | DIY  |
| TS 端到端类型      | 一般                    | 好            | ✅ 极佳                   | DIY  |
| 飞书 OAuth      | 需研究 callbacks         | 可做           | ✅ Generic OAuth plugin | DIY  |
| Bot/匿名用户支持    | 难（要 hack credentials） | 灵活           | ✅ 官方 plugin            | 灵活   |
| 多端 Session 管理 | ⚠️                    | 一般           | ✅ 一等                   | DIY  |
| 2026 年状态      | Next.js 生态默认          | ⚠️ **作者已弃维** | 🔥 增长最快                | N/A  |


### Lucia 的现状必须说清

Lucia 作者 pilcrowOnPaper 在 2025 年初宣布**正式弃维 Lucia**，仓库进入 archive 状态。理由是"auth 这件事大家应该自己写"。他维护了一本免费电子书 [The Copenhagen Book](https://thecopenhagenbook.com/) 教如何从 0 实现 auth。

**结论**：2026 年新项目不应再用 Lucia，但 Copenhagen 那本书可以作为 Phase 1 的扩展阅读，理解 session/cookie/CSRF 的底层机制。

### 关键决定因素

1. **Hono 一等支持**——硬约束，NextAuth 在 Hono 下用就是给自己找罪受
2. **Drizzle 集成丝滑**——schema 你拥有，能无缝扩 IM 业务字段（`kind: 'human'|'bot'`、群成员关系等）
3. **多端 Session + 匿名用户 + 飞书 OAuth**——这三个 IM 强相关需求 Better Auth 都更顺手
4. **学习价值更高**——2026 年正在崛起的标准，掌握它比掌握"将死的库"性价比高
5. **代码"看得懂"**——黑盒式的库会让学习者不知道认证到底怎么发生，Better Auth 的三层结构（服务核心 + 客户端 SDK + DB adapter）每一步都明示

## 不选其他的理由

- **NextAuth (Auth.js)**：v4→v5 是 breaking change，离开 Next.js 后 DX 急剧下降
- **Lucia**：作者已弃维，新项目不再合适
- **自己手写**：学习价值最高，但会多花 1-2 周。**留作 Phase 1 的扩展任务**——读 Copenhagen 那本书 + 实现一个最小可用的 session-based auth，理解 Better Auth 内部到底在做什么

## 风险与缓解

- **风险 1**：Better Auth 还在 1.x 早期，版本迭代快可能有破坏性变更
  - **缓解**：`package.json` 锁定具体小版本（不要 `^`），升级时主动 review
- **风险 2**：飞书 OAuth 不在内置 provider 列表里
  - **缓解**：用 Better Auth 的 `genericOAuth` plugin，5 分钟配置；ADR-0003 说明
- **风险 3**：社区资源不如 NextAuth 多
  - **缓解**：官方 docs 质量高；遇到问题去 GitHub Discussions 比 Stack Overflow 更快

## 影响

- Phase 1 Week 1-2 实现注册/登录用 Better Auth
- Phase 4 飞书 OAuth 接入用 Better Auth 的 `genericOAuth` plugin
- bot 用户用 Better Auth 的 anonymous plugin（或者自己设计 service account 模式，到时再决定）

## 扩展阅读

- [Better Auth 官方 docs](https://www.better-auth.com/docs/introduction)
- [The Copenhagen Book](https://thecopenhagenbook.com/) - 理解 auth 底层
- [Better Auth Hono 集成示例](https://www.better-auth.com/docs/integrations/hono)