# Chrome DevTools MCP 完整指南

> GitHub: https://github.com/ChromeDevTools/chrome-devtools-mcp
> 整理时间: 2026-03-22

---

## 一、简介

`chrome-devtools-mcp` 是一个 Model Context Protocol (MCP) 服务器，让你的 AI 编码助手（如 Gemini、Claude、Cursor、Copilot 等）能够控制和检查实时 Chrome 浏览器，获得 Chrome DevTools 的完整能力。

### 核心特性

| 特性 | 描述 |
|------|------|
| **性能洞察** | 使用 Chrome DevTools 记录追踪并提取可操作的性能洞察 |
| **高级浏览器调试** | 分析网络请求、截图、检查控制台消息（含源映射堆栈跟踪） |
| **可靠自动化** | 使用 Puppeteer 自动化操作，自动等待动作结果 |

### 系统要求

- **Node.js**: v20.19 或更新的 LTS 版本
- **Chrome**: 当前稳定版或更新
- **npm**: 已安装

---

## 二、安装配置

### 2.1 基础配置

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

### 2.2 Slim 模式（轻量级）

适用于基本浏览器任务，仅暴露 3 个工具（导航、脚本执行、截图）：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--slim", "--headless"]
    }
  }
}
```

### 2.3 各客户端安装指南

#### Claude Code

**方式一：CLI 安装（仅 MCP）**
```bash
claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest
```

**方式二：插件安装（MCP + Skills）**
```bash
# 添加市场注册表
/plugin marketplace add ChromeDevTools/chrome-devtools-mcp

# 安装插件
/plugin install chrome-devtools-mcp
```

#### Cursor

**一键安装**: [Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)

**手动安装**: `Cursor Settings` → `MCP` → `New MCP Server`

#### VS Code / Copilot

**一键安装**:
- [Install in VS Code](https://img.shields.io/badge/VS_Code-Install%20Server-0098FF)
- [Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install%20Server-24bfa5)

**CLI 安装 (macOS/Linux)**:
```bash
code --add-mcp '{"name":"io.github.ChromeDevTools/chrome-devtools-mcp","command":"npx","args":["-y","chrome-devtools-mcp"],"env":{}}'
```

#### Gemini CLI

```bash
# 项目级别
gemini mcp add chrome-devtools npx chrome-devtools-mcp@latest

# 全局
gemini mcp add -s user chrome-devtools npx chrome-devtools-mcp@latest

# 作为 Gemini 扩展安装（MCP+Skills）
gemini extensions install --auto-update https://github.com/ChromeDevTools/chrome-devtools-mcp
```

#### Codex

```bash
codex mcp add chrome-devtools -- npx chrome-devtools-mcp@latest
```

#### Windsurf

按照 [configure MCP guide](https://docs.windsurf.ai/windsurf/cascade/mcp) 使用标准配置。

#### JetBrains AI Assistant & Junie

`Settings | Tools | AI Assistant | Model Context Protocol (MCP)` → `Add`

---

## 三、配置选项

### 命令行参数

| 参数 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `--autoConnect` | boolean | false | 自动连接到本地运行的 Chrome（需 Chrome 144+） |
| `--browserUrl`, `-u` | string | - | 连接到运行中的 Chrome 实例（如 `http://127.0.0.1:9222`） |
| `--wsEndpoint`, `-w` | string | - | WebSocket 端点连接 Chrome |
| `--wsHeaders` | string | - | WebSocket 自定义头（JSON 格式） |
| `--headless` | boolean | false | 无头模式运行（无 UI） |
| `--executablePath`, `-e` | string | - | 自定义 Chrome 可执行文件路径 |
| `--isolated` | boolean | false | 使用临时用户数据目录 |
| `--userDataDir` | string | - | Chrome 用户数据目录路径 |
| `--channel` | string | stable | Chrome 渠道：`stable`, `canary`, `beta`, `dev` |
| `--logFile` | string | - | 调试日志文件路径 |
| `--viewport` | string | - | 初始视口大小（如 `1280x720`） |
| `--proxyServer` | string | - | 代理服务器配置 |
| `--acceptInsecureCerts` | boolean | false | 忽略自签名/过期证书错误 |
| `--experimentalScreencast` | boolean | false | 启用实验性录屏工具（需 ffmpeg） |
| `--slim` | boolean | false | 轻量模式（仅 3 个工具） |
| `--performanceCrux` | boolean | true | 发送 URL 到 CrUX API 获取现场数据 |
| `--usageStatistics` | boolean | true | 使用统计收集 |

