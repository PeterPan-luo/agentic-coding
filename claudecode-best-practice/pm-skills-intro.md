# PM Skills Marketplace 项目介绍

> **GitHub**: https://github.com/phuryn/pm-skills
> **作者**: Paweł Huryn (The Product Compass Newsletter)
> **许可证**: MIT

---

## 项目概述

PM Skills Marketplace 是一个为产品经理打造的 AI 技能市场，内嵌了 Teresa Torres、Marty Cagan、Alberto Savoia 等顶级产品专家的框架和方法论。

### 核心数据
- **65+ PM 技能** (Skills)
- **36 链式工作流** (Commands)
- **8 个插件** (Plugins)
- 支持 **Claude Code**、**Claude Cowork** 及其他 AI 助手

### 核心理念

> Generic AI gives you text. PM Skills Marketplace gives you structure.
>
> 通用 AI 给你文字，PM Skills Marketplace 给你结构。

每个技能都编码了一个经过验证的 PM 框架——发现、假设映射、优先级排序、策略——并逐步引导你完成。你将获得 Teresa Torres、Marty Cagan 和 Alberto Savoia 的严谨方法，融入日常工作流程，而不是只停留在书架上。

---

## 快速开始

| 场景       | 命令             |
| -------- | -------------- |
| 新创意？     | `/discover`    |
| 需要战略清晰度？ | `/strategy`    |
| 写 PRD？   | `/write-prd`   |
| 规划发布？    | `/plan-launch` |
| 定义指标？    | `/north-star`  |

---

## 概念说明

### Skills（技能）
技能是市场的构建模块。每个技能赋予 Claude 特定 PM 任务的知识、分析框架或引导式工作流。技能在相关对话中自动加载，无需显式调用。

### Commands（命令）
命令是通过 `/command-name` 触发的用户驱动工作流。它们将一个或多个技能串联成端到端的流程。

### Plugins（插件）
插件将相关技能和命令组织成可安装的包。每个插件覆盖一个 PM 领域——发现、策略、执行等。

---

## 安装方式

### Claude Cowork（推荐非开发者）

1. 打开 **Customize**（左下角）
2. 进入 **Browse plugins** → **Personal** → **+**
3. 选择 **Add marketplace from GitHub**
4. 输入: `phuryn/pm-skills`

### Claude Code（CLI）

```bash
# Step 1: Add the marketplace
claude plugin marketplace add phuryn/pm-skills

# Step 2: Install individual plugins
claude plugin install pm-toolkit@pm-skills
claude plugin install pm-product-strategy@pm-skills
claude plugin install pm-product-discovery@pm-skills
claude plugin install pm-market-research@pm-skills
claude plugin install pm-data-analytics@pm-skills
claude plugin install pm-marketing-growth@pm-skills
claude plugin install pm-go-to-market@pm-skills
claude plugin install pm-execution@pm-skills
```

### 其他 AI 助手

| 工具         | 使用方式                      | 支持内容 |
| ---------- | ------------------------- | ---- |
| Gemini CLI | 复制技能到 `.gemini/skills/`   | 仅技能  |
| OpenCode   | 复制技能到 `.opencode/skills/` | 仅技能  |
| Cursor     | 复制技能到 `.cursor/skills/`   | 仅技能  |
| Codex CLI  | 复制技能到 `.codex/skills/`    | 仅技能  |
| Kiro       | 复制技能到 `.kiro/skills/`     | 仅技能  |

---

## 8 大插件详解

### 1. pm-product-discovery（产品发现）

**领域**: 创意、实验、假设测试、OST、用户访谈

**技能 (13)**:
- `brainstorm-ideas-existing/new` — 多视角创意生成
- `brainstorm-experiments-existing/new` — 设计验证实验
- `identify-assumptions-existing/new` — 识别风险假设
- `prioritize-assumptions` — 假设优先级矩阵
- `prioritize-features` — 功能优先级排序
- `analyze-feature-requests` — 分析功能请求
- `opportunity-solution-tree` — 机会方案树 (Teresa Torres)
- `interview-script` — 创建用户访谈脚本
- `summarize-interview` — 总结访谈记录
- `metrics-dashboard` — 设计产品指标仪表板

**命令 (5)**:
- `/discover` — 完整发现周期
- `/brainstorm` — 多视角创意生成
- `/triage-requests` — 分析功能请求
- `/interview` — 访谈准备/总结
- `/setup-metrics` — 设计指标仪表板

---

### 2. pm-product-strategy（产品策略）

**领域**: 愿景、商业模式、定价、竞争分析

**技能 (12)**:
- `product-strategy` — 9 部分产品策略画布
- `startup-canvas` — 创业画布
- `product-vision` — 产品愿景
- `value-proposition` — JTBD 价值主张
- `lean-canvas` — 精益画布
- `business-model` — 商业模式画布
- `monetization-strategy` — 变现策略
- `pricing-strategy` — 定价策略
- `swot-analysis` — SWOT 分析
- `pestle-analysis` — PESTLE 宏观环境分析
- `porters-five-forces` — 波特五力分析
- `ansoff-matrix` — 安索夫矩阵

**命令 (5)**:
- `/strategy` — 创建产品策略画布
- `/business-model` — 探索商业模式
- `/value-proposition` — 设计价值主张
- `/market-scan` — 宏观环境分析
- `/pricing` — 设计定价策略

---

### 3. pm-execution（产品执行）

**领域**: PRD、OKR、路线图、冲刺、回顾、发布

