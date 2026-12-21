---
tags: [locust, docker, docker-compose, Kubernetes, 部署]
category: 02-Backend/Python/Locust
created: 2026-07-30
updated: 2026-11-03
status: 🟡 学习中
source: 容器化与Kubernetes部署.md
---
# 容器化与Kubernetes部署

## 📌 一句话总结
> 用 Docker Compose 快速搭建本地/测试环境的 Master-Worker 分布式压测集群，用原生 YAML 理解架构、用 Helm 落地生产、用 Operator 面向云原生，并用 HPA 按指标弹性伸缩 Worker。

## 🧭 内容导航
- [一、Docker Compose 基础集群配置](#一docker-compose-基础集群配置)
- [二、启动与扩展 Worker](#二启动与扩展-worker)
- [三、共享脚本与数据文件的最佳实践](#三共享脚本与数据文件的最佳实践)
- [四、网络配置解析](#四网络配置解析)
- [五、结果持久化与报告收集](#五结果持久化与报告收集)
- [六、环境变量与参数传递](#六环境变量与参数传递)
- [七、健康检查与自动重启](#七健康检查与自动重启)
- [八、性能调优建议](#八性能调优建议)
- [九、完整启动流程示例](#九完整启动流程示例)
- [十、进阶：集成 Prometheus 与 Grafana](#十进阶集成-prometheus-与-grafana)
- [十一、Kubernetes 三种部署方案对比](#十一kubernetes-三种部署方案对比)
- [十二、方案一：原生 YAML 部署](#十二方案一原生-yaml-部署)
- [十三、方案二：使用 Helm](#十三方案二使用-helm)
- [十四、方案三：Locust Kubernetes Operator](#十四方案三locust-kubernetes-operator)
- [十五、横向 Pod 自动伸缩（HPA）](#十五横向-pod-自动伸缩hpa)

---

## 一、Docker Compose 基础集群配置

Docker Compose 是本地开发和测试环境中搭建分布式压测集群最便捷的工具。创建 `docker-compose.yml` 文件，定义 Master 和 Worker 服务。

```yaml
version: '3.8'

services:
  # -------------------- Master 节点 --------------------
  master:
    image: locustio/locust:latest
    container_name: locust-master
    ports:
      - "8089:8089"      # Web UI 端口（对外暴露）
      - "5557:5557"      # Worker 通信端口（内部使用，无需对外暴露）
    volumes:
      - ./locustfile.py:/mnt/locust/locustfile.py  # 挂载测试脚本
      - ./reports:/mnt/locust/reports              # 挂载报告输出目录（可选）
    environment:
      - LOCUST_MODE=master
      - LOCUST_OPTS=--host=https://api.example.com  # 目标主机（可按需修改）
    command: -f /mnt/locust/locustfile.py --master
    networks:
      - locust-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8089"]
      interval: 10s
      timeout: 5s
      retries: 3

  # -------------------- Worker 节点（基础模板） --------------------
  worker:
    image: locustio/locust:latest
    container_name: locust-worker
    volumes:
      - ./locustfile.py:/mnt/locust/locustfile.py  # 所有 Worker 共享同一脚本
    environment:
      - LOCUST_MODE=worker
      - LOCUST_MASTER_HOST=master                   # 通过服务名访问 Master
      - LOCUST_MASTER_PORT=5557
    command: -f /mnt/locust/locustfile.py --worker --master-host master
    depends_on:
      - master
    networks:
      - locust-network
    # 资源限制（根据机器配置调整）
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G

networks:
  locust-network:
    driver: bridge
```

## 二、启动与扩展 Worker

### 2.1 启动基础集群

```bash
# 启动 Master 和 1 个 Worker
docker-compose up -d

# 查看日志
docker-compose logs -f
```

访问 `http://localhost:8089` 即可看到 Locust Web UI。

### 2.2 动态扩展 Worker 数量

使用 `--scale` 参数快速增加 Worker 实例：

```bash
# 启动 4 个 Worker
docker-compose up -d --scale worker=4

# 调整到 8 个 Worker（运行时动态扩容）
docker-compose up -d --scale worker=8 --no-recreate
```

> **注意**：`--no-recreate` 避免重建已存在的容器，仅新增或移除。若需完全重新创建，可先 `docker-compose down` 再 `up`。

### 2.3 指定不同 Worker 标签或参数

如果某些 Worker 需要执行不同任务，可以通过环境变量或命令行参数区分。一种常见做法是使用 `profiles` 或额外定义多个 Worker 服务。

```yaml
# 在 docker-compose.yml 中定义不同 Worker 组
worker-group-a:
  extends: worker  # 继承基础配置
  environment:
    - LOCUST_OPTS=--tags api

worker-group-b:
  extends: worker
  environment:
    - LOCUST_OPTS=--tags ui
```

启动时分别指定数量：

```bash
docker-compose up -d --scale worker-group-a=2 --scale worker-group-b=3
```

## 三、共享脚本与数据文件的最佳实践

为了确保所有容器使用相同的测试脚本，推荐以下两种方式：

| 方式 | 适用场景 | 操作 |
|------|---------|------|
| **挂载卷** | 开发调试，脚本频繁修改 | `volumes: - ./locustfile.py:/mnt/locust/locustfile.py` |
| **构建自定义镜像** | 生产环境，固化脚本和依赖 | 将脚本 `COPY` 进镜像，并使用该镜像替代官方镜像 |

> **推荐生产环境使用自定义镜像**，避免挂载卷带来的不一致性风险。构建方法参见“Docker 官方镜像使用与自定义镜像构建”章节。

## 四、网络配置解析

- **自定义网络** `locust-network`：确保容器间通过服务名（如 `master`）互相解析。
- **端口映射**：
  - Master 暴露 `8089` 供外部访问 Web UI。
  - Worker 无需对外暴露端口，仅需能与 Master 的 `5557` 通信。
- **跨主机部署**：若要跨多台物理机，需使用 Swarm 或 Kubernetes，并确保网络互通（可参考 Swarm 模式下的 `--publish` 和 overlay 网络）。

## 五、结果持久化与报告收集

将报告输出目录挂载到宿主机，便于收集测试结果：

```yaml
# Master 服务中
volumes:
  - ./reports:/mnt/locust/reports
command: -f /mnt/locust/locustfile.py --master --csv=/mnt/locust/reports/result --html=/mnt/locust/reports/report.html
```

测试结束后，`./reports` 目录下会生成 CSV 和 HTML 文件。

## 六、环境变量与参数传递

通过 `environment` 或 `.env` 文件集中管理配置：

```yaml
# docker-compose.yml
services:
  master:
    environment:
      - TARGET_HOST=https://api.example.com
      - RUN_ID=${RUN_ID:-default}
    command: -f /mnt/locust/locustfile.py --master --host=${TARGET_HOST}
```

使用 `.env` 文件：

```bash
# .env
TARGET_HOST=https://staging.example.com
RUN_ID=staging_2026_07_24
```

启动时自动加载。

## 七、健康检查与自动重启

在 Master 和 Worker 中添加 `healthcheck`（如 Master 示例所示），结合 `restart: unless-stopped` 可实现故障自动恢复。

```yaml
restart: unless-stopped
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8089"]
  interval: 30s
  timeout: 5s
  retries: 5
```

## 八、性能调优建议

1. **资源限制**：为 Worker 设置合理的 CPU/内存限制，避免单个 Worker 耗尽宿主机资源。
2. **Worker 数量**：通常建议每个 Worker 模拟 500~1000 并发用户，具体取决于目标系统响应时间和网络延迟。
3. **网络模式**：在 Linux 主机上可使用 `network_mode: host` 提高网络性能（需权衡安全性）。
4. **日志级别**：生产环境设置 `--loglevel WARNING` 减少日志 I/O。

## 九、完整启动流程示例

```bash
# 1. 准备 locustfile.py 和 docker-compose.yml
# 2. 启动集群（4 个 Worker）
docker-compose up -d --scale worker=4

# 3. 查看状态
docker-compose ps
docker-compose logs master

# 4. 访问 Web UI 开始测试

# 5. 测试结束后，停止并清理
docker-compose down
```

## 十、进阶：集成 Prometheus 与 Grafana

可将监控组件一并加入 Compose 文件，实现一站式监控：

```yaml
services:
  # ... Locust Master/Worker ...
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
```

配置 Locust Exporter 或内置 Prometheus 端点即可实现指标采集（参考相关章节）。

## 十一、Kubernetes 三种部署方案对比

在 Kubernetes 上部署 Locust 分布式集群，最推荐的方式是使用 **Helm** 或 **Locust Kubernetes Operator**，它们能极大地简化部署和管理工作。为帮助理解其架构，下面同样提供一个基于原生 YAML 的部署示例。

| 部署方式 | 适用场景 | 优点 |
| :--- | :--- | :--- |
| **原生 YAML** | 学习、理解架构 | 清晰展示组件关系，灵活 |
| **Helm** | **生产环境推荐** | 易于管理、升级和配置，社区支持好 |
| **Operator** | 云原生环境、频繁执行压测任务 | 声明式API，与K8s生态集成更深 |

**核心要点**：

- **生产环境**强烈推荐使用 **Helm** 方案，它隐藏了复杂的细节，并提供了丰富的配置项。
- 如果你对底层原理感兴趣，可以先用 **原生 YAML** 手动部署一次，这能帮你更好地理解 Master-Worker 的通信机制。
- 测试脚本（`locustfile.py`）建议通过 **ConfigMap** 管理，方便后续更新而无需重新构建镜像。
- 如果需要对外暴露 Web UI，可根据你的 Kubernetes 环境配置 **Ingress** 或 **LoadBalancer** 类型的 Service。

## 十二、方案一：原生 YAML 部署

这种方式通过编写 YAML 文件来手动创建所有资源，能让你清晰地了解 Locust 集群的各个组件及其关系。

### 12.1 准备测试脚本 (ConfigMap)

首先，将你的 `locustfile.py` 通过 ConfigMap 挂载到容器中，便于后续修改。

```yaml
# locust-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: locust-scripts
data:
  locustfile.py: |
    from locust import HttpUser, task, between
    class MyUser(HttpUser):
        wait_time = between(1, 3)
        @task
        def my_task(self):
            self.client.get("/")
```

```bash
kubectl apply -f locust-configmap.yaml
```

### 12.2 部署 Master 节点

Master 负责 Web UI 和调度 Worker，通常只需要一个副本。

```yaml
# locust-master.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: locust-master
spec:
  replicas: 1
  selector:
    matchLabels:
      app: locust
      role: master
  template:
    metadata:
      labels:
        app: locust
        role: master
    spec:
      containers:
      - name: master
        image: locustio/locust:latest
        args: ["-f", "/mnt/locust/locustfile.py", "--master"] # 以 Master 模式启动
        ports:
        - containerPort: 8089 # Web UI 端口
        - containerPort: 5557 # Worker 通信端口
        volumeMounts:
        - mountPath: /mnt/locust
          name: locust-scripts
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
      volumes:
      - name: locust-scripts
        configMap:
          name: locust-scripts
---
# 为 Master 创建 Service
apiVersion: v1
kind: Service
metadata:
  name: locust-master
spec:
  type: ClusterIP # 内部服务，也可改为 LoadBalancer 或 NodePort 对外暴露
  ports:
  - port: 8089
    targetPort: 8089
    name: web
  - port: 5557
    targetPort: 5557
    name: comm
  selector:
    app: locust
    role: master
```

### 12.3 部署 Worker 节点

Worker 执行具体的测试任务，可以根据需要扩展副本数。

```yaml
# locust-worker.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: locust-worker
spec:
  replicas: 3 # 初始 Worker 数量
  selector:
    matchLabels:
      app: locust
      role: worker
  template:
    metadata:
      labels:
        app: locust
        role: worker
    spec:
      containers:
      - name: worker
        image: locustio/locust:latest
        args: ["-f", "/mnt/locust/locustfile.py", "--worker", "--master-host", "locust-master"] # 连接到 Master
        volumeMounts:
        - mountPath: /mnt/locust
          name: locust-scripts
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "2000m"
      volumes:
      - name: locust-scripts
        configMap:
          name: locust-scripts
```

应用配置并扩展 Worker：

```bash
kubectl apply -f locust-master.yaml
kubectl apply -f locust-worker.yaml
# 扩展 Worker 数量
kubectl scale deployment locust-worker --replicas=5
```

### 12.4 配置 Ingress（可选）

如果需要通过域名访问 Locust Web UI，可以创建 Ingress 资源。

```yaml
# locust-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: locust-ingress
  annotations:
    kubernetes.io/ingress.class: "nginx"  # 根据你的 Ingress Controller 修改
    # 如果使用 AWS ALB Ingress Controller，需要配置如下注解
    # alb.ingress.kubernetes.io/certificate-arn: "arn:aws:acm:..."
spec:
  rules:
  - host: locust.your-domain.com  # 替换为你的域名
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: locust-master
            port:
              number: 8089
```

## 十三、方案二：使用 Helm

Helm 是 Kubernetes 的包管理器，能让你通过简单的配置部署复杂的应用。社区有成熟的 Locust Helm Chart。

**1. 添加 Helm 仓库**

```bash
helm repo add deliveryhero https://charts.deliveryhero.com/
helm repo update
```

**2. 自定义配置 (`values.yaml`)**

创建一个 `values.yaml` 文件来定制你的部署。

```yaml
# values.yaml
# 指定 Master 和 Worker 使用的镜像
image:
  repository: locustio/locust
  tag: latest

# Master 配置
master:
  resources:
    requests:
      memory: "512Mi"
      cpu: "500m"
    limits:
      memory: "1Gi"
      cpu: "1"
  service:
    type: ClusterIP # 或 LoadBalancer, NodePort

# Worker 配置
worker:
  replicas: 3 # Worker 数量
  resources:
    requests:
      memory: "512Mi"
      cpu: "500m"
    limits:
      memory: "2Gi"
      cpu: "2"

# 测试脚本配置
locustfile:
  configmap: "locust-scripts" # 如果你已经创建了 ConfigMap
  # 或者直接内联写入
  # inline: |
  #   from locust import HttpUser, task, between
  #   ...

# Ingress 配置（可选）
ingress:
  enabled: true
  className: "nginx"
  annotations:
    # kubernetes.io/ingress.class: nginx
    # alb.ingress.kubernetes.io/certificate-arn: "arn:aws:acm:..."
  hosts:
    - host: locust.your-domain.com
      paths:
        - path: /
          pathType: Prefix
```

**3. 安装/升级 Release**

```bash
# 安装
helm install my-locust deliveryhero/locust -f values.yaml

# 升级（例如修改了 values.yaml 或调整 Worker 数量后）
helm upgrade my-locust deliveryhero/locust -f values.yaml \
  --set worker.replicas=5
```

## 十四、方案三：Locust Kubernetes Operator

Operator 是 Kubernetes 的一种扩展，它将运维知识编码到软件中。`locust-k8s-operator` 可以让你通过自定义资源（CR）来声明式地管理 Locust 集群。

安装 Operator 后，你可以通过定义 `LocustTest` 资源来创建和管理一次完整的压测任务。

```yaml
apiVersion: locust.io/v1
kind: LocustTest
metadata:
  name: my-load-test
spec:
  # 定义测试参数，如目标主机、并发用户数、测试脚本等
  image: my-locust-image:latest
  host: https://my-target-api.com
  users: 1000
  hatchRate: 100
  runTime: 10m
  # ...更多配置
```

## 十五、横向 Pod 自动伸缩（HPA）

你可以利用 Kubernetes 的 HPA 根据自定义指标（如每秒请求数 RPS）来自动调整 Worker 的数量。这需要部署 Prometheus Adapter 等组件来提供自定义 API。

---

## ⚠️ 易错点与限制

- **Compose 扩容必须用 `--no-recreate`**：`docker-compose up -d --scale worker=N` 若不加 `--no-recreate`，会重建已存在容器；想要完全重建则先 `docker-compose down` 再 `up`。
- **Worker 端口无需对外暴露**：Worker 只需能访问 Master 的 `5557`；对外只暴露 Master 的 `8089`（Web UI）。
- **跨主机不能只靠 Compose**：跨多台物理机需使用 Swarm 或 Kubernetes，并确保网络互通（Swarm 下参考 `--publish` 与 overlay 网络）。
- **挂载卷的一致性风险**：生产环境用挂载卷同步脚本可能造成容器间脚本不一致，建议改为自定义镜像。
- **`network_mode: host` 有安全代价**：在 Linux 主机上可提升网络性能，但需权衡安全性。
- **单 Worker 承载有上限**：通常每个 Worker 模拟 500~1000 并发用户，具体取决于目标系统响应时间和网络延迟，不应无限堆叠并发。
- **HPA 需要额外组件**：按 RPS 等自定义指标伸缩 Worker，必须部署 Prometheus Adapter 等提供自定义 API 的组件，否则 HPA 无法读取指标。
- **官方镜像版本标签**：示例统一使用 `locustio/locust:latest`，实际部署应固定版本以免漂移。

## ✅ 最佳实践

- **生产用自定义镜像**：将脚本 `COPY` 进镜像替代挂载卷，固化脚本与依赖。
- **配置集中管理**：用 `environment` 或 `.env` 文件集中管理目标主机、运行标识等参数。
- **统一资源限制**：为 Worker 设置 CPU/内存的 limits 与 reservations，避免单点耗尽宿主机资源。
- **故障自愈**：为 Master/Worker 配置 `healthcheck` 并搭配 `restart: unless-stopped`。
- **降低日志 I/O**：生产环境设置 `--loglevel WARNING`。
- **结果落盘**：Master 挂载 `./reports`，并用 `--csv=/mnt/locust/reports/result --html=/mnt/locust/reports/report.html` 输出报告。
- **K8s 脚本用 ConfigMap 管理**：更新脚本无需重新构建镜像。
- **K8s Master 单副本**：Master 负责 Web UI 和调度，通常 `replicas: 1`；Worker 按需扩展（如 `kubectl scale deployment locust-worker --replicas=5`）。
- **K8s 对外暴露**：按环境选 `Ingress` 或 `LoadBalancer` 类型的 Service；内部通信保持 `ClusterIP`。
- **方案选型**：学习/理解架构用原生 YAML；生产推荐 Helm；云原生、频繁压测任务用 Operator。

**Docker Compose 关键点速查**

| 关键点 | 说明 |
|--------|------|
| **Master 与 Worker 通信** | 通过服务名 `master` 和端口 `5557` |
| **动态扩容** | 使用 `--scale worker=N` 调整并发能力 |
| **脚本同步** | 推荐自定义镜像，避免挂载卷的不一致问题 |
| **结果收集** | 挂载报告目录，便于提取 CSV/HTML |
| **生产环境** | 考虑 Kubernetes + Helm Chart 实现更强大的编排能力 |

## 🔗 关联笔记

- [[_MOC-locust]]
- [[分布式节点运维与容量规划]]
- [[CI-CD与压测调度]]
- [[报告生成与持久化存储]]
- [[监控仪表盘与实时分析]]
