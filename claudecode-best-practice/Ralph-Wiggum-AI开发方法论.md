# Ralph Wiggum - AI 开发方法论

## 什么是 Ralph Wiggum？

**Ralph Wiggum** 是一种 AI 辅助开发的方法论，其核心理念是"**无限循环 + 每次迭代使用全新的上下文**"。

这个名字来源于《辛普森一家》中的角色 Ralph Wiggum，他代表着一种"天真而无畏的坚持"精神——这正是该方法论的核心特质。

---

## 核心问题：Context Rot（上下文腐烂）

### 什么是 Context Rot？

当 AI 的上下文窗口填满了无关信息时，其性能会显著下降。这些"噪音"包括：
- 失败的代码尝试
- 错误信息
- 无关的讨论内容

### Context Rot 的三阶段演进

```mermaid
flowchart LR
    A["🟢 最佳状态\n0-50k tokens"] --> B["🟡 性能下降\n50k-100k tokens"]
    B --> C["🟠 严重退化\n100k+ tokens"]
    C --> D["🔴 Dumb Zone\n150k+ tokens"]

    style A fill:#90EE90
    style B fill:#FFD700
    style C fill:#FFA500
    style D fill:#FF6B6B
```

### The Dumb Zone（愚蠢区）

| Token 数量 | 状态 | 表现 |
|-----------|------|------|
| 0 - 50k | 🟢 最佳 | 高质量输出，逻辑清晰 |
| 50k - 100k | 🟡 良好 | 轻微退化，仍可接受 |
| 100k - 150k | 🟠 退化 | 明显下降，需要更多干预 |
| 150k+ | 🔴 Dumb Zone | 严重退化，效率极低 |

---

## Ralph 的解决方案

### 核心工作流程

```mermaid
flowchart TB
    subgraph Loop["🔄 Ralph 循环"]
        A[📖 读取 PROMPT.md] --> B[📋 读取实施计划]
        B --> C[⚡ 执行任务]
        C --> D{✅ 验证结果}
        D -->|成功| E[📝 Git Commit]
        D -->|失败/需要调整| F[🔄 更新计划]
        E --> G[🧹 清空上下文]
        F --> G
        G --> A
    end

    style A fill:#E3F2FD
    style B fill:#E8F5E9
    style C fill:#FFF3E0
    style D fill:#FCE4EC
    style E fill:#E8F5E9
    style F fill:#FFF8E1
    style G fill:#F3E5F5
```

### Ralph 的三大支柱

```mermaid
flowchart LR
    subgraph Pillars["Ralph 三大支柱"]
        P1["1️⃣ 每次迭代\n新会话"]
        P2["2️⃣ 文件化\n状态管理"]
        P3["3️⃣ 反馈循环"]
    end

    P1 --> R["🎯 持续高效输出"]
    P2 --> R
    P3 --> R

    style P1 fill:#BBDEFB
    style P2 fill:#C8E6C9
    style P3 fill:#FFCCBC
    style R fill:#FFF59D
```

#### 1. 每次迭代开启新会话
- 避免上下文腐烂
- 每次都从"干净"的状态开始
- 保持 AI 的最佳性能状态

#### 2. 文件化的状态管理
通过关键文件来保存和传递状态：

| 文件 | 用途 |
|------|------|
| `PRD/spec文件` | 定义目标、功能、成功标准 |
| `IMPLEMENTATION_PLAN.md` | 任务分解和进度追踪 |
| `progress.txt` | 自由格式的学习日志 |
| `Git历史` | 代码修改的证据链 |

#### 3. 反馈循环机制
- **TypeScript**: 类型检查提供即时反馈
- **单元测试**: 验证功能正确性
- **CI/CD**: 自动化验证流程

---

## 工作模式对比

### Human in the Loop vs Human on the Loop

```mermaid
flowchart TB
    subgraph HITL["Human IN the Loop (保姆式)"]
        H1[AI 执行一步] --> H2{人类确认}
        H2 -->|通过| H3[下一步]
        H2 -->|修改| H4[调整指令]
        H4 --> H1
        H3 --> H1
    end

    subgraph HOTL["Human ON the Loop (监督式)"]
        O1[AI 自主执行] --> O2[完成一批任务]
        O2 --> O3{人类审查}
        O3 -->|问题| O4[修正边界]
        O4 --> O1
        O3 -->|通过| O5[继续]
        O5 --> O1
    end

    style HITL fill:#E8EAF6
    style HOTL fill:#E0F2F1
```

