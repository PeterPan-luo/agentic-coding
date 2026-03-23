# 从 ReAct 到 Ralph Loop：AI Agent 的持续迭代范式

> 来源：微信公众号 | 作者：阿里云开发者
> 原文链接：https://mp.weixin.qq.com/s/K4ZUGBzT0s9RwFlaYcuHiA

---

## 痛点：AI 编程助手为何总是"半途而废"？

在使用 AI 编程工具时，开发者经常遭遇以下困境：

| 问题          | 描述                          |
| ----------- | --------------------------- |
| **过早退出**    | AI 在它认为"足够好"时就停止工作，而非真正完成任务 |
| **单次提示脆弱**  | 复杂任务无法通过一次提示完成，需要反复人工干预     |
| **重新提示成本高** | 每次手动重新引导都在浪费开发者时间           |
| **上下文断裂**   | 会话重启后，之前的所有进展和上下文全部丢失       |

**这些问题的本质是：LLM 的自我评估机制不可靠**——它会在主观认为"完成"时退出，而非达到客观可验证的标准。

---

## 解决思路：让 AI 持续工作直到真正完成

Claude Code 社区诞生了一种极简但有效的范式——**Ralph Loop**（也称 Ralph Wiggum Loop）：

```bash
while :; do
  cat PROMPT.md | claude-code --continue
done
```

### 核心思想

同一个提示反复输入，让 AI 在文件系统和 Git 历史中看到自己之前的工作成果。

- 这不是简单的"输出反馈为输入"
- 而是通过**外部状态**（代码、测试结果、提交记录）形成自我参照的迭代循环
- 技术实现依赖于 **Stop Hook 拦截机制**

---

## TL;DR / 快速开始

**Ralph Loop 让 AI 代理持续迭代直到任务完成。核心三要素：**

1. **明确任务 + 完成条件**：定义可验证的成功标准
2. **Stop Hook 阻止提前退出**：未达标时强制继续
3. **max-iterations 安全阀**：防止无限循环

### 最简示例（Claude Code）

```bash
# 安装插件
/plugin install ralph-wiggum@claude-plugins-official

# 运行循环
/ralph-loop "为当前项目添加单元测试
  Completion criteria:
  - Tests passing (coverage > 80%)
  - Output <promise>COMPLETE</promise>" \
  --completion-promise "COMPLETE" \
  --max-iterations 50
```

---

## Ralph Loop 概述

### 什么是 Ralph Loop？

Ralph Loop 是一种**自主迭代循环机制**：

1. 你给出一个任务和完成条件
2. 代理开始执行该任务
3. 当模型尝试结束时，**Stop Hook** 拦截退出动作
4. 重新注入原始任务提示
5. 创建自我参照的反馈循环

在这个循环中，模型可以：
- 读取上一次迭代改动过的文件
- 查看测试结果和 git 历史
- 据此逐步修正输出
- 直到达到完成条件或迭代上限

### Ralph 起源

**Ralph Wiggum** 名称来自《辛普森一家》的角色，象征"反复迭代、不放弃"的精神。

核心机制不是模型自行创造循环，而是 **Stop Hook** 在模型尝试退出时拦截，并重新注入 prompt，从而形成"自我参照反馈"。

---

## 核心原理：与传统智能体循环的对比

### 智能体的通用定义

智能体被定义为"在循环中运行工具以实现目标的 LLM 系统"，强调三个关键属性：

1. **LLM 编排推理能力**：根据观察结果进行推理和决策
2. **工具集成的迭代能力**：调用外部工具并基于输出调整行为
3. **最小化人工监督的自主性**：在有限指导下自主完成任务

### ReAct（Reason + Act）模式

遵循"**观察 → 推理 → 行动**"的节奏。

**优势**：动态适应性——遇到不可预见的工具输出时，可在当前上下文中即时修正。

**局限**：受限于 LLM 的自我评估能力。如果 LLM 产生幻觉认为任务已完成，系统就会提前停止。

### Plan-and-Execute 模式

将任务分解为静态的子任务序列，由执行器依次完成。

**优势**：处理长程任务时更具结构性。

**局限**：对环境变化的适应度较低，如果某步失败，整个计划往往崩溃。

### Ralph 循环的"外部化"范式

**打破依赖 LLM 自我评估的局限性：**

1. 当智能体试图退出时，Stop Hook 截断退出信号
2. 外部控制脚本扫描输出结果
3. 如果未发现预定义的"完成承诺"，重新加载原始提示词
4. 开启新一轮迭代

**本质是强制性的——不依赖智能体的主观判断，而是依赖外部验证。**

### 对比总结

