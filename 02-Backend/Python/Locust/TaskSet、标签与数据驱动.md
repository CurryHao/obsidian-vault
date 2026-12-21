---
tags: [locust, TaskSet, SequentialTaskSet, tag, 数据驱动]
category: 02-Backend/Python/Locust
created: 2026-07-30
updated: 2026-11-03
status: 🟡 学习中
source: TaskSet、标签与数据驱动.md
---
# TaskSet、标签与数据驱动

## 📌 一句话总结
> 用 `TaskSet` / `SequentialTaskSet` 拆分并编排业务流程，用 `@tag` 与 `--tags` / `--exclude-tags` 选择性执行，用 CSV/JSON 配合队列或循环迭代器注入测试数据，从而用一套脚本覆盖多种真实负载场景。

## 🧭 内容导航
- [一、TaskSet 与 HttpUser 的关系](#一taskst-与-httpuser-的关系)
- [二、模块化拆分的标准模式](#二模块化拆分的标准模式)
- [三、任务集嵌套、切换与数据共享](#三任务集嵌套切换与数据共享)
- [四、SequentialTaskSet 顺序任务流](#四sequentialtaskset-顺序任务流)
- [五、标签过滤与选择性执行](#五标签过滤与选择性执行)
- [六、测试数据参数化与 CSV/JSON 驱动](#六测试数据参数化与-csvjson-驱动)
- [⚠️ 易错点与限制](#-易错点与限制)
- [✅ 最佳实践](#-最佳实践)
- [🔗 关联笔记](#-关联笔记)

## 一、TaskSet 与 HttpUser 的关系

任务集嵌套与模块化拆分，是让压测脚本从“单体大杂烩”进化为**可维护、可复用、可组合**的工程化代码的核心手段。通过将不同业务域（如“浏览”、“加购”、“支付”）拆分成独立的 `TaskSet` 类，再通过嵌套组装到 `User` 中，可以像搭积木一样构建复杂的全链路压测场景。

- **`HttpUser`**：扮演“容器”角色，定义全局配置（如 `host`、`wait_time`、`weight`），并拥有一个 `client` 用于发请求。它本身**不直接处理业务逻辑**，而是通过 `tasks` 属性或 `@task` 方法将执行权委托给 `TaskSet`。
- **`TaskSet`**：扮演“业务模块”角色，封装一组相关的任务（`@task` 方法）。它**共享父级 `HttpUser` 的 `client` 和上下文**。

```python
from locust import HttpUser, TaskSet, task, between

# 定义一个独立的业务模块
class BrowseTasks(TaskSet):
    @task(3)
    def view_home(self):
        self.client.get("/")

    @task(1)
    def view_product(self):
        self.client.get("/product/123")

# 在 HttpUser 中引用该模块
class WebsiteUser(HttpUser):
    wait_time = between(1, 3)
    # 使用 tasks 属性指定顶级任务集（权重可忽略，此处所有任务集均等概率）
    tasks = [BrowseTasks]
```

## 二、模块化拆分的标准模式

### A. 按业务域拆分

将同一业务域的操作聚合在一个 `TaskSet` 中，便于团队协作和版本管理。

```text
project/
├── locustfile.py          # 主入口，组合各个模块
├── tasks/
│   ├── browse.py          # 浏览相关（首页、搜索、商品详情）
│   ├── cart.py            # 购物车相关（加购、修改数量、删除）
│   ├── order.py           # 订单相关（下单、支付、查询）
│   └── admin.py           # 后台管理（上架商品、查看报表）
```

```python
# tasks/browse.py
from locust import TaskSet, task

class BrowseTasks(TaskSet):
    @task(10)
    def homepage(self): self.client.get("/")
    
    @task(5)
    def search(self): self.client.get("/search?q=test")
```

```python
# tasks/order.py
from locust import SequentialTaskSet, task

class CheckoutFlow(SequentialTaskSet):
    @task
    def add_cart(self): self.client.post("/cart")
    
    @task
    def pay(self):
        self.client.post("/pay")
        self.interrupt()
```

```python
# locustfile.py（主入口）
from locust import HttpUser, between
from tasks.browse import BrowseTasks
from tasks.order import CheckoutFlow

class EcommerceUser(HttpUser):
    wait_time = between(1, 3)
    tasks = {
        BrowseTasks: 8,
        CheckoutFlow: 2,
    }
```

### B. 按用户角色拆分

不同的用户角色（如“游客”、“会员”、“管理员”）拥有不同的行为集合，可以通过 `TaskSet` 实现行为隔离。

```python
class GuestTasks(TaskSet):
    @task
    def browse(self): self.client.get("/")

class MemberTasks(TaskSet):
    @task
    def browse(self): self.client.get("/")
    
    @task
    def profile(self): self.client.get("/profile")

class AdminTasks(TaskSet):
    @task
    def dashboard(self): self.client.get("/admin")
    
    @task
    def manage_users(self): self.client.post("/admin/user")

# 通过类权重控制各角色的并发比例
class GuestUser(HttpUser):
    weight = 7
    tasks = [GuestTasks]

class MemberUser(HttpUser):
    weight = 2
    tasks = [MemberTasks]

class AdminUser(HttpUser):
    weight = 1
    tasks = [AdminTasks]
```

## 三、任务集嵌套、切换与数据共享

### 1. 在 TaskSet 内部调用另一个 TaskSet

可以在一个 `TaskSet` 的方法中，通过 `self.execute(OtherTaskSet)` 主动切换到另一个任务集，实现更精细的流程编排。

```python
class LoginFlow(SequentialTaskSet):
    @task
    def login(self):
        resp = self.client.post("/login", json={"user": "test"})
        if resp.status_code == 200:
            self.execute(DashboardTasks)  # 登录成功后直接进入仪表盘模块
        else:
            self.interrupt()  # 登录失败则退出整个用户

class DashboardTasks(TaskSet):
    @task
    def view_stats(self): self.client.get("/stats")
    
    @task
    def logout(self):
        self.client.post("/logout")
        self.interrupt()  # 退出任务集，回到 LoginFlow 继续执行（若 LoginFlow 未结束）
```

> **注意**：`self.execute()` 会**阻塞当前方法**，直到被调用的 `TaskSet` 执行完毕（即其中调用了 `self.interrupt()`）后，才会返回原方法继续执行。

### 2. 上下文传递与数据共享

多个 `TaskSet` 之间需要共享数据（如登录后的 Token、购物车 ID）。可以通过**父级 `HttpUser` 实例的属性**实现跨模块数据传递。

```python
class LoginTaskSet(TaskSet):
    def on_start(self):
        resp = self.client.post("/login")
        # 将 token 存储在父级 HttpUser 中（self.user 指向父级 User 实例）
        self.user.token = resp.json()["access_token"]

class OrderTaskSet(TaskSet):
    @task
    def create_order(self):
        # 读取父级 User 中存储的 token
        token = self.user.token
        self.client.post("/order", headers={"Authorization": f"Bearer {token}"})
```

**跨协程数据隔离**：每个 `User` 实例（协程）拥有独立的属性空间，因此上述方式天然支持**协程级别**的数据隔离，无需额外加锁。

### 3. 抽象基类与接口规范

对于大型项目，可以定义抽象的 `TaskSet` 基类，强制子类实现特定方法，保证代码规范。

```python
from abc import ABC, abstractmethod

class BaseTaskSet(TaskSet, ABC):
    @abstractmethod
    def setup(self):
        """每个模块必须实现初始化方法"""
        pass

    @abstractmethod
    def teardown(self):
        """每个模块必须实现清理方法"""
        pass

class ConcreteTasks(BaseTaskSet):
    def setup(self):
        print("初始化具体模块")

    def teardown(self):
        print("清理具体模块")
    
    @task
    def work(self):
        self.client.get("/")
```

## 四、SequentialTaskSet 顺序任务流

`SequentialTaskSet` 是 Locust 专门用于构建**有严格先后顺序要求的工作流**的利器。它与普通 `TaskSet` 最核心的区别在于：**完全忽略 `@task` 的权重参数，严格按照类中方法的定义顺序依次执行**。

它是模拟“登录 -> 加购 -> 结算 -> 支付”这类**有状态、强依赖**业务场景的必选方案。

### 1. 核心执行模型：线性执行与自动循环

- **执行顺序**：按 `@task` 方法在类体内的**书写顺序**，从上到下依次执行。
- **自动循环**：当执行完最后一个 `@task` 方法后，若**未调用 `self.interrupt()`**，则任务集**不会退出**，而是会**跳回第一个 `@task` 方法**，形成无限循环。
- **权重忽略**：`@task(100)` 和 `@task(1)` 在 `SequentialTaskSet` 中效果完全一样，顺序决定一切。

```python
from locust import SequentialTaskSet, task, HttpUser

class OrderWorkflow(SequentialTaskSet):
    # ⚠️ 注意：方法定义顺序即执行顺序
    @task
    def step_1_login(self):
        print("1. 执行登录")
        resp = self.client.post("/login", json={"user": "test"})
        self.user.token = resp.json()["token"]  # 存储供后续步骤使用

    @task
    def step_2_add_cart(self):
        print("2. 加入购物车")
        self.client.post("/cart", json={"id": 123}, 
                         headers={"Authorization": f"Bearer {self.user.token}"})

    @task
    def step_3_checkout(self):
        print("3. 下单结算")
        self.client.post("/order", headers={"Authorization": f"Bearer {self.user.token}"})
        # 工作流完成，退出任务集，避免重复循环
        self.interrupt()

class WebUser(HttpUser):
    tasks = [OrderWorkflow]  # 每个用户启动后，固定执行一遍工作流
```

**运行效果**：每个用户会依次执行 `step_1` -> `step_2` -> `step_3`，然后因为调用了 `interrupt()` 而退出任务集（如果父级没有其他任务，该用户即终止）。

### 2. 关键转折：`self.interrupt()` 的精准控制

`interrupt()` 是 `SequentialTaskSet` 的“出口”。它的行为取决于调用时的上下文：

| 调用上下文 | 行为效果 |
| :--- | :--- |
| **在顶级 `HttpUser` 的 `tasks` 中** | 退出当前 `SequentialTaskSet`。若 `HttpUser` 中没有其他任务集，该 `User` 实例（协程）将**直接终止**（不会重新执行）。 |
| **在父级 `TaskSet` 内部嵌套调用时** | 退出当前 `SequentialTaskSet`，**返回到父级 `TaskSet`** 继续执行其后续任务或等待调度。 |

**实战建议**：一般情况下，在 `SequentialTaskSet` 的**最后一步**明确调用 `self.interrupt()`，是避免用户“死循环”空转的标准做法。如果希望用户反复执行该工作流（例如反复下单），则**不调用** `interrupt()`，让它自动循环即可。

```python
class PaymentFlow(SequentialTaskSet):
    @task
    def pay(self):
        self.client.post("/pay")
        # 不调用 interrupt，则支付完成后会跳回第一个 @task，形成“反复支付”循环
```

### 3. 中途失败处理与优雅降级

工作流中某一步失败，后续步骤通常没有执行的意义。此时需要结合 **`catch_response`** 和 **`StopUser`** 或 **`self.interrupt()`** 进行中断。

#### A. 业务失败 -> 终止整个用户（推荐）

当遇到致命错误（如登录失败、库存为 0）时，`raise StopUser()` 直接销毁当前用户协程，避免浪费资源继续执行无效操作。

```python
class CheckoutFlow(SequentialTaskSet):
    @task
    def add_cart(self):
        with self.client.post("/cart", json={"id": 1}, catch_response=True) as resp:
            if resp.status_code == 200:
                data = resp.json()
                if data.get("stock") <= 0:
                    resp.failure("库存不足")
                    # 库存不足，直接终止当前用户，不再继续执行后续步骤
                    raise StopUser()
                resp.success()
            else:
                resp.failure("加购失败")
                raise StopUser()

    @task
    def pay(self):
        # 只有加购成功才会执行到这里
        self.client.post("/pay")
        self.interrupt()  # 成功结束
```

#### B. 非致命失败 -> 提前结束工作流（返回父级）

如果某一步失败，但希望用户**退出该工作流**，转而执行父级 `TaskSet` 中的其他任务，可以使用 `self.interrupt()`。

```python
class VipOnlyFlow(SequentialTaskSet):
    @task
    def check_vip(self):
        resp = self.client.get("/user/level")
        if resp.json().get("level") != "VIP":
            print("非VIP用户，跳过该工作流")
            self.interrupt()  # 立即退出当前任务集，返回父级任务集
            return
        print("VIP用户，继续执行")

    @task
    def vip_exclusive_offer(self):
        self.client.post("/vip/deal")
        self.interrupt()
```

### 4. 嵌套组合：顺序流在随机场景中的权重

`SequentialTaskSet` 也可以作为普通 `TaskSet` 的一个成员，放入 `HttpUser` 的 `tasks` 字典中，通过权重控制其被选中的概率。

```python
class BrowseTasks(TaskSet):
    @task
    def home(self): self.client.get("/")

class OrderFlow(SequentialTaskSet):
    @task
    def step1(self): self.client.post("/cart")
    @task
    def step2(self): 
        self.client.post("/pay")
        self.interrupt()  # 流程结束

class MixedUser(HttpUser):
    # 权重分配：浏览任务被选中的概率为 5，完整下单流程被选中的概率为 1
    tasks = {
        BrowseTasks: 5,   # 普通随机任务集
        OrderFlow: 1,     # 顺序任务集
    }
```

**执行机制**：当调度器随机选中 `OrderFlow` 时，该用户会**暂停其他所有任务**，进入顺序流执行。直到流内调用 `self.interrupt()` 返回后，才恢复正常的随机调度。

### 5. 数据上下文传递（跨步骤共享）

`SequentialTaskSet` 中的步骤共享数据，推荐存储在 **父级 `User` 实例**（`self.user`）中，而不是类变量，以确保协程级别的数据隔离。

```python
class DataDrivenFlow(SequentialTaskSet):
    @task
    def fetch_resource(self):
        resp = self.client.get("/resource/id")
        # 存储到父级 User 实例中
        self.user.resource_id = resp.json()["id"]

    @task
    def operate_resource(self):
        resource_id = self.user.resource_id  # 取回数据
        self.client.delete(f"/resource/{resource_id}")
        self.interrupt()
```

### 6. 调试技巧：查看执行轨迹

在本地调试时，可以在 `SequentialTaskSet` 中添加 `print` 或使用 `--loglevel DEBUG` 查看调度日志。

```python
class DebugFlow(SequentialTaskSet):
    @task
    def step_a(self):
        print(f"User {self.user.user_id} 正在执行 Step A")
        self.client.get("/a")

    @task
    def step_b(self):
        print(f"User {self.user.user_id} 正在执行 Step B")
        self.client.get("/b")
        self.interrupt()
```

## 五、标签过滤与选择性执行

`--tags` 和 `--exclude-tags` 是 Locust 命令行中用于**精准控制测试范围**的过滤参数。它们允许在不修改代码的前提下，灵活选择只运行“冒烟测试”或排除“慢速接口”，是 CI/CD 流水线中实现测试分层（Smoke Test / Full Test）的核心工具。

### 1. 核心原理：`@tag` 装饰器

在脚本中，使用 `@tag` 装饰器为任务打上标签（支持多个标签）。

```python
# locustfile.py
from locust import HttpUser, task, tag

class MyUser(HttpUser):
    
    @tag("smoke")  # 仅打标 smoke
    @task
    def health_check(self):
        self.client.get("/health")

    @tag("smoke", "critical")  # 同时打标 smoke 和 critical
    @task
    def login(self):
        self.client.post("/login")

    @tag("critical", "slow")   # 打标 critical 和 slow
    @task
    def report(self):
        self.client.get("/heavy_report")

    @task  # 无标签
    def index(self):
        self.client.get("/")
```

### 2. 命令行过滤逻辑（关键）

#### A. 只运行包含特定标签（`--tags`）

只运行带有指定标签的任务（**逻辑或 OR**，只要包含其中一个即执行）。

```bash
# 只执行带有 "smoke" 标签的任务
locust -f locustfile.py --tags smoke
# 执行: health_check, login (index 无标签，不执行)

# 执行带有 "smoke" 或 "critical" 标签的任务
locust -f locustfile.py --tags smoke critical
# 执行: health_check, login, report (index 依然不执行)
```

#### B. 排除包含特定标签（`--exclude-tags`）

排除所有带有指定标签的任务（**逻辑或 OR**，只要包含其中一个即被排除）。

```bash
# 不执行任何带有 "slow" 标签的任务
locust -f locustfile.py --exclude-tags slow
# 执行: health_check, login, index (report 被排除)
```

#### C. 组合使用（交集筛选）

当 `--tags` 和 `--exclude-tags` **同时使用**时，任务必须满足：**（包含 `--tags` 中的任意标签）且（不包含 `--exclude-tags` 中的任意标签）**。

```bash
# 执行带有 critical，但不带有 slow 的任务
locust -f locustfile.py --tags critical --exclude-tags slow
# 执行: login (login 有 critical，且没有 slow)
# 不执行: report (有 critical，但也有 slow，被排除)
# 不执行: health_check (没有 critical)
```

### 3. 无标签任务的行为准则（重要）

- **不指定 `--tags` 时**：所有任务（包括无标签任务）均被执行。
- **指定了 `--tags` 时**：**无标签任务默认不会被执行**，除非显式地给它们添加了标签，或在命令中未使用 `--tags`。

> **实战技巧**：如果希望无标签任务作为“兜底”任务执行，可以给它们打上一个通用标签（如 `@tag("default")`），然后在流水线中根据情况包含或排除该标签。

### 4. 分布式场景下的注意事项

- **Master 控制**：`--tags` 和 `--exclude-tags` 参数**仅在 Master 节点启动时生效**，Worker 会自动继承过滤规则，无需在每个 Worker 上重复配置。
- **Web UI 联动**：在 Web UI 模式下，`--tags` 依然生效。可以在启动时预过滤，然后在界面中点击“Start”只启动过滤后的用户类。

### 5. 进阶用法：类级别的标签继承

`@tag` 不仅可以加在方法上，还可以加在 `User` 类上（Locust 2.x+）。当类级别存在标签时，该类下**所有任务**自动继承该标签。

```python
@tag("v2", "beta")
class NewApiUser(HttpUser):
    @task
    def v2_home(self):
        self.client.get("/v2/home")
    
    @task
    def v2_order(self):
        self.client.post("/v2/order")
```

此时，`--tags v2` 会同时执行 `v2_home` 和 `v2_order`，无需在每个方法上重复打标。

### 6. 实战场景速查表

| 场景描述 | 推荐命令 | 效果 |
| :--- | :--- | :--- |
| **流水线冒烟测试**（只跑核心接口） | `--tags smoke` | 只执行标记了 `@tag("smoke")` 的任务。 |
| **全量压测，但排除慢查询接口** | `--exclude-tags slow heavy` | 排除标记了 `slow` 或 `heavy` 的接口。 |
| **压测新版本功能，但排除已知 BUG 接口** | `--tags new_feature --exclude-tags buggy` | 只测新功能，但有 BUG 的接口不测。 |
| **无过滤，全量执行** | 不加 `--tags` 或 `--exclude-tags` | 所有 `@task` 均执行。 |

## 六、测试数据参数化与 CSV/JSON 驱动

在真实压测场景中，每个虚拟用户通常需要**唯一的数据**——不同的用户名/密码、不同的商品 ID、不同的搜索关键词。将测试数据从脚本中抽离，用 CSV/JSON 驱动，是构建可靠压测套装的必要条件。

### 1. 核心模式：Queue 数据分发

用 Python 的 `csv` 或 `json` 模块在 `on_start` 中加载数据，利用 `queue.Queue` 在多用户间循环分发，避免数据冲突。

```python
import csv
import queue
from locust import HttpUser, task, between

# 在模块级别加载数据（只执行一次）
USER_CREDENTIALS = []

with open("users.csv", "r") as f:
    reader = csv.DictReader(f)
    for row in reader:
        USER_CREDENTIALS.append((row["username"], row["password"]))

class LoginUser(HttpUser):
    wait_time = between(1, 3)

    def on_start(self):
        # 每个用户启动时从队列中取值
        username, password = self.environment.runner.user_data_queue.get()
        self.username = username
        self.password = password

    @task
    def do_login(self):
        self.client.post("/login", json={
            "user": self.username,
            "pass": self.password
        })

# 在 locustfile 中配置队列（通过 init 事件）
from locust import events

@events.init.add_listener
def on_init(environment, **kwargs):
    if isinstance(environment.runner, MasterRunner):
        return  # 只在 Worker 上加载
    # 预创建队列
    q = queue.Queue()
    for cred in USER_CREDENTIALS:
        q.put(cred)
    environment.USER_DATA_QUEUE = q
```

> ⚠️ 源示例中初始化时写入的是 `environment.USER_DATA_QUEUE`，读取时使用的却是 `environment.runner.user_data_queue`，且 `MasterRunner` 未在示例中导入；复用时需统一队列属性名并补齐导入。

### 2. 更简单的方法：自定义 `__init__` / 循环迭代器

```python
import csv
import itertools

users_data = list(csv.DictReader(open("users.csv")))
# 循环迭代器
USER_CYCLE = itertools.cycle(users_data)

class MyUser(HttpUser):
    def on_start(self):
        self.user_data = next(USER_CYCLE)
        resp = self.client.post("/login", json={
            "user": self.user_data["username"],
            "pass": self.user_data["password"]
        })
```

### 3. JSON 驱动的场景化参数化

```python
import json

def load_scenarios():
    with open("scenarios.json") as f:
        return json.load(f)

SCENARIOS = load_scenarios()
# scenarios.json:
# {
#   "search": ["keyword1", "keyword2", "keyword3"],
#   "product_ids": [101, 102, 103, 104]
# }
SCENARIO_CYCLE = itertools.cycle(SCENARIOS["search"])

class SearchUser(HttpUser):
    @task
    def search(self):
        keyword = next(SCENARIO_CYCLE)
        self.client.get(f"/api/search?q={keyword}")
```

## ⚠️ 易错点与限制

### TaskSet 与模块化

| 陷阱 | 现象 | 解决方案 |
| :--- | :--- | :--- |
| **任务集嵌套后用户不退出** | `SequentialTaskSet` 执行完后反复从头开始，未调用 `interrupt()` | 在流程末尾或条件满足时调用 `self.interrupt()`。 |
| **数据共享混乱（不同用户串数据）** | 在类属性（`@classmethod`）而非实例属性（`self.user`）中存储数据 | 确保所有可变状态存储在 `self.user` 或 `self` 中，而非类变量。 |
| **模块化后权重失效** | 在 `SequentialTaskSet` 中仍尝试用权重控制顺序 | 理解 `SequentialTaskSet` 忽略权重；若需权重，使用普通 `TaskSet` 并配合 `@task(weight)`。 |
| **过度嵌套导致代码难以追踪** | `TaskSet` 层数超过 3 层，调试困难 | 控制嵌套深度，每个 `TaskSet` 职责单一；必要时使用 `on_start`/`on_stop` 打印进入/退出日志辅助定位。 |

### SequentialTaskSet

| 误区 | 现象 | 正确做法 |
| :--- | :--- | :--- |
| **以为权重能控制顺序流概率** | 在 `SequentialTaskSet` 内设置了 `@task(10)` 和 `@task(1)`，但发现执行次数一样多。 | 只在 `HttpUser` 的 `tasks` 字典中控制 `SequentialTaskSet` 的权重。内部的 `@task` 权重完全无效。 |
| **忘记调用 `interrupt()`** | 用户执行完流程后，又从第一步开始反复循环，导致统计数据的“失败率”随着无效重复请求飙升。 | 在流程最后一步明确调用 `self.interrupt()`。 |
| **在 `on_start` 中执行顺序流程** | 将全部工作流写在 `on_start` 中，导致统计无法区分各步骤，且无法利用 `wait_time`。 | `on_start` 只做登录等极简前置动作，核心工作流放在 `SequentialTaskSet` 的 `@task` 中。 |
| **中途报错未中断** | 加购失败后，后续的下单步骤依然执行，导致大量“空请求”拉低业务成功率。 | 结合 `raise StopUser()` 或 `self.interrupt()` 立即终止。 |

**补充限制**：

- `SequentialTaskSet` 内 `@task` 的权重参数被忽略，执行顺序由方法在类中的定义顺序决定。
- 必须在流程末尾调用 `self.interrupt()`，否则该任务集结束后会**从头开始重新执行**（即形成无限循环）；若业务上需要反复执行同一工作流，则可以不调用 `interrupt()`，让自动循环生效。
- `self.execute()` 会**阻塞当前方法**，直到被调用的 `TaskSet` 执行完毕（即其中调用了 `self.interrupt()`）后，才会返回原方法继续执行。
- `--tags` / `--exclude-tags` **仅在 Master 节点启动时生效**，Worker 会自动继承过滤规则。

### 标签过滤

| 陷阱 | 现象 | 解决方案 |
| :--- | :--- | :--- |
| **标签拼写错误** | 命令看起来没问题，但任务就是不执行。 | 检查 `@tag` 和命令行的字符串是否完全一致（大小写敏感）。 |
| **误以为 `--tags` 是精确匹配** | 使用了 `--tags critical slow`，以为只执行同时包含两个标签的任务。 | 记住 `--tags` 是 **OR** 关系。若要精确组合，请使用 `--tags critical --exclude-tags slow`。 |
| **无标签任务被忽略** | 指定 `--tags smoke` 后，未标记的方法没有执行。 | 这是预期行为。若不想如此，需给所有方法显式打标。 |

**无标签任务限制**：

- **不指定 `--tags` 时**：所有任务（包括无标签任务）均被执行。
- **指定了 `--tags` 时**：**无标签任务默认不会被执行**，除非显式地给它们添加了标签，或在命令中未使用 `--tags`。

### 数据驱动

1. **数据竞争**：不要在多 Worker 间使用同内存队列（每个 Worker 是独立进程，各自加载数据）
2. **数据用尽**：使用 `itertools.cycle` 循环复用数据，避免测试中途队列耗尽
3. **大文件加载**：`on_start` 中加载大数据影响启动作战，所有数据应在模块级别加载一次
4. **密码安全**：CSV 中保存明文密码仅限内测环境，生产需加密或远程读取

## ✅ 最佳实践

- **`TaskSet` 负责“做什么”**：封装业务逻辑模块（浏览、购物车、支付）。
- **`HttpUser` 负责“谁来做”**：配置全局参数（`host`、`wait_time`、`weight`）并组装 `TaskSet`。
- **`SequentialTaskSet` 负责“怎么做流程”**：确保有依赖关系的步骤按顺序执行。
- **上下文传递**：通过 `self.user` 或 `self.environment` 在模块间共享数据，但要注意实例级别的隔离。
- **模块化收益**：代码可读性提升、多团队并行开发、场景配置灵活（通过 `tasks` 字典调整权重即可切换流量模型）。
- **模块拆分边界**：按业务域拆分（浏览、购物车、订单、后台）或按用户角色拆分（游客、会员、管理员），角色并发比例可通过 `HttpUser` 的 `weight` 控制。
- **控制嵌套深度**：每个 `TaskSet` 职责单一，嵌套不超过 3 层；必要时用 `on_start` / `on_stop` 打印进入/退出日志辅助定位。
- **工作流核心守则**：**必须**在逻辑终点调用 `self.interrupt()`（或 `raise StopUser()`），否则会无限循环；仅在明确需要反复执行工作流时才省略 `interrupt()`。
- **失败处理选型**：致命错误（登录失败、库存为 0）用 `raise StopUser()` 终止整个用户；非致命失败用 `self.interrupt()` 提前结束工作流并返回父级。
- **顺序流组合策略**：将 `SequentialTaskSet` 视为“原子化”的流程模块，通过 `HttpUser` 的 `tasks` 字典权重，与其他随机任务集混合，构建“大部分时间在浏览、偶尔走完整下单流程”的真实流量模型。
- **`on_start` 保持极简**：只做登录等前置动作，核心工作流放在 `SequentialTaskSet` 的 `@task` 中，便于统计区分步骤并利用 `wait_time`。
- **标签策略**：`--tags` 是白名单（包含即执行），`--exclude-tags` 是黑名单（包含即排除），组合逻辑为“（包含 A 或 B）且（不包含 C 或 D）”；用一套脚本应对开发自测、CI 冒烟、全量压测等多种场景。
- **数据加载策略**：所有数据在模块级别加载一次，避免在 `on_start` 中重复加载大文件；使用 `itertools.cycle` 循环复用，防止数据耗尽。
- **数据隔离**：每个 `User` 实例拥有独立属性空间，数据存放在 `self.user` / `self` 而非类变量；多 Worker 各自独立加载数据，不使用跨进程共享的内存队列。
- **数据安全**：CSV 中保存明文密码仅限内测环境，生产需加密或远程读取。

## 🔗 关联笔记
- [[_MOC-locust]]
- [[用户模型与任务编排]]
- [[命令行与运行控制]]
- [[等待策略与用户节奏基础]]