| 模式 | 特点 | 适用场景 |
|------|------|----------|
| Human IN the Loop | 每步确认，精细控制 | 复杂决策、高风险操作 |
| Human ON the Loop | 批量执行，定期审查 | 重复任务、低风险操作 |

### AFK Mode vs Human-in-the-loop Mode

| 模式 | 描述 | 优势 |
|------|------|------|
| **AFK Mode** | 无人值守，通宵运行 | 最大化利用时间 |
| **Human-in-the-loop** | 逐迭代审查 | 更精细的控制 |

---

## 官方插件 vs 真正的 Ralph

### 关键区别

```mermaid
flowchart TB
    subgraph Plugin["官方插件方案"]
        A1[同一会话] --> A2[内部循环]
        A2 --> A3["❌ 无法解决 Context Rot"]
    end

    subgraph TrueRalph["真正的 Ralph"]
        B1[新会话] --> B2[外部循环]
        B2 --> B3["✅ 核心解决方案"]
    end

    style A3 fill:#FFCDD2
    style B3 fill:#C8E6C9
```

| 方案 | 会话模式 | 是否解决 Context Rot |
|------|----------|---------------------|
| 官方插件 | 同一会话内循环 | ❌ 否 |
| 真正的 Ralph | 每次迭代新会话 | ✅ 是 |

### Stop Hook 机制
官方插件使用的技术实现方式，通过钩子函数来控制循环的停止条件。

---

## Bash 实现示例

### 基础版本

```bash
while true; do
    cat PROMPT.md | claude-code
done
```

### 增强版本

```bash
#!/bin/bash
MAX_ITERATIONS=50
COMPLETION_SIGNAL="<DONE/>"

for i in $(seq 1 $MAX_ITERATIONS); do
    echo "=== Iteration $i ==="
    output=$(cat PROMPT.md | claude-code)
    echo "$output"

    if echo "$output" | grep -q "$COMPLETION_SIGNAL"; then
        echo "Task completed!"
        break
    fi
done
```

---

## Prompt 编写最佳实践

### 核心原则

1. **明确目标**: 清晰定义什么是"完成"
2. **状态追踪**: 使用文件记录进度
3. **自我验证**: 让 AI 自己检查结果
4. **优雅退出**: 定义明确的完成信号

### Prompt 模板结构

```markdown
# 项目目标
[描述你想要达成的目标]

# 当前状态
[从 progress.txt 读取]

# 实施计划
[从 IMPLEMENTATION_PLAN.md 读取]

# 行动指南
1. 读取上述文件了解当前状态
2. 执行下一个任务
3. 验证结果
4. 更新文件
5. 如果全部完成，输出 <DONE/>
```

---

## 任务适用性分析

### 适合 Ralph 的任务

| 任务类型 | 适用性 | 原因 |
|----------|--------|------|
| 功能开发 | ⭐⭐⭐⭐⭐ | 可分解、可验证 |
| Bug 修复 | ⭐⭐⭐⭐ | 有明确的成功标准 |
| 重构 | ⭐⭐⭐⭐ | 可通过测试验证 |
| 文档编写 | ⭐⭐⭐ | 需要较少迭代 |
| 架构设计 | ⭐⭐ | 需要更多人类判断 |

### 不适合 Ralph 的任务

- 需要大量创意的任务
- 没有明确成功标准的任务
- 需要实时交互的任务

---

## 资源链接

