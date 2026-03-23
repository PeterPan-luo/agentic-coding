# CLI-Anything 项目文档

> **让所有软件都能被 Agent 驱动**
>
> 今天的软件为人而生，明天的用户是 Agent。
> CLI-Anything：连接 AI Agent 与全世界软件的桥梁。

---

## 项目概述

CLI-Anything 是一个 Claude Code 插件，通过**一行命令**，让任意软件接入 OpenClaw、nanobot、Cursor、Claude Code 等 Agent 框架。

### CLI 的核心优势

| 特性 | 说明 |
|------|------|
| **结构化、可组合** | 文本命令天然匹配 LLM 的输入格式，可自由串联成复杂工作流 |
| **轻量且通用** | 几乎零开销，跨平台运行，不依赖额外环境 |
| **自描述** | 一个 `--help` 就能让 Agent 自动发现所有功能 |
| **久经验证** | Claude Code 每天通过 CLI 执行数以千计的真实任务 |
| **Agent 友好** | 结构化 JSON 输出，Agent 无需任何额外解析 |
| **确定且可靠** | 输出稳定一致，Agent 行为可预测 |

---

## 快速上手

### 环境要求

- Claude Code（需支持插件）
- Python 3.10+
- 目标软件已安装

### 安装步骤

```bash
# 第一步：添加插件市场
/plugin marketplace add HKUDS/CLI-Anything

# 第二步：安装插件
/plugin install cli-anything

# 第三步：为软件生成 CLI
/cli-anything ./gimp
```

### 备选方案：手动安装

```bash
git clone https://github.com/HKUDS/CLI-Anything.git
cp -r CLI-Anything/cli-anything-plugin ~/.claude/plugins/cli-anything
/reload-plugins
```

---

## 7 阶段全自动流水线

完整流水线自动执行：

1. **🔍 分析** — 扫描源码，将 GUI 操作映射到 API
2. **📐 设计** — 规划命令分组、状态模型、输出格式
3. **🔨 实现** — 构建 Click CLI，包含 REPL、JSON 输出、撤销/重做
4. **📋 规划测试** — 生成 TEST.md，涵盖单元测试和端到端测试计划
5. **🧪 编写测试** — 实现完整测试套件
6. **📝 文档** — 更新 TEST.md，写入测试结果
7. **📦 发布** — 生成 `setup.py`，安装到 PATH

---

## 适用场景

| 类别              | 典型软件                                                   |
| --------------- | ------------------------------------------------------ |
| **GitHub 开源项目** | VSCodium、WordPress、Calibre、Zotero、Joplin、Logseq、Penpot |
| **AI/ML 平台**    | Stable Diffusion WebUI、ComfyUI、InvokeAI、Open WebUI     |
| **数据与分析**       | JupyterLab、Apache Superset、Metabase、DBeaver、KNIME      |
| **开发工具**        | Jenkins、Gitea、Portainer、pgAdmin、SonarQube、ArgoCD       |
| **创意与媒体**       | Blender、GIMP、OBS Studio、Audacity、Krita、Kdenlive        |
| **图表与可视化**      | Draw.io、Mermaid、PlantUML、Excalidraw                    |
| **科学计算**        | ImageJ、FreeCAD、QGIS、ParaView、KiCad                     |
| **企业与办公**       | NextCloud、GitLab、Grafana、Mattermost、LibreOffice、Odoo   |

---

## 核心优势

| 现有痛点 | CLI-Anything 的解决方案 |
|----------|------------------------|
| AI 用不了真正的专业工具 | 直接对接真实软件后端，完整的专业能力，零妥协 |
| GUI 自动化三天两头崩 | 告别截图、点击和 RPA 的脆弱性，纯命令行操控 |
| Agent 需要结构化数据 | 内置 JSON 输出供 Agent 直接消费 |
| 定制集成太贵 | 一个插件自动生成 CLI，经过验证的 7 阶段流水线 |
| 原型和生产线差距大 | 1,436+ 测试用例，全部在真实软件上验证通过 |

---

## 架构设计

### 核心设计原则

1. **真实软件集成** — CLI 生成合法的项目文件，然后交给真实应用去渲染
2. **灵活的交互模式** — 有状态的 REPL 用于 Agent 交互会话，子命令模式用于脚本
3. **一致的使用体验** — 所有生成的 CLI 共享统一的 REPL 界面
4. **Agent 原生设计** — 每个命令内置 `--json` 参数，Agent 通过 `--help` 和 `which` 发现能力
5. **零妥协的依赖策略** — 真实软件是硬性要求，后端缺失时测试直接失败

---

## 插件命令

| 命令 | 说明 |
|------|------|
| `/cli-anything <软件路径或仓库>` | 构建完整的 CLI —— 全部 7 个阶段 |
| `/cli-anything:refine <软件路径> [聚焦方向]` | 优化已有的 CLI |
| `/cli-anything:test <软件路径或仓库>` | 运行测试并更新 TEST.md |
| `/cli-anything:validate <软件路径或仓库>` | 按照 HARNESS.md 标准进行验证 |

### 使用示例

