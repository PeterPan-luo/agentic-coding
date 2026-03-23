# 阿里开源 Team 版 OpenClaw（HiClaw），5分钟完成本地安装

> 来源：阿里云开发者
> 作者：澄潭、望宸
> 原文链接：https://mp.weixin.qq.com/s/1zPiI3GIExxMnK4BtDzCCQ

---

## 一、背景：OpenClaw 的痛点问题

OpenClaw 作为模型服务的新入口，能帮你写代码、查邮件、操作 GitHub、设置定时任务等。但随着使用深入，暴露出以下核心问题：

```mermaid
mindmap
  root((OpenClaw痛点))
    安全风险
      每个Agent配置自己的API Key
      GitHub PAT、LLM Key散落各处
      CVE-2026-25253漏洞
      self-hackable架构风险
    记忆爆炸
      一个Agent承担太多角色
      skills目录混乱
      MEMORY.md混杂各种记忆
      浪费token且记忆混乱
    多Agent协作低效
      手动配置SubAgent
      手动分配任务
      手动同步进度
      花大量时间当保姆
    移动端体验差
      飞书钉钉接入流程长
      公司审批需几天几周
    配置门槛高
      安装配置需大半天
      出现付费安装服务
```

---

## 二、HiClaw 的定位

**HiClaw = OpenClaw 超进化 = Team 版的 OpenClaw**

核心创新：引入 **Manager Agent** 角色，它不直接干活，而是帮你管理 Worker Agent 团队。

### 架构示意

```mermaid
graph TB
    subgraph 本地环境
        M[Manager Agent<br/>AI 管家]
        W1[Worker Alice<br/>前端开发]
        W2[Worker Bob<br/>后端开发]
        W3[Worker ...<br/>其他角色]
        M -->|管理| W1
        M -->|管理| W2
        M -->|管理| W3
    end

    U[你<br/>真人管理员<br/>只需做决策] -->|指令| M

    style M fill:#f9f,stroke:#333,stroke-width:2px
    style U fill:#bbf,stroke:#333,stroke-width:2px
```

### 两种使用模式

```mermaid
flowchart LR
    subgraph 模式一
        A1[简单任务] --> A2[直接告诉Manager]
        A2 --> A3[Manager自己处理]
    end

    subgraph 模式二
        B1[复杂任务] --> B2[Manager拆解任务]
        B2 --> B3[分配给专业Worker]
        B3 --> B4[独立Skills和Memory]
    end
```

### 核心进化项

```mermaid
graph LR
    subgraph HiClaw进化
        E1[Manager Agent<br/>多Agent协调]
        E2[AI Gateway<br/>凭证安全]
        E3[Matrix Server<br/>移动端支持]
        E4[技能自主安装<br/>开放生态]
        E5[共享文件系统<br/>记忆隔离]
    end
```

---

## 三、安全风险的解决方案

### 3.1 凭证安全设计

```mermaid
flowchart TB
    subgraph OpenClaw原生架构
        O1[Agent A] -->|持有| K1[API Key]
        O2[Agent B] -->|持有| K2[GitHub PAT]
        O3[Agent C] -->|持有| K3[LLM Key]
        K1 -.->|风险:泄露| R1[❌ 不安全]
    end

    subgraph HiClaw架构
        H1[Worker A] -->|持有| T1[Consumer Token<br/>门禁卡]
        H2[Worker B] -->|持有| T2[Consumer Token]
        G[AI Gateway] -->|存储| K4[真实凭证]
        H1 -->|代理调用| G
        H2 -->|代理调用| G
        K4 -.->|安全| R2[✅ 凭证隔离]
    end
```

### 3.2 安全对比

| 维度 | OpenClaw 原生 | HiClaw |
|------|---------------|--------|
| 凭证持有 | 每个 Agent 自己持有 | Worker 只持有 Consumer Token |
| 泄漏途径 | Agent 可直接输出凭证 | Manager 无法访问真实凭证 |
| 攻击面 | 每个 Agent 都是入口 | 只有 Manager 需要防护 |