| 资源 | 链接 | 描述 |
|------|------|------|
| Claude Code 官方文档 | [anthropic.com](https://anthropic.com) | 官方指南 |
| Ralph 社区 | [GitHub](https://github.com) | 社区讨论 |
| GSD 方法论 | - | 类似的自动化方法 |

---

## Claude Code 实践指南

### 核心思路

Ralph Wiggum 的关键是：**每次迭代启动新会话 + 文件化状态管理**

### 实践步骤

#### 1. 创建必要的文件

在项目根目录创建以下文件：

**PROMPT.md** - 主提示文件
```markdown
# 项目目标
[描述你的项目目标]

# 行动指南
1. 读取 IMPLEMENTATION_PLAN.md 了解当前进度
2. 读取 progress.txt 了解上次执行情况
3. 执行下一个待办任务
4. 运行测试验证
5. git commit 提交更改
6. 更新 IMPLEMENTATION_PLAN.md 和 progress.txt
7. 如果全部完成，输出 <DONE/>
```

**IMPLEMENTATION_PLAN.md** - 实施计划
```markdown
# 实施计划

## 待办
- [ ] 任务1
- [ ] 任务2

## 进行中
- [ ] 任务3

## 已完成
- [x] 任务0
```

**progress.txt** - 进度日志
```markdown
# 进度日志

## 2024-01-15
- 完成了任务0
- 遇到问题：xxx
- 解决方案：xxx
```

#### 2. 手动实现 Ralph 循环

每次完成一个迭代后：
1. **关闭当前会话**（或用 `/compact` 压缩上下文）
2. **开启新会话**
3. 发送：`读取 PROMPT.md 并执行`

#### 3. Bash 自动化脚本

```bash
#!/bin/bash
# ralph.sh

MAX_ITERATIONS=50
COMPLETION_SIGNAL="<DONE/>"

for i in $(seq 1 $MAX_ITERATIONS); do
    echo "=== Ralph 迭代 $i ==="

    # 启动新会话执行任务
    output=$(claude-code --print "$(cat PROMPT.md)")
    echo "$output"

    # 检查完成信号
    if echo "$output" | grep -q "$COMPLETION_SIGNAL"; then
        echo "✅ 项目完成！"
        break
    fi

    echo "⏳ 等待 5 秒后继续..."
    sleep 5
done
```

运行：
```bash
chmod +x ralph.sh
./ralph.sh
```

#### 4. 使用 Claude Code Hooks（进阶）

在 `.claude/settings.json` 中配置：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": ["echo '文件已更新，准备下一轮迭代'"]
      }
    ]
  }
}
```

### 简化版 Ralph（推荐新手）

不需要复杂脚本，只需要：

```
1. 创建 IMPLEMENTATION_PLAN.md，列出所有任务
2. 每次会话开始时说：
   "读取 IMPLEMENTATION_PLAN.md，执行下一个任务，完成后更新文件并提交"
3. 完成后关闭会话，开新会话重复步骤2
```

### Claude Code 实践要点

| 要点 | 说明 |
|------|------|
| 🔄 新会话 | 每次迭代都从干净上下文开始 |
| 📁 状态文件 | 用文件记录进度，而非依赖记忆 |
| ✅ 验证 | 每步都要运行测试/类型检查 |
| 📝 提交 | 小步提交，便于回滚 |
| 🏁 退出信号 | 定义明确的 `<DONE/>` 标记 |

### 实践流程图

```mermaid
flowchart TB
    A[📁 创建项目文件] --> B[📝 编写 PROMPT.md]
    B --> C[📋 编写 IMPLEMENTATION_PLAN.md]
    C --> D[🚀 启动 Claude Code]

    subgraph RalphLoop["Ralph 循环"]
        D --> E[📖 读取状态文件]
        E --> F[⚡ 执行任务]
        F --> G[✅ 验证结果]
        G --> H[📝 Git Commit]
        H --> I[🔄 更新进度文件]
        I --> J{完成?}
        J -->|否| K[🧹 开启新会话]
        K --> D
        J -->|是| L[🎉 项目完成]
    end

    style A fill:#E3F2FD
    style B fill:#E8F5E9
    style C fill:#FFF3E0
    style L fill:#C8E6C9
```

---

## 写在最后

Ralph Wiggum 方法论的核心在于：

> **"天真而无畏的坚持"** — 让 AI 每次都以最佳状态面对任务，通过无限循环和清晰的状态管理，实现持续高效的开发。

记住三个关键点：
1. 🔄 **循环是新会话** — 每次都从干净的状态开始
2. 📁 **状态在文件中** — 用文件保存所有进度
3. 🔁 **反馈即动力** — 让验证驱动迭代

---

*本文档基于 Ralph Wiggum AI 开发方法论教程整理*