| 模式                   | 特点                          | 适用场景         |
| -------------------- | --------------------------- | ------------ |
| **Agent Loop**       | 通用决策型，动态调整操作                | 需要灵活决策的场景    |
| **ReAct**            | 动态适应性强                      | 需要即时修正的场景    |
| **Plan-and-Execute** | 结构化任务分解                     | 长程结构化任务      |
| **Ralph Loop**       | refine-until-done 模式，外部强制控制 | 可验证任务的持续迭代修正 |

---

## Stop-hook 拦截机制

Ralph 循环的技术优雅之处在于它如何利用现有开发工具链（Bash、Git、Linter、Test Runner）构建闭环反馈系统。

### 工作原理

```
常规循环：工具输出 → 作为下一步推理参考
Ralph循环：工具输出 → 成为决定循环是否存续的"客观事实"
```

通过 `hooks/stop-hook.sh` 脚本捕获智能体的退出意图：
- 如果没有输出指定的承诺标识（如 `<promise>COMPLETE</promise>`）
- 停止钩子会阻止正常会话结束
- 强迫 LLM 面对：只要没有达到客观成功标准，就无法"下班"

---

## 状态持久化与记忆管理

### 解决上下文腐烂问题

**上下文腐烂（Context Rot）**：随着对话轮次增加，LLM 对早期指令的注意力和精确度线性下降。

**Ralph 的解决方案**：刷新上下文
- 每一轮循环是全新会话
- 智能体不再从臃肿的历史记录中读取状态
- 直接通过文件读取工具扫描项目结构和日志
- 将"状态管理"从 LLM 内存转移到硬盘（文件系统）

### 核心持久化组件

| 文件             | 作用                           |
| -------------- | ---------------------------- |
| `progress.txt` | 追加形式日志，记录每次迭代的尝试、遇到的坑、已确认的模式 |
| `prd.json`     | 结构化任务清单，完成后标记 `passes: true` |
| Git 提交记录       | 每步成功后提交，提供版本回滚和变更差分          |

### 文件结构

```
scripts/ralph/
├── ralph.sh          # 主循环脚本
├── prompt.md         # 每次迭代的提示
├── prd.json          # 任务清单
└── progress.txt      # 进度日志
```

### ralph.sh 示例

```bash
#!/bin/bash
set -e

MAX_ITERATIONS=${1:-10}
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

echo "🚀 Starting Ralph"

for i in $(seq 1 $MAX_ITERATIONS); do
  echo "═══ Iteration $i ═══"
  OUTPUT=$(cat "$SCRIPT_DIR/prompt.md" \
    | amp --dangerously-allow-all 2>&1 \
    | tee /dev/stderr) || true

  if echo "$OUTPUT" | grep -q "<promise>COMPLETE</promise>"; then
    echo "✅ Done!"
    exit 0
  fi
  sleep 2
done

echo "⚠️ Max iterations reached"
exit 1
```

### prompt.md 示例

```markdown
# Ralph Agent Instructions

## Your Task
1. Read `scripts/ralph/prd.json`
2. Read `scripts/ralph/progress.txt` (check Codebase Patterns first)
3. Check you're on the correct branch
4. Pick highest priority story where `passes: false`
5. Implement that ONE story
6. Run typecheck and tests
7. Update AGENTS.md files with learnings
8. Commit: `feat: [ID] - [Title]`
9. Update prd.json: `passes: true`
10. Append learnings to progress.txt

## Stop Condition
If ALL stories pass, reply:
<promise>COMPLETE</promise>
Otherwise end normally.
```

### prd.json 示例

```json
{
  "branchName": "ralph/feature",
  "userStories": [
    {
      "id": "US-001",
      "title": "Add login form",
      "acceptanceCriteria": [
        "Email/password fields",
        "Validates email format",
        "typecheck passes"
      ],
      "priority": 1,
      "passes": false,
      "notes": ""
    }
  ]
}
```

---

## Ralph Loop 最佳实践

### 技巧 1：理解 Ralph 是一个循环

AI 编程的演进阶段：

| 阶段             | 特点          | 局限           |
| -------------- | ----------- | ------------ |
| **Vibe 编程**    | 让 AI 写代码不检查 | 速度快，但质量差     |
| **规划模式**       | 编码前先规划      | 受限于单个上下文窗口   |
| **多阶段计划**      | 分解为多个阶段     | 需要持续人工参与     |
| **Ralph Loop** | 循环运行相同提示    | 自主选择任务，持续到完成 |

### 技巧 2：从 HITL 开始，然后转向 AFK

| 模式             | 说明                |
| -------------- | ----------------- |
| **AFK（离开键盘）**  | 设置运行后离开，完成后回来     |
| **HITL（人在回路）** | 观察一切，需要时介入，类似结对编程 |

**建议**：从 HITL 开始学习和优化提示，一旦提示稳定，转向 AFK。

### 技巧 3：定义范围

**核心原则**：必须定义明确可机器验证的完成条件。

推荐使用结构化的 `prd.json`：
- PRD 既是范围定义，也是进度跟踪器
- Ralph 在完成时将 `passes` 标记为 `true`

