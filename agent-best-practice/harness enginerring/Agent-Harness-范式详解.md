# Agent Harness 范式详解

> 来源：小红书 | 作者：草莓师姐
> 原文链接：https://www.xiaohongshu.com/explore/69bbe3c8000000002202a22d

---

## 概述

本文详细解析 **Harness Engineering** 的核心概念、实现方法和最佳实践。Harness Engineering 是 AI Agent 开发中的关键范式，它解决了 LLM Agent 在复杂任务中"每次做得不一样"的根本问题。

---

## 一、三层工程概念的嵌套关系

### 层级结构

```
┌─────────────────────────────────────────────┐
│           Harness Engineering               │
│  构建可运行、可纠错、可追溯的系统环境            │
│  ┌───────────────────────────────────────┐  │
│  │        Context Engineering             │  │
│  │    构建关键时刻的上下文视野               │  │
│  │    ┌─────────────────────────────┐    │  │
│  │    │     Prompt Engineering      │    │  │
│  │    │  明确任务目标与输入表达        │    │  │
│  │    └─────────────────────────────┘    │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### 各层核心职责

| 层级                      | 核心职责               | 关键问题       |
| ----------------------- | ------------------ | ---------- |
| **Prompt Engineering**  | 明确任务目标与输入表达        | "怎么说清楚"    |
| **Context Engineering** | 构建关键时刻的上下文视野       | "知道什么"     |
| **Harness Engineering** | 构建可运行、可纠错、可追溯的系统环境 | "在什么环境里做事" |

### 包含关系

**Prompt ⊂ Context ⊂ Harness**

---

## 二、Prompt Engineering：基础层

### 核心模块

1. **角色设定与能力边界**
2. **任务目标与验收标准**
3. **输入格式与输出约束**

### 局限性

- 单次对话的指令质量优化
- 多轮后上下文容易混乱
- 无法解决 Agent 行为不可控问题

---

## 三、Context Engineering：中间层

### 核心模块

1. **动态上下文组装**
2. **检索增强（RAG）**
3. **多轮对话管理**

### 局限性

- 动态组装上下文
- 但 Agent 行为仍然不可控
- 长时任务容易失败

---

## 四、Harness Engineering：顶层系统设计

### 核心定义

> **与其教它怎么做，不如设计一个让它自然做对的环境。**

Harness Engineering 关注的是**系统级约束与状态管理**，给 Agent 一个"操作系统"。

### 核心三步骤

1. **划定边界（Boundary）**
   - 明确 Agent 可操作的范围
   - 设定不可逾越的安全边界

2. **沉淀隐性知识（Tacit Knowledge）**
   - 将项目特有知识显性化
   - 建立可复用的知识库

3. **配置工具（Tools）**
   - 限制 Agent 可用工具集
   - 确保工具调用可追溯

### 三大关键能力

让 Agent 能够：
- **持久化状态**：跨会话记忆，崩溃后可恢复
- **验证行为**：每次行动都有反馈
- **优雅失败**：遇到问题能安全回退

---

## 五、上下文窗口利用率：Smart Zone vs Dumb Zone

### 核心洞察

![Smart Zone vs Dumb Zone](05-bottleneck.webp)

| 区间 | 上下文利用率 | 表现 |
|------|-------------|------|
| **Smart Zone** | < 40% | 高效执行，逻辑清晰 |
| **Dumb Zone** | > 40% | 性能急剧下降，幻觉增加 |

### 关键发现

**上下文窗口不是越大越好，利用率超过 40% 后，模型表现急剧下降。**

这就是为什么 Harness Engineering 需要通过**渐进式披露**和**状态外化**来控制上下文负载。

---

## 六、为什么需要 Harness Engineering？

### 模型能力已非核心瓶颈

![Why Harness Engineering](04-why-need.webp)

### Agent 失败模式

| 失败模式 | 描述 | 后果 |
|----------|------|------|
| **One-shotting** | 试图一次性完成所有任务 | 复杂任务必然失败 |
| **过早宣布胜利** | 主观认为完成，未验证 | 任务实际未完成 |
| **上下文腐烂** | 长对话后指令遗忘 | 行为偏离预期 |

### 实验证据

| 实验 | 基线 | 优化后 | 提升 |
|------|------|--------|------|
| **Can.ac** (Grok Code Fast 1) | 6.7% | 68.3% | **10x** |
| **LangChain** (Terminal Bench 2.0) | 基线 | +13.7 | **显著** |

---

## 七、Harness Engineering 的四大支柱

![Four Pillars](06-four-pillars.webp)

### 1. Context Architecture（上下文架构）

![Context Architecture](07-context-architecture.webp)

**核心要素**：
- **AGENTS.md**：约 100 行的入口文件，作为地图
- **三层体系**：入口 → 索引 → 详细文档
- **渐进式披露**：按需加载，避免上下文过载

**原则**：给 Agent 一张地图，而不是一本 1000 页的说明书。

### 2. Agent Specialization（Agent 专业化）

![Agent Specialization](08-agent-specialization.webp)

**核心原则**：
- **角色分工**：不同 Agent 负责不同任务
- **工具受限**：每个 Agent 只能访问特定工具
- **保持在 Smart Zone**：通过限制范围确保高效

**实践**：
- 代码审查 Agent：只读权限 + linter 工具
- 测试 Agent：测试框架 + 覆盖率工具
- 重构 Agent：特定文件 + 验证脚本

### 3. Persistent Memory（持久化记忆）

![Persistent Memory](09-persistent-memory.webp)

**核心组件**：
- **进度文件**：`progress.json` 记录任务状态
- **Git 日志**：版本控制作为外部记忆
- **JSON 状态**：结构化状态管理

**示例 `progress.json`**：
```json
{
  "session_id": "refactor-001",
  "completed": ["task-1", "task-2"],
  "pending": ["task-3", "task-4"],
  "current_focus": "task-3",
  "last_error": null
}
```

### 4. Structured Execution（结构化执行）

![Structured Execution](10-structured-execution.webp)

**执行流程**：
```
理解 → 规划 → 执行 → 验证 → 检查点
  ↑                              │
  └──────────────────────────────┘
