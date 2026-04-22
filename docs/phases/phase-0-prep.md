# Phase 0：准备期

> 时长：1 周（约 25 小时）
> 目标：搭好「6 个月持续学习」这个工程的脚手架

---

## 为什么需要 Phase 0

> 80% 的自学计划死于第 3 个月失去节奏。Phase 0 不是浪费时间，是把"持续性"这件事工程化。

直接冲 Phase 1 的代码会让人很爽，但**两周后你会发现**：

- 笔记散落在 5 个地方，搜不到
- 踩过的坑下次又踩一遍
- 读过的好文章关掉就忘了
- 没有节奏感，进度全凭"今晚有没有空"

Phase 0 的目的是把这些都解决掉。

## 任务分解

### Day 1-2：工具链 setup（4-6h）

#### 必备工具


| 工具             | 用途        | 备注                                                                               |
| -------------- | --------- | -------------------------------------------------------------------------------- |
| Cursor         | 主 IDE     | 已有                                                                               |
| Node.js 22 LTS | 运行时       | 用 `[fnm](https://github.com/Schniz/fnm)` 或 `[mise](https://mise.jdx.dev/)` 管理多版本 |
| pnpm 9+        | 包管理       | `corepack enable && corepack prepare pnpm@latest --activate`                     |
| Bun            | 脚本运行      | 不用作主运行时，只用 `bun x` 跑零依赖脚本                                                        |
| Docker Desktop | 本地容器      | Phase 1 起就要用                                                                     |
| OrbStack（可选）   | Docker 替代 | 比 Docker Desktop 轻量，强烈推荐 macOS                                                   |


#### 账号 / API key


| 服务               | 用途             | 备注                                                                              |
| ---------------- | -------------- | ------------------------------------------------------------------------------- |
| 飞书开发者账号          | Phase 4 飞书 bot | [open.feishu.cn](https://open.feishu.cn/) 注册 + 创建第一个「自建应用」（个人开发者认证可能 1-2 天，先启动） |
| DeepSeek         | 主 LLM          | 充 50 元够用很久；API 兼容 OpenAI SDK                                                    |
| Anthropic Claude | 备选 LLM         | 国外，需要代理，但效果最好                                                                   |
| OpenAI           | 备选 LLM         | 同上                                                                              |
| GitHub           | 代码 + CI        | 已有                                                                              |
| Fly.io           | Phase 1 末部署    | 现在不用注册，Phase 1.3 时再说                                                            |


### Day 3-4：学习仓库 + Notion workspace（6-8h）

#### GitHub 仓库

仓库已在 `/Users/jinle/code/mini-im` 初始化。

第一周内推送到 GitHub：

```bash
cd /Users/jinle/code/mini-im
git add .
git commit -m "chore: initialize mini-im learning project"
gh repo create mini-im --public --source=. --remote=origin --push
```

#### Notion workspace 结构

挂在「拥抱AI」页面下，命名为「Mini-IM | 前端转 AI 全栈 6 个月计划」。

```
Mini-IM 学习计划/
├── 📅 6 个月 Roadmap          (镜像 docs/roadmap.md，方便手机查)
├── 📝 周报数据库              (每周一页，含模板)
├── 📚 学习笔记                (按 Phase 分组的子页)
│   ├── Phase 0 笔记
│   ├── Phase 1 笔记
│   └── ... (按需添加)
├── 🐛 踩坑速查数据库          (每个坑独立页，方便搜索)
└── 📊 月度复盘数据库          (每月一页，含模板)
```

> 这部分由 Notion MCP 自动创建，无需手动操作。

#### 周报模板字段


| 字段   | 类型     | 说明                      |
| ---- | ------ | ----------------------- |
| 周次   | Title  | 如 "W3 - 2026-05-04"     |
| 阶段   | Select | Phase 0 / 1 / 2 / 3 / 4 |
| 状态   | Select | 进行中 / 已复盘               |
| 实际时长 | Number | 本周真实投入小时数               |
| 完成   | Text   | 本周做完了什么                 |
| 困惑   | Text   | 卡住的地方                   |
| 下周计划 | Text   | 下周打算干什么                 |
| 收藏链接 | Text   | 本周 mark 的好资料            |


#### 月度复盘模板字段


| 字段       | 类型    | 说明              |
| -------- | ----- | --------------- |
| 月份       | Title | 如 "2026-05"     |
| 计划 vs 实际 | Text  | 偏差分析            |
| 最大收获     | Text  | 学到的最重要 1-3 件事   |
| 最大教训     | Text  | 浪费时间最多的事        |
| 下月调整     | Text  | 节奏 / 内容 / 优先级调整 |
| 阶段验收状态   | Text  | 当前阶段进度评估        |


### Day 5-7：知识地基预热 + Hello World（10-12h）

#### 必读（按顺序）


| #   | 资料                                                                                                        | 时长  | 为什么读                            |
| --- | --------------------------------------------------------------------------------------------------------- | --- | ------------------------------- |
| 1   | [Building Effective Agents - Anthropic](https://www.anthropic.com/research/building-effective-agents)     | 1h  | 理解整个 6 月最终目标的"Agent"到底是什么       |
| 2   | [Vercel AI SDK Quickstart](https://ai-sdk.dev/)                                                           | 2h  | Phase 2 起的核心工具，先建立印象            |
| 3   | [Hono Getting Started](https://hono.dev/docs/getting-started/basic)                                       | 1h  | Phase 1 后端框架                    |
| 4   | [飞书｜开发自建应用](https://open.feishu.cn/document/home/develop-a-bot-in-5-minutes/create-an-app)                | 1h  | Phase 4 平台基础                    |
| 5   | [飞书｜接收消息事件](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message/events/receive) | 1h  | 提前看一眼，建立"原来 bot 是这样接消息"的印象      |
| 6   | [The Copenhagen Book](https://thecopenhagenbook.com/)（仅看 Sessions / Cookies / CSRF 三章）                    | 2h  | 理解 auth 底层机制，用 Better Auth 时不发懵 |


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

- `mini-im` GitHub repo 公开 + README 显示在主页
- Notion workspace 5 个区域全部建好 + 第一篇 Weekly notes 写完
- docker compose 启动 Postgres + Hono，`/hello` 能返回 PG 版本号
- 飞书开发者认证已提交（等审核中也算）
- DeepSeek API key 已申请、能 curl 通
- 必读清单 6 篇已读完，关键收获写在 Notion 学习笔记
- 在日历上 block 出未来 6 周的"周日复盘 2 小时"

## 时间预算建议


| 块                         | 适合时段               |
| ------------------------- | ------------------ |
| Day 1-2（工具链）              | 工作日晚上，每晚 2-3h      |
| Day 3-4（仓库 + Notion）      | 工作日晚上，每晚 2-3h      |
| Day 5-7（阅读 + Hello World） | 周末整块 + 工作日 1-2h 收尾 |


## 容易踩的坑

1. **完美主义陷阱**：不要花一周去研究"哪个 Notion 模板最好看"。先建起来，能用就行，6 个月里慢慢迭代
2. **工具收集癖**：必备清单之外的工具（如 Linear、Raycast、Obsidian）不要在 Phase 0 引入，分散注意力
3. **过度阅读**：6 篇必读读完就停，不要扩展到 20 篇。Phase 1 才是重头戏
4. **跳过 Hello World**：很多人觉得 hello world 太蠢直接跳过，结果 Phase 1 第一天就在 docker 网络/PG 连接字符串这种破事上耽误半天

## 完成后

进入 [Phase 1：Mini IM 后端筑基](./phase-1-mini-im.md)。