### 3.3 Worker 权限边界

```mermaid
graph LR
    subgraph Worker能看到
        A[✅ 任务文件、代码仓库]
        B[✅ 自己的工作目录]
        C[✅ Consumer Token]
    end

    subgraph Worker看不到
        D[❌ LLM API Key]
        E[❌ GitHub PAT]
        F[❌ 任何加密凭证]
    end
```

### 3.4 技能安全安装流程

```mermaid
sequenceDiagram
    participant M as Manager
    participant W as Worker
    participant S as skills.sh

    M->>W: 派发任务: "开发Higress WASM插件"
    W->>W: 发现缺少工具
    W->>S: skills find higress wasm
    S-->>W: 返回技能列表
    W->>S: skills add alibaba/higress@higress-wasm-go-plugin
    S-->>W: 技能安装完成(隔离容器内)
    W->>M: 任务完成

    Note over W: Worker运行在隔离容器<br/>不持有真实凭证
```

---

## 四、移动端体验的解决方案

```mermaid
flowchart TB
    subgraph OpenClaw
        O1[申请飞书/钉钉机器人] --> O2[公司审批流程]
        O2 --> O3[等待数天/数周]
        O3 --> O4[BOT API额度限制]
    end

    subgraph HiClaw
        H1[内置Matrix服务器]
        H2[Element Web客户端]
        H3[FluffyChat移动端]
        H4[消息实时推送]
        H5[所有对话可见]

        H1 --> H2
        H1 --> H3
        H1 --> H4
        H1 --> H5
    end

    style H1 fill:#9f9,stroke:#333
```

---

## 五、多Agent协作效率的解决方案

### 5.1 架构模式

```mermaid
graph TB
    subgraph Supervisor架构
        M1[Manager<br/>中心节点]
        W1[Worker 1]
        W2[Worker 2]
        W3[Worker 3]
        M1 --> W1
        M1 --> W2
        M1 --> W3
    end

    subgraph Swarm蜂群架构
        R[Matrix群聊房间]
        A[Alice: 我在做登录页面]
        B[Bob: 知道了,API配合设计]
        C[所有Worker可见完整上下文]
        R --> A
        R --> B
        R --> C
    end
```

### 5.2 防惊群设计

```mermaid
flowchart LR
    A[群聊消息] --> B{是否@某Agent?}
    B -->|是| C[触发LLM调用]
    B -->|否| D[不触发<br/>成本可控]
    C --> E[Agent响应]

    style B fill:#ff9,stroke:#333
```

### 5.3 Human in the Loop

```mermaid
sequenceDiagram
    participant U as 用户
    participant M as Manager
    participant A as Worker Alice
    participant B as Worker Bob

    U->>M: 创建项目
    M->>A: @alice 你有新任务
    A->>M: 任务完成
    M->>B: @bob 继续后续任务
    B->>M: 发现问题
    M->>U: @你 需要决策
    U->>A: 直接@alice 修正

    Note over U: 所有协作过程都在Matrix群聊里
    Note over M: 全程可见，随时介入
```

**核心优势**：
- **全程可见**：所有 Agent 的协作过程都在 Matrix 群聊里
- **随时介入**：发现问题可以直接 @某个 Agent 修正
- **自然交互**：就像在微信群里和一群同事协作

### 5.4 Manager 核心能力

```mermaid
graph LR
    subgraph Manager能力
        C1[Worker生命周期管理<br/>自动配置、技能分配]
        C2[自动分派任务<br/>拆解并分配任务]
        C3[Heartbeat自动监工<br/>定期检查状态]
        C4[项目群自动拉起<br/>创建Matrix Room]
    end
```

---

## 六、记忆爆炸的解决方案

### 6.1 架构设计

