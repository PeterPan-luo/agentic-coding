# Agent-Browser：AI 代理的浏览器自动化 CLI

**来源**: https://github.com/vercel-labs/agent-browser

## 关键要点

- **专为 AI 代理设计**：这是一个无头浏览器自动化 CLI 工具，使用原生 Rust 构建，无需 Node.js 运行时（守护进程），为 AI 代理提供快速、可靠的浏览器控制能力
- **快照-引用工作流**：核心设计模式是 `snapshot` 获取可访问性树和元素引用（@e1, @e2），然后用引用进行交互，这对 LLM 特别友好
- **多种认证持久化方案**：支持持久化配置文件、会话持久化、从浏览器导入认证、状态文件加密存储等多种方式保持登录状态
- **云浏览器集成**：支持 Browserless、Browserbase、Browser Use、Kernel 等云浏览器服务，方便在无头环境（serverless、CI/CD）中部署
- **安全特性**：提供认证保险库、内容边界标记、域名白名单、操作策略、操作确认等安全功能，适合 AI 代理安全部署

## 完整总结

### 项目简介

agent-browser 是由 Vercel Labs 开发的无头浏览器自动化命令行工具，专门为 AI 代理设计。它使用原生 Rust CLI 构建，具有客户端-守护进程架构：Rust CLI 负责解析命令，Rust 守护进程通过直接的 CDP（Chrome DevTools Protocol）协议控制浏览器，无需依赖 Node.js。

### 核心工作流

该工具的核心设计理念是「快照-引用」模式：

```bash
agent-browser open example.com
agent-browser snapshot -i              # 获取交互元素及其引用
agent-browser click @e2                # 使用引用点击元素
agent-browser fill @e3 "test@email.com" # 使用引用填写表单
```

这种模式特别适合 AI 代理，因为快照提供了确定性的元素引用，无需复杂的 DOM 查询。

### 安装方式

支持多种安装方式：
- **全局安装**（推荐）：`npm install -g agent-browser`
- **Homebrew**（macOS）：`brew install agent-browser`
- **Cargo**（Rust）：`cargo install agent-browser`
- 首次使用需运行 `agent-browser install` 下载 Chrome for Testing

### 主要功能

**浏览器操作**：
- 导航（open、back、forward、reload）
- 元素交互（click、fill、type、hover、drag、upload）
- 信息获取（get text/html/value/attr/title/url）
- 状态检查（is visible/enabled/checked）
- 语义定位器（find role/text/label/placeholder）

**快照与截图**：
- `snapshot` 获取带引用的可访问性树
- 支持过滤选项（-i 交互元素、-c 紧凑、-d 深度限制）
- `screenshot --annotate` 带编号标签的截图，便于视觉 AI 模型理解

**会话与认证**：
- `--profile` 持久化浏览器配置
- `--session-name` 自动保存/恢复 cookies 和 localStorage
- `--auto-connect` 从已登录的 Chrome 导入认证状态
- 认证保险库支持本地加密存储凭据

**安全特性**（可选启用）：
- 域名白名单限制导航范围
- 内容边界标记防止 LLM 混淆
- 操作策略文件限制危险操作
- 输出长度限制防止上下文溢出

### 云服务集成

支持多个云浏览器提供商，适合 serverless 和 CI/CD 环境：
- **Browserless**：企业级云浏览器服务
- **Browserbase**：专为 AI 代理设计的远程浏览器基础设施
- **Browser Use**：AI 代理云浏览器，提供免费额度
- **Kernel**：支持隐蔽模式和持久化配置的云浏览器

### iOS 模拟器支持

可以通过 Appium 和 XCUITest 驱动控制 iOS 模拟器中的真实 Mobile Safari：

```bash
agent-browser -p ios --device "iPhone 16 Pro" open https://example.com
```

### 流媒体预览

通过 WebSocket 流式传输浏览器视口，支持「配对浏览」——人类可以与 AI 代理同时观看和交互。

### 项目状态

- GitHub 星标：22k+
- 分支：1.3k+
- 贡献者：78+
- 最新版本：v0.20.5（2026-03-14）
- 开源协议：Apache-2.0

### 适用场景

1. **AI 代理自动化**：让 AI 代理能够自主浏览和操作网页
2. **端到端测试**：自动化 UI 测试和回归测试
3. **数据抓取**：从动态网页提取数据
4. **认证流程自动化**：处理登录、OAuth、2FA 等复杂认证场景
5. **移动端测试**：在 iOS 模拟器中测试移动网页

### Skills 集成使用

agent-browser 可以作为 AI 编程助手的内置技能使用，让 AI 直接控制浏览器执行任务。

#### 安装 Skill

```bash
npx skills add vercel-labs/agent-browser
```

支持的 AI 编程工具：
- **Claude Code** - 安装后会在项目 `.claude/skills/agent-browser/SKILL.md` 添加技能
- **Cursor**
- **Codex**
- **Gemini CLI**
- **GitHub Copilot**
- **Goose**
- **OpenCode**
- **Windsurf**

> 注意：skill 从仓库动态获取，会自动保持最新。不要从 `node_modules` 复制 `SKILL.md`，否则会过时。

#### 直接告诉 AI 使用

最简单的方式是直接告诉 AI：

```
Use agent-browser to test the login flow.
Run agent-browser --help to see available commands.
```

AI 会自动阅读 `--help` 输出并学会使用。

#### 在 AGENTS.md / CLAUDE.md 中配置

为了更稳定地使用，可以在项目或全局指令文件中添加：

```markdown
## Browser Automation

Use `agent-browser` for web automation. Run `agent-browser --help` for all commands.

Core workflow:

1. `agent-browser open <url>` - Navigate to page
2. `agent-browser snapshot -i` - Get interactive elements with refs (@e1, @e2)
3. `agent-browser click @e1` / `fill @e2 "text"` - Interact using refs
4. Re-snapshot after page changes
```

#### AI 工作流示例

```bash
# 1. 导航并获取快照
agent-browser open example.com
agent-browser snapshot -i --json   # AI 解析树和引用

# 2. AI 从快照中识别目标引用
# 3. 使用引用执行操作
agent-browser click @e2
agent-browser fill @e3 "input text"

# 4. 页面变化后重新获取快照
agent-browser snapshot -i --json
```

#### 命令链式调用

使用 `&&` 可以在单次调用中执行多个命令，提高效率：

```bash
# 打开、等待加载、获取快照
agent-browser open example.com && agent-browser wait --load networkidle && agent-browser snapshot -i

# 填写表单并提交
agent-browser fill @e1 "user@example.com" && agent-browser fill @e2 "pass" && agent-browser click @e3
```

---

*总结时间：2026-03-15*