### 技巧 4：跟踪 Ralph 的进度

通过 `progress.txt` 和 `prd.json`：
- 读取已完成的工作和学到的代码库模式
- 了解待办任务和优先级
- 追加本次迭代的进度和学到的模式

**最佳实践**：
- 在 `progress.txt` 顶部维护"代码库模式"部分
- 每次迭代只处理一个任务
- 记录遇到的坑和解决方案

### 技巧 5：使用反馈循环

在 Ralph 提示中明确要求运行反馈循环：

```markdown
在每次迭代中：
1. 实现功能
2. 运行类型检查：`tsc --noEmit`
3. 运行测试：`npm test`
4. 运行 Linter：`npm run lint`
5. 只有在所有检查通过后才提交
```

### 技巧 6：小步迭代

每次迭代应该：
- 完成一个功能
- 运行反馈循环
- 提交代码

**好处**：
- 更容易调试
- 更好的 Git 历史
- 更快的反馈周期

### 技巧 7：优先处理高风险任务

优先级顺序：
1. 架构决策和核心抽象
2. 模块之间的集成点
3. 未知的未知和探索性工作
4. 标准功能和实现
5. 抛光、清理和快速胜利

### 技巧 8：明确定义软件质量

在 `AGENTS.md` 或 Ralph 提示中明确质量标准：

```markdown
## 代码质量标准
这是生产代码库。请遵循：
- 使用 TypeScript 严格模式，禁止 any 类型
- 每个函数都需要单元测试
- 遵循现有的文件结构和命名约定
- 提交前必须通过所有 lint 和类型检查

优先级：可维护性 > 性能 > 快速交付
```

### 技巧 9：使用 Docker 沙箱

```bash
docker sandbox run claude
```

在容器内运行，项目目录被挂载但其他内容隔离。

### 技巧 10：控制成本

**成本估算指南（Claude 3.5 Sonnet）**：

| 任务规模 | 迭代次数 | 预估成本 |
|----------|----------|----------|
| 小任务 | 5-10 | $5-15 |
| 中等任务 | 20-30 | $15-50 |
| 大型任务 | 30-50 | $50-150 |

### 技巧 11：替代循环类型

| 循环类型 | 用途 |
|----------|------|
| **测试覆盖率循环** | 迭代直到覆盖率达到目标 |
| **重复代码循环** | 识别克隆，重构为共享实用程序 |
| **Linting 循环** | 逐个修复 Linting 错误 |
| **熵循环** | 扫描代码异味并清理 |

---

## 实践建议

### 明确完成标准

**推荐格式**：
```
完成条件：
- 所有测试通过
- 构建无错误
- Lint 结果清洁
- 明确输出标记（如 <promise>COMPLETE</promise>）
- 测试覆盖率 > 80%
```

**避免模糊标准**：如"让它好看一点"

### 安全机制和资源控制

```bash
/ralph-loop "Task description" --max-iterations 30 --completion-promise "DONE"
```

**建议迭代次数**：
- 小任务：5-10 次
- 中等任务：20-30 次
- 大型任务：30-50 次

### 场景适用性

**✅ 适合场景：**
- TDD 开发：写测试 → 跑失败 → 改代码 → 重复直到全绿
- Greenfield 项目：定义好需求，过夜执行
- 有自动验证的任务：测试、Lint、类型检查
- 代码重构：机械化重构、大规模测试迁移
- 测试迁移：从 Jest 到 Vitest 等框架迁移

**❌ 不适合场景：**
- 需要主观判断或人类设计抉择
- 没有明确成功标准的任务
- 整体策略规划和长期决策
- 成本敏感场景

---

## 框架和工具实现

| 框架/工具                      | 说明                    |
| -------------------------- | --------------------- |
| **LangChain / DeepAgents** | `--ralph` 模式支持        |
| **Kimi-cli**               | `loop_control` 控制循环行为 |
| **AI SDK (JavaScript)**    | `RalphLoopAgent` 精细控制 |
| **Claude Code**            | `/ralph-loop` 命令      |

---

## 结论

**Ralph Loop 是一种以持续迭代修正为中心的 agent 运行范式：**

1. 通过 **Stop Hook** 和**明确完成条件**使代理不再轻易退出
2. 与一般意义上的 agent loop 并不矛盾
3. 在特定类型任务（可验证目标条件）下是一种强化迭代模式
4. 适当理解二者的适用边界，能帮助开发者更合理选择架构和控制策略

---

## 参考资料

- https://www.aihero.dev/tips-for-ai-coding-with-ralph-wiggum
- https://github.com/muratcankoylan/ralph-wiggum-marketer/
- https://github.com/frankbria/ralph-claude-code
- https://github.com/anthropics/claude-code/blob/main/plugins/ralph-wiggum/README.md

---

*整理时间：2026-03-22*