```

**关键机制**：
- **理解→规划**：先分析再行动
- **执行→验证**：每步都有反馈
- **检查点**：定期保存状态

---

## 八、代码仓库知识存储布局（OpenAI 实践）

### 核心原则

> **要给 Codex 的是一张地图，而不是一本 1,000 页的说明书。**

### 为什么大指令文件会失败

| 问题 | 说明 |
|------|------|
| **情境是稀缺资源** | 巨大指令文件挤掉任务、代码和相关文档 |
| **过多指导反而无效** | 当一切都"重要"时，一切都不重要 |
| **立即腐烂** | 庞杂手册变成陈旧规则的坟场 |
| **难以核实** | 单个 blob 不适合机械检查，漂移不可避免 |

### 渐进式披露架构

```
代码仓库根目录/
│
├── AGENTS.md                    # 入口文件（约 100 行）
│   ├── 内容目录/地图
│   └── 指向 → docs/ 目录
│
├── docs/                        # 结构化知识库
│   ├── design/                  # 设计文档（编目和索引）
│   │   ├── README.md           # 设计文档索引
│   │   ├── feature-001.md      # 功能设计文档
│   │   └── feature-002.md
│   │
│   ├── architecture/            # 架构文档（域和包分层）
│   │   ├── README.md           # 架构文档索引
│   │   ├── domain-layers.md    # 业务域分层说明
│   │   └── dependencies.md     # 依赖关系图
│   │
│   ├── plans/                   # 执行计划（进度和决策日志）
│   │   ├── README.md           # 计划索引
│   │   ├── sprint-001.md       # 冲刺计划
│   │   └── decisions.md        # 决策日志
│   │
│   └── tech-debt/               # 技术债务追踪
│       ├── README.md           # 债务索引
│       └── backlog.md          # 待处理清单
│
├── .claude/                     # Claude Code 配置
│   ├── CLAUDE.md               # Claude 指令文件
│   └── skills/                 # 技能模块
│
└── scripts/                     # 工具脚本
    └── ralph/                   # Ralph Loop 配置
        ├── ralph.sh            # 主循环脚本
        ├── prompt.md           # 提示模板
        ├── prd.json            # 任务清单
        └── progress.txt        # 进度日志
```

### AGENTS.md 示例结构

```markdown
# 项目名称 - Agent 指南

## 快速开始
简要说明如何开始工作

## 项目结构
目录结构概述和各目录用途