```mermaid
graph TB
    subgraph Matrix群聊房间
        M1[只保留有意义的沟通]
        M2[决策记录]
        M3[上下文精简]
    end

    subgraph MinIO共享文件系统
        F1[代码文件]
        F2[文档]
        F3[临时文件]
        F4[大量中间产物]
    end

    M1 -.->|有意义的信息| F1
    M2 -.-> F2

    style M3 fill:#9f9,stroke:#333
    style F4 fill:#ff9,stroke:#333
```

### 6.2 成本对比

```mermaid
graph LR
    subgraph 原生OpenClaw
        O1[代码: 3×50k×$3/M = $0.45]
        O2[信息: 10×100k×$3/M = $3.00]
        O3[总计: $3.45]
    end

    subgraph HiClaw按任务分配
        H1[代码: 3×50k×$3/M = $0.45<br/>Sonnet]
        H2[信息: 10×100k×$0.25/M = $0.25<br/>Haiku]
        H3[总计: $0.70<br/>节省80%]
    end

    style H3 fill:#9f9,stroke:#333
```

---

## 七、HiClaw 架构设计

### 7.1 整体架构

```mermaid
graph TB
    subgraph HiClaw All-in-One
        subgraph OpenClaw pi-mono
            CNS[中枢神经系统]
        end

        subgraph Higress AI Gateway
            GW[大脑接入]
            GW1[灵活切换LLM供应商]
            GW2[凭证集中管理]
            GW3[按需授权]
        end

        subgraph Tuwunel Matrix Server
            MS[感知器官]
            EW[Element Web]
            FC[FluffyChat]
        end
    end

    CNS <--> GW
    CNS <--> MS

    style CNS fill:#f9f,stroke:#333,stroke-width:2px
    style GW fill:#9f9,stroke:#333
    style MS fill:#99f,stroke:#333
```

### 7.2 组件说明

```mermaid
graph LR
    subgraph 组件列表
        C1[Higress Gateway<br/>端口:18080<br/>AI Gateway+反向代理]
        C2[Higress Console<br/>端口:18001<br/>模型配置、路由管理]
        C3[Element Web<br/>端口:18080<br/>对话客户端]
        C4[MinIO<br/>端口:9000/9001<br/>共享文件系统]
    end
```

---

## 八、快速开始

### 8.1 安装步骤

```mermaid
flowchart TB
    A[开始] --> B{操作系统?}
    B -->|macOS/Linux| C[bash < curl -sSL<br/>https://higress.ai/hiclaw/install.sh]
    B -->|Windows| D[PowerShell 7+<br/>运行安装脚本]
    C --> E[智能检测时区<br/>选择最近镜像]
    D --> E
    E --> F[Docker封装<br/>所有组件容器化]
    F --> G[只需配置LLM API Key]
    G --> H[安装完成]

    style H fill:#9f9,stroke:#333
```

### 8.2 使用流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant B as 浏览器
    participant M as Manager
    participant W as Worker

    U->>B: 打开 http://127.0.0.1:18088
    B->>U: 显示登录页面
    U->>B: 输入用户名密码
    B->>M: 连接Manager对话
    U->>M: 创建Worker
    M->>W: 自动配置Worker
    U->>M: 分配任务
    M->>W: @Worker 执行任务
    W->>M: 任务完成
    M->>U: 汇报结果
```

### 8.3 移动端接入

```mermaid
flowchart LR
    A[下载FluffyChat] --> B[选择其他服务器]
    B --> C[填入Matrix服务器地址]
    C --> D[随时查看进度]
    D --> E[随时干预]
```

---

## 九、Showcase：实现一款 SaaS 产品

### 9.1 团队组建

```mermaid
graph TB
    subgraph AI团队
        M[Manager<br/>项目协调]
        A[Alex<br/>产品经理]
        S[Sam<br/>全栈开发]
        T[Taylor<br/>内容运营]
        J[Jordan<br/>数据分析]
    end

    U[你] --> M
    M --> A
    M --> S
    M --> T
    M --> J

    style M fill:#f9f,stroke:#333,stroke-width:2px
    style U fill:#bbf,stroke:#333,stroke-width:2px
