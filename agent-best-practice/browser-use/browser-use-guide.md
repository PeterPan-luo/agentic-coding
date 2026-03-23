# Browser-Use 完整指南

> 让网站对 AI 智能体可访问，轻松实现在线任务自动化

## 目录

1. [项目简介](#项目简介)
2. [核心特性](#核心特性)
3. [安装配置](#安装配置)
4. [快速开始](#快速开始)
5. [LLM 集成](#llm-集成)
6. [CLI 命令行工具](#cli-命令行工具)
7. [模板系统](#模板系统)
8. [自定义工具](#自定义工具)
9. [认证处理](#认证处理)
10. [生产环境部署](#生产环境部署)
11. [Cloud 云服务](#cloud-云服务)
12. [常见问题](#常见问题)
13. [最佳实践](#最佳实践)

---

## 项目简介

**Browser-Use** 是一个开源的 Python 库，旨在让 AI 智能体能够像人类一样与网站交互。通过结合大语言模型（LLM）和浏览器自动化技术，Browser-Use 可以：

- 自动导航网页
- 填写表单
- 点击按钮
- 提取数据
- 执行复杂的在线任务

### GitHub 仓库

- 地址：https://github.com/browser-use/browser-use
- 许可证：MIT License

---

## 核心特性

| 特性 | 描述 |
|------|------|
| **智能交互** | AI 驱动的网页元素识别和交互 |
| **多 LLM 支持** | 支持 OpenAI、Google、Anthropic、Browser-Use 自有模型 |
| **自定义工具** | 可扩展的工具系统，添加自定义功能 |
| **CLI 工具** | 命令行界面，支持快速浏览器操作 |
| **Cloud 服务** | 提供云端浏览器，支持隐身模式和代理轮换 |
| **认证支持** | 支持真实浏览器配置文件，复用已保存的登录状态 |

---

## 安装配置

### 环境要求

- Python >= 3.11
- uv 包管理器（推荐）

### 安装步骤

```bash
# 创建项目并安装 browser-use
uv init && uv add browser-use && uv sync

# 如果没有安装 Chromium，运行以下命令
uvx browser-use install
```

### 配置 API 密钥

创建 `.env` 文件：

```bash
# Browser Use Cloud API（可选）
BROWSER_USE_API_KEY=your-key

# 或使用其他 LLM 提供商
GOOGLE_API_KEY=your-key
ANTHROPIC_API_KEY=your-key
```

---

## 快速开始

### 基础示例

```python
from browser_use import Agent, Browser, ChatBrowserUse
import asyncio

async def main():
    browser = Browser()

    agent = Agent(
        task="查找 browser-use 仓库的 star 数量",
        llm=ChatBrowserUse(),
        browser=browser,
    )
    await agent.run()

if __name__ == "__main__":
    asyncio.run(main())
```

### 使用云端浏览器

```python
browser = Browser(
    use_cloud=True,  # 使用 Browser Use Cloud 的隐身浏览器
)
```

---

## LLM 集成

### 支持的模型

#### 1. ChatBrowserUse（推荐）

Browser-Use 优化的模型，专为浏览器自动化任务设计：

- 完成任务速度比其他模型快 3-5 倍
- SOTA（State-of-the-Art）准确率

**定价（每百万 tokens）：**

| 类型 | 价格 |
|------|------|
| 输入 tokens | $0.20 |
| 缓存输入 tokens | $0.02 |
| 输出 tokens | $2.00 |

```python
from browser_use import ChatBrowserUse

llm = ChatBrowserUse()
```

#### 2. Google Gemini

```python
from browser_use import ChatGoogle

llm = ChatGoogle(model='gemini-3-flash-preview')
```

#### 3. Anthropic Claude

```python
from browser_use import ChatAnthropic

llm = ChatAnthropic(model='claude-sonnet-4-6')
```

#### 4. 开源预览模型

```python
llm = ChatBrowserUse(model='browser-use/bu-30b-a3b-preview')
```

> 注意：使用开源模型时，Browser-Use 仍会发送默认的智能体系统提示，无需额外配置。

---

## CLI 命令行工具

Browser-Use 提供了强大的 CLI 工具，支持持久化浏览器会话：

### 基础命令

```bash
# 打开网页
browser-use open https://example.com

# 查看可点击元素
browser-use state

# 点击元素（通过索引）
browser-use click 5

# 输入文本
browser-use type "Hello World"

# 截图
browser-use screenshot page.png

# 关闭浏览器
browser-use close
```

### CLI 优势

- **持久化会话**：浏览器在命令之间保持运行，快速迭代
- **快速操作**：每次操作约 100ms
- **调试友好**：方便查看页面状态和元素

---

## 模板系统

使用模板快速生成可运行的代码：

```bash
# 生成默认模板
uvx browser-use init --template default

# 指定输出路径
uvx browser-use init --template default --output my_agent.py
```

### 可用模板

| 模板名称 | 描述 |
|----------|------|
| `default` | 最小化配置，快速入门 |
| `advanced` | 所有配置选项，带详细注释 |
| `tools` | 自定义工具扩展示例 |

---

## 自定义工具

扩展智能体能力，添加自定义工具：

```python
from browser_use import Agent, Browser, Tools
import asyncio

# 创建工具集合
tools = Tools()

@tools.action(description='执行自定义操作')
def custom_tool(param: str) -> str:
    return f"结果: {param}"

async def main():
    browser = Browser()

    agent = Agent(
        task="你的任务",
        llm=ChatBrowserUse(),
        browser=browser,
        tools=tools,  # 传入自定义工具
    )
    await agent.run()
```

---

## 认证处理

### 方法 1：使用真实浏览器配置文件

复用已有的 Chrome 配置文件和保存的登录状态：

```python
from browser_use import Browser

browser = Browser(
    user_data_dir="~/.config/google-chrome",  # Chrome 配置目录
)
```

### 方法 2：AgentMail

使用临时邮箱账户处理需要邮箱验证的场景。

### 方法 3：同步认证配置到云端

```bash
curl -fsSL https://browser-use.com/profile.sh | BROWSER_USE_API_KEY=XXXX sh
```

---

## 生产环境部署

### 挑战

- Chrome 浏览器内存消耗大
- 并行运行多个智能体管理复杂
- 需要处理反爬虫检测

### 解决方案：Browser Use Cloud

Browser Use Cloud 提供：

| 功能 | 描述 |
|------|------|
| **可扩展浏览器基础设施** | 自动扩展，按需使用 |
| **内存管理** | 云端管理，无需担心本地资源 |
| **代理轮换** | 自动更换 IP，避免被封 |
| **隐身浏览器指纹** | 模拟真实用户，降低检测风险 |
| **高性能并行执行** | 支持大规模并行任务 |

---

## Cloud 云服务

### 为什么使用 Cloud？

1. **跳过复杂配置**：无需本地安装和管理浏览器
2. **更快速**：云端优化，执行速度更快
3. **隐身模式**：内置反检测功能
4. **可扩展**：轻松扩展到大规模任务

### 使用 Cloud

```python
from browser_use import Browser

browser = Browser(
    use_cloud=True,  # 启用云端浏览器
)
```

---

## 常见问题

### Q: 推荐使用哪个模型？

**A:** 推荐 `ChatBrowserUse()`，它是专门为浏览器自动化优化的模型，比其他模型快 3-5 倍，且准确率最高。

### Q: 是否免费使用？

**A:** 是的！Browser-Use 是开源的（MIT 许可证），完全免费。你只需要选择一个 LLM 提供商（OpenAI、Google、Browser-Use 或本地 Ollama）。

### Q: 如何处理 CAPTCHA？

**A:** CAPTCHA 需要更好的浏览器指纹和代理。建议使用 Browser Use Cloud，它提供专门设计的隐身浏览器来避免检测和 CAPTCHA 挑战。

### Q: 如何进入生产环境？

**A:** 本地运行 Chrome 消耗内存且难以管理。建议使用 Browser Use Cloud API，它处理了：
- 可扩展的浏览器基础设施
- 内存管理
- 代理轮换
- 隐身浏览器指纹
- 高性能并行执行

---

## 最佳实践

### 1. 模型选择

- **生产环境**：使用 `ChatBrowserUse()` 获得最佳性能
- **开发测试**：可使用 `ChatGoogle()` 或 `ChatAnthropic()` 进行对比
- **成本敏感**：使用开源模型 `browser-use/bu-30b-a3b-preview`

### 2. 任务设计

- 明确任务目标，提供具体指令
- 复杂任务拆分为多个简单任务
- 利用自定义工具扩展能力

### 3. 错误处理

```python
import asyncio
from browser_use import Agent, Browser, ChatBrowserUse

async def main():
    browser = Browser()
    agent = Agent(
        task="你的任务",
        llm=ChatBrowserUse(),
        browser=browser,
        max_actions_per_step=5,  # 限制每步最大操作数
    )

    try:
        result = await agent.run()
        print(f"任务完成: {result}")
    except Exception as e:
        print(f"任务失败: {e}")
    finally:
        await browser.close()

if __name__ == "__main__":
    asyncio.run(main())
```

### 4. Claude Code 集成

为 Claude Code 安装技能，启用 AI 辅助浏览器自动化：

```bash
mkdir -p ~/.claude/skills/browser-use
curl -o ~/.claude/skills/browser-use/SKILL.md \
  https://raw.githubusercontent.com/browser-use/browser-use/main/skills/browser-use/SKILL.md
```

### 5. 资源管理

- 始终在使用后关闭浏览器
- 长时间任务考虑使用 Cloud 服务
- 并行任务时注意内存使用

---

## 示例场景

### 1. 表单填写

**任务**："使用我的简历和信息填写这份工作申请表"

```python
agent = Agent(
    task="使用我的简历信息填写 [网址] 的工作申请表",
    llm=ChatBrowserUse(),
    browser=browser,
)
```

### 2. 网购

**任务**："将这个购物清单添加到我的 Instacart"

```python
agent = Agent(
    task="将以下商品添加到 Instacart 购物车：牛奶、面包、鸡蛋",
    llm=ChatBrowserUse(),
    browser=browser,
)
```

### 3. 个人助手

**任务**："帮我找组装自定义 PC 的配件"

```python
agent = Agent(
    task="帮我搜索并比较以下配件的价格：RTX 4090、AMD Ryzen 9 7950X、32GB DDR5 内存",
    llm=ChatBrowserUse(),
    browser=browser,
)
```

---

## 资源链接

- **官方文档**：https://docs.browser-use.com
- **Cloud 文档**：https://docs.browser-use.com/cloud
- **示例代码**：https://github.com/browser-use/browser-use/tree/main/examples
- **Discord 社区**：https://discord.gg/browser-use
- **Twitter**：[@browser_use](https://twitter.com/browser_use)

---

## 版本信息

- **最后更新**：2026-03-22
- **来源**：https://github.com/browser-use/browser-use

---

> **"告诉你的电脑要做什么，它就会完成。"**
