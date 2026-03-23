# 一文讲清楚 Harness Engineering

> 来源：微信公众号 | 作者：蔡超谈软件
> 原文链接：https://mp.weixin.qq.com/s/TjqHm72KzNI0HNERO00ADA

---

## 核心观点

**AI 最大的问题，从来不是"不会做"，而是"每次都做得不一样"。**

如果你已经开始用 AI 写代码，你大概率经历过这种状态：
- 有时候，它非常惊艳
- 有时候，它又让人抓狂
- 你让它写一个功能，它完成了
- 你让它改一下，它开始偏离
- 你再补充一些说明，它看起来更努力，但结果却更不稳定

于是你开始不断优化 prompt：写得更详细、加更多约束、补更多上下文。但慢慢你会发现一件有点反直觉的事情：**你写得越多，它不一定做得越对。**

---

## 一、问题不在 Agent，而在"你给它的世界"

我们之所以会陷入"不断优化 prompt"的循环，是因为我们默认了一件事：AI 像一个工程师，只要你讲清楚，它就能做好。但这其实是一个误解。

### 人类工程师 vs Agent 的工作方式

| 人类工程师             | Agent                      |
| ----------------- | -------------------------- |
| 阅读 → 理解 → 设计 → 实现 | 观察 → 尝试 → 调用工具 → 获得反馈 → 修正 |
| 线性读完说明            | 不会线性读完你的说明                 |
| 建立完整的全局理解         | 不会建立完整的全局理解                |
| 长期记住规则            | 不会长期记住规则                   |

Agent 只是在当前上下文里，做一个"看起来合理的下一步"。

**这意味着一件关键的事情：决定它行为的，不是你写了什么，而是它"身处什么环境"。**

---

## 二、Harness Engineering 的核心理念

> **与其教它怎么做，不如设计一个让它自然做对的环境。**

### 从 "说什么" 到 "在什么环境里做事"

当你的 AI Agent 开始失控，问题不在模型，而在 Harness。

- **2025年**：见证了 AI Agent 的爆发
- **2026年**：发现一个残酷现实——**再强的 LLM，没有 Harness 就是"裸奔"**

### OpenAI 的实践案例

OpenAI 最近披露：
- 用 3 人小团队
- 5 个月内生成一百万行代码
- 实现 3.5 个 PR/人/天的吞吐量

**关键不是用了 GPT-5，而是他们实践了 Harness Engineering**

### Mitchell Hashimoto（HashiCorp 创始人）的洞察

> "每次 Agent 犯错，你都应该设计一个系统，让它永远不再犯同样的错误。"

---

## 三、Agentic 技术的演进阶段

| 阶段                      | 关注点          | 核心问题           | 失效场景          |
| ----------------------- | ------------ | -------------- | ------------- |
| Prompt Engineering      | 说什么          | 单次对话的指令质量      | 多轮后上下文混乱      |
| Context Engineering     | 知道什么         | 动态组装上下文        | Agent 行为不可控   |
| **Harness Engineering** | **在什么环境里做事** | **系统级约束与状态管理** | **长时任务、自主决策** |

**Harness Engineering 关注的是环境设计**——给 Agent 一个"操作系统"，让它能：
- 持久化状态
- 验证行为
- 优雅失败

---

## 四、Harness Engineering 的四大支柱

**如果把 LLM 比作 CPU，Harness 就是操作系统：**

1. **上下文治理（Context Curation）**
   - 不是塞满上下文，而是智能裁剪和恢复

2. **工具编排（Tool Orchestration）**
   - 验证参数、沙箱执行、防幻觉调用

3. **状态持久化（State Persistence）**
   - 跨会话记忆，崩溃后可恢复

4. **渐进式披露（Progressive Disclosure）**
   - 按需加载技能和权限，最小权限原则

---

## 五、实战：构建"代码自治优化"的 Harness

### 场景设定

