# gstack 完整指南

> **gstack 将 Claude Code 从一个通用助手变成了一支可按需召唤的专家团队。**

由 Y Combinator CEO Garry Tan 创建的开源软件工厂，让你用结构化的角色和审核门控取代混乱的通用模式。

---

## 目录

1. [简介与核心理念](#简介与核心理念)
2. [快速开始](#快速开始)
3. [安装指南](#安装指南)
4. [核心技能概览](#核心技能概览)
5. [技能详解](#技能详解)
6. [工作流程](#工作流程)
7. [浏览器自动化](#浏览器自动化)
8. [Greptile 集成](#greptile-集成)
9. [故障排除](#故障排除)
10. [常见问题](#常见问题)

---

## 简介与核心理念

### 什么是 gstack？

gstack 是 Garry Tan 的开源 Claude Code 配置，包含 15 个专业技能和 6 个强力工具，全部以斜杠命令形式提供。

**背景**：Garry Tan 在 60 天内写了超过 60 万行生产代码，每天产出 1-2 万行可用代码，同时兼任 YC CEO。这不是打字速度的提升，而是工具链的革命。

### 核心问题

**没有 gstack 时**：
- Agent 会字面理解你的请求，从不质疑你是否在构建正确的东西
- "审查我的 PR" 每次给出不一致的深度
- "发布这个" 变成关于该做什么的长篇讨论
- Agent 能写代码但看不到你的应用 — 半盲状态
- 你仍然手动做 QA：打开浏览器、点击、检查页面

**有了 gstack 后**：
- 结构化的专家角色，每个都有明确的职责范围
- 一致、可预测的高质量输出
- 真正的浏览器自动化，Agent 可以看到并操作你的应用
- 完整的工作流程从计划到发布

### 适用人群

- **创始人和 CEO** — 特别是仍然想亲自写代码的技术创始人
- **首次使用 Claude Code 的用户** — gstack 是最好的起点
- **技术负责人和资深工程师** — 为每个 PR 带来严格的审查、QA 和发布自动化

---

## 快速开始

### 前 10 分钟

1. **安装 gstack**（30 秒）
2. **运行 `/office-hours`** — 描述你想构建什么，它会重新定义问题
3. **运行 `/plan-ceo-review`** — 对任何功能想法
4. **运行 `/review`** — 对任何有更改的分支
5. **运行 `/qa`** — 对你的 staging URL

预期在任何已有测试设置的仓库中，5 分钟内获得有用的运行结果。

---

## 安装指南

### 系统要求

- Claude Code
- Git
- Bun v1.0+
- Node.js（仅 Windows 需要）

### 步骤 1：安装到你的机器

在 Claude Code 中粘贴：

```
Install gstack: run `git clone https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup` then add a "gstack" section to CLAUDE.md that says to use the /browse skill from gstack for all web browsing, never use mcp__claude-in-chrome__* tools, and lists the available skills.
```

### 步骤 2：添加到仓库供队友使用（可选）

```
Add gstack to this project: run `cp -Rf ~/.claude/skills/gstack .claude/skills/gstack && rm -rf .claude/skills/gstack/.git && cd .claude/skills/gstack && ./setup`
```

### 支持 Codex、Gemini CLI 或 Cursor

gstack 适用于任何支持 SKILL.md 标准的 Agent：

```bash
git clone https://github.com/garrytan/gstack.git ~/.codex/skills/gstack
cd ~/.codex/skills/gstack && ./setup --host codex
```

### 安装内容

- 技能文件（Markdown 提示词）在 `~/.claude/skills/gstack/`
- 符号链接指向 gstack 目录
- 浏览器二进制文件 `browse/dist/browse`（约 58MB，gitignored）
- `node_modules/`（gitignored）
- `/retro` 保存 JSON 快照到项目的 `.context/retros/`

---

## 核心技能概览

### 规划阶段

| 技能                     | 角色              | 功能                      |
| ---------------------- | --------------- | ----------------------- |
| `/office-hours`        | YC Office Hours | 起点。六个强制性问题在写代码前重新定义产品   |
| `/plan-ceo-review`     | CEO / 创始人       | 重新思考问题，找到隐藏在请求中的 10 星产品 |
| `/plan-eng-review`     | 工程经理            | 锁定架构、数据流、图表、边缘情况和测试     |
| `/plan-design-review`  | 高级设计师           | 交互式计划模式设计审查             |
| `/design-consultation` | 设计合作伙伴          | 从零构建完整的设计系统             |

### 审查与 QA 阶段

| 技能               | 角色       | 功能                      |
| ---------------- | -------- | ----------------------- |
| `/review`        | 资深工程师    | 找出通过 CI 但在生产环境爆炸的 bug   |
| `/investigate`   | 调试器      | 系统化根因调试                 |
| `/design-review` | 会写代码的设计师 | 现场 UI 审计 + 修复循环         |
| `/qa`            | QA 负责人   | 测试应用，找 bug，用原子提交修复，重新验证 |
| `/qa-only`       | QA 报告员   | 纯报告模式，不修改代码             |

### 发布阶段

| 技能                  | 角色    | 功能                    |
| ------------------- | ----- | --------------------- |
| `/ship`             | 发布工程师 | 同步 main，运行测试，推送，创建 PR |
| `/document-release` | 技术写作者 | 更新所有项目文档以匹配你刚发布的内容    |
| `/retro`            | 工程经理  | 团队感知的每周回顾             |

### 浏览器与工具

| 技能                       | 角色     | 功能                         |
| ------------------------ | ------ | -------------------------- |
| `/browse`                | QA 工程师 | 给 Agent 眼睛。真实 Chromium 浏览器 |
| `/setup-browser-cookies` | 会话管理器  | 从真实浏览器导入 cookies           |
| `/codex`                 | 第二意见   | 来自 OpenAI Codex CLI 的独立审查  |

### 安全与防护

| 技能                | 功能                        |
| ----------------- | ------------------------- |
| `/careful`        | 在破坏性命令前警告                 |
| `/freeze`         | 限制文件编辑到一个目录               |
| `/guard`          | `/careful` + `/freeze` 组合 |
| `/unfreeze`       | 解除 `/freeze` 边界           |
| `/gstack-upgrade` | 升级 gstack 到最新版本           |

---

## 技能详解

### `/office-hours` — YC 办公时间

**这是每个项目应该开始的地方。**

在计划、审查、写代码之前 — 坐下来和 YC 风格的合伙人一起思考你真正在构建什么。

#### 重构案例

用户说："我想为我的日历构建一个每日简报应用。"

经过深入询问后，Agent 回应：
> "我要挑战你的框架，因为我认为你已经超越了它。你说是'多 Google 日历管理的每日简报应用'。但你实际描述的是一个个人参谋长 AI。"

然后提取出用户没意识到的五个能力：
1. **监控你的日历** — 检测过期信息、缺失位置、权限缺口
2. **生成真正的准备工作** — 不是物流摘要，而是为董事会会议、播客、融资做准备
3. **管理你的 CRM** — 会面对象、关系、需求、历史
4. **优先级排序** — 标记何时需要开始准备、主动预留时间
5. **用钱换取杠杆** — 积极寻找委托或自动化的方式

#### 两种模式

**Startup 模式** — 针对创始人和内部创业者。六个来自 YC 合伙人评估产品的问题：
- 需求现实
- 现状分析
- 痛苦的具体性
- 最窄切入点
- 观察与惊喜
- 未来适配

**Builder 模式** — 针对黑客马拉松、副业项目、开源、学习。你得到一个热情的合作者帮你找到想法最酷的版本。

---

### `/plan-ceo-review` — CEO 审查

**创始人模式。**

让模型带着品味、雄心、用户同理心和长期视角思考。

核心问题：**这个产品到底是为了什么？**

#### 示例

构建 Craigslist 风格的列表应用，用户说：
> "让卖家为他们的物品上传照片。"

弱助手只会添加文件选择器并保存图片。

但在 `/plan-ceo-review` 模式，模型应该问"照片上传"是否是真正的功能。也许真正的功能是帮助某人创建一个真正能卖出去的列表。

如果那是真正的工作，整个计划就会改变：
- 我们能从照片识别产品吗？
- 我们能推断 SKU 或型号吗？
- 我们能搜索网络并自动起草标题和描述吗？
- 我们能提取规格、类别和价格比较吗？
- 我们能建议哪张照片最适合作为主图吗？
- 我们能检测上传的照片是否丑陋、黑暗、杂乱吗？
- 我们能让体验感觉高端而不是 2007 年的死表单吗？

#### 四种模式

- **SCOPE EXPANSION** — 梦想大。Agent 提议雄心勃勃的版本
- **SELECTIVE EXPANSION** — 保持当前范围为基准，看看还有什么可能
- **HOLD SCOPE** — 对现有计划的最大严格性
- **SCOPE REDUCTION** — 找到最小可行版本

---

### `/plan-eng-review` — 工程审查

**工程经理模式。**

一旦产品方向正确，我想要完全不同的智能。不要更多的发散式构思。要模型成为我最好的技术负责人。

这个模式应该搞定：
- 架构
- 系统边界
- 数据流
- 状态转换
- 失败模式
- 边缘情况
- 信任边界
- 测试覆盖

**关键解锁：图表。**

LLM 在被迫绘制系统时变得更加完整。序列图、状态图、组件图、数据流图，甚至测试矩阵。图表将隐藏的假设暴露出来。

#### Review Readiness Dashboard

每次审查（CEO、Eng、Design）记录其结果：

```
+====================================================================+
|                        REVIEW READINESS DASHBOARD                   |
+====================================================================+
| Review        | Runs | Last Run            | Status  | Required    |
|---------------|------|---------------------|---------|-------------|
| Eng Review    | 1    | 2026-03-16 15:00    | CLEAR   | YES         |
| CEO Review    | 1    | 2026-03-16 14:30    | CLEAR   | no          |
| Design Review | 0    | —                   | —       | no          |
+--------------------------------------------------------------------+
| VERDICT: CLEARED — Eng Review passed                               |
+====================================================================+
```

---

### `/review` — 代码审查

**偏执资深工程师模式。**

通过测试并不意味着分支安全。

这是一个结构性审计，不是风格挑剔。模型应该寻找：
- N+1 查询
- 过期读取
- 竞态条件
- 糟糕的信任边界
- 缺失索引
- 转义 bug
- 破坏的不变量
- 糟糕的重试逻辑
- 通过但错过真正失败模式的测试

#### Fix-First 方法

发现会得到行动，不只是列出。明显的机械修复（死代码、过期注释、N+1 查询）自动应用 — 你看到 `[AUTO-FIXED] file:line Problem → what was done`。真正模棱两可的问题（安全、竞态条件、设计决策）会被提出让你决定。

---

### `/qa` — QA 测试

**QA 负责人模式。**

`/browse` 给 Agent 眼睛。`/qa` 给它测试方法论。

最常见用例：你在功能分支上，刚完成编码，想验证一切正常。只需说 `/qa` — 它读取 git diff，识别你的更改影响哪些页面和路由，启动浏览器，并测试每一个。

#### 四种模式

- **Diff-aware**（功能分支自动）— 读取 `git diff main`，识别受影响页面，专门测试
- **Full** — 系统探索整个应用。5-15 分钟
- **Quick**（`--quick`）— 30 秒冒烟测试。首页 + 前 5 个导航目标
- **Regression**（`--regression baseline.json`）— 运行完整模式，然后与之前基线比较

#### 示例

```
You: /qa https://staging.myapp.com
Claude: [Explores 12 pages, fills 3 forms, tests 2 flows]
QA Report: staging.myapp.com — Health Score: 72/100
Top 3 Issues:
1. CRITICAL: Checkout form submits with empty required fields
2. HIGH: Mobile nav menu doesn't close after selecting an item
3. MEDIUM: Dashboard chart overlaps sidebar below 1024px
[Full report with screenshots saved to .gstack/qa-reports/]
```

---

### `/ship` — 发布

**发布机器模式。**

一旦决定构建什么、确定技术计划、运行严肃审查，我不要更多讨论。我要执行。

`/ship` 是最后一公里。它用于准备好的分支，不是决定构建什么。

这是模型应该停止表现得像头脑风暴伙伴，开始表现得像有纪律的发布工程师：
- 与 main 同步
- 运行正确的测试
- 确保分支状态正常
- 更新变更日志或版本（如果仓库需要）
- 推送
- 创建或更新 PR

#### 测试引导

如果你的项目没有测试框架，`/ship` 会设置一个 — 检测运行时、研究最佳框架、安装它、为实际代码编写 3-5 个真实测试、设置 CI/CD（GitHub Actions）、创建 TESTING.md。

---

### `/browse` — 浏览器自动化

**QA 工程师模式。**

这是闭环的技能。之前，Agent 可以思考和编码但仍然半盲。它必须猜测 UI 状态、认证流程、重定向、控制台错误、空状态和损坏的布局。现在它可以直接去看。

它是一个编译的二进制文件，通过 HTTP 与持久的 Chromium 守护进程通信 — 基于 Microsoft 的 Playwright。

第一次调用启动浏览器（约 3 秒）。之后的每次调用：约 100-200ms。浏览器在命令之间保持运行，所以 cookies、标签页和 localStorage 会延续。

#### 示例

```
You: /browse staging.myapp.com — log in, test the signup flow
Claude: [18 tool calls, ~60 seconds]
> browse goto https://staging.myapp.com/signup
> browse snapshot -i
> browse fill @e2 "test@example.com"
> browse fill @e3 "password123"
> browse click @e5 (Submit)
> browse screenshot /tmp/signup.png
> Read /tmp/signup.png
...
All 4 pages load correctly. No console errors. No broken layouts.
```

#### 浏览器交接

当无头浏览器卡住 — CAPTCHA、MFA、复杂认证 — 移交给用户：

```
Claude: I'm stuck on a CAPTCHA. Opening a visible Chrome.
> browse handoff "Stuck on CAPTCHA at login page"
Chrome opened with all your cookies and tabs intact.
You: done
Claude: > browse resume
Got a fresh snapshot. Continuing QA.
```

---

### `/design-review` — 设计审查

**会写代码的设计师模式。**

`/plan-design-review` 在实现前审查你的计划。`/design-review` 在之后审计和修复实时站点。

它在你的实时站点上运行 80 项视觉审计，然后进入修复循环：对于每个设计发现，它定位源文件，进行最小的 CSS/样式更改，用 `style(design): FINDING-NNN` 提交，重新导航验证，并拍摄前后截图。

#### 示例

```
You: /design-review https://myapp.com
Claude: [Runs full 80-item visual audit on the live site]
Design Score: C | AI Slop Score: D
12 findings (4 high, 5 medium, 3 polish)
Fixing 9 design issues...
style(design): FINDING-001 — replace 3-column icon grid with asymmetric layout
style(design): FINDING-002 — add heading scale 48/32/24/18/16
style(design): FINDING-003 — remove gradient hero, use bold typography
...
Final audit:
Design Score: C → B+ | AI Slop Score: D → A
```

---

### `/retro` — 回顾

**工程经理模式。**

在一周结束时，我想知道实际发生了什么。不是感觉 — 是数据。`/retro` 分析提交历史、工作模式和发布速度，写出一个坦诚的回顾。

它是团队感知的。它识别谁在运行命令，给你自己工作的最深入处理，然后分解每个贡献者，包含具体的赞扬和成长机会。

#### 示例

```
You: /retro
Claude: Week of Mar 1: 47 commits (3 contributors), 3.2k LOC, 38% tests, 12 PRs
## Your Week
32 commits, +2.4k LOC, 41% tests. Peak hours: 9-11pm.
Biggest ship: cookie import system (browser decryption + picker UI).
## Team Breakdown
### Alice
12 commits focused on app/services/. Every PR under 200 LOC — disciplined.
Opportunity: test ratio at 12% — worth investing.
### Bob
3 commits — fixed the N+1 query on dashboard. Small but high-impact.
Opportunity: only 1 active day this week — check if blocked.
```

---

### `/codex` — 第二意见

**第二意见模式。**

当 `/review` 从 Claude 的视角捕获 bug 时，`/codex` 带来完全不同的 AI — OpenAI 的 Codex CLI — 来审查同一个 diff。不同的训练、不同的盲点、不同的优势。

#### 三种模式

- **Review** — 运行 `codex review` 对当前 diff。返回 PASS/FAIL 裁决
- **Challenge** — 对抗模式。Codex 积极尝试破坏你的代码
- **Consult** — 带会话连续性的开放对话

#### 跨模型分析

当 `/review`（Claude）和 `/codex`（OpenAI）都审查了同一个分支：

```
CODEX REVIEW: PASS (3 findings)
[P2] Race condition in payment handler
[P3] Missing null check on user.email
[P3] Token comparison not using constant-time compare

Cross-model analysis (vs /review):
OVERLAP: Race condition in payment handler (both caught it)
UNIQUE TO CODEX: Token comparison timing attack
UNIQUE TO CLAUDE: N+1 query in listing photos
```

---

### 安全技能

#### `/careful`

在破坏性命令前警告：
- `rm -rf` / `rm -r`
- `DROP TABLE` / `DROP DATABASE`
- `git push --force`
- `git reset --hard`
- `kubectl delete`

常见构建清理（`rm -rf node_modules`、`dist`、`.next`）已白名单。

#### `/freeze`

限制所有文件编辑到单个目录。防止意外更改范围外的代码。

```
You: /freeze src/billing
Claude: Edits restricted to src/billing/. Run /unfreeze to remove.
```

#### `/guard`

完整安全模式 — `/careful` + `/freeze` 组合。

---

## 工作流程

### Sprint 流程

gstack 是一个流程，不是工具集合。技能按照 sprint 运行的方式排序：

**Think → Plan → Build → Review → Test → Ship → Reflect**

每个技能馈入下一个。`/office-hours` 写入设计文档供 `/plan-ceo-review` 阅读。`/plan-eng-review` 写入测试计划供 `/qa` 使用。`/review` 捕获 `/ship` 验证已修复的 bug。没有东西漏掉，因为每一步都知道之前发生了什么。

### 典型流程示例

```
You:    I want to build a daily briefing app for my calendar.
You:    /office-hours
Claude: [asks about the pain — specific examples]
        [challenges 4 premises]
        [generates 3 implementation approaches]

You:    /plan-ceo-review
Claude: [reads the design doc, challenges scope]

You:    /plan-eng-review
Claude: [ASCII diagrams for data flow, state machines, error paths]

You:    Approve plan. Exit plan mode.
Claude: [writes 2,400 lines across 11 files. ~8 minutes.]

You:    /review
Claude: [AUTO-FIXED] 2 issues. [ASK] Race condition → you approve fix.

You:    /qa https://staging.myapp.com
Claude: [opens real browser, clicks through flows, finds and fixes a bug]

You:    /ship
Claude: Tests: 42 → 51 (+9 new). PR: github.com/you/app/pull/42
```

### 10-15 个并行 Sprint

gstack 在一个 sprint 中很强大。在十个同时运行时是变革性的。

[Conductor](https://conductor.build) 并行运行多个 Claude Code 会话 — 每个在自己的隔离工作区。一个会话运行 `/office-hours` 处理新想法，另一个对 PR 做 `/review`，第三个实现功能，第四个在 staging 上运行 `/qa`，还有六个在其他分支上。

---

## 浏览器自动化

### 命令参考

| 类别      | 命令                                                                    | 用途            |
| ------- | --------------------------------------------------------------------- | ------------- |
| 导航      | `goto`, `back`, `forward`, `reload`, `url`                            | 到达页面          |
| 读取      | `text`, `html`, `links`, `forms`, `accessibility`                     | 提取内容          |
| 快照      | `snapshot [-i] [-c] [-d N] [-s sel] [-D] [-a] [-o] [-C]`              | 获取引用、差异、注释    |
| 交互      | `click`, `fill`, `select`, `hover`, `type`, `press`, `scroll`, `wait` | 使用页面          |
| 检查      | `js`, `eval`, `css`, `attrs`, `is`, `console`, `network`, `dialog`    | 调试验证          |
| 视觉      | `screenshot`, `pdf`, `responsive`                                     | 看到 Claude 看到的 |
| 比较      | `diff`                                                                | 发现环境间差异       |
| 标签页     | `tabs`, `tab`, `newtab`, `closetab`                                   | 多页工作流         |
| Cookies | `cookie-import`, `cookie-import-browser`                              | 导入 cookies    |

### 工作原理

```
┌─────────────────────────────────────────────────────────────────┐
│ Claude Code                                                      │
│   │                                                              │
│   "browse goto https://staging.myapp.com"                        │
│   │                                                              │
│   ▼                                                              │
│   ┌──────────┐  HTTP POST  ┌──────────────┐                     │
│   │ browse   │ ──────────► │ Bun HTTP     │                     │
│   │ CLI      │             │ server       │                     │
│   │          │ ◄────────── │              │                     │
│   │ compiled │ plain text  │ Playwright   │──── Chromium        │
│   │ binary   │             │ API calls    │   (headless)        │
│   └──────────┘             └──────────────┘                     │
│   ~1ms startup        persistent daemon                         │
│   auto-starts on first call                                      │
│   auto-stops after 30 min idle                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 性能对比

| 工具                | 首次调用    | 后续调用           | 每次调用上下文开销    |
| ----------------- | ------- | -------------- | ------------ |
| Chrome MCP        | ~5s     | ~2-5s          | ~2000 tokens |
| Playwright MCP    | ~3s     | ~1-3s          | ~1500 tokens |
| **gstack browse** | **~3s** | **~100-200ms** | **0 tokens** |

在 20 命令的浏览器会话中，MCP 工具仅在协议框架上就消耗 30,000-40,000 tokens。gstack 消耗零。

---

## Greptile 集成

[Greptile](https://greptile.com) 是一个 YC 公司，自动审查你的 PR。它捕获真正的 bug — 竞态条件、安全问题、通过 CI 但在生产环境爆炸的问题。

### 设置

在 [greptile.com](https://greptile.com) 的 GitHub 仓库上安装 Greptile — 大约 30 秒。

### 工作原理

gstack 解决了自动审查者的分类问题。`/review` 和 `/ship` 现在是 Greptile 感知的：

- **有效问题** 被添加到关键发现并在发布前修复
- **已修复问题** 获得自动回复确认
- **误报** 被推回 — 你确认，回复解释为什么错了

### 学习历史

每个你确认的误报被保存到 `~/.gstack/greptile-history.md`。未来运行自动跳过代码库的已知 FP 模式。

---

## 故障排除

### 技能不显示？

```bash
cd ~/.claude/skills/gstack && ./setup
```

### `/browse` 失败或二进制找不到？

```bash
cd ~/.claude/skills/gstack && bun install && bun run build
```

### 项目副本过期？

运行 `/gstack-upgrade` — 或在 `~/.gstack/config.yaml` 中设置 `auto_upgrade: true`

### Windows 用户

gstack 通过 Git Bash 或 WSL 在 Windows 11 上工作。除了 Bun 外还需要 Node.js — Bun 在 Windows 上有 Playwright 管道传输的已知 bug。确保 `bun` 和 `node` 都在 PATH 上。

---

## 常见问题

### gstack 与普通 Claude Code 有何不同？

普通 Claude Code 是通用助手。gstack 将其变成专家团队 — 每个都有特定角色和可预测的输出。

### 我需要所有 15 个技能吗？

不。从 `/office-hours`、`/review`、`/qa` 和 `/ship` 开始。这些覆盖核心工作流。

### gstack 适合大型团队吗？

是的。将 gstack 添加到仓库的 `.claude/skills/` 目录，队友克隆时自动获得。

### 浏览器自动化安全吗？

`/browse` 运行持久 Chromium 会话。Cookies、localStorage 和会话状态在命令之间延续。不要在敏感生产环境使用，除非你打算这样做。会话在 30 分钟空闲后自动关闭。

### gstack 多少钱？

**免费。MIT 许可。开源。可用。**

没有高级层级。没有等待列表。没有附加条件。

---

## 资源

- **GitHub**: https://github.com/garrytan/gstack
- **作者**: Garry Tan ([@garrytan](https://x.com/garrytan))
- **Y Combinator**: https://www.ycombinator.com/

---

> **We're hiring.** 想每天发布 10K+ 行代码并帮助加固 gstack？
> 来 YC 工作 — ycombinator.com/software
> 极具竞争力的薪酬和股权。旧金山，Dogpatch 区。

---

*本指南基于 gstack 官方文档整理，最后更新：2026年3月*
