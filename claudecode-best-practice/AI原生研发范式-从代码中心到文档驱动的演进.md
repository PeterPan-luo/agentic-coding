# AI 原生研发范式：从"代码中心"到"文档驱动"的演进

> 原文来源：阿里云开发者
> 作者：无岳

## TL;DR 核心要点

### 三大痛点

1. **上下文腐烂 (Context Decay)**：对话越长，AI 注意力越分散，代码质量下降；新建对话丢失上下文
2. **审查瘫痪 (Review Paralysis)**：AI 能快速生成上万行代码，人类无法逐行审查，导致"不敢合并"或"盲目合并"
3. **维护断层 (Maintenance Gap)**：后期维护时，人看不懂 AI 生成的代码，新 AI 也缺乏背景知识

### 核心解决方案：SDD (Spec-Driven Development)

SDD 不是传统文档的复辟，而是 **Vibe Coding 的"存档点"**。它用文档锚点锁定上下文，让你在"Rerolling over debugging"时拥有稳定的"种子"。

---

## 落地版本选择

| 版本                     | 适用场景               | 特点                                               |
| ---------------------- | ------------------ | ------------------------------------------------ |
| **Lite 版 (Vibe Mode)** | 个人开发、原型验证、极速迭代     | 零侵入、无痛回滚，仅需一份 `Task_Spec`                        |
| **标准版 (Team Mode)**    | 多人协作、复杂业务逻辑、长期维护项目 | 完整的 Requirements → Interface → Implementation 链路 |

### 30 分钟快速上手 (Lite 版)

1. **0-3min (Initialization)**：给 AI "家规/约束/口径"，让它复述确认
2. **3-10min (Research)**：给大模型上下文和需求，产出 Spec 文档，你 Sign-off
3. **10-15min (Plan)**：让大模型按 Spec 规划步骤并更新到文档
4. **15-25min (Execute)**：按 Spec 描述分步写代码 + 最小单测
5. **25-30min (Review)**：新对话/换模型审查 Spec + Diff，人工 Review 后上线

---

## SDD 核心理念

### 文档是 AI 之间的"通信协议"

- 人把模糊意图明确成可验证的规范 (Spec)
- AI 读取 Spec 生成代码、测试、变更说明
- 另一 AI 以 Spec 为准绳进行 Review
- 通过"以 Spec 为准"的闭环，减少口头沟通失真

### 五个直接收益

1. **解决上下文丢失**：Spec 作为稳定锚点，任务可随时恢复
2. **AI 起草，人类 Review**：人专注于正确性与决策
3. **角色边界清晰**：PM 看需求 Spec，前后端看接口 Spec，QA 看试验 Spec
4. **解耦模型与工具**：Spec 让产能可迁移
5. **信心锚点**：SDD 文档是唯一能完全掌控的真理

---

## RIPER 工作流 (The RIPER Cycle)

### 初始化 (Initialization) —— 装载大脑

**通用启动指令 (System Prompt)**：
```
# Role
You are a Senior Engineer following the "Spec-Driven Development" protocol.

# Workflow Rules
1. Context First: Before coding, ALWAYS check if a relevant Spec file exists in `docs/`.
2. No Hallucinations: If the user request contradicts the Spec, STOP and ask for clarification.
3. Update Loop: If you change the code logic, suggest updates to the corresponding Spec file immediately.

# File Structure Strategy
- Use `01_requirements.md` for User Stories.
- Use `02_interface.md` for Tech Stack & Data Structures.
- Use `03_implementation.md` for detailed Logic/Prompts.
```

### Step 1: Research (调研与意图锁定)

- 让 AI 阅读并复述需求
- 澄清边界：涉及哪些业务领域？需要参考哪些现有代码？
- 产出：Requirement Spec (需求意图)

### Step 2: Innovate (设计与推演)

- **禁止写代码**，进行"审讯游戏"
- 生成草案：让 AI 整理《技术实施草案》(HLD)
- 强制互问互答：问"还有没有更好的方案？这样做的坏处是什么？"
- 产出：Design Spec (设计/技术规格书)

### Step 3: Plan (规划与契约)

- 明确物理路径：要修改哪些文件？要新增哪些方法和类？
- Mock 数据：先定义好接口的 Request/Response 示例
- 认知对齐：确保 AI 真正理解逻辑
- 产出：Implementation Spec (详细实施/接口文档)

### Step 4: Execute (执行与编码)

- 分步指令：不要一次生成大量代码
- 实时自检：每做完一步让 AI 总结
- 人工干预：发现跑偏立刻暂停，回滚后重试
- 硬性门禁：Lint Check、Compile Check

### Step 5: Review (验收与对齐)

- **New Chat / New Model**：换对话窗口甚至换模型
- 法医式审查：把 Spec 文档和 Git Diff 喂给新 AI
- 旁观者视角：不要问"你觉得对吗"，要问"专家会指出哪些隐患"
- 硬性门禁：Automated Tests、Interface Contract

### L.A.F.R. 故障排查协议

1. **Locate (定位)**：投喂 Spec + 相关代码 + 报错日志
2. **Analyze (分析)**：判断是"执行层错误"还是"设计层错误"
3. **Fix (修复)**：代码错→生成补丁；文档错→先改文档再生成代码
4. **Record (留痕)**：更新 SKILL.md，防止下次复发