有一个屎山 Python 项目，想让 Agent 自动完成：
1. 识别代码坏味道（长函数、魔法数字、缺少类型注解）
2. 生成优化方案并实施重构
3. 运行测试验证不破坏功能
4. 生成代码审查报告

### 目录结构设计

```
.skills/
└── code-refactor-agent/
    ├── SKILL.md              # Skill 入口，按需加载到上下文
    ├── rules/
    │   ├── python-style.md   # Python 代码规范
    │   └── refactor-patterns.md  # 重构模式库
    ├── tools/
    │   ├── analyze_code.py   # 代码分析工具
    │   ├── run_tests.sh      # 测试执行包装器
    │   └── rollback.py       # 安全回滚工具
    └── templates/
        └── refactor_plan.md  # 重构计划模板
```

### SKILL.md 核心设计原则

不同于一次性 Prompt（1000页的说明书），它采用**渐进式加载指引（一张地图）**：

```markdown
# Code Refactor Agent Skill

## 激活条件
当用户要求"优化代码"、"重构遗留代码"或"改进代码质量"时激活。

## 系统原则
1. **最小破坏原则**：每次只重构一个函数/类，确保测试通过后再继续
2. **状态持久化**：每次会话结束必须更新 `progress.json`
3. **失败熔断**：如果测试连续失败 3 次，立即停止并请求人工干预

## 工具使用规范
- 代码分析：优先使用 `analyze_code.py`，而非让 LLM 直接读文件
- 测试验证：必须通过 `run_tests.sh` 验证
- 版本控制：每次成功重构后自动提交

## 安全边界（Guardrails）
- 禁止修改 `requirements.txt` 和配置文件
- 禁止删除已有测试文件
- 遇到 `FIXME` 或 `HACK` 注释时，必须标记为需要人工审查
```

### 状态管理：progress.json

```json
{
  "session_id": "refactor-legacy-001",
  "target_file": "legacy_module.py",
  "completed": [
    {
      "function": "process_data",
      "commit": "a1b2c3d",
      "timestamp": "2026-03-20T10:00:00Z",
      "tests_passed": true
    }
  ],
  "pending": [
    "optimize_query_builder",
    "extract_constants_from_config"
  ],
  "current_focus": "optimize_query_builder",
  "attempt_count": 0,
  "last_error": null
}
```

### Agent 的自治工作流

**初始化阶段（仅执行一次）：**
1. 读取 SKILL.md 和 progress.json
2. 运行 analyze_code.py 生成问题清单
3. 写入 progress.json 制定分阶段计划

**执行阶段（循环执行，可跨会话）：**
1. 加载 progress.json 恢复状态
2. 选取下一个 pending 任务
3. 实施重构 → 运行 run_tests.sh 验证
4. 如果测试通过：git commit + 更新 progress.json
5. 如果测试失败：查看错误输出 → 重试（最多 3 次）
6. 优雅退出，保存状态供下次会话继续

---

## 六、开发者转型：从"码农"到"AI 系统架构师"

**Harness Engineering 正在重新定义开发者的角色：**

> 不再写代码，而是设计"能写代码的系统"。

---

## 关键要点总结

1. **问题本质**：AI 的问题不是"不会做"，而是"每次做得不一样"
2. **核心洞察**：决定 Agent 行为的是它"身处什么环境"，而非你写了什么
3. **三大阶段**：Prompt Engineering → Context Engineering → Harness Engineering
4. **四大支柱**：上下文治理、工具编排、状态持久化、渐进式披露
5. **实践方法**：用 SKILL.md + tools + rules + templates 构建自治系统
6. **角色转变**：开发者从写代码转变为设计"能写代码的系统"

---

## 相关资源

- 原文：[一文讲清楚 Harness Engineering](https://mp.weixin.qq.com/s/TjqHm72KzNI0HNERO00ADA)
- 作者：蔡超谈软件

---

*整理时间：2026-03-22*
