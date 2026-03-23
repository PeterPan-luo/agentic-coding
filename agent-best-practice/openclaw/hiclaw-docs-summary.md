# HiClaw 文档汇总

> 来源: https://github.com/alibaba/hiclaw/tree/main/docs/zh-cn

---

## 目录

1. [系统概览](#系统概览)
2. [快速入门](#快速入门)
3. [组件详解](#组件详解)
4. [Manager 使用指南](#manager-使用指南)
5. [Worker 使用指南](#worker-使用指南)
6. [开发指南](#开发指南)
7. [常见问题](#常见问题)

---

## 系统概览

HiClaw 是一个 **Agent 团队系统**，让多个 AI Agent 通过即时通讯（Matrix 协议）在人工监督下协同工作，同时具备企业级安全特性。

### 核心架构

```
┌─────────────────────────────────────────────────────────────────┐
│                      Manager 容器                                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │ Higress AI   │ │ Tuwunel      │ │ Element Web  │            │
│  │ 网关 :8080   │ │ Matrix :6167 │ │ Nginx :8088  │            │
│  └──────────────┘ └──────────────┘ └──────────────┘            │
│  ┌──────────────┐ ┌──────────────┐                             │
│  │ MinIO        │ │ Manager      │                             │
│  │ :9000/:9001  │ │ Agent        │                             │
│  └──────────────┘ └──────────────┘                             │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│ Worker Alice  │     │ Worker Bob    │     │ Worker ...    │
│ OpenClaw      │     │ OpenClaw      │     │ OpenClaw      │
│ mc + mcporter │     │ mc + mcporter │     │ mc + mcporter │
└───────────────┘     └───────────────┘     └───────────────┘
```

### 核心特性

- **IM-based 多 Agent 协作**: 通过 Matrix 协议实现 Agent 间通信
- **Human-in-the-Loop**: 人工管理员可随时介入监督
- **企业级安全**: 集中式凭据管理，Worker 永不接触敏感凭据
- **MCP 集成**: 支持 GitHub、GitLab 等外部工具
- **动态权限控制**: 可随时授予/撤销 Worker 的工具访问权限

---

## 快速入门

### 前置条件

- 已安装并运行 Docker
- 一个 LLM API Key（如阿里云百炼 Qwen、OpenAI 等）
- （可选）GitHub PAT，用于 GitHub 协作功能

### 安装步骤

**方式 A：一键安装**

```bash
bash <(curl -sSL https://higress.ai/hiclaw/install.sh)
```

**方式 B：使用 Make**

```bash
HICLAW_LLM_API_KEY="sk-xxx" make install
```

### 登录 Element Web

访问 http://127.0.0.1:18088，使用安装时设置的管理员凭据登录。

### 创建第一个 Worker

在 Element Web 中向 `manager` 用户发送私信：

> 请为我创建一个名为 alice 的 Worker，负责前端开发任务。

### 分配任务

在 Alice 的房间中发送：

> Alice，请为一个 hello-world 项目创建一个简单的 README.md。

---

## 组件详解

### AI 网关（Higress）

所有外部访问的统一入口：

| 端口 | 服务 | 用途 |
|------|------|------|
| 8080 | 网关 | 反向代理（宿主机默认 18080） |
| 8001 | 控制台 | 管理 API（宿主机默认 18001） |

**已配置的路由：**

- `matrix-local.hiclaw.io` → Matrix 服务器
- `matrix-client-local.hiclaw.io` → Element Web
- `fs-local.hiclaw.io` → MinIO 文件系统
- `aigw-local.hiclaw.io` → AI 网关（LLM + MCP）

### Matrix 服务器（Tuwunel）

- 高性能 Matrix 服务器（conduwuit 的 fork）
- 管理人工管理员、Manager 和 Worker 之间的所有 IM 通信
- 支持单步注册（使用 token）

### HTTP 文件系统（MinIO）

- 集中式文件存储
- `mc mirror --watch` 提供实时双向同步
- 所有 Agent 配置、任务说明和结果均存储于此

### Manager Agent（OpenClaw）

负责协调整个团队：

- 接收人工管理员的任务
- 创建 Worker（Matrix 账号 + Higress Consumer + 配置文件）
- 分配和跟踪任务
- 执行心跳检查
- 管理凭据和访问控制
- 自动停止/启动空闲 Worker

### Worker Agent（OpenClaw）

轻量级无状态容器：

- 启动时从 MinIO 拉取配置
- 通过 Matrix 房间通信
- 使用 mcporter CLI 调用 MCP Server 工具
- 可随时销毁和重建，不会丢失状态

---

## Manager 使用指南

### 环境变量配置

| 变量                     | 必填  | 默认值                | 说明          |
| ---------------------- | --- | ------------------ | ----------- |
| `HICLAW_LLM_API_KEY`   | 是   | -                  | LLM API Key |
| `HICLAW_LLM_PROVIDER`  | 否   | `qwen`             | LLM 提供商     |
| `HICLAW_DEFAULT_MODEL` | 否   | `qwen3.5-plus`     | 默认模型        |
| `HICLAW_ADMIN_USER`    | 否   | `admin`            | 管理员用户名      |
| `HICLAW_GITHUB_TOKEN`  | 否   | -                  | GitHub PAT  |
| `HICLAW_WORKSPACE_DIR` | 否   | `~/hiclaw-manager` | 工作空间目录      |

### 多渠道通信

Manager 支持多种通信渠道：

- Matrix（默认）
- Discord
- 飞书
- Telegram
- 企业微信

### 会话管理

**会话保留策略：**

- 私信会话：每天 04:00 重置
- 群组房间：2 天无活动后重置

**每日保活通知：**

每天 10:00 发送保活通知，提醒管理员对活跃房间进行保活操作。

### YOLO 模式

完全自主运行模式，跳过所有交互式管理员提示：

```bash
# 启用 YOLO 模式
docker exec hiclaw-manager touch /root/manager-workspace/yolo-mode
```

### 监控与日志

```bash
# 查看所有组件日志
docker logs hiclaw-manager -f

# 查看特定组件日志
docker exec hiclaw-manager cat /var/log/hiclaw/manager-agent.log
docker exec hiclaw-manager cat /var/log/hiclaw/tuwunel.log
docker exec hiclaw-manager cat /var/log/hiclaw/higress-console.log
```

---

## Worker 使用指南

### 安装方式

**方式一：直接创建（推荐）**

Manager 通过挂载的容器运行时 socket 自动创建 Worker 容器：

> 帮我创建一个名为 alice 的 Worker，用于前端开发。直接创建。

**方式二：Docker Run 命令**

Manager 提供 `docker run` 命令，手动执行：

```bash
docker run -d --name hiclaw-worker-alice \
-e HICLAW_WORKER_NAME=alice \
-e HICLAW_FS_ENDPOINT=http://<manager-ip>:9000 \
-e HICLAW_FS_ACCESS_KEY=<key> \
-e HICLAW_FS_SECRET_KEY=<secret> \
hiclaw/worker-agent:latest
```

### 故障排查

**Worker 无法启动：**

```bash
docker logs hiclaw-worker-alice
```

**Worker 无法连接 Matrix：**

```bash
docker exec hiclaw-worker-alice curl -sf http://matrix-local.hiclaw.io:18080/_matrix/client/versions
```

**Worker 无法访问 LLM：**

```bash
docker exec hiclaw-worker-alice curl -sf \
-H "Authorization: Bearer <token>" \
http://aigw-local.hiclaw.io:8080/v1/models
```

### 生命周期管理

- **自动停止**：空闲 Worker 在超时后自动停止
- **自动启动**：任务分配时自动唤醒
- **重启后重建**：Manager 重启时自动重建缺失的 Worker 容器

---

## 开发指南

### 本地构建镜像

```bash
# 构建所有镜像
make build

# 仅构建 Manager
make build-manager

# 仅构建 Worker
make build-worker

# 指定版本标签
make build VERSION=0.1.0
```

### 推送镜像

```bash
# 多架构推送（amd64 + arm64）
make push VERSION=0.1.0 REGISTRY=ghcr.io REPO=higress-group/hiclaw
```

### 运行测试

```bash
# 完整测试套件
export HICLAW_LLM_API_KEY="your-api-key"
make test

# 指定测试
make test TEST_FILTER="01 02 03"

# 快速冒烟测试
make test-quick
```

### 修改代码

**修改 Agent 行为：**

- Manager SOUL: `manager/agent/SOUL.md`
- Manager 心跳: `manager/agent/HEARTBEAT.md`
- 技能: `manager/agent/skills/*/SKILL.md`

**添加新的 MCP Server：**

1. 在 `setup-higress.sh` 中添加服务器配置
2. 创建 Worker 技能 SKILL.md
3. 添加测试覆盖

---

## 常见问题

### Q: Manager Agent 启动超时或失败？

进容器查看日志：

```bash
docker exec -it hiclaw-manager cat /var/log/hiclaw/manager-agent.log
```

可能原因：
- Docker VM 内存不足（建议 4GB+）
- 配置脏数据（重新安装）
- Mac M 系列芯片 + 低版本 Docker（升级到 4.39.0+）

### Q: 局域网其他电脑如何访问？

- Element Web: `http://<局域网IP>:18088`
- Matrix Server: `http://<局域网IP>:18080`

### Q: 如何切换模型？

直接告诉 Manager：

> 切换到 `claude-3-5-sonnet`

Manager 会自动更新配置中的 `contextWindow` 和 `maxTokens`。

### Q: Worker 一直显示"输入中"？

正常现象，OpenClaw 正在执行任务。单次任务超时为 30 分钟。

查看执行细节：

```bash
docker exec -it hiclaw-manager ls .openclaw/agents/main/sessions/
```

### Q: HTTP 401: invalid access token？

检查是否选择了百炼 Coding Plan 但未激活：

1. 访问：https://www.aliyun.com/benefit/scene/codingplan
2. 使用阿里云账号登录
3. 完成激活

### Q: 如何对接飞书/钉钉/Discord/Telegram？

修改 `~/hiclaw-manager/openclaw.json`，参照 [OpenClaw 渠道文档](https://docs.openclaw.ai) 配置。

---

## 文件系统布局

### Manager 工作空间

```
~/hiclaw-manager/
├── SOUL.md                  # Manager 身份
├── AGENTS.md                # 工作空间指南
├── HEARTBEAT.md             # 心跳检查清单
├── openclaw.json            # 生成的配置
├── skills/                  # Manager 技能
├── worker-skills/           # Worker 技能定义
├── workers-registry.json    # Worker 注册信息
├── state.json               # 活跃任务状态
├── worker-lifecycle.json    # Worker 生命周期
├── primary-channel.json     # 主通知渠道
├── trusted-contacts.json    # 受信联系人
├── coding-cli-config.json   # 编码 CLI 配置
├── yolo-mode                # YOLO 模式标记
└── memory/                  # 记忆文件
```

### MinIO 对象存储

```
MinIO bucket: hiclaw-storage/
├── agents/
│   ├── alice/               # Worker Alice 配置
│   │   ├── SOUL.md
│   │   ├── openclaw.json
│   │   ├── skills/
│   │   └── mcporter-servers.json
│   └── bob/                 # Worker Bob 配置
├── shared/
│   ├── tasks/               # 任务规格和结果
│   │   └── task-{id}/
│   │       ├── meta.json    # 任务元数据
│   │       ├── spec.md      # 任务规格
│   │       ├── base/        # 参考文件
│   │       └── result.md    # 任务结果
│   └── knowledge/           # 共享参考资料
└── workers/                 # Worker 工作产出
```

---

## 安全模型

```
┌──────────────────────────────────────┐
│            Higress 网关              │
│   Consumer key-auth（BEARER token）  │
│                                      │
│  manager: 完全访问权限               │
│  worker-alice: AI + FS + MCP(github) │
│  worker-bob:   AI + FS              │
└──────────────────────────────────────┘
```

- 每个 Worker 拥有唯一的 Consumer 和 BEARER token
- Manager 控制每个 Worker 可访问的路由和 MCP Server
- 外部 API 凭据集中存储在 MCP Server 配置中
- Worker 永远无法直接看到外部 API 凭据

---

## 通信模型

所有通信都在 Matrix 房间中进行：

```
房间："Worker: Alice"
├── 成员：@admin、@manager、@alice
├── Manager 分配任务 → 所有人可见
├── Alice 汇报进度 → 所有人可见
├── 人工管理员随时可以介入 → 所有人可见
└── Manager 和 Worker 之间没有隐藏通信
```

---

## 相关链接

- **GitHub**: https://github.com/alibaba/hiclaw
- **Higress AI**: https://higress.ai
- **OpenClaw 文档**: https://docs.openclaw.ai