```bash
# 从本地源码构建
/cli-anything /home/user/gimp

# 从 GitHub 仓库构建
/cli-anything https://github.com/blender/blender

# 优化已有的 CLI
/cli-anything:refine /home/user/gimp
/cli-anything:refine /home/user/shotcut "画中画和视频叠加合成"

# 运行测试
/cli-anything:test /home/user/inkscape

# 验证
/cli-anything:validate /home/user/audacity
```

---

## 使用生成的 CLI

```bash
# 安装
cd <软件名>/agent-harness
pip install -e .

# 验证安装
which cli-anything-<软件名>

# 开始使用
cli-anything-<软件名> --help
cli-anything-<软件名>                    # 进入 REPL
cli-anything-<软件名> --json <命令>      # JSON 输出供 Agent 使用
```

### REPL 模式示例

```bash
$ cli-anything-blender
╔══════════════════════════════════════════╗
║       cli-anything-blender v1.0.0       ║
║     Blender CLI for AI Agents           ║
╚══════════════════════════════════════════╝

blender> scene new --name ProductShot
✓ Created scene: ProductShot

blender[ProductShot]> object add-mesh --type cube --location 0 0 1
✓ Added mesh: Cube at (0, 0, 1)

blender[ProductShot]*> render execute --output render.png --engine CYCLES
✓ Rendered: render.png (1920×1080, 2.3 MB) via blender --background

blender[ProductShot]> exit
Goodbye! 👋
```

---

## 测试结果

在 9 款复杂开源应用上实测，全部 1,436 项测试 **100% 通过**。

| 软件 | 领域 | 测试数量 |
|------|------|----------|
| GIMP | 图像编辑 | 107 |
| Blender | 3D 建模与渲染 | 208 |
| Inkscape | 矢量图形 | 202 |
| Audacity | 音频制作 | 161 |
| LibreOffice | 办公套件 | 158 |
| OBS Studio | 直播与录制 | 153 |
| Kdenlive | 视频剪辑 | 155 |
| Shotcut | 视频剪辑 | 154 |
| Draw.io | 图表绘制 | 138 |

### 测试层级

| 测试层级 | 说明 |
|----------|------|
| **单元测试** | 每个核心函数的隔离验证，使用合成数据 |
| **端到端测试（原生）** | 项目文件的完整生成流程 |
| **端到端测试（真实后端）** | 调用真实软件并验证输出 |
| **CLI 子进程测试** | 通过 subprocess 调用已安装命令 |

---

## 项目结构

```
cli-anything/
├── README.md                    # 英文文档
├── README_CN.md                 # 中文文档
├── assets/                      # 图片和媒体文件
├── cli-anything-plugin/         # Claude Code 插件
│   ├── HARNESS.md               # 方法论 SOP（唯一权威来源）
│   ├── README.md                # 插件文档
│   ├── QUICKSTART.md            # 5 分钟快速上手
│   ├── PUBLISHING.md            # 分发与发布指南
│   ├── repl_skin.py             # 统一 REPL 界面
│   ├── commands/                # 插件命令定义
│   └── scripts/                 # 安装脚本
├── gimp/agent-harness/          # GIMP CLI
├── blender/agent-harness/       # Blender CLI
├── inkscape/agent-harness/      # Inkscape CLI
├── audacity/agent-harness/      # Audacity CLI
├── libreoffice/agent-harness/   # LibreOffice CLI
├── obs-studio/agent-harness/    # OBS Studio CLI
├── kdenlive/agent-harness/      # Kdenlive CLI
├── shotcut/agent-harness/       # Shotcut CLI
└── drawio/agent-harness/        # Draw.io CLI
```

---

## HARNESS.md 核心经验

| 经验 | 说明 |
|------|------|
| **必须用真实软件** | CLI 必须调用真实应用进行渲染，不能用替代品 |
| **渲染鸿沟** | GUI 应用在渲染时才应用特效，要用原生渲染器 |
| **滤镜转译** | 在不同格式间映射特效时要注意：重复滤镜合并、流排序、参数空间差异 |
| **时间码精度** | 非整数帧率会导致累积舍入误差，用 `round()` 而非 `int()` |
| **输出验证** | 不要因为进程退出码为 0 就信任导出成功，要验证魔术字节、结构等 |

---

## 运行测试

```bash
# 运行某个 CLI 的测试
cd <软件名>/agent-harness
python3 -m pytest cli_anything/<软件名>/tests/ -v

# 强制安装模式（推荐用于验证）
CLI_ANYTHING_FORCE_INSTALLED=1 python3 -m pytest cli_anything/<软件名>/tests/ -v -s
```

---

## 参与贡献

- **新的目标软件** — 用插件生成 CLI，通过 PUBLISHING.md 提交成果
- **方法论改进** — 向 HARNESS.md 提 PR
- **插件增强** — 新命令、阶段优化、更好的验证逻辑
- **测试覆盖** — 更多端到端场景、边界情况、工作流测试

---

## 许可证

MIT License — 可自由使用、修改和分发。

---

## 相关链接

- GitHub 仓库: https://github.com/HKUDS/CLI-Anything
- 中文文档: https://github.com/HKUDS/CLI-Anything/blob/main/README_CN.md

---

> **CLI-Anything** — _一行命令，让任何软件成为 Agent 的原生工具。_
>
> 为 AI Agent 时代而生 | 9 款专业软件实测 | 1,436 项测试全部通过
