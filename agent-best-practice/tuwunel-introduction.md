# Tuwunel 框架介绍及使用指南

## 概述

**Tuwunel** 是一个高性能的 Matrix 家服务器（Homeserver），完全使用 **Rust** 编写。它是 **conduwuit** 的官方继任者，可以用作 Synapse 的替代方案，与你喜欢的客户端、桥接器或机器人配合使用。

- **GitHub**: https://github.com/matrix-construct/tuwunel
- **Stars**: 359+
- **Forks**: 21+
- **License**: Apache-2.0

## 主要特性

1. **高性能** - 完全使用 Rust 编写，具有出色的性能和内存安全性
2. **企业级就绪** - 可扩展、低成本的企业解决方案
3. **社区驱动** - 由全职员工持续开发
4. **Matrix 规范完整实现** - 几乎完整实现了 Matrix 规范
5. **瑞士政府赞助** - 目前已部署用于瑞士公民服务

## 安装方式

### 1. Docker（推荐）

```bash
# DockerHub
docker pull jevolk/tuwunel:latest

# GitHub Container Registry
docker pull ghcr.io/matrix-construct/tuwunel:latest
```

### 2. 二进制文件

从 [GitHub Releases](https://github.com/matrix-construct/tuwunel/releases) 下载静态二进制文件。

### 3. 包管理器

| 系统            | 包名                                           |
| ------------- | -------------------------------------------- |
| Arch Linux    | `tuwunel` 或 `tuwunel-git`                    |
| Nix/NixOS     | `matrix-tuwunel` / `services.matrix-tuwunel` |
| Alpine        | `tuwunel`                                    |
| Debian/Ubuntu | `.deb` 包（从 Releases 下载）                      |
| RHEL/CentOS   | `.rpm` 包（从 Releases 下载）                      |

### 4. 源码编译

```bash
git clone https://github.com/matrix-construct/tuwunel.git
cd tuwunel
cargo build --release
```

## 快速开始

### 步骤 1: 配置

复制并编辑示例配置文件 `tuwunel-example.toml`：

```bash
# 必须配置的选项
server_name = "your-domain.com"
database_path = "/path/to/database"
```

> **提示**: 避免使用子域名作为 `server_name`。你可以稍后使用 `.well-known` 文件进行委托，但永远无法更改 `server_name`。

### 步骤 2: 设置 TLS 证书

推荐使用 **Caddy** 反向代理，它可以自动处理证书续订。

示例 `/etc/caddy/Caddyfile` 配置（配合 Element 客户端）：

```caddyfile
tuwunel.me, tuwunel.me:8448 {
    reverse_proxy localhost:8008
}

web.tuwunel.me {
    root * /var/www/element/
    file_server
}
```

重载配置：

```bash
caddy reload --config /etc/caddy/Caddyfile
```

### 步骤 3: 启动服务器

```bash
# 直接启动
./tuwunel

# 或使用 Docker
docker run -d \
  -v /path/to/config:/etc/tuwunel \
  -p 8008:8008 \
  jevolk/tuwunel:latest
```

### 步骤 4: 注册用户

1. 连接你的 Matrix 客户端
2. 注册第一个用户名
3. **第一个注册的用户自动获得服务器管理员权限**

> **提示**: 配置一个秘密的 `registration_token` 并设置 `allow_registration = true` 以控制注册。

## 迁移指南

### 从 conduwuit 迁移

✅ **支持** - 最少支持一年，可能无限期支持

迁移非常简单，只需：
1. 更新到最新的 Tuwunel
2. 将可执行文件路径从 `conduwuit` 改为 `tuwunel`

所有 `conduwuit` 相关配置仍然被识别，包括：
- 环境变量前缀 `CONDUWUIT_`
- 旧版前缀 `CONDUIT_`

### 从 Synapse 迁移

❌ **暂不支持** - 计划中，订阅 [Issue #2](https://github.com/matrix-construct/tuwunel/issues/2)

### 从 Conduit 迁移

❌ **暂不支持** - 计划中，订阅 [Issue #41](https://github.com/matrix-construct/tuwunel/issues/41)

> ⚠️ **警告**: 永远不要在不同的 Conduit 分支之间切换，否则会损坏数据库！

## 版本升级与降级

- **降级总是安全的**，但可能被版本保护机制阻止
- **主分支** (`main`) 始终是相对安全的
- **建议使用 `:latest` 标签** 进行自动更新
- **`:preview` 标签** 提供最新的发布候选版本

## 获取帮助

### 官方支持

- **私信**: [@jason:tuwunel.me](https://matrix.to/#/@jason:tuwunel.me)
- **紧急联系**: jasonzemos@gmail.com

### 社区支持

- **非官方聊天室**: [#tuwunel:matrix.org](https://matrix.to/#/#tuwunel:matrix.org)
- **GitHub Issues**: https://github.com/matrix-construct/tuwunel/issues

## 示例 Docker Compose

```yaml
version: '3'

services:
  tuwunel:
    image: jevolk/tuwunel:latest
    container_name: tuwunel
    restart: unless-stopped
    ports:
      - "8008:8008"
      - "8448:8448"
    volumes:
      - ./config:/etc/tuwunel
      - ./data:/var/lib/tuwunel
    environment:
      - TUWUNEL_SERVER_NAME=your-domain.com
      - TUWUNEL_DATABASE_PATH=/var/lib/tuwunel
      - TUWUNEL_ALLOW_REGISTRATION=true
      - TUWUNEL_REGISTRATION_TOKEN=your-secret-token
```

## 配置示例

```toml
# tuwunel.toml

# 服务器名称（必需）
server_name = "example.com"

# 数据库路径（必需）
database_path = "/var/lib/tuwunel"

# 监听地址
address = "127.0.0.1"
port = 8008

# 注册设置
allow_registration = true
registration_token = "your-secure-token"

# 日志级别
log = "info"

# 最大请求体大小
max_request_size = 20_000_000  # 20 MB
```

## 与其他方案对比

| 特性 | Tuwunel | Synapse | Conduit |
|------|---------|---------|---------|
| 语言 | Rust | Python | Rust |
| 性能 | 高 | 中等 | 高 |
| 内存占用 | 低 | 高 | 低 |
| Matrix 规范 | 几乎完整 | 完整 | 部分 |
| 企业支持 | 是 | 是 | 否 |

## 相关链接

- [GitHub 仓库](https://github.com/matrix-construct/tuwunel)
- [GitHub Releases](https://github.com/matrix-construct/tuwunel/releases)
- [GitHub Issues](https://github.com/matrix-construct/tuwunel/issues)
- [This Week in Matrix - Tuwunel 相关](https://matrix.org/blog/2026/02/06/this-week-in-matrix-2026-02-06/)
- [Cloudflare: Serverless Matrix Homeserver](https://blog.cloudflare.com/serverless-matrix-homeserver-workers/)

---

> **Tuwunel 的主题是"共情"** - 基于 Edith Stein 的著作。共情是我们处理每条信息以及我们在每次对话中对他人责任的基础。