### 示例配置

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "chrome-devtools-mcp@latest",
        "--channel=canary",
        "--headless=true",
        "--isolated=true"
      ]
    }
  }
}
```

### WebSocket 连接带自定义头

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "chrome-devtools-mcp@latest",
        "--wsEndpoint=ws://127.0.0.1:9222/devtools/browser/<id>",
        "--wsHeaders={\"Authorization\":\"Bearer YOUR_TOKEN\"}"
      ]
    }
  }
}
```

---

## 四、连接到运行中的 Chrome

### 4.1 自动连接（Chrome 144+）

**Step 1**: 在 Chrome 中启用远程调试
1. 访问 `chrome://inspect/#remote-debugging`
2. 按对话框允许传入调试连接

**Step 2**: 配置 MCP 服务器
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest", "--autoConnect"]
    }
  }
}
```

### 4.2 手动连接（远程调试端口）

**Step 1**: 配置 MCP 客户端
```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "chrome-devtools-mcp@latest",
        "--browser-url=http://127.0.0.1:9222"
      ]
    }
  }
}
```

**Step 2**: 启动 Chrome

> ⚠️ **警告**: 启用远程调试端口会开放调试端口，任何应用都可连接并控制浏览器。请勿在调试端口开放时浏览敏感网站。

**macOS**:
```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --remote-debugging-port=9222 \
  --user-data-dir=/tmp/chrome-profile-stable
```

**Linux**:
```bash
/usr/bin/google-chrome \
  --remote-debugging-port=9222 \
  --user-data-dir=/tmp/chrome-profile-stable
```

**Windows**:
```cmd
"C:\Program Files\Google\Chrome\Application\chrome.exe" ^
  --remote-debugging-port=9222 ^
  --user-data-dir="%TEMP%\chrome-profile-stable"
