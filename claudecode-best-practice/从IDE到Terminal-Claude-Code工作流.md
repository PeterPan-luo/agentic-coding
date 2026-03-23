# 从IDE到Terminal：适合后端宝宝体质的Claude Code工作流

> 来源：得物技术 | 作者：羊羽
> 原文：https://mp.weixin.qq.com/s/x9wUAM6QI1Ogv2B0biawbg

## 目录

- [一、背景](#一背景)
- [二、工具选型](#二工具选型)
  - [1. Claude Code CLI](#1claude-code-cli)
  - [2. 快速切换模型](#2快速切换模型)
- [三、开发环境](#三开发环境)
  - [1. 多屏协作](#1多屏协作)
  - [2. GUI/TUI衔接](#2guitui衔接)
- [四、多Agent协作](#四多agent协作)
  - [1. 主从架构](#1主从架构)
  - [2. 规范驱动开发(SDD)](#2规范驱动开发sdd)
- [五、CC拓展](#五cc拓展)
  - [1. 命令(command)](#1命令command)
  - [2. 技能(skill)](#2技能skill)
  - [3. 子代理(subAgent)](#3子代理subagent)
  - [4. MCP](#4mcp)
  - [5. 钩子(hook)](#5钩子hook)
  - [6. 插件(plugin)](#6插件plugin)
- [六、CC技巧](#六cc技巧)
- [七、总结](#七总结)

---

## 一、背景

之前对 AI 编程一直是观望态度，但是部门最近在做 AI 辅助编程 POC，有幸成为 POC 用户，用上了高级编程模型。尽管自认为是一个在代码上很挑剔的人，但是试了下感觉居然还可以（Go、React）！

既然尝到甜头了，是时候好好地研究研究，沉淀一套自己的工作流、方法论，解放生产力，顺应潮流努力成为 AI 时代的受益者。

新的开发范式需要搭建新的开发环境和匹配自己开发习惯的工作流，这就像刚学编程那会，需要挑一个自己喜欢的 IDE、熟悉 IDE 快捷键和优化 IDE 设置一样。

---

## 二、工具选型

### 两个基础认知

1. **AI 辅助编程工具由脑和手两部分组成**
   - 脑是外接的大模型 API
   - 手是各个产品调教的提示词和内部工作流
   - 【脑】决定了工具的上限，【手】决定了工具的下限
   - 大模型就像是汽车里的发动机，规格是通用、统一、标准化的

2. **AI 辅助编程领域【千帆竞发】，单纯就【工具】来说【没有技术壁垒】**
   - A 产品抛出的杀手级特性，不出半个月一定会有 B 产品跟进
   - Claude Code CLI 的开发者就使用 Claude Code CLI 迭代 Claude Code CLI

### 1. Claude Code CLI

选型标准：
1. 这个工具一定得便捷地支持模型插拔
2. 这个工具一定要有积极的维护者，不断迭代优化

**选择 Claude Code CLI（后文以 CC 代指）：**
- 是一个商业化产品，有专门的技术团队在不停地更新、迭代
- 可以非常便捷地支持大模型插拔，随时根据成本、效率、体验来切换合适的大模型

### 2. 快速切换模型

通过自定义 Shell 函数来实现便捷的模型切换，不同的场景、不同的任务使用不同的模型。

**基本原理**：CC 支持环境变量注入 LLM 配置信息，只需要按场景注入【行内临时环境变量】即可。

#### Shell 配置示例

```bash
# claude 默认
alias claude='zcc'

# Kimi
function kcc(){
    echo Kimi Claude Code...
    local model="kimi-k2.5"
    ANTHROPIC_BASE_URL="https://api.moonshot.cn/anthropic" \
    ANTHROPIC_AUTH_TOKEN="sk-xxxxxxxxx" \
    ANTHROPIC_SMALL_FAST_MODEL="$model" \
    ANTHROPIC_DEFAULT_OPUS_MODEL="$model" \
    ANTHROPIC_DEFAULT_SONNET_MODEL="$model" \
    ANTHROPIC_DEFAULT_HAIKU_MODEL="$model" \
    CLAUDE_CODE_SUBAGENT_MODEL="$model" \
    launch_claude_code $@
}

# 智谱GLM
function zcc(){
    echo GLM Claude Code...
    ANTHROPIC_BASE_URL="https://open.bigmodel.cn/api/anthropic" \
    ANTHROPIC_AUTH_TOKEN="sk-xxxxxxxxx" \
    launch_claude_code $@
}

# 七牛
function qcc(){
    echo QiNiu Claude Code...
    local model="minimax/minimax-m2.1"
    ANTHROPIC_BASE_URL="https://api.qnaigc.com" \
    ANTHROPIC_AUTH_TOKEN="sk-xxxxxxxxx" \
    ANTHROPIC_SMALL_FAST_MODEL="$model" \
    ANTHROPIC_DEFAULT_OPUS_MODEL="$model" \
    ANTHROPIC_DEFAULT_SONNET_MODEL="$model" \
    ANTHROPIC_DEFAULT_HAIKU_MODEL="$model" \
    CLAUDE_CODE_SUBAGENT_MODEL="$model" \
    launch_claude_code $@
}

function launch_claude_code(){
    CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1 \
    command claude $@
}
```

---

## 三、开发环境

### 1. 多屏协作

三显示器布局方案：

| 显示器 | 用途 |
|--------|------|
| MacBook 内置显示器 | 浏览器、VPN、网易云音乐、Finder（临时操作）；飞书（沟通协作） |
| 中间主屏 | 浏览器（输出）；IDE（写代码、看代码，多 Project 标签页） |
| 左边竖屏 | 浏览器（看文档、查资料）；TUI 工具（辅助编程） |

### 2. GUI/TUI衔接

**问题**：希望开发工作的【主轴】是 IDE，流程的起点是 IDE。但是 IDE 在中间屏幕，终端在左边屏幕，它们是独立软件，没法自动跟随切换 Project 的工作目录。

**期待流程**：
1. 在 IDE 里打开项目 A
2. 点击 IDE 里的某个【按钮】，左边屏幕自动【新建】项目 A 的 CC 会话终端
3. 跟左边的 CC 对话，让它干活
4. 在 IDE 里评审、调试、诊断
5. 切换项目时，自动【切换】到对应的 CC 会话终端

**实现方案**：
- macOS 上的原生软件大部分支持 AppleScript 自动化
- JetBrains IDE 支持集成外部命令

#### AppleScript 自动化脚本需求

```markdown
## 工具功能说明

创建一个 macOS 上的 iTerm2 自动化工具，主要功能包括:

### 核心需求
1. 智能窗口管理：自动使用或创建 iTerm2 窗口
2. 项目标签管理：为每个项目目录维护独立的标签页，支持标签复用
3. 三面板布局：自动创建固定的三面板布局(上方一个全宽面板，下方两个并排面板)
4. 命令自动执行：在每个面板中自动切换到项目目录并执行预定义的命令

### 使用场景
```bash
# 基本用法：在当前目录打开
./open-claude-in-iterm.sh

# 指定项目目录
./open-claude-in-iterm.sh /path/to/project
```

### 面板命令配置
```bash
PAN1_CMD="claude"     # 上方面板命令
PAN2_CMD="claude"     # 左下面板命令
PAN3_CMD="claude"     # 右下面板命令
```

### 三面板布局
```
┌─────────────────────────┐
│   上方面板 (全宽)         │
│   执行: PAN1_CMD         │
├──────────────┬──────────┤
│  左下面板    │  右下面板 │
│  PAN2_CMD   │  PAN3_CMD │
└──────────────┴──────────┘
```

### 分割顺序(重要)
1. 初始状态：一个全屏 session(上方面板)
2. 第一次分割：对上方 session 执行水平分割，创建下方面板
3. 第二次分割：对下方 session 执行垂直分割，创建右下面板
```

---

## 四、多Agent协作

每个项目的终端，自动划分 3 个子窗口，每个子窗口都是一个 CC 会话。

### 1. 主从架构

**工作流设计**：

| 角色 | 位置 | 模型选择 | 职责 |
|------|------|----------|------|
| 架构师 | 上面大屏 | 贵的模型（如 Claude） | 聊需求、对方案、产出任务列表 |
| 开发者 | 下面两个小屏 | 领域特定模型（如 GLM、MiniMax） | 落地方案和任务 |

**模式优势**：匹配现实中的组织架构和成本取舍

### 2. 规范驱动开发(SDD)

模拟现实中的软件开发流程，将开发生命周期拆分为 3 个阶段：

1. **【proposal】** 需求对齐、方案设计、任务细化
2. **【apply】** 开发任务实施
3. **【archive】** 功能验收、文档沉淀

**阶段 1 和 阶段 2** 通过格式设计良好的【设计文档和任务文档】进行上下文交接。

---

## 五、CC拓展

CC 本质上是一个朴素的 ReAct 模式智能体。

### 1. 命令(command)

**本质**：预定义的提示词模板，目的省事，不用每次重复输入类似的提示词。

**示例**：
```markdown
请调用 git diff --cached 获取当前暂存区的代码变动。
忽略所有的 node_modules 或二进制文件。
基于变动内容，判断这是一个 feat (新功能), fix (修复) 还是 chore (杂务)。
生成一个不超过 50 字符的标题，并在正文详细列出影响的文件。
由我确认后执行 git commit。
```

### 2. 技能(skill)

**与命令的差别**：
- 命令是用户主动提交的提示词
- 技能是 Agent 自己决策后自动导入的提示词
- 技能包里还可能携带配套的工具、脚本、命令或文档

### 3. 子代理(subAgent)

**特点**：
- 可以并行处理任务的独立 AI 代理
- 每个子代理拥有**独立的上下文窗口**
- 主代理的上下文窗口中包含子代理的简短描述信息

**配置示例**：
```json
{
  "agents":{
    "code-reviewer":{
      "description":"专门负责代码审查的子代理",
      "model":"claude-opus-4-5",
      "instructions":"你是一个专业的代码审查专家,专注于检查代码质量、安全漏洞和性能问题。",
      "tools":["read", "search", "git"],
      "permissions":{
        "allowWrite":false
      }
    },
    "test-writer":{
      "description":"专门负责编写测试的子代理",
      "model":"claude-sonnet-4-5",
      "instructions":"你是一个测试工程师,专注于编写全面的单元测试和集成测试。",
      "tools":["read", "write", "bash"]
    },
    "doc-generator":{
      "description":"专门负责生成文档的子代理",
      "model":"claude-sonnet-4-5",
      "instructions":"你是一个技术文档专家,专注于生成清晰、准确的技术文档。",
      "tools":["read", "write"]
    }
  }
}
```

**优势**：避免上下文污染和占用

### 4. MCP

**与技能的差别**：

| 特性 | MCP | 技能 |
|------|-----|------|
| 工具说明 | 每次都需要提交所有工具的完整元信息，占用大量上下文 | 渐进式披露，先提供少量关键信息 |
| 能力类型 | 偏向远程 RPC | 偏向本地 IPC |

### 5. 钩子(hook)

在特定事件触发时自动执行的脚本，用于：
- 自定义工作流
- 拦截危险操作
- 自动格式化代码

类似 Linux NetFilter，CC 在很多地方植入了流程执行的劫持点。

### 6. 插件(plugin)

上述各种拓展打包、分发、安装的一种格式（类似 npm 包、pip 包、apk 包）。

**插件包内容**：
- Skills
- 斜杠命令
- MCP 服务器配置
- SubAgent 定义
- Hooks

---

## 六、CC技巧

### 1. 飞书MCP

飞书官方提供了 MCP，可用来读写飞书文档。

### 2. @模糊搜索

直接在终端里模糊搜索文件，不用从 IDE 里复制文件路径。

### 3. WebFetch

**问题**：CC 在访问地址之前会先调用 anthropic.com 的风控接口，政策原因会拒绝来自中国大陆、香港的请求。

**解决方案**：在 `~/.claude/settings.json` 中添加：
```json
{
  "skipWebFetchPreflight":true
}
```

### 4. WebSearch

默认的 WebSearch 工具需要官方付费订阅才能使用。

**替代方案**：
- 免费：Brave MCP
- 收费：智谱套餐限量提供联网搜索 MCP

**禁用自带 WebSearch**（避免额外 token 开销）：
```json
{
  "permissions":{
    "deny":[
      "WebSearch"
    ]
  }
}
```

### 5. iTerm2通知

配置 iTerm2 在需要输入时发出声音和通知，避免忘记确认操作而阻塞进度。

### 6. 清空上下文

完成一个任务时，执行 `/clear` 命令清空上下文。

**恢复上下文的自定义命令**：
```markdown
# Context Catch-up

当前对话已被 `/clear`，请通过 git 状态恢复上下文。

使用方式：
1. 阅读 `git status`（必要时结合 `git diff`）
2. 仅基于文件变更推断正在进行的任务
3. 延续现有实现思路，不要假设额外背景
4. 在未收到明确指令前，先给出你对当前上下文的判断

目标：
- 快速找回任务状态
- 避免旧对话或错误假设干扰新任务
```

### 7. 注意力哨兵

在记忆文件里要求大模型扮演一个特别的角色，如果聊着聊着角色行为丢失了，说明大模型注意力失焦了，这时候就该 clear 一下重开会话。

### 8. 拓展市场

1. https://skills.sh
2. https://www.aitmpl.com

### 9. 状态行个性化

状态行显示在 Claude Code 会话界面底部，可自定义显示 git 分支名、目录名、模型名等。

推荐开源项目：[claude-code-statusline-pro-aicodeditor](https://github.com/HorizonWing/claude-code-statusline-pro-aicodeditor)

---

## 七、总结

新的开发范式需要搭建新的开发环境和匹配自己开发习惯的工作流。虽然暂时还没有使用 CC 产出什么说得上来的东西，但是确实花了很多时间琢磨怎么让它用起来更顺手。

### 参考资料

1. https://www.ginonotes.com/posts/how-i-use-every-claude-code-feature
2. https://www.cnblogs.com/knqiufan/p/19449849
