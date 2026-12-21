---
tags: [locust, CI/CD, Jenkins, GitLab, 回归测试, 调度]
category: 02-Backend/Python/Locust
created: 2026-07-30
updated: 2026-11-03
status: 🟡 学习中
source: CI-CD与压测调度.md
---
# CI-CD与压测调度

## 📌 一句话总结
> 将 Locust 接入 GitHub Actions、GitLab CI、Jenkins 与 Kubernetes CronJob，以「单机快速验证 + 分布式压测 + MR 相对基线门禁 + 夜间定时回归」实现自动压测、SLA 判定、结果归档与质量阻断。

## 🧭 内容导航
- [一、通用设计原则](#一通用设计原则)
- [二、GitHub Actions 流水线模板](#二github-actions-流水线模板)
- [三、GitLab CI 流水线模板](#三gitlab-ci-流水线模板)
- [四、Jenkins 流水线模板](#四jenkins-流水线模板)
- [五、性能测试左移与 MR 质量门禁](#五性能测试左移与-mr-质量门禁)
- [六、基准测试结果对比与性能回归阈值](#六基准测试结果对比与性能回归阈值)
- [七、夜间定时回归压测调度](#七夜间定时回归压测调度)
- [八、SLA 校验脚本](#八sla-校验脚本)
- [⚠️ 易错点与限制](#️-易错点与限制)
- [✅ 最佳实践](#-最佳实践)
- [🔗 关联笔记](#-关联笔记)

## 一、通用设计原则

将 Locust 压测集成到 CI/CD 流水线中，可以实现 **“代码提交 → 自动构建 → 自动部署 → 自动压测 → 质量门禁”** 的全自动化闭环。流水线需同时覆盖单机快速验证和分布式集群压测两种场景。

| 原则 | 说明 |
|------|------|
| **参数化** | 将目标主机、并发数、运行时长、SLA 阈值等作为流水线参数，便于不同环境复用 |
| **结果持久化** | 将 CSV/HTML 报告作为流水线制品（Artifacts）保存，便于事后分析 |
| **质量门禁** | 基于失败率、P95 响应时间等指标判定构建是否通过 |
| **环境隔离** | 压测环境与生产环境严格隔离，避免影响线上业务 |
| **清理机制** | 无论成功或失败，确保释放资源（如 Kubernetes Pods、Docker 容器） |

## 二、GitHub Actions 流水线模板

### 2.1 单机模式（快速验证）

```yaml
# .github/workflows/locust-single.yml
name: Locust Performance Test (Single)

on:
  workflow_dispatch:                     # 手动触发
  push:
    branches: [ main, develop ]
    paths:
      - 'locustfile.py'
      - 'requirements.txt'

env:
  TARGET_HOST: https://staging-api.example.com
  USERS: 100
  SPAWN_RATE: 10
  RUN_TIME: 2m
  MAX_FAILURE_RATE: 1.0                  # 失败率阈值 (%)
  MAX_P95_MS: 500                        # P95 响应时间阈值 (ms)

jobs:
  performance-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          pip install --upgrade pip
          pip install -r requirements.txt  # 包含 locust

      - name: Run Locust (headless)
        run: |
          mkdir -p reports
          locust -f locustfile.py \
            --headless \
            --host ${{ env.TARGET_HOST }} \
            -u ${{ env.USERS }} \
            -r ${{ env.SPAWN_RATE }} \
            -t ${{ env.RUN_TIME }} \
            --csv=reports/report \
            --html=reports/report.html \
            --loglevel WARNING

      - name: Validate SLA
        run: |
          python scripts/validate_sla.py \
            --csv-prefix reports/report \
            --max-failure-rate ${{ env.MAX_FAILURE_RATE }} \
            --max-p95 ${{ env.MAX_P95_MS }}

      - name: Upload test reports
        uses: actions/upload-artifact@v4
        if: always()                       # 无论测试是否通过都上传
        with:
          name: locust-reports
          path: reports/
```

### 2.2 分布式模式（Kubernetes + KEDA 自动伸缩）

```yaml
# .github/workflows/locust-distributed.yml
name: Locust Distributed Test (K8s)

on:
  workflow_dispatch:
    inputs:
      users:
        description: 'Total users'
        required: true
        default: 1000
      run_time:
        description: 'Run time (e.g. 10m)'
        required: true
        default: '10m'
      target_host:
        description: 'Target host'
        required: true
        default: 'https://prod-api.example.com'

jobs:
  distributed-load-test:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure kubectl
        uses: azure/setup-kubectl@v4
        with:
          version: 'latest'

      - name: Set up Kubeconfig
        run: |
          mkdir -p $HOME/.kube
          echo "${{ secrets.KUBECONFIG }}" | base64 -d > $HOME/.kube/config

      - name: Install Helm (if not present)
        uses: azure/setup-helm@v4
        with:
          version: 'v3.14.0'

      - name: Deploy Locust cluster with Helm
        run: |
          helm upgrade --install locust ./helm/locust \
            --namespace locust --create-namespace \
            --set master.resources.requests.cpu=500m \
            --set worker.replicas=0 \
            --set worker.resources.requests.cpu=1000m \
            --set worker.resources.requests.memory=2Gi \
            --set locustfile.configmap=locust-scripts \
            --set env.TARGET_HOST=${{ github.event.inputs.target_host || env.TARGET_HOST }} \
            --wait

      - name: Scale workers to target
        run: |
          kubectl scale deployment locust-worker -n locust --replicas=${{ github.event.inputs.users && (github.event.inputs.users / 200) | int || 5 }}

      - name: Wait for workers ready
        run: |
          kubectl wait --for=condition=available deployment/locust-worker -n locust --timeout=120s

      - name: Start load test via API
        run: |
          # 通过 Master API 启动测试（需使用 locust-swarm 或直接调用）
          pip install locust-swarm
          locust-swarm --master-host locust-master.locust.svc.cluster.local \
            --users ${{ github.event.inputs.users || 1000 }} \
            --spawn-rate 100 \
            --run-time ${{ github.event.inputs.run_time || '10m' }} \
            --host ${{ github.event.inputs.target_host || env.TARGET_HOST }}

      - name: Wait for test completion and collect results
        run: |
          # 轮询 Master API 等待测试结束
          while true; do
            state=$(curl -s http://localhost:8089/stats/state | jq -r .state)
            if [ "$state" = "stopped" ]; then
              break
            fi
            sleep 5
          done
          # 下载报告
          curl -o reports/report.html http://localhost:8089/stats/report
          # 导出 CSV（需通过 API 或直接访问 Master Pod 的 /stats/requests）
          kubectl exec deployment/locust-master -n locust -- cat /home/locust/worker_stats.csv > reports/report_stats.csv 2>/dev/null || true

      - name: Validate SLA
        run: |
          python scripts/validate_sla.py --csv-prefix reports/report --max-failure-rate 1.0 --max-p95 500

      - name: Upload reports
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: locust-distributed-reports
          path: reports/

      - name: Cleanup
        if: always()
        run: |
          helm uninstall locust -n locust
          kubectl delete namespace locust
```

> **说明**：上述示例中使用了 `locust-swarm` 工具来触发分布式测试，也可以直接通过 Master Web API (`/swarm` 和 `/stop`) 实现。

## 三、GitLab CI 流水线模板

### 3.1 单机模式

```yaml
# .gitlab-ci.yml
image: python:3.11-slim

variables:
  TARGET_HOST: "https://staging-api.example.com"
  USERS: 50
  SPAWN_RATE: 5
  RUN_TIME: "1m"
  MAX_FAILURE_RATE: "1.0"
  MAX_P95_MS: "500"

stages:
  - test
  - report

cache:
  paths:
    - .cache/pip

before_script:
  - pip install --upgrade pip
  - pip install -r requirements.txt

.locust_base: &locust_base
  stage: test
  script:
    - mkdir -p reports
    - locust -f locustfile.py --headless --host $TARGET_HOST -u $USERS -r $SPAWN_RATE -t $RUN_TIME --csv=reports/report --html=reports/report.html --loglevel WARNING
    - python scripts/validate_sla.py --csv-prefix reports/report --max-failure-rate $MAX_FAILURE_RATE --max-p95 $MAX_P95_MS
  artifacts:
    when: always
    paths:
      - reports/
    expire_in: 7 days

single-test:
  extends: .locust_base
  only:
    - merge_requests
    - main

# 分布式测试（Kubernetes）
distributed-test:
  stage: test
  image: bitnami/kubectl:latest
  only:
    - schedules                     # 定时触发
  variables:
    KUBECONFIG: /tmp/config
  before_script:
    - echo "$KUBE_CONFIG" | base64 -d > $KUBECONFIG
  script:
    - helm upgrade --install locust ./helm/locust -n locust --create-namespace --set worker.replicas=0 --wait
    - kubectl scale deployment locust-worker -n locust --replicas=5
    - kubectl wait --for=condition=available deployment/locust-worker -n locust --timeout=120s
    - |
      # 通过 port-forward 访问 Master API
      kubectl port-forward service/locust-master -n locust 8089:8089 &
      sleep 5
      curl -X POST http://localhost:8089/swarm -H "Content-Type: application/json" -d '{"user_count": 1000, "spawn_rate": 100, "host": "'"$TARGET_HOST"'"}'
      sleep $RUN_TIME
      curl -X POST http://localhost:8089/stop
      curl -o reports/report.html http://localhost:8089/stats/report
      kill %1
    - python scripts/validate_sla.py --csv-prefix reports/report --max-failure-rate 1.0 --max-p95 500
  artifacts:
    when: always
    paths:
      - reports/
  after_script:
    - helm uninstall locust -n locust || true
    - kubectl delete namespace locust || true
```

### 3.2 使用 GitLab CI 的 Schedule 定时压测

在项目 CI/CD → Schedules 中创建定时任务，触发 `distributed-test` 作业，实现每日凌晨自动执行压测。该方式无需维护 K8s RBAC，直接使用 Runner 执行。

## 四、Jenkins 流水线模板（Declarative Pipeline）

### 4.1 单机模式

```groovy
// Jenkinsfile
pipeline {
    agent any

    environment {
        TARGET_HOST = 'https://staging-api.example.com'
        USERS = '100'
        SPAWN_RATE = '10'
        RUN_TIME = '2m'
        MAX_FAILURE_RATE = '1.0'
        MAX_P95_MS = '500'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup Python') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Run Locust') {
            steps {
                sh '''
                    . venv/bin/activate
                    mkdir -p reports
                    locust -f locustfile.py \
                      --headless \
                      --host ${TARGET_HOST} \
                      -u ${USERS} \
                      -r ${SPAWN_RATE} \
                      -t ${RUN_TIME} \
                      --csv=reports/report \
                      --html=reports/report.html \
                      --loglevel WARNING
                '''
            }
        }

        stage('Validate SLA') {
            steps {
                sh '''
                    . venv/bin/activate
                    python scripts/validate_sla.py \
                      --csv-prefix reports/report \
                      --max-failure-rate ${MAX_FAILURE_RATE} \
                      --max-p95 ${MAX_P95_MS}
                '''
            }
        }

        stage('Archive Reports') {
            steps {
                archiveArtifacts artifacts: 'reports/**', fingerprint: true
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
```

### 4.2 分布式模式（Kubernetes + KEDA）

```groovy
pipeline {
    agent any

    parameters {
        string(name: 'TARGET_HOST', defaultValue: 'https://prod-api.example.com', description: 'Target host')
        string(name: 'USERS', defaultValue: '1000', description: 'Total users')
        string(name: 'RUN_TIME', defaultValue: '10m', description: 'Run time')
        choice(name: 'KEDA_ENABLED', choices: ['true', 'false'], description: 'Enable KEDA autoscaling')
    }

    environment {
        KUBECONFIG = credentials('kubeconfig-file')   // Jenkins credential
    }

    stages {
        stage('Deploy Locust Cluster') {
            steps {
                script {
                    sh """
                        helm upgrade --install locust ./helm/locust \
                          -n locust --create-namespace \
                          --set worker.replicas=0 \
                          --set env.TARGET_HOST=${params.TARGET_HOST} \
                          --wait
                    """
                    if (params.KEDA_ENABLED == 'true') {
                        sh "kubectl apply -f keda-scaledobject.yaml -n locust"
                    } else {
                        def workers = (params.USERS as int) / 200
                        sh "kubectl scale deployment locust-worker -n locust --replicas=${workers.intValue()}"
                    }
                    sh "kubectl wait --for=condition=available deployment/locust-worker -n locust --timeout=120s"
                }
            }
        }

        stage('Start Test') {
            steps {
                script {
                    // 使用 port-forward 或直接通过 Ingress 访问 Master API
                    sh """
                        kubectl port-forward service/locust-master -n locust 8089:8089 &
                        sleep 5
                        curl -X POST http://localhost:8089/swarm \
                          -H "Content-Type: application/json" \
                          -d '{"user_count": ${params.USERS}, "spawn_rate": 100, "host": "${params.TARGET_HOST}"}'
                        sleep ${params.RUN_TIME}
                        curl -X POST http://localhost:8089/stop
                        mkdir -p reports
                        curl -o reports/report.html http://localhost:8089/stats/report
                        kill %1
                    """
                }
            }
        }

        stage('Validate and Collect') {
            steps {
                sh '''
                    # 从 Master Pod 复制 CSV 统计（需配置共享存储）
                    kubectl exec deployment/locust-master -n locust -- cat /home/locust/stats.csv > reports/report_stats.csv || true
                    python scripts/validate_sla.py --csv-prefix reports/report --max-failure-rate 1.0 --max-p95 500
                '''
            }
        }
    }

    post {
        always {
            sh 'helm uninstall locust -n locust || true'
            sh 'kubectl delete namespace locust || true'
            archiveArtifacts artifacts: 'reports/**'
        }
    }
}
```

## 五、性能测试左移与 MR 质量门禁

性能测试左移的目标是：**在代码合并到主分支之前，以极低的成本和极短的耗时，完成对变更引入的性能风险的评估**。它不是要在 MR 阶段完成全链路容量测试，而是构建一道**快速、可靠、增量式**的质量门禁，拦截明显的性能回归。

### 5.1 左移压测与 MR 门禁的设计理念

| 维度       | 传统压测（右移）                | 左移 MR 门禁                      |
| -------- | ----------------------- | --------------------------- |
| **触发时机** | 版本发布前/上线后               | 每次 MR/PR                     |
| **测试范围** | 全链路、全场景                 | 变更相关的核心 API + 烟雾基线           |
| **并发量级** | 生产级（数千~数万）              | 中等量级（50~500）或增量对比           |
| **运行时长** | 10 分钟~数小时                | 1~3 分钟                       |
| **环境**   | 专属压测环境/生产镜像             | 特性环境或共享测试环境                 |
| **评判标准** | 绝对 SLA（失败率<1%，P95<500ms） | **相对基线**（P95 恶化<10%，绝对阈值双重卡） |
| **失败处理** | 输出报告，人工分析               | **阻断 MR**，强制修复               |

**核心逻辑**：不要求单次 MR 跑出系统的极限，而是**与上一次基线运行对比**，确认本次变更没有显著拖慢响应时间或增加错误率。

### 5.2 整体架构与数据流

```text
开发者提交 MR → CI 触发性能门禁 Job → 启动特性环境/部署 → 执行基准压测（5 个核心 API）
                                                                    ↓
获取基线数据（最近一次主分支压测结果存储） ← 比较逻辑（相对变化率 + 绝对阈值） → 判断/输出报告 → 阻断/通过 MR
```

### 5.3 Locustfile 设计：专为门禁设计的轻量级测试

门禁场景不需要全量业务，只覆盖**变更最可能影响的 2~5 个核心读/写接口**，压测时长控制在 **60~120 秒**。

```python
# perf_gate_locustfile.py
from locust import HttpUser, task, between, events
import os
import json
import time

class GateUser(HttpUser):
    """MR门禁专用用户：轻量、快速、稳定"""
    
    # 固定思考时间短（模拟机器流量）
    wait_time = between(0.5, 1.5)
    
    # 只压测核心读接口和关键写接口
    @task(5)
    def get_user_profile(self):
        self.client.get("/api/v1/users/me", name="01_get_profile")
    
    @task(3)
    def list_orders(self):
        self.client.get("/api/v1/orders?limit=10", name="02_list_orders")
    
    @task(2)
    def create_order(self):
        # 写操作需使用幂等数据
        payload = {
            "product_id": "GATE_TEST_001",
            "quantity": 1,
            "timestamp": int(time.time())
        }
        self.client.post("/api/v1/orders", json=payload, name="03_create_order")
    
    @task(1)
    def search_products(self):
        self.client.get("/api/v1/products?keyword=test", name="04_search")

# 测试结束时，将关键指标输出到标准输出，便于CI捕获
@events.test_stop.add_listener
def on_test_stop(environment, **kwargs):
    stats = environment.stats
    total = stats.total
    result = {
        "timestamp": int(time.time()),
        "total_requests": total.num_requests,
        "failure_rate": total.num_failures / max(1, total.num_requests),
        "avg_rt_ms": total.avg_response_time,
        "p95_ms": total.get_response_time_percentile(0.95),
        "p99_ms": total.get_response_time_percentile(0.99),
        "endpoints": {}
    }
    for (name, method), entry in stats.entries.items():
        result["endpoints"][name] = {
            "requests": entry.num_requests,
            "failures": entry.num_failures,
            "p95_ms": entry.get_response_time_percentile(0.95)
        }
    
    # 输出JSON到文件，供流水线解析
    with open("gate_result.json", "w") as f:
        json.dump(result, f, indent=2)
    
    # 同时打印到控制台，便于流水线日志查看
    print("\n" + "="*60)
    print(f"PERF GATE RESULT: P95={result['p95_ms']:.0f}ms, Failure={result['failure_rate']*100:.2f}%")
    print("="*60)
```

### 5.4 基线存储与管理

MR 门禁的核心是**与基线对比**，基线通常是最近一次主分支通过的压测结果。

#### 方案 A：存储为 JSON 文件（Git LFS 或制品库）

```json
// baseline.json (存储在制品库或Git LFS)
{
  "commit_sha": "abc123",
  "timestamp": 1721800000,
  "p95_ms": 120,
  "failure_rate": 0.001,
  "endpoints": {
    "01_get_profile": {"p95_ms": 100, "failure_rate": 0.001},
    "02_list_orders": {"p95_ms": 150, "failure_rate": 0.002},
    "03_create_order": {"p95_ms": 200, "failure_rate": 0.001},
    "04_search": {"p95_ms": 80, "failure_rate": 0.0}
  }
}
```

#### 方案 B：存储于 InfluxDB/TimescaleDB（推荐）

便于历史趋势与多人协作：

```sql
-- 存储基线
INSERT INTO performance_baseline (branch, commit_sha, p95_ms, failure_rate, endpoints_json, created_at)
VALUES ('main', 'abc123', 120, 0.001, '{"01_get_profile": {...}}', NOW());
```

在门禁流水线中查询最近一次主分支通过的基线：

```sql
SELECT * FROM performance_baseline 
WHERE branch = 'main' AND status = 'passed' 
ORDER BY created_at DESC LIMIT 1;
```

### 5.5 质量门禁判定逻辑（Python 脚本）

```python
# scripts/perf_gate_judge.py
import json
import sys
import math

def load_baseline(baseline_path):
    with open(baseline_path, 'r') as f:
        return json.load(f)

def load_current_result(result_path):
    with open(result_path, 'r') as f:
        return json.load(f)

def judge(baseline, current, 
          p95_regression_threshold=10,   # P95恶化百分比阈值（%）
          failure_rate_abs_threshold=1.0, # 失败率绝对阈值（%）
          p95_abs_threshold=500,          # P95绝对上限（ms）
          required_endpoints=None):       # 必须覆盖的端点列表
    
    # 1. 检查端点覆盖率（防止因为404/500导致测试失效）
    if required_endpoints:
        current_endpoints = set(current['endpoints'].keys())
        missing = set(required_endpoints) - current_endpoints
        if missing:
            print(f"❌ 缺少关键端点压测数据: {missing}")
            return False, "missing_endpoints"
    
    # 2. 绝对失败率检查
    failure_rate_pct = current['failure_rate'] * 100
    if failure_rate_pct > failure_rate_abs_threshold:
        print(f"❌ 失败率 {failure_rate_pct:.2f}% > {failure_rate_abs_threshold}%")
        return False, "failure_rate_high"
    
    # 3. 绝对P95检查
    if current['p95_ms'] > p95_abs_threshold:
        print(f"❌ P95 {current['p95_ms']:.0f}ms > {p95_abs_threshold}ms")
        return False, "p95_abs_exceed"
    
    # 4. 相对基线回归检查（各端点分别检查）
    regression_detected = False
    for endpoint, ep_data in current['endpoints'].items():
        if endpoint not in baseline['endpoints']:
            continue  # 新增端点，跳过回归检查
        baseline_p95 = baseline['endpoints'][endpoint]['p95_ms']
        current_p95 = ep_data['p95_ms']
        if baseline_p95 > 0:
            change_pct = (current_p95 - baseline_p95) / baseline_p95 * 100
            if change_pct > p95_regression_threshold:
                print(f"⚠️ 端点 [{endpoint}] P95 恶化: {baseline_p95:.0f}ms -> {current_p95:.0f}ms ({change_pct:+.1f}%)")
                regression_detected = True
    
    if regression_detected:
        print(f"❌ 检测到性能回归（P95恶化 > {p95_regression_threshold}%）")
        return False, "p95_regression"
    
    # 5. 全部通过
    print("✅ 性能门禁通过：无显著回归，指标在阈值范围内")
    return True, "passed"

if __name__ == "__main__":
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument("--baseline", required=True, help="基线JSON文件路径")
    parser.add_argument("--current", required=True, help="当前压测结果JSON路径")
    parser.add_argument("--p95-threshold", type=float, default=10, help="P95恶化百分比阈值")
    parser.add_argument("--failure-rate", type=float, default=1.0, help="失败率绝对阈值(%)")
    parser.add_argument("--p95-abs", type=int, default=500, help="P95绝对阈值(ms)")
    parser.add_argument("--required-endpoints", nargs='+', default=[], help="必须覆盖的端点名列表")
    args = parser.parse_args()
    
    baseline = load_baseline(args.baseline)
    current = load_current_result(args.current)
    
    passed, reason = judge(
        baseline, current,
        p95_regression_threshold=args.p95_threshold,
        failure_rate_abs_threshold=args.failure_rate,
        p95_abs_threshold=args.p95_abs,
        required_endpoints=args.required_endpoints if args.required_endpoints else None
    )
    
    if not passed:
        sys.exit(1)  # 阻断流水线
    sys.exit(0)
```

### 5.6 GitLab CI 流水线模板（集成门禁）

```yaml
# .gitlab-ci.yml (性能门禁Job)
stages:
  - deploy-test-env
  - performance-gate
  - e2e-test

variables:
  PERF_GATE_USERS: 50
  PERF_GATE_RUN_TIME: "2m"
  PERF_GATE_SPAWN_RATE: 10

# 仅当MR涉及API代码变更时触发门禁
.performance_gate_rules: &perf_gate_rules
  rules:
    - if: '$CI_MERGE_REQUEST_IID && ($CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "main" || $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "develop")'
      changes:
        - src/api/**/*
        - src/controllers/**/*
        - locustfile.py

performance-gate:
  stage: performance-gate
  image: python:3.11-slim
  rules:
    - *perf_gate_rules
  before_script:
    - pip install locust pandas requests
  script:
    # 1. 下载基线数据（来自主分支最近的压测制品）
    - |
      if [ -f "baseline.json" ]; then
        echo "使用本地基线文件"
      else
        echo "从制品库拉取基线..."
        # 假设基线存储在 MinIO/S3 或 GitLab 通用包库
        curl -o baseline.json ${BASE_URL}/baseline.json || echo "基线不存在，使用保守默认值"
      fi
    
    # 2. 启动目标服务（假设已在 pre-stage 完成部署）
    # 3. 运行门禁压测
    - mkdir -p reports
    - locust -f perf_gate_locustfile.py --headless 
        --host ${TARGET_HOST} 
        -u ${PERF_GATE_USERS} 
        -r ${PERF_GATE_SPAWN_RATE} 
        -t ${PERF_GATE_RUN_TIME} 
        --loglevel WARNING 
        --html=reports/gate_report.html
    
    # 4. 执行判定
    - python scripts/perf_gate_judge.py 
        --baseline baseline.json 
        --current gate_result.json 
        --p95-threshold 10 
        --failure-rate 1.0 
        --p95-abs 500 
        --required-endpoints 01_get_profile 02_list_orders
    
    # 5. 如果当前MR通过，更新基线（可选：仅当分支为main时）
    - |
      if [ "$CI_MERGE_REQUEST_TARGET_BRANCH_NAME" == "main" ] && [ $? -eq 0 ]; then
        echo "MR合并到主分支，更新基线..."
        cp gate_result.json baseline.json
        # 上传到制品库
        curl -X PUT -T baseline.json ${BASE_URL}/baseline.json
      fi
  artifacts:
    when: always
    paths:
      - reports/gate_report.html
      - gate_result.json
    expire_in: 7 days
```

### 5.7 GitHub Actions 集成

```yaml
# .github/workflows/perf-gate.yml
name: Performance Gate

on:
  pull_request:
    branches: [ main, develop ]
    paths:
      - 'src/api/**'
      - 'src/controllers/**'
      - 'locustfile.py'

jobs:
  perf-gate:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: pip install locust pandas
      
      - name: Download baseline from main branch
        run: |
          curl -s -o baseline.json \
            https://raw.githubusercontent.com/${GITHUB_REPOSITORY}/main/perf_baseline.json \
            || echo '{"p95_ms": 200, "failure_rate": 0.001, "endpoints": {}}' > baseline.json
      
      - name: Deploy target service (mini)
        run: |
          # 如果是微服务，可快速启动单体测试模式
          docker-compose -f docker-compose.test.yml up -d
          sleep 10
      
      - name: Run performance gate
        run: |
          locust -f perf_gate_locustfile.py --headless \
            --host http://localhost:8080 \
            -u 50 -r 10 -t 2m \
            --loglevel WARNING
      
      - name: Judge gate result
        id: judge
        run: |
          python scripts/perf_gate_judge.py \
            --baseline baseline.json \
            --current gate_result.json
      
      - name: Upload gate report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: perf-gate-report
          path: reports/gate_report.html
      
      - name: Comment PR with result
        if: always()
        uses: marocchino/sticky-pull-request-comment@v2
        with:
          header: perf-gate
          message: |
            ## 🚦 Performance Gate Result
            - **P95**: `${{ fromJSON(gate_result.json).p95_ms }}ms`
            - **Failure Rate**: `${{ fromJSON(gate_result.json).failure_rate * 100 }}%`
            - **Status**: ${{ steps.judge.outputs.passed == 'true' && '✅ Pass' || '❌ Block' }}
            > [View Full Report](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
```

### 5.8 Jenkins 流水线实现（Groovy）

```groovy
// Jenkinsfile (性能门禁)
pipeline {
    agent any
    
    parameters {
        booleanParam(name: 'SKIP_PERF_GATE', defaultValue: false, description: '跳过性能门禁？')
    }
    
    stages {
        stage('Performance Gate') {
            when {
                expression { 
                    // 仅对MR且包含API变更时触发
                    return (env.CHANGE_TARGET == 'main' || env.CHANGE_TARGET == 'develop') 
                           && !params.SKIP_PERF_GATE
                }
            }
            steps {
                script {
                    // 1. 准备基线
                    if (fileExists('baseline.json')) {
                        echo '使用本地基线'
                    } else {
                        // 从制品服务器下载基线
                        sh 'curl -o baseline.json ${BASELINE_SERVER_URL}/locust_baseline.json'
                    }
                    
                    // 2. 运行压测
                    sh '''
                        pip install locust
                        locust -f perf_gate_locustfile.py --headless \
                            --host ${TARGET_HOST} \
                            -u 50 -r 10 -t 2m \
                            --loglevel WARNING
                    '''
                    
                    // 3. 执行判定并设置构建状态
                    def judgeResult = sh(
                        script: '''
                            python scripts/perf_gate_judge.py \
                                --baseline baseline.json \
                                --current gate_result.json \
                                --p95-threshold 10
                        ''',
                        returnStatus: true
                    )
                    
                    if (judgeResult != 0) {
                        error("性能门禁未通过，请检查性能回归！")
                    }
                }
            }
            post {
                always {
                    // 归档报告
                    archiveArtifacts artifacts: 'reports/*.html, gate_result.json', fingerprint: true
                    // 更新基线（如果当前是主分支且通过）
                    if (env.BRANCH_NAME == 'main' && currentBuild.result == 'SUCCESS') {
                        sh 'cp gate_result.json baseline.json'
                        // 上传到制品服务器
                    }
                }
            }
        }
    }
}
```

### 5.9 MR 门禁常见挑战与解决方案

| 挑战 | 解决方案 |
|------|---------|
| **环境差异导致响应时间波动** | 使用**相对变化率**（如 <10%）而非绝对数值作为主要判定依据；对读写操作使用幂等数据；预热运行 10s 后再采集指标 |
| **基线数据不可靠** | 基线应取 **最近 3 次主分支通过结果的中位数**，而非单次值；基线需带有 `commit_sha`，自动更新 |
| **测试数据污染** | 为每条压测使用**独立租户**或 **`test_user_{timestamp}`** 动态身份；写操作使用**幂等性设计**或测试后数据回滚 |
| **压测结果不稳定** | 将 MR 门禁的并发数控制在 **20~200** 的低水位，避免触发系统限流/熔断干扰评判；重复执行 3 轮取中位数 |
| **新接口无基线** | 新接口跳过回归比较，但必须通过**绝对阈值**（P95 < 500ms，失败率 < 1%） |
| **门禁耗时过长** | 限定总时长 < 3 分钟；使用分布式模式时预置 Worker，避免拉起耗时；必要时允许高级用户通过 `/skip-perf` 跳过 |

## 六、基准测试结果对比与性能回归阈值

基准测试结果对比与性能回归阈值设定，是整个 **“性能门禁（Perf Gate）”** 中最核心、也最容易引发争议的环节。阈值设得太严，会因环境抖动导致大量误报，阻塞研发流程；设得太松，又会放过真正的性能劣化。要解决这个问题，不能依赖拍脑袋决定的固定百分比（如“统一 10%”），而需要建立一套**基于统计学和历史数据的动态阈值体系**。

### 6.1 为什么“固定百分比阈值”不靠谱？

在实际的 CI 环境中，响应时间天然存在波动，常见干扰源包括：

- **环境噪声**：共享测试环境的 CPU 抢占、网络微突发。
- **GC（垃圾回收）暂停**：Java/Go 应用在压测中偶发 GC 导致毛刺。
- **缓存命中率变化**：测试数据分布不均导致缓存失效。
- **基线漂移**：随着业务迭代，接口本身变复杂，基线响应时间自然缓慢上升。

**如果简单地设定“P95 恶化超过 10% 就报错”**，在低延迟接口（如 10ms）上，波动 1ms（10%）可能毫无意义；在高延迟接口（如 500ms）上，波动 50ms（10%）却可能极具参考价值。

### 6.2 科学的阈值设定策略（三层防御体系）

推荐使用 **“绝对兜底 + 相对历史波动 + 统计离群检测”** 三层防御策略。

| 层级 | 策略名称 | 核心逻辑 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **L1** | **绝对硬阈值** | 响应时间不得超过 SLA 约定值（如 P95 < 800ms） | 防止接口彻底变慢，不依赖基线 |
| **L2** | **滚动基线对比** | 与最近 N 次（如最近 5 次）主分支构建的**中位数**对比 | 消除单次基线异常的干扰，适应缓慢演进 |
| **L3** | **统计离群检测（IQR/3-Sigma）** | 计算历史数据的标准差（σ），仅当变化超过 **3σ** 或 **1.5×IQR** 时报警 | 消除环境毛刺，只捕捉显著的、非偶然的性能回归 |

### 6.3 落地实施：动态阈值计算器（Python）

需要将上述策略编码为 Python 脚本。假设有一个数据存储（如 JSON 文件或 InfluxDB），存储了最近 30 次主分支构建的 `p95` 数据点。

#### 1. 获取历史数据集

```python
# 模拟从 InfluxDB 或制品库拉取的历史 P95 数据（单位：ms）
# 按时间倒序，最新在前，取最近 20 个有效数据点
history_p95 = [102, 105, 98, 110, 108, 115, 120, 112, 106, 100,
               104, 107, 111, 109, 103, 101, 108, 114, 106, 99]  # 20个历史点
```

#### 2. 计算动态基线（滚动中位数 + 标准差）

```python
import numpy as np

def calculate_dynamic_baseline(history, window=10):
    # 取最近 window 条数据（应对慢演进）
    recent = history[:window]
    
    # L2: 基线使用中位数（抗异常值干扰）
    baseline_median = np.median(recent)
    
    # L3: 计算绝对中位差（MAD），比标准差更稳健
    mad = np.median(np.abs(recent - baseline_median))
    # 通常 MAD 乘以 1.4826 等价于标准差（假设正态分布）
    robust_std = mad * 1.4826
    
    return baseline_median, robust_std
```

#### 3. 核心判定逻辑

```python
def judge_performance_regression(current_p95, baseline_median, robust_std, 
                                 absolute_limit=800,  # L1：绝对硬阈值
                                 mad_multiplier=3.0): # L3：统计阈值，3倍标准差
    
    # --- L1: 绝对硬阈值检查 ---
    if current_p95 > absolute_limit:
        print(f"❌ L1 阻断: P95({current_p95}ms) > 硬阈值({absolute_limit}ms)")
        return False, "absolute_limit"

    # --- L2 & L3 联合判断 ---
    # 只有当变化幅度同时满足以下条件时才阻断：
    # 条件1：相对变化率 > 15% （过滤微小的正常波动）
    # 条件2：绝对增长值 > 3 * 历史稳健标准差（证明是显著离群）
    
    change_pct = (current_p95 - baseline_median) / baseline_median * 100
    abs_change = current_p95 - baseline_median
    
    if change_pct > 15 and abs_change > (mad_multiplier * robust_std):
        print(f"❌ L2+L3 阻断: 变化率 {change_pct:.1f}%，"
              f"绝对值增长 {abs_change:.0f}ms，超过 {mad_multiplier}σ 阈值")
        return False, "statistical_regression"
    
    print(f"✅ 性能回归检测通过: 变化率 {change_pct:.1f}%，"
          f"基线 {baseline_median:.0f}ms → 当前 {current_p95:.0f}ms")
    return True, "passed"
```

### 6.4 实战演练：模拟不同场景

| 场景 | 历史基线中位数 | 稳健标准差 (σ) | 当前 P95 | 变化率 | 判定结果 | 原因分析 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **代码优化，响应变快** | 100ms | 5ms | 90ms | -10% | ✅ **通过** | 性能变好，不阻断 |
| **环境正常抖动** | 100ms | 5ms | 108ms | +8% | ✅ **通过** | 变化率 < 15%，且波动在 3σ 内 |
| **环境偶发毛刺** | 100ms | 5ms | 125ms | +25% | ✅ **通过**（关键） | 虽然变化率大，但绝对增长 25ms < 3σ(15ms)？*(25 > 15，这里会阻断，调整为：如果毛刺是瞬时的，需依赖重试机制)*。**实际优化**：在流水线中，若判定为离群，可触发自动重试（重跑一次），若第二次恢复，则放行。 |
| **真实代码性能回退** | 100ms | 5ms | 160ms | +60% | ❌ **阻断** | 变化率极大，且远超 3σ，确认为回归 |
| **高延迟接口慢演进** | 500ms | 20ms | 580ms | +16% | ✅ **通过** | 变化率仅超 1%，且差值在 3σ 内，认为正常业务演变 |

> **特别注意**：对于 L3 离群检测，强烈建议在流水线中增加 **“失败时自动重试 1 次”** 的机制。如果重试后指标恢复，说明是环境抖动，不算回归；如果重试后依然失败，则精准阻断。

### 6.5 针对不同端点设定差异化参数（Threshold Matrix）

在真实系统中，不同接口的稳定性要求不同。建议在 `locustfile` 或配置中心定义阈值矩阵：

```yaml
# perf_gate_config.yaml
thresholds:
  # 核心读接口：绝对阈值高，但回归容忍度低
  - endpoint_regex: ".*/api/v1/users/.*"
    absolute_p95: 200
    regression_pct: 10
    mad_multiplier: 2.5

  # 报表导出接口：绝对阈值高，容忍度高
  - endpoint_regex: ".*/api/v1/reports/export"
    absolute_p95: 3000
    regression_pct: 25
    mad_multiplier: 3.0

  # 健康检查接口：绝对阈值低，但可容忍波动
  - endpoint_regex: ".*/health"
    absolute_p95: 50
    regression_pct: 30
    mad_multiplier: 4.0
```

### 6.6 基线存储与更新策略（防止基线腐烂）

建议采用 **“滚动窗口 + 强制下限”** 策略：

1.  **存储结构**：在 InfluxDB 或 PostgreSQL 中存储每次压测的 `commit_sha`, `p95`, `timestamp`。
2.  **更新时机**：
    - 每当 **主分支** 的压测门禁通过时，将该数据点推入历史数据集。
    - 剔除超过 **30 天** 的历史数据，避免陈旧数据拉低标准差。
3.  **强制回滚机制**：如果连续 3 次构建，P95 都稳定在历史基线 + 15% 以上，说明业务确实变重了。此时应更新基线，而不是每次都报警。**必须有人工审批**来确认这是否符合预期的业务变化。

### 6.7 在 CI 流水线中的最终集成（以 GitLab CI 为例）

```yaml
.perf-gate:
  script:
    # 1. 获取当前压测结果 (gate_result.json)
    # 2. 下载历史基线数据集 (history.json)
    # 3. 运行 Python 动态判定
    - python scripts/dynamic_perf_judge.py 
        --current gate_result.json 
        --history history.json 
        --config perf_gate_config.yaml
  # 4. 如果脚本返回值非 0，自动重试一次（消除毛刺）
  retry:
    max: 2
    when: failure
```

## 七、夜间定时回归压测调度

相比 MR 门禁的“轻量快速验证”，夜间回归压测承担的是**全链路、长周期、高并发**的深度探测任务。它不仅要跑完脚本，还必须具备**自动化调度、资源生命周期管理、结果持久化存储以及智能告警**能力。在 Kubernetes 环境下，最契合的方案是 **CronJob + Helm + 编排脚本**。

### 7.1 架构设计：Operator 模式

**不**直接在 CronJob 中运行 `locust`，而是运行一个**编排容器（Orchestrator）**。该容器具备 K8s 操作权限，负责 Locust 集群的**部署、启动、监控、采集与销毁**。

```mermaid
graph TD
    A[K8s CronJob] -->|触发| B(编排容器)
    B -->|1. helm upgrade --install| C[Locust Master + Worker]
    B -->|2. curl /swarm| C
    C -->|3. 执行压测| D[目标系统]
    C -->|4. 暴露 /stats| B
    B -->|5. 轮询等待完成| C
    B -->|6. curl /stats/report| E[对象存储 S3/MinIO]
    B -->|7. 解析 SLA| F[告警/通知]
    B -->|8. helm uninstall| C
```

### 7.2 核心编排脚本实现（Python）

将编排逻辑封装为 Docker 镜像，由 CronJob 触发执行。

```python
# orchestrator.py
import os
import time
import json
import requests
import subprocess
import sys
from datetime import datetime

# --- 配置参数（由环境变量注入）---
NAMESPACE = os.getenv("LOCUST_NAMESPACE", "perf-nightly")
RELEASE_NAME = os.getenv("LOCUST_RELEASE", "locust-nightly")
HELM_CHART = os.getenv("HELM_CHART", "./helm/locust")  # Locust Helm Chart 路径
TARGET_HOST = os.getenv("TARGET_HOST")
USERS = int(os.getenv("USERS", "1000"))
SPAWN_RATE = int(os.getenv("SPAWN_RATE", "100"))
RUN_TIME = os.getenv("RUN_TIME", "30m")  # 夜间测试时长
SLA_FAILURE_RATE = float(os.getenv("SLA_FAILURE_RATE", "1.0"))
SLA_P95_MS = int(os.getenv("SLA_P95_MS", "500"))
S3_BUCKET = os.getenv("S3_BUCKET", "perf-reports")
SLACK_WEBHOOK = os.getenv("SLACK_WEBHOOK")

def run_shell(cmd):
    print(f"Exec: {cmd}")
    return subprocess.run(cmd, shell=True, capture_output=True, text=True)

def deploy_locust():
    """1. 部署或升级 Locust 集群"""
    cmd = (f"helm upgrade --install {RELEASE_NAME} {HELM_CHART} -n {NAMESPACE} "
           f"--create-namespace --wait "
           f"--set master.resources.requests.cpu=500m "
           f"--set worker.replicas=0 "  # 先不启动 Worker
           f"--set env.TARGET_HOST={TARGET_HOST}")
    return run_shell(cmd)

def scale_workers(replicas):
    """2. 扩展 Worker 数量"""
    return run_shell(f"kubectl scale deployment {RELEASE_NAME}-worker -n {NAMESPACE} --replicas={replicas}")

def wait_for_workers_ready(timeout=120):
    """3. 等待 Worker Pods 就绪"""
    start = time.time()
    while time.time() - start < timeout:
        res = run_shell(f"kubectl get deployment {RELEASE_NAME}-worker -n {NAMESPACE} -o json")
        if res.returncode == 0:
            status = json.loads(res.stdout)
            ready = status.get("status", {}).get("readyReplicas", 0)
            desired = status.get("status", {}).get("replicas", 0)
            if ready == desired and ready > 0:
                return True
        time.sleep(5)
    return False

def start_load_test():
    """4. 通过 Master API 启动压测"""
    # 先做 Port-forward 或直接访问 Service
    master_svc = f"{RELEASE_NAME}-master.{NAMESPACE}.svc.cluster.local"
    url = f"http://{master_svc}:8089/swarm"
    payload = {
        "user_count": USERS,
        "spawn_rate": SPAWN_RATE,
        "host": TARGET_HOST
    }
    try:
        resp = requests.post(url, json=payload, timeout=10)
        return resp.status_code == 200
    except Exception as e:
        print(f"Start test failed: {e}")
        return False

def wait_for_test_completion():
    """5. 轮询 Master 状态，直到测试结束或超时"""
    master_svc = f"{RELEASE_NAME}-master.{NAMESPACE}.svc.cluster.local"
    state_url = f"http://{master_svc}:8089/stats/state"
    # 给测试额外 5 分钟缓冲
    timeout = int(RUN_TIME.replace("m", "")) * 60 + 300
    start = time.time()
    while time.time() - start < timeout:
        try:
            resp = requests.get(state_url, timeout=5)
            if resp.status_code == 200 and resp.json().get("state") == "stopped":
                return True
        except:
            pass
        time.sleep(10)
    return False

def collect_results():
    """6. 下载 HTML 报告和 CSV 统计"""
    master_svc = f"{RELEASE_NAME}-master.{NAMESPACE}.svc.cluster.local"
    report_url = f"http://{master_svc}:8089/stats/report"
    csv_url = f"http://{master_svc}:8089/stats/requests/csv"
    
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    
    # 下载 HTML
    resp = requests.get(report_url)
    with open(f"report_{timestamp}.html", "wb") as f:
        f.write(resp.content)
    
    # 下载 CSV
    resp = requests.get(csv_url)
    with open(f"stats_{timestamp}.csv", "wb") as f:
        f.write(resp.content)
    
    return f"report_{timestamp}.html", f"stats_{timestamp}.csv"

def validate_sla(csv_file):
    """7. 解析 CSV 验证 SLA（使用 pandas）"""
    import pandas as pd
    df = pd.read_csv(csv_file)
    total = df[df['Name'] == 'Aggregated'].iloc[0]
    
    failure_rate = total['Fails'] / total['Requests'] * 100
    p95 = total['95%ile']
    
    passed = (failure_rate <= SLA_FAILURE_RATE) and (p95 <= SLA_P95_MS)
    return passed, failure_rate, p95

def send_slack_notification(status, report_file, failure_rate, p95):
    """8. 发送通知（可选）"""
    if not SLACK_WEBHOOK:
        return
    color = "good" if status else "danger"
    text = (f"*Nightly Performance Test*\n"
            f"Status: {'✅ Passed' if status else '❌ Failed'}\n"
            f"Failure Rate: {failure_rate:.2f}%\n"
            f"P95: {p95:.0f}ms\n"
            f"Report: {report_file}")
    requests.post(SLACK_WEBHOOK, json={"text": text, "attachments": [{"color": color, "text": text}]})

def cleanup():
    """9. 清理资源（无论成败）"""
    run_shell(f"helm uninstall {RELEASE_NAME} -n {NAMESPACE} || true")
    # 可选：删除 Namespace 以彻底清理
    # run_shell(f"kubectl delete namespace {NAMESPACE}")

# -------- 主流程 ----------
if __name__ == "__main__":
    try:
        print("🚀 Deploying Locust...")
        deploy_locust()
        
        print("⚙️ Scaling workers...")
        # 计算 Worker 数量：假设每个 Worker 可支撑 200 用户
        worker_count = max(1, USERS // 200)
        scale_workers(worker_count)
        
        if not wait_for_workers_ready():
            raise Exception("Workers not ready")
        
        print("🏁 Starting load test...")
        if not start_load_test():
            raise Exception("Failed to start test")
        
        print("⏳ Waiting for test completion...")
        if not wait_for_test_completion():
            raise Exception("Test timeout")
        
        print("📊 Collecting results...")
        html_file, csv_file = collect_results()
        
        print("🔍 Validating SLA...")
        passed, fr, p95 = validate_sla(csv_file)
        send_slack_notification(passed, html_file, fr, p95)
        
        # 上传到 S3（示例）
        # import boto3; boto3.client('s3').upload_file(html_file, S3_BUCKET, html_file)
        
        if not passed:
            print(f"❌ SLA Failed: FR={fr:.2f}%, P95={p95}ms")
            sys.exit(1)
        else:
            print("✅ All SLA passed")
            
    except Exception as e:
        print(f"❌ Error: {e}")
        send_slack_notification(False, "Error", 0, 0)
        sys.exit(1)
    finally:
        print("🧹 Cleaning up...")
        cleanup()
```

### 7.3 Kubernetes CronJob 配置

```yaml
# cronjob-nightly-perf.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-perf-test
  namespace: perf-system
spec:
  # 每天凌晨 2:00 (UTC) 执行
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid        # 不允许重叠运行
  startingDeadlineSeconds: 600     # 10 分钟内未启动则跳过
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 1              # 失败后仅重试一次
      ttlSecondsAfterFinished: 3600 # 完成后 1 小时自动清理 Pod
      template:
        spec:
          serviceAccountName: locust-orchestrator  # 拥有 Helm/K8s 权限
          restartPolicy: Never
          containers:
          - name: orchestrator
            image: your-registry/locust-orchestrator:v1  # 打包了上述 Python 脚本
            imagePullPolicy: Always
            env:
            - name: TARGET_HOST
              value: "https://prod-api.example.com"
            - name: USERS
              value: "5000"
            - name: RUN_TIME
              value: "30m"
            - name: S3_BUCKET
              value: "perf-reports-prod"
            - name: SLACK_WEBHOOK
              valueFrom:
                secretKeyRef:
                  name: slack-secret
                  key: webhook_url
            resources:
              requests:
                memory: "256Mi"
                cpu: "100m"
              limits:
                memory: "512Mi"
                cpu: "500m"
---
# 必要的 RBAC 权限
apiVersion: v1
kind: ServiceAccount
metadata:
  name: locust-orchestrator
  namespace: perf-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: locust-orchestrator
rules:
- apiGroups: ["*"]
  resources: ["deployments", "services", "pods", "configmaps", "namespaces"]
  verbs: ["get", "create", "delete", "list", "watch", "patch"]
- apiGroups: ["helm.helm.sh"]
  resources: ["*"]
  verbs: ["*"]  # 需要 Helm 操作权限
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: locust-orchestrator
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: locust-orchestrator
subjects:
- kind: ServiceAccount
  name: locust-orchestrator
  namespace: perf-system
```

### 7.4 其他环境替代方案

| 环境 | 替代方案 | 触发方式 | 核心差异 |
| :--- | :--- | :--- | :--- |
| **GitLab CI** | **Schedules** | `.gitlab-ci.yml` 中的 `only: - schedules` | 无需维护 K8s RBAC，直接使用 Runner 执行 |
| **Jenkins** | **Pipeline + Build Trigger** | 配置 `Build periodically` (cron) | 适合已有 Jenkins Master 的团队 |
| **AWS Fargate** | **EventBridge Scheduler** | 触发 ECS RunTask | 需将编排逻辑写入容器，无 K8s 环境 |

#### GitLab CI Schedule 配置示例（轻量级）

```yaml
# .gitlab-ci.yml (部分)
nightly-perf-test:
  stage: performance
  image: your-registry/locust-orchestrator:v1
  only:
    - schedules  # 仅定时任务触发
  variables:
    TARGET_HOST: "https://prod-api.example.com"
    USERS: "5000"
    RUN_TIME: "30m"
  script:
    # 直接运行编排脚本（无需 Kubectl，可直接调用 Locust 容器）
    - python orchestrator.py
  artifacts:
    paths:
      - report_*.html
      - stats_*.csv
    expire_in: 7 days
```

### 7.5 结果持久化与数据关联

夜间测试的关键资产是**历史趋势数据**。编排脚本在采集结果后，除了保存 HTML 报告，**必须**将 `stats_history.csv` 中的时间序列数据写入时序数据库（如 InfluxDB）。

```python
# 在 collect_results 后增加
def push_to_influxdb(csv_file):
    import pandas as pd
    from influxdb_client import InfluxDBClient
    df = pd.read_csv(csv_file)
    # 将数据格式化为 Line Protocol 并写入
    # 这样可在 Grafana 中叠加显示「每日凌晨2点测试的RPS基线」
```

## 八、SLA 校验脚本

```python
import pandas as pd
import sys
import argparse

def validate_sla(csv_prefix, max_failure_rate, max_p95):
    stats = pd.read_csv(f"{csv_prefix}_stats.csv")
    total = stats[stats['Name'] == 'Aggregated'].iloc[0]
    failure_rate = total['Fails'] / total['Requests'] * 100
    p95 = total['95%ile']

    exit_code = 0
    if failure_rate > max_failure_rate:
        print(f"❌ Failure rate {failure_rate:.2f}% > {max_failure_rate}%")
        exit_code = 1
    if p95 > max_p95:
        print(f"❌ P95 {p95:.0f}ms > {max_p95}ms")
        exit_code = 1

    if exit_code == 0:
        print(f"✅ SLA passed: Failure={failure_rate:.2f}%, P95={p95:.0f}ms")
    sys.exit(exit_code)

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--csv-prefix", required=True)
    parser.add_argument("--max-failure-rate", type=float, default=1.0)
    parser.add_argument("--max-p95", type=int, default=500)
    args = parser.parse_args()
    validate_sla(args.csv_prefix, args.max_failure_rate, args.max_p95)
```

## ⚠️ 易错点与限制

### 阈值与门禁

- **固定百分比阈值不可靠**：CI 环境存在 CPU 抢占、网络微突发、GC 暂停、缓存命中率变化和基线漂移；同样的 10% 在 10ms 接口与 500ms 接口上的意义完全不同。
- **L2+L3 联合判定仍可能误判**：源笔记中的“环境偶发毛刺”场景（P95 125ms，+25%，绝对增长 25ms）按代码 `change_pct > 15 and abs_change > 3σ` 会被阻断，因此必须依赖“失败自动重试 1 次”来区分瞬时抖动与真实回归。
- **基线会腐烂**：需使用滚动窗口、剔除超过 30 天的历史数据，并对连续 3 次稳定超过基线 +15% 的情况执行人工审批后的基线更新。
- **新接口无基线**：新接口跳过回归比较，但仍必须通过绝对阈值（P95 < 500ms，失败率 < 1%）。
- **门禁并发不宜过高**：MR 门禁并发控制在 20~200 的低水位，避免触发限流/熔断；重复执行 3 轮取中位数。

### 夜间调度

| 挑战 | 解决方案 |
| :--- | :--- |
| **Worker 拉起耗时过长** | 使用 `helm upgrade` 时预置 `worker.replicas=0`，待依赖就绪后再 `scale`，避免调度启动阻塞 CronJob 超时 |
| **压测跑了一整夜没停** | 编排脚本中设置**双重超时**：`RUN_TIME` 传参 + 代码层 `timeout = RUN_TIME + 15m`，超时强制调用 `/stop` 并清理 |
| **CronJob 执行失败（OOM）** | 编排脚本仅做调度和计算，不执行压测流量，因此内存消耗极低（`< 512Mi`）。切勿将 Locust Worker 跑在 CronJob 内 |
| **夜间测试数据污染业务** | 压测请求必须使用**独立的测试标识**（如 Header `X-ENV: NIGHTLY`），确保业务侧可进行路由隔离或数据打标 |
| **多环境（Staging/Prod）** | 使用 K8s 命名空间隔离环境（`perf-staging` vs `perf-prod`），或通过 `--set` 动态切换不同的 `values.yaml` |

### 流水线模板本身

- 分布式模板通过 Master API 启动测试时，需确保 Master Service 可达；GitLab/Jenkins 使用 `kubectl port-forward` 后必须 `kill` 后台进程。
- 分布式模式必须先等待 Worker 全部就绪再启动压测，结束时先停止测试再释放资源。
- 高并发时使用 `--loglevel WARNING`，避免日志 I/O 成为性能瓶颈。
- 资源清理必须放在 `post` / `always` / `if: always()` 中，避免残留 Pods 产生费用。
- GitHub Actions 分布式模板中 `env.TARGET_HOST` 在该 workflow 内未定义；GitLab 分布式脚本中的 `sleep $RUN_TIME` 依赖运行环境对时长后缀的支持。

## ✅ 最佳实践

| 类别 | 实践 | 说明 |
|------|------|------|
| 流水线 | **统一脚本仓库** | 将 `locustfile.py`、`requirements.txt`、Helm Chart 等放在同一个代码仓库，保持版本一致 |
| 流水线 | **参数化** | 目标主机、并发数、运行时长、SLA 阈值均作为流水线参数，便于不同环境复用 |
| 流水线 | **敏感信息管理** | 目标主机认证信息（如 API Key）通过 CI/CD 的 Secret 变量注入，避免硬编码 |
| 流水线 | **结果持久化** | CSV/HTML 报告作为 Artifacts 保存；关键指标存入 InfluxDB，通过 Grafana 展示历史趋势 |
| 流水线 | **质量门禁** | 通过 SLA 验证脚本的退出码决定 Pipeline 成败，实现质量门禁 |
| 流水线 | **环境隔离** | 压测环境与生产环境严格隔离；使用独立测试环境或专属租户，防止压测数据污染生产 |
| 流水线 | **渐进式伸缩** | 分布式模式启动时先保证 Worker 全部就绪，再开始测试；结束时先停止测试再释放资源 |
| 流水线 | **日志采样** | 高并发时降低日志级别（`--loglevel WARNING`），避免日志 I/O 成为性能瓶颈 |
| 流水线 | **清理保障** | 使用 `post` / `always` / `if: always()` 确保资源回收，避免残留 Pods 产生费用 |
| MR 门禁 | **门禁指标双轨制** | 绝对阈值兜底 + 相对回归拦截，防止基线下沉 |
| MR 门禁 | **基线智能化** | 基线取最近 3 次主分支通过结果的中位数，并在主分支通过时自动更新，无需人工维护 |
| MR 门禁 | **快速反馈** | 门禁总耗时控制在 **3 分钟以内**，避免拖慢研发流转 |
| MR 门禁 | **可观测性透传** | 将门禁结果以 **PR/MR 评论** 形式自动呈现，便于开发者理解失败原因 |
| MR 门禁 | **分层策略** | MR 门禁仅做轻量烟雾测试（50~100 并发），定期夜间任务再做全链路容量测试（数千并发），形成“日常左移快速反馈 + 夜间深度扫描”的组合拳 |
| 阈值 | **绝对阈值兜底** | 保证服务核心 SLA，无论基线如何变化都不能超限 |
| 阈值 | **相对基线（中位数）** | 消除单次异常，反映系统当前的真实水位 |
| 阈值 | **统计离群（MAD/σ）** | 过滤环境抖动，只针对统计上显著的性能变化进行阻断 |
| 阈值 | **差异化配置** | 不同业务属性的接口（读/写/导出）适用不同的容忍度 |
| 阈值 | **重试与人工确认** | 结合自动重试机制大幅降低误报率，再配合基线的定期人工审核 |

## 🔗 关联笔记

- [[_MOC-locust]]
- [[命令行与运行控制]]
- [[断言、失败处理与SLA校验]]
- [[报告生成与持久化存储]]
- [[容器化与Kubernetes部署]]
- [[分布式架构、通信与一致性]]
- [[监控仪表盘与实时分析]]