```

### 9.2 项目执行流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant M as Manager
    participant A as Alex(PM)
    participant S as Sam(Dev)
    participant T as Taylor(运营)
    participant J as Jordan(数据)

    U->>M: 启动项目: AI写作助手MVP
    M->>M: 创建项目群,起草计划
    M->>U: 展示计划请确认
    U->>M: 确认

    rect rgb(200, 230, 200)
        Note over M,A: Phase 1: 产品定义
        M->>A: task-001: 竞品调研&PRD
        A->>M: PRD完成
    end

    rect rgb(200, 200, 230)
        Note over M,S: Phase 2: 开发
        M->>S: task-002: 技术选型&架构
        S->>M: 技术栈确定
        M->>S: task-003: 核心功能开发
        S->>M: Demo部署完成
        M->>A: task-004: 产品验收
        A->>M: 发现问题,需要修改
        M->>S: task-006: 修改
        S->>M: 修改完成
    end

    rect rgb(230, 200, 200)
        Note over M,T: Phase 3: 上线准备
        M->>T: task-005: 发布素材
        T->>M: 素材就绪
    end

    M->>U: MVP开发完成!

    rect rgb(230, 230, 200)
        Note over M,J: 数据监控
        M->>J: 配置数据埋点
        J->>M: 首日数据报告
    end

    M->>U: 项目日报
```

### 9.3 项目计划示例

```mermaid
gantt
    title AI写作助手MVP 项目计划
    dateFormat  YYYY-MM-DD
    section Phase1
    竞品调研&PRD (alex)     :a1, 2024-01-01, 1d
    section Phase2
    技术选型&架构 (sam)     :a2, after a1, 1d
    核心功能开发 (sam)      :a3, after a2, 1d
    代码审查 (alex)         :a4, after a3, 1d
    section Phase3
    发布素材准备 (taylor)   :a5, after a1, 2d
```

---

## 十、适用人群

```mermaid
mindmap
  root((HiClaw适用人群))
    独立开发者
      一个人干一个团队的活
    OpenClaw深度用户
      想要更安全更易用的体验
    一人公司创始人
      需要AI员工分担工作
    企业
      构建数字员工
```

---

## 十一、技术栈

```mermaid
graph LR
    subgraph 开源组件
        A[OpenClaw]
        B[Higress AI Gateway]
        C[Element IM客户端]
        D[Tuwunel IM服务器]
        E[MinIO共享文件系统]
        F[Matrix实时通信协议]
    end

    subgraph 协议
        G[Apache 2.0]
    end

    A --> G
    B --> G
    C --> G
    D --> G
    E --> G
```

---

## 十二、相关链接

| 类型 | 链接 |
|------|------|
| GitHub | https://github.com/higress-group/hiclaw |
| 文档 | https://github.com/higress-group/hiclaw/tree/main/docs |
| 官网 | https://higress.ai/hiclaw |
| 钉钉交流群 | 163855016601 |
| Discord | https://discord.gg/n6mV8xEYUF |

---

## 总结

HiClaw 通过以下核心设计解决了 OpenClaw 的落地痛点：

1. **Manager Agent 架构** - 像贾维斯一样管理 AI 员工团队
2. **AI Gateway 凭证隔离** - Worker 永远接触不到真实凭证
3. **内置 Matrix Server** - 零对接成本的移动端支持
4. **共享上下文 + 防惊群** - 高效透明的多 Agent 协作
5. **MinIO 共享文件系统** - 工作中间产物不污染上下文
6. **All-in-One 封装** - 5分钟完成本地安装

> **核心价值**：一个 AI，带着 4 个 AI 员工，干完了一个团队的活。而你只需要躺在沙发上在手机上查看进度，并在关键决策时参与指导。