---

## 文档结构规范

```
docs/
├── specs/
│   └── feature-001-checkin/       # 一个 feature 一个目录
│       ├── 00_context.md          # 可选：业务背景/现状/约束
│       ├── 01_requirement.md      # 需求意图（PM/业务/Owner）
│       ├── 02_interface.md        # 接口契约（前后端协议）
│       ├── 03_implementation.md   # 实施细节（AI Coder 执行指令）
│       └── 04_test_spec.md        # 测试策略与用例（QA）
├── decisions/
│   ├── AI_CHANGELOG.md            # 决策与变更日志
│   └── ADR-xxxx.md                # 可选：重大架构决策记录
├── skills/
│   └── SKILL.md                   # 团队规则库/"家规"
└── logs/
    └── ai-review-reports/         # 每次 Review 报告归档
```

### 四类核心文档

#### A. Requirement Spec (01_requirement.md)

- 背景 (Context)
- 目标 (Goals)
- 范围 (In Scope / Out of Scope)
- 验收标准 (Acceptance Criteria, AC) - **必须可验证**
- 约束 (Constraints)
- 风险与灰度 (Risks & Rollout)

#### B. Interface Spec (02_interface.md)

- 总览：鉴权方式、幂等要求、错误码规范
- Endpoint：路径、方法、说明
- Request/Response：字段表/Schema
- Error Codes：错误码、含义、触发条件
- Examples：成功/失败示例

#### C. Implementation Spec (03_implementation.md)

- 目标复述
- 变更范围：要改哪些文件/模块（带路径）
- 数据变更：表结构/索引/迁移
- 核心流程：伪代码/步骤
- 关键校验与异常
- 分步执行计划
- 回滚与兼容

#### D. Test Spec (04_test_spec.md)

- 测试范围
- 测试策略
- 用例列表
- 数据准备
- 回归影响

---

## 团队协作 SOP

### 技术铁三角协作闭环

| 阶段 | 角色 | 动作 |
|------|------|------|
| 后端作为定义者 | 后端 | 先产出契约（技术文档、接口文档） |
| 并行开发 | 前端 | 基于接口文档生成 TypeScript 类型、Mock Server |
| 并行开发 | 测试 | 基于需求+接口生成测试用例、自动化脚本 |
| 交付与归档 | 全员 | 提交代码时附带实施总结，项目结束后归档所有文档 |

### 文档的"双态"生命周期

| 状态 | 阶段 | 特点 |
|------|------|------|
| **热数据** | 开发期 | 文档是草稿纸，无需实时同步 |
| **冷数据** | 归档期 | 精简后上传知识库，成为团队资产 |

---

## 基础设施与资产沉淀

### 团队的"第二大脑" (The Skill Store)

在项目根目录维护 `.cursorrules` 文件或 `docs/skills/SKILL.md`：

```markdown
# 技术偏好
本项目使用 Java 17，优先使用 Record 类，禁止使用 Lombok。

# 业务铁律
所有涉及金额的字段，数据库必须用 Decimal(19,4)，Java 必须用 BigDecimal。

# 测试规范
单元测试必须使用 JUnit 5，且必须覆盖空指针异常。
```

### 错误即规则 (Error to Rule)

- 传统模式：出现 Bug → 修代码 → 提交 → 下次还敢
- SDD 模式：出现 Bug → 修 Skill → 让 AI 重新生成代码

---

## 风险防范

### 数据安全分级

| 级别 | 类型 | 策略 |
|------|------|------|
| C3 | 高敏感/核心代码 | 严禁喂给外部大模型，使用私有化部署 |
| C1/C2 | 通用逻辑/工具 | 大胆使用最先进的外部模型 |

### 幻觉识别

- 如果 AI 调用了一个你没见过的库函数，**90% 是幻觉**
- 强制 AI 提供代码的出处或官方文档链接
- **看不懂的代码就不要用**

### 责任归属

**谁 Sign-off 文档，谁 Sign-off 代码，谁就对 Bug 负责。**

---

## 金句摘录

> "如果修复太慢，就重生成。" — Vibe Coding 宣言
>
> "但重生成的前提是：Spec 是准确的。否则重生成就是抽奖。"

> "下一个编程语言应该是直接给 AI 设计的，让 AI 可以高效创作。我建议命名为 Machine Done（机器完成），后缀名就叫 .md。"

> "SDD 实际上是 Vibe Coding 的'安全带'——它极轻，但能让你在高速飙车时，始终不偏离轨道。"

> "代码会过时，工具会迭代，模型会换代。但你对业务的理解、对架构的审美、以及驾驭 AI 的能力，将是你在这个时代最坚固的护城河。"

---

## 关键洞察

1. **SDD 不是"写更多文档"，而是"写对地方"**：文档只写到能驱动实现与验收的程度
2. **Spec 是 AI 的执行指令集**：能直接喂给 AI 生成代码/测试/评审
3. **让 AI 做执行，人做决策**：人从"复读机"和"搬运工"中解放出来
4. **文档是跨角色的通用字节码**：前端看不懂后端的 Java，但所有 AI 都能看懂 Markdown
5. **积累"如何让 AI 写出好代码"的知识**：这才是团队的核心资产

---

*整理时间：2026-03-09*