```

---

## 五、工具参考

### 5.1 输入自动化（8 个工具）

| 工具 | 描述 | 必需参数 |
|------|------|----------|
| `click` | 点击元素 | `uid` |
| `drag` | 拖拽元素到另一个元素 | `from_uid`, `to_uid` |
| `fill` | 填充输入框/选择框 | `uid`, `value` |
| `fill_form` | 批量填充表单 | `elements` (array) |
| `handle_dialog` | 处理浏览器对话框 | `action` (accept/dismiss) |
| `hover` | 悬停在元素上 | `uid` |
| `press_key` | 按键或组合键 | `key` (如 "Enter", "Control+A") |
| `upload_file` | 上传文件 | `filePath`, `uid` |

### 5.2 导航自动化（6 个工具）

| 工具 | 描述 | 必需参数 |
|------|------|----------|
| `close_page` | 关闭页面 | `pageId` |
| `list_pages` | 列出所有打开的页面 | 无 |
| `navigate_page` | 导航到 URL/前进/后退/刷新 | `type`, `url` (type=url 时) |
| `new_page` | 创建新页面 | `url` |
| `select_page` | 选择页面作为后续操作上下文 | `pageId` |
| `wait_for` | 等待指定文本出现 | `text` |

### 5.3 模拟（2 个工具）

| 工具 | 描述 | 参数 |
|------|------|------|
| `emulate` | 模拟各种特性 | `cpuThrottlingRate`, `geolocation`, `networkConditions` |
| `resize_page` | 调整页面窗口大小 | `width`, `height` |

**网络条件选项**:
- `No emulation` - 禁用
- `Offline` - 离线
- `Slow 3G` / `Fast 3G`
- `Slow 4G` / `Fast 4G`

### 5.4 性能（3 个工具）

| 工具 | 描述 | 必需参数 |
|------|------|----------|
| `performance_start_trace` | 开始性能追踪 | `autoStop`, `reload` |
| `performance_stop_trace` | 停止性能追踪 | 无 |
| `performance_analyze_insight` | 分析特定性能洞察 | `insightName`, `insightSetId` |

### 5.5 网络（2 个工具）

| 工具 | 描述 | 参数 |
|------|------|------|
| `list_network_requests` | 列出所有网络请求 | `resourceTypes`, `pageIdx`, `pageSize` |
| `get_network_request` | 获取特定请求详情 | `reqid`, `requestFilePath`, `responseFilePath` |

### 5.6 调试（5 个工具）

| 工具 | 描述 | 必需参数 |
|------|------|----------|
| `evaluate_script` | 在页面中执行 JavaScript | `function` |
| `list_console_messages` | 列出控制台消息 | 无 |
| `get_console_message` | 获取特定控制台消息 | `msgid` |
| `take_screenshot` | 截图 | 无（可选：`uid`, `fullPage`, `format`） |
| `take_snapshot` | 获取页面快照（基于 a11y 树） | 无（可选：`verbose`） |

---

## 六、使用示例

### 6.1 第一个提示词

测试安装是否成功：

```
Check the performance of https://developers.chrome.com
```

AI 客户端应该打开浏览器并记录性能追踪。

### 6.2 常见使用场景

**性能分析**:
```
分析 https://example.com 的性能，找出可能的优化点
```

**网络请求检查**:
```
打开 https://api.example.com 并查看所有网络请求
```

**截图测试**:
```
截取 https://example.com 的完整页面截图
```

**表单自动化**:
```
打开 https://example.com/login 并填写登录表单
```

---

## 七、用户数据目录

默认用户数据目录：

| 系统 | 路径 |
|------|------|
| Linux/macOS | `$HOME/.cache/chrome-devtools-mcp/chrome-profile-$CHANNEL` |
| Windows | `%HOMEPATH%/.cache/chrome-devtools-mcp/chrome-profile-$CHANNEL` |

- 目录在运行之间不会清除
- 使用 `--isolated=true` 可使用临时目录（关闭后自动清理）

---

## 八、隐私与数据收集

### 8.1 使用统计

- **默认启用**：收集工具调用成功率、延迟等信息
- **禁用方式**：
  ```json
  "args": ["-y", "chrome-devtools-mcp@latest", "--no-usage-statistics"]
  ```
- 或设置环境变量：`CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS=1` 或 `CI=1`

### 8.2 CrUX 数据

- 性能工具可能发送 URL 到 Google CrUX API 获取真实用户体验数据
- 禁用方式：`--no-performance-crux`

### 8.3 安全提示

> `chrome-devtools-mcp` 会暴露浏览器实例内容给 MCP 客户端。避免在浏览器中处理敏感或个人信息。

---

## 九、故障排除

### 9.1 调试模式

启动时启用调试并输出日志：

```bash
DEBUG=* npx chrome-devtools-mcp@latest --log-file=/path/to/debug.log
```

### 9.2 常见问题

| 问题 | 解决方案 |
|------|----------|
| `ERR_MODULE_NOT_FOUND` | 清除 npm 缓存：`rm -rf ~/.npm/_npx && npm cache clean --force` |
| `Target closed` 错误 | 确保没有 Chrome 实例运行；确保安装了最新稳定版 Chrome |
| macOS Web Bluetooth 崩溃 | 在 `系统设置 > 隐私与安全 > 蓝牙` 中授予 MCP 客户端蓝牙权限 |
| VM 连接主机失败 | 使用 SSH 隧道：`ssh -N -L 127.0.0.1:9222:127.0.0.1:9222 user@host` |
| WSL 问题 | 在 WSL 内安装 Chrome 或使用 Mirrored networking |

### 9.3 WSL Chrome 安装

```bash
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

---

## 十、Slim 模式工具

轻量模式仅包含 3 个工具：

| 工具 | 描述 |
|------|------|
| `navigate_page` | 页面导航 |
| `evaluate_script` | 执行 JavaScript |
| `take_screenshot` | 截图 |

适用于基本浏览器任务，资源消耗更低。

---

## 十一、调试 Android 上的 Chrome

参考官方文档：[Debugging Chrome on Android](https://developer.chrome.com/docs/devtools/remote-debugging/)

---

## 十二、相关资源

- **GitHub 仓库**: https://github.com/ChromeDevTools/chrome-devtools-mcp
- **工具参考文档**: [docs/tool-reference.md](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md)
- **故障排除指南**: [docs/troubleshooting.md](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/troubleshooting.md)
- **Chrome DevTools 文档**: https://developer.chrome.com/docs/devtools/
- **CrUX (Chrome User Experience Report)**: https://developer.chrome.com/docs/crux/

---

## 总结

Chrome DevTools MCP 是一个强大的工具，让 AI 编码助手能够：

1. **自动化浏览器操作** - 点击、填表、导航、截图
2. **性能分析** - 记录追踪、获取 Core Web Vitals、分析性能洞察
3. **网络调试** - 查看请求/响应、分析 API 调用
4. **控制台调试** - 执行脚本、查看日志、错误追踪
5. **设备模拟** - 网络限速、地理位置、视口调整

通过 MCP 协议，它可以无缝集成到各种 AI 编码工具中，让 AI 具备浏览器级别的调试和测试能力。