**技能 (15)**:
- `create-prd` — 8 部分 PRD 模板
- `brainstorm-okrs` — 团队级 OKR
- `outcome-roadmap` — 结果导向路线图
- `sprint-plan` — 冲刺计划
- `retro` — 冲刺回顾
- `release-notes` — 发布说明
- `pre-mortem` — 预验尸风险分析
- `stakeholder-map` — 利益相关者映射
- `summarize-meeting` — 会议总结
- `user-stories` — 用户故事 (3C's + INVEST)
- `job-stories` — Job Stories
- `wwas` — Why-What-Acceptance 格式
- `test-scenarios` — 测试场景
- `dummy-dataset` — 模拟数据集
- `prioritization-frameworks` — 9 种优先级框架

**命令 (10)**:
- `/write-prd` — 创建 PRD
- `/plan-okrs` — 头脑风暴 OKR
- `/transform-roadmap` — 转换路线图
- `/sprint` — 冲刺生命周期
- `/pre-mortem` — 预验尸分析
- `/meeting-notes` — 会议纪要
- `/stakeholder-map` — 利益相关者映射
- `/write-stories` — 编写故事
- `/test-scenarios` — 生成测试场景
- `/generate-data` — 创建模拟数据

---

### 4. pm-market-research（市场研究）

**领域**: 用户画像、细分、旅程图、市场规模、竞品分析

**技能 (7)**:
- `user-personas` — 用户画像
- `market-segments` — 市场细分
- `user-segmentation` — 用户细分
- `customer-journey-map` — 客户旅程图
- `market-sizing` — TAM/SAM/SOM 市场规模
- `competitor-analysis` — 竞品分析
- `sentiment-analysis` — 情感分析

**命令 (3)**:
- `/research-users` — 构建画像和旅程图
- `/competitive-analysis` — 竞争分析
- `/analyze-feedback` — 用户反馈分析

---

### 5. pm-data-analytics（数据分析）

**领域**: SQL、队列分析、A/B 测试

**技能 (3)**:
- `sql-queries` — 自然语言生成 SQL
- `cohort-analysis` — 队列分析
- `ab-test-analysis` — A/B 测试分析

**命令 (3)**:
- `/write-query` — 生成 SQL 查询
- `/analyze-cohorts` — 队列分析
- `/analyze-test` — 分析 A/B 测试结果

---

### 6. pm-go-to-market（上市策略）

**领域**: 滩头市场、ICP、增长飞轮、GTM 动作

**技能 (6)**:
- `gtm-strategy` — 完整 GTM 策略
- `beachhead-segment` — 滩头市场细分
- `ideal-customer-profile` — 理想客户画像
- `growth-loops` — 增长飞轮
- `gtm-motions` — GTM 动作评估
- `competitive-battlecard` — 竞争对战卡

**命令 (3)**:
- `/plan-launch` — 完整 GTM 策略
- `/growth-strategy` — 增长策略
- `/battlecard` — 创建对战卡

---

### 7. pm-marketing-growth（营销增长）

**领域**: 营销创意、定位、价值主张、北极星指标

**技能 (5)**:
- `marketing-ideas` — 营销创意
- `positioning-ideas` — 产品定位
- `value-prop-statements` — 价值主张声明
- `product-name` — 产品命名
- `north-star-metric` — 北极星指标

**命令 (2)**:
- `/market-product` — 营销头脑风暴
- `/north-star` — 定义北极星指标

---

### 8. pm-toolkit（工具箱）

**领域**: 简历、法律文档、校对

**技能 (4)**:
- `review-resume` — PM 简历评审
- `draft-nda` — NDA 起草
- `privacy-policy` — 隐私政策
- `grammar-check` — 语法检查

**命令 (5)**:
- `/review-resume` — 简历评审
- `/tailor-resume` — 针对职位定制简历
- `/draft-nda` — 起草 NDA
- `/privacy-policy` — 起草隐私政策
- `/proofread` — 校对

---

## 方法论来源

项目技能基于以下顶级产品专家的著作：

| 专家 | 著作 |
|------|------|
| Teresa Torres | *Continuous Discovery Habits* |
| Marty Cagan | *INSPIRED* & *TRANSFORMED* |
| Alberto Savoia | *The Right It* |
| Dan Olsen | *The Lean Product Playbook* |
| Roger L. Martin | *Playing to Win* |
| Ash Maurya | *Running Lean* |
| Strategyzer | *Business Model Generation* |
| Christina Wodtke | *Radical Focus* |
| Anthony W. Ulwick | *Jobs to Be Done* |
| Alistair Croll & Benjamin Yoskovitz | *Lean Analytics* |
| Sean Ellis | *Hacking Growth* |
| Maja Voje | *Go-To-Market Strategist* |

---

## 使用示例

### 技能示例
```
我们的 AI 写作助手创意有哪些风险假设？
帮我构建一个改善用户激活的机会方案树
根据企业客户的功能请求进行优先级排序
```

### 命令示例
```
/discover AI 驱动的远程团队会议摘要工具
/brainstorm experiments existing — 我们需要减少引导流程中的流失
/interview prep — 我们要采访企业买家关于采购工作流
/strategy 面向代理机构的 B2B 项目管理工具
/write-prd 智能通知系统减少告警疲劳
```

---

## 总结

PM Skills Marketplace 是产品经理的 AI 驱动操作系统，将顶级产品方法论转化为可执行的 AI 技能和工作流。无论你是需要发现新机会、制定策略、执行计划还是增长产品，这个市场都能提供结构化的指导和支持。

**Star the repo if this project helps you! ⭐**
