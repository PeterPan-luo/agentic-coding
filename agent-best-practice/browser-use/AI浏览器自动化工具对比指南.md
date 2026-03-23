# AI 浏览器自动化工具对比指南

> 整理时间：2026-03-22

---

## 目录

1. [工具概览](#工具概览)
2. [核心对比](#核心对比)
3. [各工具详解](#各工具详解)
4. [使用场景推荐](#使用场景推荐)
5. [选型决策树](#选型决策树)
6. [总结](#总结)

---

## 工具概览

| 工具                      | 开发者                | 语言/架构               | 核心定位                     | GitHub                                                      |
| ----------------------- | ------------------ | ------------------- | ------------------------ | ----------------------------------------------------------- |
| **Chrome DevTools MCP** | Chrome DevTools 团队 | Node.js + MCP       | MCP 协议连接 Chrome DevTools | [链接](https://github.com/ChromeDevTools/chrome-devtools-mcp) |
| **Agent-Browser**       | Vercel Labs        | Rust CLI + CDP      | AI 代理专用浏览器 CLI           | [链接](https://github.com/vercel-labs/agent-browser)          |
| **Browser-Use**         | Browser-Use 团队     | Python + Playwright | AI 智能体自动化库               | [链接](https://github.com/browser-use/browser-use)            |
| **gstack /browse**      | Garry Tan (YC)     | Bun + Playwright    | Claude Code 专家技能套件       | [链接](https://github.com/garrytan/gstack)                    |

---

## 核心对比

### 1. 架构与性能

| 维度        | Chrome DevTools MCP | Agent-Browser | Browser-Use | gstack /browse |
| --------- | ------------------- | ------------- | ----------- | -------------- |
| **底层技术**  | Puppeteer + CDP     | Rust + CDP    | Playwright  | Playwright     |
| **首次启动**  | ~5s                 | ~3s           | ~3s         | ~3s            |
| **后续调用**  | ~2-5s               | ~100ms        | ~100ms      | ~100-200ms     |
| **上下文开销** | ~2000 tokens        | 0 tokens      | 0 tokens    | 0 tokens       |
| **守护进程**  | 否                   | 是 (Rust)      | 是 (Python)  | 是 (Bun)        |
| **运行时依赖** | Node.js             | 无 (原生二进制)     | Python      | Bun/Node.js    |

### 2. 功能特性

| 功能         | Chrome DevTools MCP | Agent-Browser | Browser-Use | gstack /browse |
| ---------- | ------------------- | ------------- | ----------- | -------------- |
| **性能分析**   | ✅ 完整                | ❌             | ❌           | ❌              |
| **网络请求分析** | ✅ 完整                | ✅ 基础          | ✅ 基础        | ✅ 基础           |
| **控制台调试**  | ✅ 完整                | ✅ 基础          | ❌           | ✅              |
| **页面快照**   | ✅ a11y 树            | ✅ a11y 树 + 引用 | ✅ DOM       | ✅ a11y 树 + 引用  |
| **截图**     | ✅                   | ✅ 带注释         | ✅           | ✅ 带注释          |
| **表单填充**   | ✅                   | ✅             | ✅           | ✅              |
| **文件上传**   | ✅                   | ✅             | ✅           | ✅              |
| **多标签页**   | ✅                   | ✅             | ✅           | ✅              |
| **设备模拟**   | ✅ 网络/地理位置           | ✅ iOS 模拟器     | ✅ 视口        | ✅ 响应式          |
| **录屏**     | ✅ (ffmpeg)          | ✅ 流媒体         | ❌           | ❌              |

### 3. 认证与持久化

| 方式                 | Chrome DevTools MCP | Agent-Browser      | Browser-Use         | gstack /browse    |
| ------------------ | ------------------- | ------------------ | ------------------- | ----------------- |
| **配置文件持久化**        | ✅ `--userDataDir`   | ✅ `--profile`      | ✅ `user_data_dir`   | ✅                 |
| **从浏览器导入 Cookies** | ✅ `--autoConnect`   | ✅ `--auto-connect` | ✅ 配置目录              | ✅ `cookie-import` |
| **会话持久化**          | ✅                   | ✅ `--session-name` | ✅                   | ✅ 守护进程保持          |
| **认证保险库**          | ❌                   | ✅ 加密存储             | ❌                   | ❌                 |
| **云端浏览器**          | ❌                   | ✅ 多服务商             | ✅ Browser Use Cloud | ❌                 |

### 4. 云服务集成

| 云服务商 | Chrome DevTools MCP | Agent-Browser | Browser-Use | gstack /browse |
|----------|---------------------|---------------|-------------|----------------|
| **Browserless** | ❌ | ✅ | ❌ | ❌ |
| **Browserbase** | ❌ | ✅ | ❌ | ❌ |
| **Browser Use Cloud** | ❌ | ✅ | ✅ 原生 | ❌ |
| **Kernel** | ❌ | ✅ | ❌ | ❌ |

### 5. AI 集成方式

| 集成方式 | Chrome DevTools MCP | Agent-Browser | Browser-Use | gstack /browse |
|----------|---------------------|---------------|-------------|----------------|
| **MCP 协议** | ✅ 原生 | ❌ | ❌ | ❌ |
| **Skill 文件** | ✅ 可选 | ✅ SKILL.md | ✅ SKILL.md | ✅ 原生 |
| **LLM 原生支持** | ❌ | ❌ | ✅ 内置 Agent | ❌ |
| **支持 Claude Code** | ✅ | ✅ | ✅ | ✅ 原生 |
| **支持 Cursor** | ✅ | ✅ | ✅ | ✅ |
| **支持 Codex** | ✅ | ✅ | ✅ | ✅ |
| **支持 Gemini CLI** | ✅ | ✅ | ✅ | ✅ |

### 6. 安全特性

| 特性 | Chrome DevTools MCP | Agent-Browser | Browser-Use | gstack /browse |
|------|---------------------|---------------|-------------|----------------|
| **域名白名单** | ❌ | ✅ | ❌ | ❌ |
| **操作策略** | ❌ | ✅ | ❌ | ✅ `/careful` |
| **内容边界标记** | ❌ | ✅ | ❌ | ❌ |
| **输出长度限制** | ❌ | ✅ | ❌ | ❌ |
| **破坏性命令警告** | ❌ | ✅ | ❌ | ✅ `/careful` |
| **目录编辑限制** | ❌ | ✅ | ❌ | ✅ `/freeze` |

---

## 各工具详解

### Chrome DevTools MCP

#### 核心优势
- **完整的 DevTools 能力**：性能追踪、网络分析、控制台调试
- **MCP 原生支持**：无缝集成所有 MCP 兼容的 AI 工具
- **官方支持**：Chrome DevTools 团队维护

#### 独有功能
- 性能追踪与 Core Web Vitals 分析
- 源映射堆栈跟踪
- CrUX 真实用户体验数据

#### 配置示例
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

#### 典型用法
```
检查 https://example.com 的性能，找出可能的优化点
```

---

### Agent-Browser

#### 核心优势
- **极致性能**：Rust 原生构建，无 Node.js 依赖
- **快照-引用模式**：确定性元素引用 (@e1, @e2)，LLM 友好
- **丰富的云服务集成**：支持 4+ 云浏览器服务商

#### 独有功能
- iOS 模拟器 Safari 控制
- 流媒体预览（配对浏览）
- 认证保险库加密存储
- 完善的安全策略系统

#### 配置示例
```bash
# 安装
npm install -g agent-browser
agent-browser install

# 使用
agent-browser open example.com
agent-browser snapshot -i
agent-browser click @e2
```

#### 典型用法
```bash
# 链式调用
agent-browser open example.com && agent-browser wait --load networkidle && agent-browser snapshot -i
```

---

### Browser-Use

#### 核心优势
- **Python 原生**：简单易用的 Python API
- **内置 LLM Agent**：开箱即用的智能体
- **专用模型**：Browser-Use 优化的 LLM，速度提升 3-5 倍

#### 独有功能
- ChatBrowserUse 专用模型
- 自定义工具扩展系统
- 原生 Cloud 服务集成

#### 代码示例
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

asyncio.run(main())
```

#### CLI 工具
```bash
browser-use open https://example.com
browser-use state
browser-use click 5
browser-use screenshot page.png
```

---

### gstack /browse

#### 核心优势
- **完整的专家团队**：15 个专业技能，不仅是浏览器
- **工作流集成**：与 /qa、/review、/ship 等技能无缝配合
- **零 Token 开销**：编译二进制 + 持久守护进程

#### 独有功能
- YC Office Hours 风格的产品思考
- CEO/Eng/Design 三层审查
- 自动修复循环
- 团队感知的周回顾

#### 配置示例
```bash
# 安装
git clone https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack && ./setup
```

#### 典型用法
```
/browse staging.myapp.com — log in, test the signup flow
/qa https://staging.myapp.com
/ship
```

---

## 使用场景推荐

### 场景 1：性能分析与调试
**推荐：Chrome DevTools MCP**

```
需求：分析网站性能、Core Web Vitals、网络瀑布图
原因：唯一提供完整 DevTools 性能能力的工具
```

### 场景 2：生产环境部署
**推荐：Agent-Browser 或 Browser-Use**

```
需求：Serverless/CI/CD 环境中运行浏览器自动化
原因：
- Agent-Browser：云服务商支持最广，安全特性完善
- Browser-Use：原生 Cloud 支持，Python 生态友好
```

### 场景 3：AI 智能体开发
**推荐：Browser-Use**

```
需求：构建自主浏览网页的 AI 智能体
原因：内置 Agent 类和 LLM 集成，开箱即用
```

### 场景 4：Claude Code 工作流
**推荐：gstack**

```
需求：完整的开发工作流（规划→编码→审查→测试→发布）
原因：15 个专业技能形成完整闭环
```

### 场景 5：快速浏览器操作
**推荐：Agent-Browser**

```
需求：低延迟、高频率的浏览器命令
原因：Rust 原生 + 守护进程，后续调用 ~100ms
```

### 场景 6：iOS 移动端测试
**推荐：Agent-Browser**

```
需求：在 iOS 模拟器中测试 Mobile Safari
原因：唯一支持 iOS 模拟器的工具
```

### 场景 7：Python 项目集成
**推荐：Browser-Use**

```
需求：在 Python 代码中集成浏览器自动化
原因：Python 原生 API，与现有代码库无缝集成
```

### 场景 8：MCP 生态集成
**推荐：Chrome DevTools MCP**

```
需求：与其他 MCP 工具协同工作
原因：原生 MCP 协议支持
```

---

## 选型决策树

```
开始
  │
  ├─ 需要性能分析/DevTools 完整能力？
  │   └─ 是 → Chrome DevTools MCP
  │
  ├─ 需要 iOS 模拟器测试？
  │   └─ 是 → Agent-Browser
  │
  ├─ Python 项目 / 构建 AI 智能体？
  │   └─ 是 → Browser-Use
  │
  ├─ 使用 Claude Code 完整工作流？
  │   └─ 是 → gstack
  │
  ├─ Serverless/CI/CD 生产环境？
  │   ├─ 需要 Python 生态 → Browser-Use
  │   └─ 需要极致性能/安全 → Agent-Browser
  │
  └─ 通用浏览器自动化？
      ├─ 熟悉 Python → Browser-Use
      ├─ 熟悉 CLI → Agent-Browser
      └─ 使用 MCP 工具 → Chrome DevTools MCP
```

---

## 总结

### 工具定位总结

| 工具 | 一句话定位 |
|------|-----------|
| **Chrome DevTools MCP** | 最完整的浏览器调试能力，适合性能分析和深度调试 |
| **Agent-Browser** | 最快的浏览器 CLI，适合 AI 代理和生产环境部署 |
| **Browser-Use** | 最易用的 Python 库，适合 AI 智能体开发 |
| **gstack** | 最完整的开发工作流，适合 Claude Code 深度用户 |

### 组合使用建议

这些工具并非互斥，可以根据场景组合使用：

1. **开发阶段**：使用 gstack 的 `/office-hours` + `/plan-ceo-review` 规划
2. **编码阶段**：使用 gstack 的完整工作流
3. **性能优化**：切换到 Chrome DevTools MCP 做深度分析
4. **生产部署**：使用 Agent-Browser 或 Browser-Use 的云服务

### 学习路径建议

```
入门 → Browser-Use（Python 简单易上手）
进阶 → Agent-Browser（CLI 高效，功能丰富）
专业 → gstack（完整工作流）
深度 → Chrome DevTools MCP（性能分析专家）
```

---

## 相关资源

- [Chrome DevTools MCP 完整指南](./Chrome-DevTools-MCP-完整指南.md)
- [Agent-Browser 使用指南](./agent-browser-browser-automation-cli.md)
- [Browser-Use 完整指南](./browser-use-guide.md)
- [gstack 完整指南](./gstack-guide.md)

---

*本文档基于各工具官方文档整理，最后更新：2026年3月*
