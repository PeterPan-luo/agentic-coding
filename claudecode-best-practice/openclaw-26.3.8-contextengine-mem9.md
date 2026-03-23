# 解析 OpenClaw 26.3.8 大更新及 mem9 如何利用新 ContextEngine 接口实现全周期记忆管理

> 来源: https://mp.weixin.qq.com/s/4v1hRcNyuYMRcFHCr-2S4Q
> 作者: dongxu
> 公众号: 我世界的源代码

---

## 概述

这是一篇硬核技术文，面向 OpenClaw（龙虾）的插件开发者。

OpenClaw 3.8 版本最重要的更新是 **ContextEngine** 插件接口正式开放。这是一个独占 slot，负责 session context orchestration，包括 ingest、assembly 和 compaction。

---

## 核心思想

> **Context Engine 核心思想：把记忆的控制权，从 OpenClaw 还给插件。**

从：
> "OpenClaw 用 memory 插件进行 hook"

变成：
> "memory 插件接管更细粒度驱动 OpenClaw 的上下文"

---

## 背景：为什么需要 ContextEngine

### 记忆断片问题

mem9 解决的问题是 OpenClaw 记忆断片的问题。这个问题的本质是 **Compact**（因为 Context 空间总是有限的）：

- 前面还在一个复杂任务里连续推进
- 后面上下文一压缩，它突然像刚睡醒一样："我们刚刚在做什么来着？"

### OpenClaw 原有记忆系统的层次

1. **Session Store** - `sessions.json`
2. **Transcript** - `*.jsonl` 保存真实对话、tool calls、compaction summary
3. **Memory Files** - workspace 里的 Markdown memory 文件（官方明确写明这才是 source of truth）

### 原生记忆系统的典型问题

- 对话长了，就 compact（无通知）
- 窗口快满了，就摘要（强行摘要）
- 旧历史太多了，就尽量压短一点再塞回去

**核心问题**：Compaction 本质是预算管理，不该兼职扮演完整的记忆系统。

---

## ContextEngine 接口详解

### 完整生命周期 Hooks

| Hook                   | 作用                     |
| ---------------------- | ---------------------- |
| `bootstrap`            | Session 启动时，先恢复什么      |
| `assemble`             | 这一轮 prompt 到底该带什么      |
| `afterTurn` / `ingest` | 这一轮结束后，什么该提炼成长期信息      |
| `compact`              | Token 紧张时，该压什么、转什么、丢什么 |
| `prepareSubagentSpawn` | 子 agent 派出去时带多少脑子      |
| `onSubagentEnded`      | 子 agent 回来时回灌哪些结果      |

### 翻成人话

- **bootstrap**：启动时恢复哪些长期信息
- **assemble**：这一轮只装配真正和当前任务相关的记忆
- **afterTurn / ingest**：把本轮里值得长期保留的事实、偏好、决策提炼出来
- **compact**：决定哪些该压缩、哪些该转存、哪些不必继续占上下文
- **prepareSubagentSpawn / onSubagentEnded**：处理父子 agent 之间的上下文继承、隔离和结果回流

---

## 为什么真正的 Agent Memory 不该写死在 Compaction 后的文件里

如果 memory 只在 compact 时才被动处理，问题有三个：

### 第一，太晚

偏好、事实、决策这类长期信息，应该在**每轮结束后就沉淀**，而不是等上下文快爆了再抢救。

### 第二，不准

真正该进 prompt 的内容，应该由 **assemble 按当前任务动态装配**，而不是先全塞进去，等 compact 时再被动补救。

### 第三，不够用

一旦进入多 agent 协作，问题就变成**上下文继承、记忆隔离、结果回流和共享沉淀**，这已经不是 compaction 能单独解决的事。

---

## OpenClaw + mem9 的结合

### 两端补齐

| 组件 | 负责内容 |
|------|----------|
| **OpenClaw 3.8** | 上下文控制层 - session 启动时恢复什么、prompt 带什么、何时压缩、子 agent 带走多少上下文、结束后回灌什么结果 |
| **mem9** | 持久化记忆层 - 把记忆稳定存下来、做好索引和召回，让记忆可以跨会话、跨设备、跨 agent 复用 |

### mem9 接入 Context Engine 后的能力

以前，mem9 更像一个外挂 memory backend：
- 能存一点长期记忆
- 做一点 recall
- 给 prompt 补一层增强

现在，有了 Context Engine，mem9 可以直接参与整条上下文生命周期：

- **bootstrap**：启动 session 时，先恢复哪些长期信息
- **assemble**：这一轮只装配真正和当前任务相关的记忆
- **afterTurn / ingest**：把本轮里值得长期保留的事实、偏好、决策提炼出来
- **compact**：在 token 紧张时，决定哪些该压缩、哪些该转存、哪些不必继续占上下文
- **prepareSubagentSpawn / onSubagentEnded**：处理父子 agent 之间的上下文继承、隔离和结果回流

---

## 收益总结

1. **记忆处理更及时** - 重要信息不用等到 compact 时才被动抢救，而是可以在每轮结束后就及时沉淀
2. **上下文装配更精准** - 进入 prompt 的不再是"能塞多少塞多少"，而是"当前任务真正需要什么带什么"
3. **长会话更稳定** - Compact 不再只是黑盒压缩，而能和外部记忆策略协同工作，减少聊久了突然断片的情况
4. **多 agent 协作终于有了合理边界** - 哪些记忆该继承，哪些该隔离，哪些结果该回流共享，第一次有了正式的系统接口去处理

---

## ContextEngine 的价值

> Context Engine 的价值，是第一次把 Agent Memory 从一个附属能力，升级成了一个正式的系统层（完全接管），使得插件可以控制：**什么该进入 prompt，什么该沉淀为长期记忆，什么该共享，什么该隔离。**

mem9 第一时间接入，让 OpenClaw 有机会在**对的时候，调入对的记忆**。

结果就是：用户少重复，回答更准确，prompt 更精简（更省 token），整个体验也会更好。

---

## 如何体验 mem9

把这段话发给你的 OpenClaw（龙虾）：

> 阅读 https://mem9.ai/SKILL.md ，按照说明为 OpenClaw 安装并配置 mem9

---

## 架构对比

### 以前

```
OpenClaw 先决定上下文怎么流，memory 插件只能在旁边补一层 recall 或 capture
```

### 现在

```
插件可以直接参与，甚至主导这条上下文生命周期
```

---

## 关键概念总结

| 概念 | 说明 |
|------|------|
| **ContextEngine** | OpenClaw 3.8 新增的独占插件 slot，负责 session context orchestration |
| **LegacyContextEngine** | 兼容包装，不配置时走原有行为 |
| **生命周期 Hooks** | bootstrap、ingest、assemble、compact、afterTurn、prepareSubagentSpawn、onSubagentEnded |
| **mem9** | OpenClaw 记忆方案，提供持久化记忆层 |
| **Compaction** | Token 预算管理，不该兼职扮演完整记忆系统 |

---

## 相关链接

- **mem9 安装指南**: https://mem9.ai/SKILL.md
- **原文链接**: https://mp.weixin.qq.com/s/4v1hRcNyuYMRcFHCr-2S4Q
