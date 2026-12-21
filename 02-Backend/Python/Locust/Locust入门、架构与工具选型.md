---
tags: [locust, 架构, 性能测试, 选型]
category: 02-Backend/Python/Locust
created: 2026-07-30
updated: 2026-11-03
status: 🟡 学习中
source: Locust入门、架构与工具选型.md
---
# Locust入门、架构与工具选型

## 📌 一句话总结
> Locust 基于 gevent 协程，用同步代码的写法实现异步并发，采用 Master-Worker 星型拓扑 + ZeroMQ 的轻量分布式架构；脚本即纯 Python 代码，调试与 CI/CD 集成成本最低；生产级负载压测应优先选择 `FastHttpUser`。

## 🧭 内容导航
- [一、工具选型对比](#一工具选型对比)
- [二、gevent 协程并发内核](#二gevent-协程并发内核)
- [三、HttpUser 与 FastHttpUser 选型](#三httpuser-与-fasthttpuser-选型)
- [四、分布式架构与核心组件](#四分布式架构与核心组件)
- [五、运行时序与统计聚合](#五运行时序与统计聚合)
- [六、容器化部署与扩容](#六容器化部署与扩容)
- [七、单机多进程与分布式取舍](#七单机多进程与分布式取舍)

---

## 一、工具选型对比

JMeter、Gatling 和 Locust 分别代表了性能测试工具演进的三个不同代际。选型不仅是选工具，更是选**团队的技术栈适配度**和**测试资产的长期维护成本**。以下从**架构内核、脚本范式、调试体验、资源消耗、生态集成**五个维度拆解。

### 1.1 并发模型与架构内核（最本质差异）

| 工具 | 并发模型 | 资源调度单位 | 内核语言 |
| :--- | :--- | :--- | :--- |
| **JMeter** | **纯线程池 (Thread-based)** | 操作系统线程 (OS Thread) | Java |
| **Gatling** | **异步非阻塞 (Akka Netty)** | 事件驱动 (Actor Model) | Scala / Java |
| **Locust** | **协程 (Greenlet/gevent)** | 用户态协程 (User-space) | Python |

- **JMeter**：每个虚拟用户（VU）独占一个 Java 线程。线程的创建/销毁和上下文切换由操作系统内核管理，内存开销较大（默认栈约 1MB）。**优点**是逻辑隔离稳定；**硬伤**是单机模拟 1000 用户时，线程调度开销会成为瓶颈。
- **Gatling**：基于 Netty 的异步 IO，通过事件回调处理请求。**优点**是极高的吞吐量（单机能轻松上万并发）；**硬伤**是代码执行流是非线性的，编写复杂业务流（如"加购->支付->等待回调"）时需要处理状态机，认知负担重。
- **Locust**：基于 gevent 的协程。**优点**是它把"线程的阻塞等待"伪装成了"协程的主动让出"，单机并发能力远超 JMeter，略逊于 Gatling 的纯异步，但维持在极高水平（官方数据单核 ~16k RPS）。

### 1.2 脚本编写范式（可维护性鸿沟）

这是三个工具**战略上最大的分水岭**。

| 工具 | 脚本形态 | 编程范式 | 版本控制友好度 |
| :--- | :--- | :--- | :--- |
| **JMeter** | `.jmx` XML 文件（GUI 拖拽生成） | 可视化配置 + 组件拼接 | **极差**（XML 难以 diff/merge） |
| **Gatling** | `.scala` 或 `.java` 代码（DSL） | 函数式编程 + 声明式 DSL | **优秀**（纯代码） |
| **Locust** | `.py` 纯 Python 代码（装饰器风格） | **命令式 + 声明式混合** | **最优**（Python 原生） |

- **JMeter 的现实痛点**：虽然 GUI 对新手友好，但企业级压测中，成百上千的请求需要关联（正则/JSON提取）、断言、循环。一旦逻辑复杂，`.jmx` 文件变得臃肿且难以维护；且 GUI 模式耗内存，生产环境必须切换为 `non-GUI` 命令行。
- **Gatling 的学习门槛**：DSL 极为优雅，但 Scala 的函数式思维（`exec`, `.pause`, `.repeat` 链式调用）对于纯 Java/Python 背景的测试人员是降维打击，编写复杂条件分支（if-else）较别扭。
- **Locust 的降维优势**：你不需要学习新的 DSL，你的脚本就是**纯 Python 代码**。你可以写 `if`、写 `for`、调用第三方库（如 `faker` 造数）。**你可以像写单元测试一样写压测脚本**，这使得 Pytest 集成、Mock 替换、调试变得异常丝滑。

### 1.3 调试能力与问题定位

性能测试最痛苦的莫过于"脚本跑不通"或"报错不知道在哪"。

- **JMeter**：依赖 `View Results Tree` 监听器。在高并发下开启该组件会严重消耗内存，通常只能在调试阶段使用。报错堆栈信息深埋在 Java Exception 中，阅读体验一般。
- **Gatling**：异步非阻塞模式下，堆栈信息往往丢失上下文（callback hell 带来的问题），报错时难以定位是哪个请求前的哪个变量赋值出了问题。
- **Locust**：**降维打击级的调试体验**。因为你在写 Python 函数，你可以在 `@task` 方法内部直接 `print()`，甚至 `import pdb; pdb.set_trace()` 打断点。报错时，Python 的 Traceback 会精确指向代码行。这种"即时反馈"让脚本调试时间缩短 70% 以上。

### 1.4 资源消耗与分布式策略

| 工具 | 单机极限并发（估算） | 分布式协调机制 |
| :--- | :--- | :--- |
| **JMeter** | 1000 ~ 2000 VUs（受限于线程数） | Master-Slave，基于 RMI（易超时，配置复杂） |
| **Gatling** | 10000+ VUs（受限于 Netty 事件循环） | 商业版支持，开源集群搭建较麻烦 |
| **Locust** | 3000 ~ 8000 VUs（受限于 GIL 和 gevent 调度） | Master-Worker，基于 **ZeroMQ**，**极其轻量** |

- **关键取舍**：Locust 受限于 Python GIL，单个进程只能跑满 1 个核。但它的分布式机制极为成熟，你只需要启动 `--master` 和 `--worker`，它能自动将协程分发到不同机器的不同进程上。
- **JMeter** 的分布式依赖 RMI 端口，经常需要处理防火墙和 `rmi_keystore` 问题，在生产环境扩容节点时较繁琐。

### 1.5 监控集成与报告体系

| 工具 | 原生实时监控 | 趋势数据库集成 | 离线报告质量 |
| :--- | :--- | :--- | :--- |
| **JMeter** | GUI 聚合报告 + 后端监听器 | InfluxDB + Grafana（需配置） | 官方 HTML 报告较为基础 |
| **Gatling** | 命令行实时统计 | **原生支持**（开箱即用） | **最华丽**（精美图表、百分位分布、响应时间瀑布图） |
| **Locust** | **Web UI 极简实时（Flask）** | 需引入 `locust-plugins` 或 TimescaleDB | **弱项**（仅提供 CSV，需自建可视化） |

- **结论**：若团队追求**开箱即用**的炫酷报告，Gatling 胜出。但 Locust 的哲学是"可编程监控"，因为它能轻易对接 Prometheus SDK，将 `custom_stats`（如"库存扣减成功数"）直接暴露为 Metric，这是 JMeter 和 Gatling 难以做到的。

### 1.6 终极选型决策矩阵（务实建议）

| 场景 | 推荐工具 | 核心理由 |
| :--- | :--- | :--- |
| **传统企业、非技术型测试团队、领导要求 GUI 操作** | **JMeter** | 社区最大，中文资料最全，插件生态（如 `jpgc`）丰富，门槛最低。 |
| **纯后端微服务、追求极致性能吞吐、团队懂 Scala/Java 函数式** | **Gatling** | 资源利用率最高，异步模型最适合压测纯 API 网关。 |
| **DevOps 团队、Python 技术栈、需精准业务验证（加购/支付/抽奖）、需 CI/CD 流水线深度集成** | **Locust** | 脚本即代码，可维护性最强，调试最快，分布式扩容最顺滑，自定义指标最灵活。 |

**最终洞察**：**Locust 是用"工程师的思维"解决"测试的问题"**，而 JMeter 是用"配置员的思维"。在云原生和 GitOps 时代，压测脚本不再是"一次性工具"，而是**随业务迭代的长期资产**。如果团队已经在用 Python 做自动化测试或数据造数，**选 Locust 就是顺理成章的最优解**——因为不需要额外维护一套 Java/Scala 环境和构建工具（Maven/SBT）。

---

## 二、gevent 协程并发内核

理解 `gevent` 的协程模型，是掌握 Locust 高性能原理的关键。它让 Locust 能用同步代码的写法，实现异步并发的效果，这也是其单机就能支持数千并发用户的秘密所在。

### 2.1 核心概念：Greenlet 与协作式调度

`gevent` 基于 **Greenlet** 实现。可以把 Greenlet 理解为一个**极其轻量级的协程**，它的创建和切换开销远低于操作系统层面的线程。

`gevent` 采用的是**协作式多任务**调度。这意味着：

- **主动让出 (Yield)**：一个 Greenlet 在遇到 I/O 操作（如网络请求、读写文件）时，会**主动让出 CPU**，通知调度器"我要等待数据，你们先运行"。
- **调度器接管**：`gevent` 的核心**事件循环（Event Loop）** 会立刻接管控制权，调度另一个处于就绪状态的 Greenlet 运行。
- **恢复执行**：当之前的 I/O 操作完成，事件循环会收到通知，并将该 Greenlet 恢复为就绪状态，等待下一次被调度。

这种机制确保了 CPU 资源被充分利用，不会因为等待 I/O 而空闲。

### 2.2 关键优势：为何 Locust 选择 gevent

- **极高的并发能力**：Greenlet 的轻量级特性，使得在单台机器上模拟成千上万的并发用户成为可能。根据官方测试，在最佳场景下，一个 Locust 进程（单核）使用 `FastHttpUser` 每秒可处理约 **16,000** 个请求。
- **同步风格，异步执行**：这是 `gevent` 最显著的特点。你编写的压测代码看起来是普通的、阻塞式的同步代码，但得益于 `gevent`，它在运行时是异步的。这**极大地降低了编写高性能异步代码的门槛**。
- **"猴子补丁" (Monkey Patching)**：通过 `monkey.patch_all()`，`gevent` 可以动态替换 Python 标准库（如 `socket`, `time`）中的阻塞函数。这意味着像 `requests` 这样的同步库，在被"猴子补丁"后，其 I/O 操作也能变为非阻塞，自动与 `gevent` 的调度机制协同工作。

---

## 三、HttpUser 与 FastHttpUser 选型

选择 `HttpUser` 还是 `FastHttpUser` 是 Locust 压测脚本中的第一个性能分水岭。同一台机器上，`FastHttpUser` 吞吐量可达 `HttpUser` 的**数十倍**，且 CPU 占用更低——这是生产级压测必须掌握的关键抉择。

**一句话结论**：`HttpUser` 用 Python 的 `requests.Session`，适合调试和低负载；`FastHttpUser` 用 C 编写的 `geventhttpclient`，适合任何真实负载压测。

### 3.1 核心差异对比

| 维度 | `HttpUser` | `FastHttpUser` |
|------|-----------|----------------|
| 底层库 | `requests`（纯 Python） | `geventhttpclient`（C 编写 + gevent 协程） |
| 单 Worker RPS 上限 | ~1,000–2,000 | ~5,000–15,000+ |
| Cookie 处理 | 自动继承 Session.cookies | 默认自动处理 |
| 连接池 | `requests` 适配器管理 | 高性能连接池，复用更高效 |
| CPU 占用 | 较高（Python 对象开销） | 较低（C 高效解析 HTTP） |
| 与 `requests` API 兼容性 | 完全兼容 | 大体兼容，少数差异 |

### 3.2 迁移：一行代码

```python
# 原来
from locust import HttpUser

class MyUser(HttpUser):
    @task
    def my_task(self):
        self.client.get("/api/test")

# 改为
from locust import FastHttpUser

class MyUser(FastHttpUser):
    @task
    def my_task(self):
        self.client.get("/api/test")
```

`self.client` 的 API 调用完全一样：`.get()`、`.post()`、`.put()`、`.delete()` 都可用。

### 3.3 选择建议

- **开发/调试/demo** → `HttpUser`（便于加断点、日志、与 IDE 联动）
- **CI 轻量测试** → `HttpUser`
- **生产级负载压测** → **`FastHttpUser`（无一例外）**
- **需要第三方库（如 `requests-oauthlib`）** → `HttpUser`（除非你愿意手写 OAuth 逻辑）

---

## 四、分布式架构与核心组件

理解 Locust 的分布式架构是走向**生产级压测**的关键一步。当单台机器的 CPU 或内存无法模拟目标并发数时，分布式集群能将负载生成能力线性扩展。

Locust 的分布式设计遵循 **"协调-执行"分离** 的原则，架构极其轻量，基于 **ZeroMQ** 实现高速通信。下面从**顶层拓扑**、**核心组件职责**、**通信机制**、**数据流**和**状态同步陷阱**五个层面拆解。

### 4.1 顶层拓扑：一主多从（Master-Worker）

Locust 采用标准的 **Master-Worker** 星型拓扑：

- **1 个 Master 节点**：不发送任何请求，负责调度、统计聚合和 Web UI 展示。
- **N 个 Worker 节点**：真正执行压测的"苦力"，运行 `User` 类中的 `@task` 逻辑。
- **通信端口**：
  - `5557` (控制端口)：Master 向 Worker 下发指令（启动、停止、调整并发）。
  - `5558` (数据端口)：Worker 定期向 Master 上报实时统计数据（RPS、响应时间、失败数）。

```text
        [ Web UI / CLI ] 
              |
        +-----v------+
        |   Master   | (协调者 + 统计聚合器)
        | (Port 5557)| (Port 5558)
        +-----+------+
              |
      ZeroMQ 集群通信
              |
    +---------+---------+---------+
    |         |         |         |
+---v---+ +---v---+ +---v---+ +---v---+
|Worker1| |Worker2| |Worker3| |WorkerN| (执行者)
| 协程池 | | 协程池 | | 协程池 | | 协程池 |
+-------+ +-------+ +-------+ +-------+
```

### 4.2 核心组件职责详解

#### A. Master 节点（大脑）

- **调度器 (Scheduler)**：接收 CLI/Web 的并发指令，计算每个 Worker 应分配的用户数（`spawn_count`），通过 ZeroMQ 广播 `spawn` 消息。
- **统计聚合器 (Stats Aggregator)**：接收所有 Worker 上报的原始请求记录（成功/失败/耗时），进行**归并排序**，计算全局的 RPS、P50/P95/P99、异常率。**注意**：Master 不执行任何 `self.client.get`，它只做 CPU 轻量的计算。
- **Web Server (Flask)**：提供实时监控界面和 REST API（供 CI/CD 查询状态）。

#### B. Worker 节点（肌肉）

- **Local Runner**：每个 Worker 内部运行一个独立的 `Runner` 实例。它维护本地的 Greenlet 协程池。
- **Task Executor**：实例化 `User` 类，按 `wait_time` 和 `@task` 权重循环执行。
- **Stats Publisher**：每 **3 秒**（默认 `--stats-interval`）将本地的累积统计快照打包，通过 `5558` 端口推送给 Master。

#### C. 通信总线（ZeroMQ）

Locust 选型 ZeroMQ 而非 RabbitMQ/Kafka，因为 ZMQ 是**嵌入式网络库**，不需要额外安装中间件，且延迟极低（微秒级）。

- **REQ/REP 模式**：用于控制命令，确保指令可靠送达（Worker 必须回复 ACK）。
- **PUB/SUB 模式**：用于统计数据推送，Worker 发布（PUB），Master 订阅（SUB），允许断连重试，适合高频数据流。

---

## 五、运行时序与统计聚合

### 5.1 关键启动与握手流程（运行时序）

执行启动命令时，背后发生了一系列精密的握手：

1. **Worker 注册**：Worker 启动后，通过 `5557` 发送 `client_ready` 消息，携带本机 IP 和 Worker ID。
2. **Master 确认**：Master 记录活跃 Worker 列表，回复 `spawning` 消息（告知当前无任务）。
3. **下发负载**：用户在 Web 点击 "Start Swarming"，Master 计算目标数：`per_worker = total_users // worker_count`，下发 `spawn` 指令（包含 User 类名和权重配置）。
4. **Worker 执行**：Worker 收到指令，立即开始孵化 Greenlet 协程。执行过程**完全自主**，Master 不干涉每个请求的细节。
5. **心跳保活**：Worker 每秒发送 `heartbeat`，若 Master 超过 3 秒未收到某 Worker 的心跳，则将其标记为 Dead，并在 Web 界面显示掉线。
6. **数据上报**：Worker 每 3 秒上报统计，Master 实时更新 Web 图表。

### 5.2 数据流与状态聚合（如何看全局指标）

分布式下，你在 Master Web 界面看到的 **"Total Requests per Second"** 是精确聚合值，但需注意以下机制：

```python
# Worker 端（简化逻辑）
def send_stats():
    stats = {
        "entries": [
            {"name": "/api/order", "num_requests": 120, "total_response_time": 24000, "failures": 2}
        ],
        "current_rps": 150.5
    }
    zmq_socket.send_json(stats)  # 推送给 Master

# Master 端（聚合逻辑）
def aggregate(stats_from_all_workers):
    global_rps = sum([w["current_rps"] for w in stats_from_all_workers])
    global_total_requests = sum([w["entries"]["num_requests"] ...])
    # 计算平均响应时间：总耗时 / 总请求数（加权平均）
    global_avg_rt = total_time_sum / total_count
```

- **响应时间百分位（P95/P99）**：Master 默认**不保留原始全量数据**以节省内存，它使用 **HdrHistogram** 算法进行压缩存储，误差在 1% 以内，用于展示长尾延迟。

---

## 六、容器化部署与扩容

生产级分布式压测通常使用容器编排，保证 Worker 的快速扩缩容：

```yaml
# docker-compose.yml 核心片段
services:
  master:
    image: locustio/locust:latest
    ports:
      - "8089:8089"   # Web UI
      - "5557:5557"   # Control
      - "5558:5558"   # Data
    command: -f /mnt/locustfile.py --master --host=https://api.example.com

  worker:
    image: locustio/locust:latest
    # 使用 scale 参数动态扩容
    command: -f /mnt/locustfile.py --worker --master-host=master
    deploy:
      replicas: 10    # 10 个 Worker 并发执行
```

**Kubernetes 下扩容**：直接 `kubectl scale deployment locust-worker --replicas=50`，集群瞬间增加 50 倍压力，非常适合混沌工程。

---

## 七、单机多进程与分布式取舍

- **单机多进程 (`--processes N`)**：适用于单台**物理大内存、多核 CPU** 的机器，通过启动多个 Worker 进程绕开 Python GIL。优点是无需网络通信，数据聚合在本地，延迟最低。
- **分布式 (`--master` + `--worker`)**：适用于**跨机器**或 **K8s 集群**，能突破单机网卡带宽和 TCP 端口限制。

---

## ⚠️ 易错点与限制

### gevent 模型的边界

- **I/O 密集型，非 CPU 密集型**：`gevent` 的优势在于处理 I/O 等待。如果任务是计算密集型的（如大量数学运算），它会长时间占用 CPU，阻塞事件循环，反而降低并发性能。
- **单线程限制**：一个 `gevent` 进程默认只能使用一个 CPU 核心。要利用多核，需要启动多个 Locust 进程或使用分布式模式。
- **Windows 支持不完美**：`gevent` 的核心依赖（如 `libev`）在 Windows 上的性能和支持不如 Linux 完善。因此，**运行大规模压测时，强烈建议在 Linux 环境下进行**。
- **调试复杂性**：`gevent` 的异步切换和"猴子补丁"可能会给调试带来一些挑战，例如堆栈跟踪可能不如同步代码直观。

### FastHttpUser 常见坑点

1. **错误类型差异**：`FastHttpUser` 抛出 `geventhttpclient` 异常，不是 `requests.ConnectionError`。如果你在 `catch_response=True` 中做异常分类，需要适配。
2. **SSL 证书差异**：`FastHttpUser` 默认不信任自签名证书，需显式设置 `ssl=False` 参数。
3. **依赖冲突**：不能同时 `from locust import HttpUser, FastHttpUser` 在同一文件中混用。
4. **连接数限制**：`HttpUser` 默认连接池很小，高并发下容易耗尽；`FastHttpUser` 连接池默认更大。
5. **Cookie 手动管理**：虽然自动处理，但跨 User 实例间不共享——需要手动在 `on_start` 中传递 Token。

### 分布式下的关键陷阱（实战血泪史）

| 陷阱 | 原因分析 | 解决方案 |
| :--- | :--- | :--- |
| **Worker 间状态不同步** | Worker 进程间内存隔离。例如：每个 Worker 都独立执行 `on_start` 登录，可能导致测试账号被踢下线或 Token 刷新冲突。 | **不要依赖共享内存**。使用 **Redis 或消息队列**在 Worker 间分发唯一 Token 池（使用 `queue.Queue` 在 Worker 启动时预取）。 |
| **Master 成为瓶颈** | 若有 100 个 Worker，每 3 秒上报大量数据，Master 的 Python GIL 在解析 JSON 和聚合计算时可能跑满单核 CPU。 | 减少上报频率（`--stats-interval 10`），或使用 `--processes` 仅用于单机多进程（不推荐分布式混用）。 |
| **网络分区（脑裂）** | Worker 网络闪断，但仍在发送请求，Master 显示 Worker 掉线但仍收到统计数据。 | 设置严格的 `--master-heartbeat-timeout`（默认 3s），超时后 Master 主动断开并尝试重连。 |
| **测试账号资源耗尽** | 分布式下总并发是 `Worker数 × 每Worker并发`，若每个用户需占用一个真实手机号/邮箱，极易耗尽。 | 使用 **参数化数据池**，在 Worker 的 `on_start` 中从共享 Redis List 中 `LPOP` 唯一数据，测试结束 `RPUSH` 归还。 |
| **ZeroMQ 文件描述符限制** | 高并发下 ZMQ 连接数激增，触发 Linux `ulimit -n` 限制。 | 在所有 Worker 机器上执行 `ulimit -n 65535` 再启动 Locust。 |

---

## ✅ 最佳实践

1. **优先使用 `FastHttpUser`**：它基于 `geventhttpclient`，专为高并发优化，性能远超基于 `requests` 的 `HttpUser`。
2. **善用连接池**：确保 HTTP 客户端复用连接（Keep-Alive），减少握手开销。
3. **禁用不必要的特性**：在压测环境中，可以关闭 SSL 验证（`client.verify = False`）并提高日志级别（`--loglevel WARNING`）以减少开销。
4. **从单机到分布式**：当单机性能达到瓶颈时，通过 `--master` 和 `--worker` 扩展为分布式集群，是突破单核限制、模拟更高并发的标准路径。
5. **大规模压测跑在 Linux 上**：避开 Windows 下 `libev` 支持不完善的问题。
6. **分布式前先调优通信开销**：高并发 Worker 场景下降低 `--stats-interval` 上报频率，避免 Master 单核跑满。
7. **分布式数据用外部共享存储**：Token、唯一账号等动态数据放 Redis/消息队列，不要依赖 Worker 进程内存。
8. **提前放开文件描述符**：所有 Worker 机器执行 `ulimit -n 65535`。

---

## 🔗 关联笔记

- [[_MOC-locust]]
- [[分布式架构、通信与一致性]]
- [[HTTP请求与连接管理]]
- [[性能瓶颈与稳定性调优]]
- [[容器化与Kubernetes部署]]
- [[命令行与运行控制]]
