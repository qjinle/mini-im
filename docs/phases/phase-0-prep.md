# Phase 0：准备期

> 时长：3-5 天（约 15 小时）
> 目标：把工具链、账号、知识地基准备好，确保 Phase 1 第一天能直接写代码

---

## 任务分解

### Day 1-2：工具链 + 账号（4-6h）

#### 必备工具

| 工具 | 用途 | 备注 |
|------|------|------|
| Cursor | 主 IDE | 已有 |
| Node.js 22 LTS | 运行时 | 用 [`fnm`](https://github.com/Schniz/fnm) 或 [`mise`](https://mise.jdx.dev/) 管理多版本 |
| pnpm 9+ | 包管理 | `corepack enable && corepack prepare pnpm@latest --activate` |
| Bun | 脚本运行 | 不用作主运行时，只用 `bun x` 跑零依赖脚本 |
| Docker Desktop | 本地容器 | Phase 1 起就要用 |
| OrbStack（可选） | Docker 替代 | 比 Docker Desktop 轻量，强烈推荐 macOS |

#### 账号 / API key

| 服务 | 用途 | 备注 |
|------|------|------|
| 飞书开发者账号 | Phase 4 飞书 bot | [open.feishu.cn](https://open.feishu.cn/) 注册 + 创建第一个「自建应用」（个人开发者认证可能 1-2 天，先启动） |
| DeepSeek | 主 LLM | 充 50 元够用很久；API 兼容 OpenAI SDK |
| Anthropic Claude | 备选 LLM | 国外，需要代理，但效果最好 |
| OpenAI | 备选 LLM | 同上 |
| GitHub | 代码 + CI | 已有 |
| Fly.io | Phase 1 末部署 | 现在不用注册，Phase 1.3 时再说 |

#### GitHub 仓库

仓库已在 `/Users/jinle/code/mini-im` 初始化。把它推到远端：

```bash
cd /Users/jinle/code/mini-im
gh repo create mini-im --public --source=. --remote=origin --push
```

### Day 3-5：知识地基预热 + Hello World（10h）

#### 必读（按顺序）

| # | 资料 | 时长 | 为什么读 |
|---|------|------|---------|
| 1 | [Building Effective Agents - Anthropic](https://www.anthropic.com/research/building-effective-agents) | 1h | 理解整个 6 月最终目标的"Agent"到底是什么 |
| 2 | [Vercel AI SDK Quickstart](https://ai-sdk.dev/) | 2h | Phase 2 起的核心工具，先建立印象 |
| 3 | [Hono Getting Started](https://hono.dev/docs/getting-started/basic) | 1h | Phase 1 后端框架 |
| 4 | [飞书｜开发自建应用](https://open.feishu.cn/document/home/develop-a-bot-in-5-minutes/create-an-app) | 1h | Phase 4 平台基础 |
| 5 | [飞书｜接收消息事件](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/events/receive) | 1h | 提前看一眼，建立"原来 bot 是这样接消息"的印象 |
| 6 | [The Copenhagen Book](https://thecopenhagenbook.com/)（仅看 Sessions / Cookies / CSRF 三章） | 2h | 理解 auth 底层机制，用 Better Auth 时不发懵 |

读的时候**只在脑子里过**，不强制记笔记。真正学到的东西在 Phase 1 写代码时会自然冒出来。

#### Hello World 实战（强制完成）

证明你能把 docker → DB → API 这条最短链路打通。

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: dev
      POSTGRES_DB: miniim
    ports:
      - "5432:5432"
```

```typescript
// apps/server/src/hello.ts
import { Hono } from 'hono'
import postgres from 'postgres'

const sql = postgres('postgres://postgres:dev@localhost:5432/miniim')
const app = new Hono()

app.get('/hello', async (c) => {
  const [{ version }] = await sql`select version()`
  return c.json({ message: 'mini-im is alive', pg: version })
})

export default app
```

跑起来后访问 `http://localhost:3000/hello`，看到 PG 版本号即通过。

> 不要用 AI 生成这段代码，自己手写一遍。这是 Phase 0 唯一的"代码题"。

## Phase 0 验收清单

进入 Phase 1 前必须全部 ✅：

- [ ] `mini-im` GitHub repo 公开 + README 显示在主页
- [ ] docker compose 启动 Postgres + Hono，`/hello` 能返回 PG 版本号
- [ ] 飞书开发者认证已提交（等审核中也算）
- [ ] DeepSeek API key 已申请、能 curl 通
- [ ] 必读清单 6 篇已读完

## 容易踩的坑

1. **工具收集癖**：必备清单之外的工具（Linear、Raycast、Obsidian 等）不要在 Phase 0 引入，分散注意力
2. **过度阅读**：6 篇必读读完就停，不要扩展到 20 篇。Phase 1 才是重头戏
3. **跳过 Hello World**：很多人觉得 hello world 太蠢直接跳过，结果 Phase 1 第一天就在 docker 网络 / PG 连接字符串这种破事上耽误半天
4. **完美主义陷阱**：纠结哪个 ORM/auth 库更好——已经在 ADR 里定了，按计划来，遇到问题 Phase 1 再调整

## 完成后

进入 [Phase 1：Mini IM 后端筑基](./phase-1-mini-im.md)。
