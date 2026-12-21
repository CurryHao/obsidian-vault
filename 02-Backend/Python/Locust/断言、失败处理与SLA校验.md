---
tags: [locust, 断言, 失败处理, SLA, 异常]
category: 02-Backend/Python/Locust
created: 2026-07-30
updated: 2026-11-03
status: 🟡 学习中
source: 断言、失败处理与SLA校验.md
---
# 断言、失败处理与SLA校验

## 📌 一句话总结
> Locust 默认按“HTTP 状态码 + 网络异常”双轨自动判定失败；业务断言需用 `catch_response` 手动标记，失败后可选择继续、停止用户、中断 TaskSet、重试或终止全局测试；响应时间 SLA 则通过 `stats` 百分位数在测试结束或运行中做统计性校验。

## 🧭 内容导航
- [一、默认校验：状态码与异常的双轨自动捕获](#一默认校验状态码与异常的双轨自动捕获)
- [二、业务断言：catch_response 覆盖自动校验](#二业务断言catch_response-覆盖自动校验)
- [三、失败后的行为控制](#三失败后的行为控制)
- [四、自动重试机制](#四自动重试机制)
- [五、响应时间阈值断言与 SLA 合规性校验](#五响应时间阈值断言与-sla-合规性校验)
- [六、异常请求明细查看与快速定位](#六异常请求明细查看与快速定位)
- [⚠️ 易错点与限制](#️-易错点与限制)
- [✅ 最佳实践](#-最佳实践)
- [🔗 关联笔记](#-关联笔记)

## 一、默认校验：状态码与异常的双轨自动捕获

Locust 默认会从**两个维度**自动判定请求是否失败，并分别计入 Web UI 的 **Failures** 和 **Exceptions** 选项卡。

| 判定维度 | 触发条件 | 统计归属 | 是否自动重试 |
| :--- | :--- | :--- | :--- |
| **HTTP 状态码** | 响应码 >= 400 | **Failures**（失败数） | 否 |
| **网络/协议异常** | 连接超时、连接拒绝、TLS 握手失败 | **Exceptions**（异常数） | 否 |

```text
# Web UI 中你会看到：
Type     Name                # Requests    # Failures    Median Response Time
GET      /api/order          1,000         5 (0.5%)     120ms
         (其中 5 个是 500 错误，自动计入 Failures)
```

### 1.1 `HttpUser` vs `FastHttpUser` 的底层捕获逻辑差异（关键）

| 特性                        | **`HttpUser` (基于 `requests`)**                                     | **`FastHttpUser` (基于 `geventhttpclient`)**                                        |
| :------------------------ | :----------------------------------------------------------------- | :-------------------------------------------------------------------------------- |
| **状态码 4xx/5xx**           | **不抛异常**，返回 `Response` 对象。Locust 框架检查 `resp.status_code` 并自动标记为失败。 | **默认抛异常**（`HTTPError`）。Locust 捕获异常并计入 `Exceptions`。                               |
| **网络异常**（超时/DNS）          | 抛出 `requests.exceptions.Timeout` 等，被 Locust 捕获。                    | 抛出 `geventhttpclient.exceptions.Timeout` 等，被 Locust 捕获。                           |
| **`catch_response` 下的行为** | 需手动 `resp.success()` / `resp.failure()`，框架不再自动判定状态码。               | 需手动 `resp.success()` / `resp.failure()`，框架不再自动判定状态码。                              |
| **关键配置**                  | 无特殊配置。                                                             | **`raise_on_error`** 参数：默认为 `True`（抛异常）。若设为 `False`，则行为同 `HttpUser`（不抛异常，框架标记失败）。 |

**实战建议**：
- 若你希望所有 4xx/5xx 统一显示在 **Failures** 中（而非 Exceptions），在 `FastHttpUser` 中设置 `raise_on_error = False`。
- 若你希望区分“网络问题”和“业务拒绝”，则保持默认，4xx/5xx 进入 Exceptions，连接错误也进入 Exceptions（但可通过异常类型区分）。

```python
from locust import FastHttpUser

class MyUser(FastHttpUser):
    # 让 FastHttpUser 像 HttpUser 一样，将 4xx/5xx 作为普通失败统计，而非抛异常
    raise_on_error = False
```

### 1.2 异常类型对照（调试参考）

| 客户端 | 超时异常 | 连接异常 | HTTP 错误异常 |
| :--- | :--- | :--- | :--- |
| **HttpUser** | `requests.exceptions.Timeout`<br>`requests.exceptions.ConnectTimeout`<br>`requests.exceptions.ReadTimeout` | `requests.exceptions.ConnectionError` | **不抛异常**（仅返回响应对象） |
| **FastHttpUser**<br>(`raise_on_error=True`) | `geventhttpclient.exceptions.Timeout` | `geventhttpclient.exceptions.ConnectionError` | `geventhttpclient.exceptions.HTTPError`<br>（状态码 >= 400） |

## 二、业务断言：catch_response 覆盖自动校验

当接口返回 HTTP 200，但业务字段 `code != 0` 时，必须使用 `catch_response` 手动标记失败。

```python
@task
def create_order(self):
    with self.client.post("/order", json={"product": "book"}, catch_response=True) as resp:
        # 即使 status_code 是 200，框架也不会自动标记成功
        if resp.status_code == 200:
            data = resp.json()
            if data.get("code") == 0:
                resp.success()   # 手动标记成功
            else:
                resp.failure(f"业务错误: {data.get('msg')}")  # 标记失败，计入 Failures
        else:
            # 对于 4xx/5xx，catch_response 下框架不会自动标记，需手动处理
            resp.failure(f"HTTP 错误: {resp.status_code}")
```

**关键点**：一旦启用 `catch_response`，**所有状态码**（包括 200）都不会自动判定，必须显式调用 `resp.success()` 或 `resp.failure()`。

### 2.1 捕获并处理网络层异常（超时/连接拒绝）

在使用 `catch_response` 时，网络层异常（如超时）**不会被 `with` 块捕获**，需要在外部用 `try-except` 处理，或依赖 Locust 全局自动捕获。

```python
@task
def fragile_api(self):
    try:
        with self.client.get("/unstable", catch_response=True, timeout=3) as resp:
            if resp.status_code == 200:
                resp.success()
            else:
                resp.failure(f"HTTP {resp.status_code}")
    except Exception as e:
        # 捕获超时、连接错误等（这些异常 Locust 会自动统计，但不会执行到 with 块内部）
        # 手动上报失败（若不处理，Locust 会将其计入 Exceptions，而这里我们可以选择转为 Failures）
        self.environment.events.request.fire(
            request_type="GET",
            name="/unstable",
            response_time=0,
            response_length=0,
            exception=e,
            context={}
        )
        # 可选：退出用户
        # raise StopUser()
```

### 2.2 全局异常监听与日志（`@events.request`）

若需要在异常发生时执行自定义逻辑（如打印日志、发送告警），可使用监听器。

```python
from locust import events

@events.request.add_listener
def on_request(request_type, name, response_time, response_length, response, exception, context, **kwargs):
    if exception:
        # 所有异常都会进入这里（包括状态码 4xx/5xx 抛出的 HTTPError）
        print(f"[ERROR] {name} 失败: {exception}")
        # 可在此处记录到外部日志系统
```

## 三、失败后的行为控制

断言失败（如 `response.failure()`）默认**不会停止用户**，也不会中断测试流程。这种设计基于**统计完整性**的考量——即使某个请求失败了，用户也应当继续模拟后续行为，以真实反映业务场景。你可以根据业务严重性，在**继续执行**、**停止当前用户**、**重试请求**或**直接终止整个测试**之间自由选择。

### 3.1 默认行为：继续执行（Continue）

使用 `response.failure()` 时，当前请求被标记为失败并计入统计，但**用户会立即执行下一个任务**（遵循 `wait_time` 逻辑）。

```python
@task
def browse(self):
    with self.client.get("/product", catch_response=True) as resp:
        if resp.status_code != 200:
            resp.failure("页面加载失败")
            # 函数执行完毕，用户继续执行后续任务
        # 即使失败，也继续执行此处的后续逻辑
```
**适用场景**：非关键路径失败（如推荐商品加载失败），不影响核心下单流程。

### 3.2 停止当前用户（Stop User）

当遇到致命错误（如登录失败、Token 无效），后续任务毫无意义时，应**立即销毁当前用户协程**，释放资源。

- **方案 A：抛出 `StopUser` 异常（推荐）**
  框架会优雅地终止该用户，调用 `on_stop()` 钩子，并停止孵化该用户的新任务。

```python
from locust.exception import StopUser

@task
def login(self):
    with self.client.post("/auth", json={"user": "test"}, catch_response=True) as resp:
        if resp.status_code != 200:
            resp.failure("登录失败")
            raise StopUser()  # 用户终止，释放协程
        # 登录成功，继续执行
```

- **方案 B：抛出 `AssertionError`（慎用）**
  虽然也能终止用户，但异常会记入 **Exceptions** 而非 **Failures**，且不会触发 `on_stop`，**不推荐**用于业务断言。

### 3.3 退出当前任务集（Interrupt TaskSet）

如果失败仅影响当前**子流程**（如购物车结算失败），但用户仍可返回主流程继续浏览，使用 `self.interrupt()` 退出当前 `TaskSet`，回到父级任务池。

```python
class CheckoutFlow(SequentialTaskSet):
    @task
    def step_pay(self):
        with self.client.post("/pay", catch_response=True) as resp:
            if resp.json().get("balance") < 0:
                resp.failure("余额不足，跳过支付流程")
                self.interrupt()  # 跳出当前 SequentialTaskSet，返回主浏览任务
                return
            # 正常支付逻辑...
```

### 3.4 基于错误类型的智能策略（失败分类）

根据不同的失败原因，采取不同的控制策略：

```python
@task
def smart_request(self):
    try:
        with self.client.post("/order", json={...}, catch_response=True, timeout=5) as resp:
            data = resp.json()
            if data.get("code") == 1001:  # 库存不足
                resp.failure("库存不足，跳过该用户")
                raise StopUser()  # 无法继续，销毁用户
            elif data.get("code") == 1002:  # 系统繁忙，可重试
                resp.failure("系统繁忙")
                gevent.sleep(1)
                # 递归调用自身（需注意防止无限递归）
                return self.smart_request()
            else:
                resp.success()
    except TimeoutError:
        # 网络超时，标记失败但继续执行其他任务
        pass
```

### 3.5 决策速查表

| 业务场景 | 推荐策略 | 代码方式 |
| :--- | :--- | :--- |
| **非关键信息加载失败**（如广告位） | **继续执行**，仅记录失败 | `response.failure()` |
| **登录/鉴权失败** | **停止当前用户** | `raise StopUser()` |
| **购物车结算失败**，但用户还能浏览 | **退出当前 TaskSet** | `self.interrupt()` |
| **服务器返回 5xx 或超时（临时故障）** | **重试 3 次** | 循环/装饰器 + `gevent.sleep` |
| **业务返回“库存为 0”（明确不可恢复）** | **停止用户** | `raise StopUser()` |
| **CI/CD 流水线 - 失败率过高** | **终止整个测试** | `env.runner.quit()` |
| **调试阶段**（希望看到完整栈信息） | **抛异常** | `raise AssertionError` |

### 3.6 全局控制：终止整个测试（Fail Fast）

如果压测目标是验证系统是否满足 SLA，一旦**全局失败率**超过阈值（如 5%），应立即停止整个测试，避免无效压测。

- **方式一**：使用 `--exit-code-on-error` 参数，只要有任何失败，测试结束时进程退出码非 0（适用于 CI/CD）。
- **方式二**：编写全局事件监听器，通过 `environment.runner.quit()` 直接终止。

```python
@events.request.add_listener
def on_request(exception, **kwargs):
    if exception:
        # 获取当前环境
        env = kwargs.get('environment')
        if env and env.runner:
            stats = env.runner.stats
            total = stats.total.num_requests
            failures = stats.total.num_failures
            if total > 100 and (failures / total) > 0.05:  # 失败率超5%
                print("失败率超阈值，强制终止测试！")
                env.runner.quit()  # 立即退出所有 Worker
```

## 四、自动重试机制

Locust **不内置自动重试**，但可以通过编程实现，且不影响统计准确性。重试必须设置最大次数与退避间隔。

### 4.1 简单循环重试（同步阻塞式）

适用于幂等接口（如查询状态）。

```python
@task
def query_status(self):
    max_retries = 3
    for attempt in range(1, max_retries + 1):
        with self.client.get("/status", catch_response=True, timeout=5) as resp:
            if resp.status_code == 200:
                # 成功则立即标记成功并退出循环
                resp.success()
                return
            # 失败时记录，但不立即调用 failure()
            if attempt < max_retries:
                gevent.sleep(2 ** attempt)  # 退避等待 2s, 4s
        # 若所有重试均失败，在循环外统一标记最终失败
    # 循环结束未返回，说明全部失败
    with self.client.get("/status", catch_response=True) as final_resp:
        final_resp.failure("重试 3 次后仍失败")
```

### 4.2 装饰器封装：按状态码重试

```python
def retry_request(func):
    def wrapper(self, *args, **kwargs):
        max_retries = kwargs.pop('retries', 3)
        for attempt in range(max_retries):
            with func(self, *args, catch_response=True, **kwargs) as resp:
                if resp.status_code < 500:
                    resp.success()
                    return
                # 5xx 错误，等待后重试
                gevent.sleep(2 ** attempt)
                resp.failure(f"重试 {attempt+1} 次失败")
        # 最终失败
    return wrapper

@task
@retry_request
def flaky_post(self):
    return self.client.post("/flaky", json={...})
```

### 4.3 装饰器封装：抛异常触发重试（可复用）

通过抛 `AssertionError` 触发重试，支持“重试耗尽后停用户或仅记录失败”。

```python
import functools
from locust.exception import StopUser

def retry_on_failure(max_retries=3, delay=1, stop_on_fatal=True):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(self, *args, **kwargs):
            last_exception = None
            for attempt in range(1, max_retries + 1):
                try:
                    return func(self, *args, **kwargs)
                except AssertionError as e:
                    last_exception = e
                    if attempt < max_retries:
                        gevent.sleep(delay * attempt)
                        continue
                    else:
                        if stop_on_fatal:
                            # 如果希望终止用户
                            raise StopUser(f"重试失败: {e}")
                        else:
                            # 只记录失败，继续执行
                            self.environment.events.request.fire(exception=e, ...)
        return wrapper
    return decorator

# 使用
@task
@retry_on_failure(max_retries=3)
def flaky_api(self):
    with self.client.get("/unstable", catch_response=True) as resp:
        if resp.status_code != 200:
            # 抛出自定义异常，触发重试
            raise AssertionError(f"状态码异常: {resp.status_code}")
        resp.success()
```

### 4.4 重试的统计要求

- 重试成功和失败都计入统计数据，会难以区分真实成功率；推荐将重试逻辑封装在 `try` 内，**最终只上报最后一次结果**，或在 `name` 中标注 `retry` 区分。
- 永远设置**最大重试次数**和**退避间隔**，否则在服务故障时，重试风暴会迅速耗尽压测机资源。

## 五、响应时间阈值断言与 SLA 合规性校验

**响应时间阈值断言**与 **SLA 合规性校验**，是性能测试从“发现性能问题”到“验证性能目标”的关键环节。与业务逻辑断言不同，**响应时间断言是统计性的**——它检验的不是单次请求的快慢，而是**在压测周期内，整个请求集合的百分位数（Percentile）是否满足预设标准**。Locust 本身**不内置** SLA 断言，但可通过其统计 API 实现。

### 5.1 核心区别：单次断言 vs. 统计断言

| 维度 | 业务逻辑断言（内容/状态码） | 响应时间 SLA 断言 |
| :--- | :--- | :--- |
| **断言目标** | 单个请求的响应内容 | **整个压测周期内的请求延迟分布** |
| **校验对象** | `resp.json().get("code")` | `stats` 中的 P95、P99、平均响应时间 |
| **触发时机** | 请求返回时立即校验 | **测试结束后**（或定期检查） |
| **失败后果** | 标记该请求失败，影响 `# Failures` | 标记整体测试失败，影响 CI/CD 退出码 |

### 5.2 方案一：测试结束后进行静态 SLA 校验（最常用）

在 `@events.test_stop` 监听器中，从 `environment.runner.stats` 提取统计数据，与预设阈值比较。

```python
from locust import events

# 预设 SLA 阈值（单位：毫秒）
SLA_CONFIG = {
    "/api/order": {"p95": 200, "p99": 500},
    "/api/login": {"p95": 100, "p99": 300},
    "/api/search": {"p95": 500, "p99": 1000},
}

@events.test_stop.add_listener
def on_test_stop(environment, **kwargs):
    """
    测试结束时执行 SLA 校验，若失败则通过环境变量标记状态。
    """
    stats = environment.runner.stats
    # 获取所有请求的统计条目
    entries = stats.entries.values()
    
    sla_passed = True
    for entry in entries:
        name = entry.name
        if name not in SLA_CONFIG:
            continue  # 忽略未定义 SLA 的接口
        
        p95 = entry.get_response_time_percentile(0.95)
        p99 = entry.get_response_time_percentile(0.99)
        expected = SLA_CONFIG[name]
        
        if p95 > expected["p95"]:
            print(f"[SLA 失败] {name} P95={p95}ms > 阈值 {expected['p95']}ms")
            sla_passed = False
        if p99 > expected["p99"]:
            print(f"[SLA 失败] {name} P99={p99}ms > 阈值 {expected['p99']}ms")
            sla_passed = False
    
    # 将结果写入文件或环境变量，供 CI/CD 读取
    with open("sla_result.txt", "w") as f:
        f.write("PASS" if sla_passed else "FAIL")
    
    # 若希望测试进程以非 0 退出码结束（CI/CD 识别失败）
    if not sla_passed:
        environment.process_exit_code = 1
```
**注意**：在 `test_stop` 中设置 `environment.process_exit_code = 1` 后，Locust 进程将以非 0 状态码退出，适用于 Jenkins/GitLab CI 的判断。

### 5.3 方案二：动态 SLA 监控（压测中途检查）

对于长时间运行的压测（如 24 小时稳定性测试），可以在测试进行中检测 SLA 劣化，并触发告警或自动停止。

```python
import gevent
from locust import events

@events.init.add_listener
def start_sla_monitor(environment, **kwargs):
    """启动一个后台协程，定期检查 SLA 状态"""
    def monitor_loop():
        while True:
            gevent.sleep(60)  # 每 60 秒检查一次
            if environment.runner is None:
                break
            stats = environment.runner.stats
            # 检查关键接口的 P95
            for name, threshold in SLA_CONFIG.items():
                entry = stats.get(name, None)
                if entry and entry.num_requests > 100:  # 有足够样本才判断
                    p95 = entry.get_response_time_percentile(0.95)
                    if p95 > threshold["p95"] * 1.5:  # 超出阈值 50% 视为严重
                        print(f"[告警] {name} P95={p95}ms 严重超阈值！")
                        # 可选：触发环境告警、发送消息、或停止测试
                        # environment.runner.quit()
    gevent.spawn(monitor_loop)
```

### 5.4 方案三：请求级硬阈值（针对单次请求的绝对上限）

对于某些**极关键接口**（如支付、登录），可能有单次请求不能超过某值的硬约束（如 >5s 即算失败）。这种方式通过 **`catch_response` + `response_time`** 实现。

```python
@task
def critical_pay(self):
    with self.client.post("/pay", json={...}, catch_response=True) as resp:
        # 假设断言业务成功
        if resp.json().get("code") != 0:
            resp.failure("业务失败")
            return
        
        # 响应时间硬断言
        if resp.elapsed.total_seconds() > 5.0:  # 5 秒绝对上限
            resp.failure(f"响应超时: {resp.elapsed.total_seconds():.2f}s")
        else:
            resp.success()
```

> **注意**：这种方式会影响**失败率**（`# Failures`）指标，而非单独生成 SLA 报告。

### 5.5 高级实践：百分位数计算原理与验证

Locust 的 `get_response_time_percentile(percentile)` 使用 **HdrHistogram** 算法，以压缩方式存储延迟数据，误差在 1% 以内。

**手动验证百分位数**：可以通过导出的 CSV 文件（`--csv` 参数）离线计算，与 Locust 内置值对比，确保 SLA 校验的准确性。

```python
# 从 CSV 中计算 P95（示例）
import pandas as pd

df = pd.read_csv("stats_stats.csv")
p95 = df[df["Name"] == "/api/order"]["95%"].iloc[0]
```

### 5.6 多维度 SLA（吞吐量、失败率）

响应时间不是唯一的 SLA 指标。一个完整的 SLA 校验通常包含：

| 指标 | 阈值示例 | 校验方式 |
| :--- | :--- | :--- |
| **P95 响应时间** | < 200ms | `entry.get_response_time_percentile(0.95)` |
| **失败率** | < 0.1% | `entry.num_failures / entry.num_requests` |
| **平均吞吐量（RPS）** | > 1000 | `entry.total_rps` 或 `environment.runner.stats.total.current_rps` |
| **总请求数**（验证是否达到目标压力） | > 100000 | `entry.num_requests` |

```python
def comprehensive_sla_check(environment):
    stats = environment.runner.stats
    for entry in stats.entries.values():
        failure_rate = entry.num_failures / (entry.num_requests + 1e-9)
        if failure_rate > 0.001:  # 0.1%
            print(f"[SLA 失败] {entry.name} 失败率 {failure_rate*100:.2f}%")
            return False
        # 吞吐量检查...
    return True
```

### 5.7 分布式环境下的 SLA 聚合

在 Master-Worker 模式下，**所有统计在 Master 节点聚合**，因此 SLA 校验只需在 Master 端执行。

> **重要**：`events.test_stop` 在 **Master 和 Worker 都会触发**。为避免重复校验，可以在监听器中判断 `isinstance(environment.runner, MasterRunner)`（需导入 `MasterRunner`）。

```python
from locust.runners import MasterRunner

@events.test_stop.add_listener
def on_test_stop(environment, **kwargs):
    if not isinstance(environment.runner, MasterRunner):
        return  # Worker 节点跳过
    # 仅在 Master 执行 SLA 校验
```

### 5.8 CI/CD 集成流水线示例

```yaml
# .gitlab-ci.yml 片段
performance-test:
  script:
    - locust -f locustfile.py --headless -u 1000 -r 100 -t 5m --html=report.html
    - python -c "from sla_check import run_sla; run_sla()"  # 自定义 SLA 校验脚本
  after_script:
    - if [ -f sla_result.txt ] && grep -q "FAIL" sla_result.txt; then exit 1; fi
```

## 六、异常请求明细查看与快速定位

在 Locust 的 Web UI 中，**Failures（失败明细）** 是定位脚本逻辑错误和系统业务异常的“第一现场”。它不同于底层的 **Exceptions（异常堆栈）**，Failures 更偏向于**业务层面的失败记录**（如 HTTP 400/500，或手动标记的业务错误）。要快速定位问题，不仅要会看，更要**学会在失败信息中“带料”**。

### 6.1 在哪里查看 Failures？

- **Web UI 界面**：点击顶部导航栏的 **`Failures`** 选项卡。此处按 `Name`（请求名称）和 `Error`（错误类型）分组聚合，显示发生次数和最后发生时间。
- **CSV 报告**：若启动了 `--csv` 参数，会生成 `[prefix]_failures.csv` 文件，包含所有失败的明细，适合离线分析。
- **控制台日志**：配合 `--loglevel INFO` 或 `--loglevel DEBUG`，失败信息会实时打印在终端。

### 6.2 关键操作：在失败信息中嵌入“定位线索”（核心）

**痛点**：默认的 Failures 只有 `Status Code` 或 `Exception Type`，无法区分是哪个用户、传了什么参数导致失败。

**解法**：在 `catch_response` 的 `failure()` 方法中，**强制携带上下文信息**。

```python
from locust import HttpUser, task

class OrderUser(HttpUser):
    @task
    def create_order(self):
        # 假设每个用户有独立的 user_id 和 product_id
        payload = {"uid": self.user_id, "pid": 1001}
        
        with self.client.post("/order", json=payload, catch_response=True) as resp:
            if resp.status_code != 200:
                # ✅ 优良实践：将关键入参和响应体截断放入失败信息
                resp.failure(
                    f"下单失败 | 状态码: {resp.status_code} | "
                    f"入参: {payload} | "
                    f"响应: {resp.text[:200]}"
                )
            elif resp.json().get("code") != 0:
                # 业务失败同样携带上下文
                resp.failure(
                    f"业务拒绝 | code: {resp.json().get('code')} | "
                    f"msg: {resp.json().get('msg')} | "
                    f"用户: {self.user_id}"
                )
            else:
                resp.success()
```
**效果**：当你在 Web UI 点击 Failures 详情时，直接看到入参和响应片段，无需再去翻日志。

### 6.3 快速定位三步法（Case 实战）

假设压测过程中 Failures 突然飙升，请按以下流程操作：

#### Step 1：看类型（区分“网络层”与“业务层”）
- **`ConnectionError` / `Timeout`**：说明压测机到目标服务器网络不通，或服务器连接池已满。
- **`HTTP 500`**：服务器内部错误，需查看服务端日志。
- **自定义业务错误（如 "库存不足"）**：说明业务逻辑触发了限制，系统仍在正常处理。

#### Step 2：看趋势（利用 Charts 辅助）
切回 **Charts** 图表，观察 Failures 曲线是**“瞬时毛刺”**还是**“持续攀升”**。
- **瞬时毛刺**：可能是网络波动或服务器 GC（垃圾回收）停顿，检查是否有定时任务。
- **持续攀升**：说明系统已达瓶颈，需立即关注响应时间（RT）曲线是否同步上升。

#### Step 3：单点复现（使用 `run_single_user`）
如果 Web UI 显示的错误信息不够明确，将失败的入参提取出来，使用 Locust 的调试工具本地复现：

```python
# debug.py (本地运行)
from locust import run_single_user
from my_locustfile import OrderUser

# 仅运行单个用户，并启用调试日志
run_single_user(OrderUser)
```

### 6.4 分布式场景下的特殊注意事项

在 Master-Worker 模式下，Failures 由各 Worker 上报，Master 聚合展示。

- **上下文丢失**：如果 Worker 上报的数据过大，可能会截断。确保你的 `failure()` 消息**精简但精准**（如上文案例，控制响应体长度）。
- **定位异常节点**：若怀疑某个 Worker 异常，可在失败消息中加入 `worker_id`：

```python
import os
worker_id = os.environ.get('LOCUST_WORKER_ID', 'unknown')

# 在 failure 消息中携带
resp.failure(f"Worker {worker_id} | 错误信息...")
```

### 6.5 避免“假成功”陷阱

很多初学者只看 Failures 为 0 就认定系统健康，这是一个巨大的误区。

- **HTTP 200 掩盖业务失败**：如果未使用 `catch_response` 校验 `code`，即使返回 `{"code": 1001, "msg": "库存不足"}`，Locust 也会统计为成功（Success）。
- **解决方案**：强制为所有**核心业务接口**（如下单、支付）启用 `catch_response` 并进行业务断言。

### 6.6 快速诊断速查表

| Failures 显示内容 | 大概率原因 | 优先排查方向 |
| :--- | :--- | :--- |
| `ConnectionError: 111` | 目标端口未开放或连接被拒绝 | 检查服务是否存活，防火墙/安全组规则 |
| `ReadTimeout` / `Timeout` | 服务器响应过慢 | 检查服务端 CPU/DB 连接数，是否有死锁 |
| `HTTP 429 Too Many Requests` | 触发了限流（Rate Limit） | 降低并发数，或检查是否未携带必要 Token |
| `HTTP 404` | URL 路径错误 | 检查 `self.client.get()` 中的路径，是否遗漏 `name` 参数 |
| `JSONDecodeError` | 响应非 JSON（可能是 HTML 错误页） | 打印响应体内容，确认服务器是否返回了异常堆栈 |
| 自定义业务错误 | 业务逻辑拦截（如余额不足） | 检查前置数据准备（账号是否具备资格） |

## ⚠️ 易错点与限制

### 断言与异常捕获类

| 陷阱 | 表现 | 解决方案 |
| :--- | :--- | :--- |
| **`FastHttpUser` 默认 4xx 计入 Exceptions** | Web UI 中 Failures 少，Exceptions 多，难以区分。 | 若希望统一为 Failures，设置 `raise_on_error=False`。 |
| **忘记在 `catch_response` 中调用 `success()`** | 请求永远不会被标记为成功或失败，在 Web UI 中显示为 **“未统计”**，导致总请求数异常。 | 务必在所有分支（包括异常分支）调用 `success()` 或 `failure()`。 |
| **`catch_response` 块内未捕获网络异常** | 超时异常导致 `with` 块提前退出，无法执行 `resp.failure()`。 | 使用 `try-except` 包裹 `with` 块，并手动上报事件（或依赖全局自动统计）。 |
| **业务码失败但未 `catch_response`** | 接口返回 200，但 `code=500`，Locust 认为成功，压测报告“零失败”但业务实际全挂。 | 对所有关键接口（如下单、支付）强制使用 `catch_response` 校验业务码。 |
| **重试导致统计失真** | 重试成功和失败都计入统计数据，难以区分真实成功率。 | 推荐将重试逻辑封装在 `try` 内，**最终只上报最后一次结果**，或在 `name` 中标注 `retry` 区分。 |

### SLA 校验类

| 陷阱 | 现象 | 解决方案 |
| :--- | :--- | :--- |
| **样本量不足时百分位数无效** | 刚启动时 P95 异常波动，误判 SLA 失败 | 在 `test_stop` 中检查 `entry.num_requests > 100` 再校验。 |
| **`test_stop` 在 Worker 重复触发** | 同一校验逻辑执行多次，产生多余日志 | 使用 `isinstance(environment.runner, MasterRunner)` 判断。 |
| **SLA 阈值硬编码在脚本中** | 环境不同（dev/staging/prod）需改代码 | 从环境变量或配置文件读取：`os.getenv("SLA_P95_ORDER", 200)`。 |
| **未考虑响应时间单位** | Locust 内部以毫秒存储，配置值用秒表示 | 统一单位，建议配置使用**毫秒**，避免乘以 1000。 |
| **CSV 报告与内存统计不一致** | 命令行 `--csv` 导出的 P95 与 `test_stop` 中计算的有偏差 | 以内存统计为准（实时聚合），CSV 仅作离线备份。 |

### 流程与限制

- **默认安全**：`response.failure()` 是**统计性**的，不影响流程；只有主动 `raise StopUser` 或 `self.interrupt` 时，流程才会改变。
- **`AssertionError` 的副作用**：会终止用户，但异常记入 **Exceptions** 而非 **Failures**，且不触发 `on_stop`，不适合作为业务断言手段。
- **递归重试风险**：`smart_request` 中递归调用自身需防止无限递归。
- **分布式一致性**：在 Master-Worker 模式下，`StopUser` 和 `interrupt` 仅在当前 Worker 的当前协程生效，不影响其他 Worker。
- **大消息被截断**：Worker 上报的失败消息过大可能被截断，需精简但精准。

## ✅ 最佳实践

- **默认校验**：HTTP 状态码 >= 400 自动失败（`HttpUser`）或抛异常（`FastHttpUser`），网络异常自动捕获。
- **业务校验**：**必须使用 `catch_response=True`** 手动标记 `success()` / `failure()`，否则 200 + 错误码会被误判为成功。
- **行为统一**：若希望 `FastHttpUser` 与 `HttpUser` 行为完全一致（4xx/5xx 计入 Failures），设置 `raise_on_error = False`。
- **黄金法则**：对于涉及资金、库存、用户状态的接口，永远不要依赖默认的状态码校验。
- **显式控制失败后行为**：按业务严重性选择继续、停用户、中断 TaskSet、重试或终止全局测试；重试务必设置最大次数与退避间隔。
- **SLA 作为质量门禁**：在 `@events.test_stop` 中用 `get_response_time_percentile` 校验 P95/P99 并设置 `process_exit_code`，建议作为 CI/CD 强制检查项；完整 SLA 应包含响应时间、失败率、吞吐量三个维度。
- **长时压测用动态监控**：结合后台协程定期检查 P95，在压测中途提前发现性能劣化。
- **失败信息带料**：不要在 Failures 里只留状态码，把入参和响应片段（截断）塞进去，实现“看图说话”。
- **区分故障性质**：网络故障查机器，业务拒绝查脚本与数据；分布式排查给 Worker 打 ID 标签。

## 🔗 关联笔记
- [[_MOC-locust]]
- [[请求回调与自定义统计扩展]]
- [[监控仪表盘与实时分析]]
- [[CI-CD与压测调度]]