## 核心概念
- 架构模式
- 关键抽象
- 设计原则

## 开发规范
- 代码风格
- 命名约定
- 测试要求

## 知识库索引
- [设计文档](./docs/design/README.md)
- [架构文档](./docs/architecture/README.md)
- [执行计划](./docs/plans/README.md)
- [技术债务](./docs/tech-debt/README.md)

## 黄金原则
1. 倾向使用共享实用程序包
2. 验证边界或依赖类型化 SDK
3. ...
```

### 知识库管理机制

**严格执行**：
- **专职 linter**：验证知识库格式和完整性
- **CI 作业**：验证知识库更新状况
- **"doc-gardening" 智能体**：定期扫描过时文档并发起修复 PR

### 从智能体的视角

> 在运行时无法在情境中访问的任何内容都是不存在的。
> 存储在 Google Docs、聊天记录或人们头脑中的知识都无法被系统访问。

**代码仓库本地的、已版本化的工件就是它所能看到的全部。**

### 取舍原则

| 倾向选择 | 原因 |
|----------|------|
| 可完全内化于仓库的依赖 | 智能体可推理 |
| "枯燥"的技术 | 可组合性、API 稳定性、训练集表现好 |
| 重新实现功能子集 | 比绕过不透明上游行为更便宜 |

---

## 九、最佳实践总结

### 核心原则

1. **最小破坏原则**：每次只改动一小部分
2. **状态持久化**：每步都保存进度
3. **失败熔断**：连续失败 N 次后请求人工干预
4. **渐进式披露**：按需加载上下文

### 目录结构示例

```
.skills/
└── code-refactor-agent/
    ├── SKILL.md              # 入口文件（地图）
    ├── rules/
    │   ├── python-style.md   # 代码规范
    │   └── refactor-patterns.md
    ├── tools/
    │   ├── analyze_code.py
    │   ├── run_tests.sh
    │   └── rollback.py
    └── templates/
        └── refactor_plan.md
```

### SKILL.md 设计要点

```markdown
# Skill 入口

## 激活条件
明确说明何时激活此 Skill

## 系统原则
1. 最小破坏原则
2. 状态持久化
3. 失败熔断

## 工具使用规范
- 优先使用专用工具
- 每步验证

## 安全边界
- 禁止修改 X
- 遇到 Y 必须人工介入
```

---

## 十、关键要点速查表

| 概念 | 定义 | 关键实践 |
|------|------|----------|
| **Prompt Engineering** | 明确任务目标与输入表达 | 角色设定、验收标准 |
| **Context Engineering** | 构建上下文视野 | RAG、多轮管理 |
| **Harness Engineering** | 系统级环境设计 | 四大支柱 |
| **Smart Zone** | 上下文利用率 < 40% | 渐进式披露 |
| **AGENTS.md** | 约 100 行入口文件 | 地图而非说明书 |
| **Persistent Memory** | 跨会话记忆 | progress.json、Git |

---

## 十一、开发者角色转变

> **不再写代码，而是设计"能写代码的系统"。**

### 传统开发者 → AI 系统架构师

| 传统职责 | 新职责 |
|----------|--------|
| 编写代码 | 设计环境 |
| 调试代码 | 明确意图 |
| Code Review | 构建反馈回路 |
| "再努力一点" | "还需要什么能力？" |

---

## 相关资源

- 小红书原文：[大模型笔记｜Harness Engineering详解](https://www.xiaohongshu.com/explore/69bbe3c8000000002202a22d)
- 作者：草莓师姐
- 本目录图片：[./harness-engineering-images/](./harness-engineering-images/)

---

## 相关文章

本目录下还有以下相关文章：

1. [一文讲清楚 Harness Engineering](一文讲清楚Harness-Engineering.md) - 概念解析
2. [OpenAI：Harness Engineering](OpenAI-Harness-Engineering构建智能体驱动的软件工程.md) - OpenAI 实践
3. [从 ReAct 到 Ralph Loop](从ReAct到Ralph-Loop-AI-Agent持续迭代范式.md) - 迭代范式
4. [工程知识引擎](工程知识引擎-Harness-Engineering体系下的工程知识底座.md) - 阿里云实践
5. [YC总裁开源 AI 工程团队 gstack](YC总裁开源AI工程团队gstack.md) - Garry Tan 实践

---

*整理时间：2026-03-22*
