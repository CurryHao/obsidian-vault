---
tags: [locust, HTTP, 连接池, 超时, 文件上传]
category: 02-Backend/Python/Locust
created: 2026-07-30
updated: 2026-11-03
status: 🟡 学习中
source: HTTP请求与连接管理.md
---
# HTTP请求与连接管理

## 📌 一句话总结
> Locust 压测的 HTTP 层核心，是选对 `HttpUser` / `FastHttpUser`，并正确管理请求头、Cookie、连接复用、超时与上传数据，避免压测机自身先于目标服务崩溃。

## 🧭 内容导航
- [一、底层客户端与连接池机制](#一底层客户端与连接池机制)
- [二、请求头与会话状态持久化](#二请求头与会话状态持久化)
- [三、Token 过期自动刷新与重试控制](#三token-过期自动刷新与重试控制)
- [四、超时配置](#四超时配置)
- [五、文件上传与二进制流处理](#五文件上传与二进制流处理)

## 一、底层客户端与连接池机制

连接池复用和 Keep-Alive 长连接管理是决定压测性能的关键因素。核心原则是：**尽可能复用连接，减少 TCP 握手开销**。理解 `HttpUser` 和 `FastHttpUser` 的底层差异，能帮你有效避免压测机自身的性能瓶颈。

### 1.1 核心利器：`FastHttpUser`

对于大多数高并发场景，官方推荐的实践是**直接使用 `FastHttpUser`**。

*   **性能飞跃**：`FastHttpUser` 使用 `geventhttpclient` 替代 `requests`，其内置的连接池和更高效的实现能带来 **5-6 倍**的性能提升。在最佳场景下，单进程（单核）可处理约 **16,000 RPS**，而 `HttpUser` 约为 **4,000 RPS**。
*   **无缝切换**：它的 API 与 `HttpUser` 几乎相同，通常只需将导入的基类从 `HttpUser` 替换为 `FastHttpUser` 即可。

```python
# 只需修改这一行导入
from locust import FastHttpUser, task

class MyUser(FastHttpUser):
    @task
    def my_task(self):
        self.client.get("/")
```

### 1.2 两种客户端综合对比

| 特性 | **`HttpUser` (基于 `requests`)** | **`FastHttpUser` (基于 `geventhttpclient`)** |
| :--- | :--- | :--- |
| **Session 对象** | `requests.Session`，**原生支持** Cookie 持久化与连接复用。 | 轻量级 `HTTPClient`，默认**不自动管理** Cookie。 |
| **Headers 持久化** | 通过 `self.client.headers` 字典持久化，请求时自动合并。 | 通过 `self.client.headers` 字典持久化，请求时自动合并。 |
| **Cookie 处理** | **自动处理**（`Set-Cookie` 自动存入，后续请求自动携带）。 | **需显式开启或手动管理**。需设置 `self.client.cookies` 或手动构造 `Cookie` 头。 |
| **连接池模型** | **每个用户独立**。每个虚拟用户（`HttpUser` 实例）都有自己的连接池。 | **内置共享池**。所有用户共享同一个高效连接池，连接复用率更高。 |
| **默认行为** | 使用 `requests.Session`，默认支持 Keep-Alive 并复用连接。 | **默认启用 Keep-Alive** 和连接复用，开箱即用。 |
| **性能定位** | 功能全面，但高并发下 CPU 开销较大。 | 性能优先，资源消耗低，**是高并发压测的首选**。 |

### 1.3 高级配置：调优连接池

#### A. 为 `HttpUser` 配置全局共享连接池（不推荐）

`HttpUser` 默认每个用户独立连接池，可能会导致连接数爆炸。虽然可以通过自定义 `PoolManager` 强制所有用户共享一个连接池，但这**会破坏用户隔离性**，可能引入状态污染，通常**不推荐**。

```python
from locust import HttpUser
from urllib3 import PoolManager

class MyUser(HttpUser):
    # 不推荐：所有用户共享同一个连接池，可能引发意外问题
    pool_manager = PoolManager(maxsize=10, block=True)  # 限制全局最大10个连接
```

#### B. 为 `FastHttpUser` 调优连接池大小

`FastHttpUser` 使用 `geventhttpclient`，可通过类属性调整其并发连接数。

```python
from locust import FastHttpUser

class MyUser(FastHttpUser):
    # 调整并发连接数，允许单个用户（或用户组）建立更多并发连接
    concurrency = 100
```

### 1.4 Keep-Alive 验证与排查

确保 Keep-Alive 生效，避免因连接未复用导致的性能问题。

*   **检查日志**：压测时观察 Locust 控制台输出。如果出现大量 `ConnectionResetError` 或 `ReadTimeout`，可能意味着服务端未正确支持 Keep-Alive 或连接超时设置过短。
*   **服务端配置**：确认目标服务器的 Keep-Alive 超时时间（如 `keepalive_timeout`）设置合理，通常建议在 1-5 秒之间，避免空闲连接被过早关闭。
*   **监控系统资源**：压测时留意 Locust 进程的 CPU 和内存使用情况。如果 CPU 成为瓶颈，说明需要增加 Worker 节点或优化脚本。

## 二、请求头与会话状态持久化

请求头（Headers）与会话状态（Session）的持久化管理，是模拟有状态用户（如已登录用户）的核心能力。这背后不仅是“存一个变量”那么简单，更涉及底层 HTTP 客户端的差异、Token 自动刷新以及协程间的数据隔离。

### 2.1 Headers 持久化：设置、合并与优先级

无论哪种 User 类型，`self.client.headers` 都是一个持久化的类字典对象。

- **设置全局 Headers**：通常在 `on_start` 中执行，一次设置，全生命周期有效。
- **请求级覆盖**：在调用 `get/post` 时传入 `headers` 参数，会**临时覆盖**会话级 Headers 中的同名键，但不会修改会话级 Headers 本身。

```python
from locust import HttpUser, task, between

class AuthUser(HttpUser):
    def on_start(self):
        # 1. 会话级持久化 Headers（作用于该用户的所有请求）
        self.client.headers.update({
            "User-Agent": "Locust/2.x",
            "Accept": "application/json"
        })
        # 假设登录获取 token
        resp = self.client.post("/login", json={"user": "test"})
        token = resp.json()["access_token"]
        # 追加认证头
        self.client.headers.update({"Authorization": f"Bearer {token}"})

    @task
    def profile(self):
        # 此请求自动携带 User-Agent, Accept, Authorization
        self.client.get("/profile")

    @task
    def special_request(self):
        # 请求级覆盖：本次请求将 Accept 临时改为 text/plain
        # 注意：仅本次生效，self.client.headers 中的 Accept 依然是 application/json
        self.client.get("/raw", headers={"Accept": "text/plain"})
```

### 2.2 Cookie 持久化（Session 状态）

#### A. `HttpUser`：零代码自动管理

`HttpUser` 的 `client` 基于 `requests.Session`。登录接口返回的 `Set-Cookie` 会被自动存储，并在后续请求中自动携带，完全无需手动干预。

```python
class HttpUserExample(HttpUser):
    def on_start(self):
        # 登录后，服务器返回的 Session ID Cookie 自动保存
        self.client.post("/login", json={"username": "test", "password": "123"})
        # 后续 client.get("/dashboard") 会自动携带该 Cookie

    @task
    def dashboard(self):
        self.client.get("/dashboard")  # Cookie 自动附带
```

#### B. `FastHttpUser`：需显式开启或手动管理

`FastHttpUser` 默认**不存储** Cookie。要启用自动 Cookie 管理，需在 `on_start` 中设置 `self.client.cookies`。

```python
from locust import FastHttpUser, task

class FastUserWithCookies(FastHttpUser):
    def on_start(self):
        # 方法一：开启自动 Cookie 管理（推荐，简洁）
        # 注意：需在发起登录请求前设置 cookies 对象
        from geventhttpclient.cookies import CookieJar
        self.client.cookies = CookieJar()

        # 登录（此时 Set-Cookie 会自动存入 CookieJar）
        self.client.post("/login", json={"user": "test"})

        # 方法二：手动提取并设置（备选，用于特殊场景）
        # resp = self.client.post("/login", json={"user": "test"})
        # session_id = resp.headers.get("Set-Cookie", "").split(";")[0]
        # self.client.headers.update({"Cookie": session_id})

    @task
    def check(self):
        # 自动携带 Cookie
        self.client.get("/profile")
```

### 2.3 跨任务集（TaskSet）的状态共享

当使用 `SequentialTaskSet` 或嵌套 `TaskSet` 时，Headers 和 Cookies 存储在 `self.client` 中，天然对所有子任务可见。但如果你需要共享**业务数据**（如订单 ID、用户余额），应挂载在 `self.user`（父级 User 实例）上。

```python
from locust import SequentialTaskSet, task, HttpUser

class CheckoutFlow(SequentialTaskSet):
    @task
    def add_cart(self):
        resp = self.client.post("/cart", json={"id": 1})
        # 将订单号存储在父级 User 实例中，供后续步骤使用
        self.user.order_id = resp.json()["order_id"]

    @task
    def pay(self):
        order_id = self.user.order_id  # 取出共享数据
        self.client.post(f"/pay/{order_id}")
        self.interrupt()
```

### 2.4 隔离性：协程间的 Headers/Cookies 完全隔离

在 Locust 中，每个 `User` 实例（Greenlet）拥有**独立的** `self.client` 对象。

- **绝对安全**：用户 A 修改了 `self.client.headers`，不会影响用户 B。
- **适用场景**：这使得每个虚拟用户都能拥有独立的登录态、独立的 Cookie，完美模拟真实多用户并发场景。

## 三、Token 过期自动刷新与重试控制

在生产级压测中，Token 可能会在长时间运行时过期。通过 `@events.request` 监听器或 `catch_response` 统一处理 401 状态码，实现“遇过期自动刷新并重试”。

```python
from locust import HttpUser, task, events
import time

class SmartUser(HttpUser):
    token_expire_at = 0

    def refresh_token(self):
        resp = self.client.post("/auth/refresh", json={"refresh": self.refresh_token})
        new_token = resp.json()["access_token"]
        self.client.headers.update({"Authorization": f"Bearer {new_token}"})
        self.token_expire_at = time.time() + 300  # 假设5分钟有效期

    @task
    def critical_api(self):
        # 策略：每次请求前检查是否即将过期（避免无效请求）
        if time.time() > self.token_expire_at - 10:
            self.refresh_token()

        with self.client.get("/api/order", catch_response=True) as resp:
            if resp.status_code == 401:
                # Token 失效（可能因服务端主动吊销），刷新并重试
                self.refresh_token()
                # 手动重试（注意防死循环）
                retry_resp = self.client.get("/api/order")
                if retry_resp.status_code == 200:
                    resp.success()
                else:
                    resp.failure("重试后仍失败")
            elif resp.status_code != 200:
                resp.failure(f"业务错误: {resp.status_code}")
```

## 四、超时配置

超时（Timeout）配置是保障压测稳定性的最后一道防线。它决定了当目标服务变慢或不可用时，你的压测协程（Greenlet）是“死等”还是“快速失败”。

理解 **连接超时（Connect Timeout）** 与 **读取超时（Read/Network Timeout）** 的区别，并掌握 `HttpUser` 与 `FastHttpUser` 的底层差异，能帮你避免压测机自身因资源耗尽而“雪崩”。

### 4.1 超时的两个核心阶段

| 阶段 | 官方属性名 | 定义 | 典型场景 |
| :--- | :--- | :--- | :--- |
| **连接超时** | `connection_timeout` | 建立 TCP 三次握手的最大等待时间。 | 目标服务器负载极高，TCP 全连接队列满，无法响应 SYN 包。 |
| **读取超时** | `network_timeout` | 建立连接后，等待服务器返回**响应头或响应体第一个字节**的最大时间。 | 服务器业务逻辑处理慢（如慢 SQL、死锁），或带宽受限导致数据传输缓慢。 |

> **总超时（Total Timeout）**：`HttpUser` 支持将二者合设（元组）；`FastHttpUser` 通常使用单值作为总超时。

### 4.2 配置层级：全局默认 vs 请求级覆盖

Locust 支持**三级**超时配置，优先级从低到高为：

#### A. 类级全局默认（最常用）

在 `User` 类中直接定义，作用于该用户发出的**所有请求**。

```python
from locust import HttpUser, task

class BaseUser(HttpUser):
    # 连接超时 3 秒，读取超时 10 秒（仅 HttpUser 支持分别设置）
    connection_timeout = 3.0
    network_timeout = 10.0

    @task
    def quick_api(self):
        # 默认使用上述 3s/10s
        self.client.get("/ping")
```

#### B. 客户端实例级覆盖（进阶）

在 `on_start` 或 `__init__` 中修改 `self.client` 的属性，影响该用户后续所有请求。对于 `FastHttpUser`，通常会直接修改 `self.client.timeout`（该值覆盖 `network_timeout`）。

```python
class DynamicUser(HttpUser):
    def on_start(self):
        # 根据用户类型动态调整超时
        if self.user_type == "vip":
            self.client.timeout = 5.0  # HttpUser 和 FastHttpUser 均支持
        else:
            self.client.timeout = 2.0
```

#### C. 请求级精准覆盖（最高优先级）

在调用 `get/post` 时传入 `timeout` 参数，**仅本次请求生效**。

```python
@task
def slow_order(self):
    # 下单接口允许更长时间（覆盖全局 10s，设为 30s）
    self.client.post("/order", json={...}, timeout=30)

@task
def health_check(self):
    # 健康检查接口苛刻（覆盖全局，设为 2s）
    self.client.get("/health", timeout=2)
```

### 4.3 `HttpUser` vs `FastHttpUser` 的超时机制（核心差异）

这是最容易被忽视的踩坑点：

| 特性 | **`HttpUser` (基于 requests)** | **`FastHttpUser` (基于 geventhttpclient)** |
| :--- | :--- | :--- |
| **是否支持分离超时** | ✅ **支持**。`timeout=(connect_sec, read_sec)` | ❌ **不支持元组**。只接受单个 `float`，代表**总请求超时**（连接+读取的总和）。 |
| **类属性映射** | `connection_timeout` / `network_timeout` | **仅 `network_timeout`** 生效（用作总超时）。`connection_timeout` 被忽略或需通过底层 client 设置。 |
| **默认值** | 若未设置，默认 `None`（无限等待，**风险极高**） | 默认 `None`（无限等待，风险极高） |
| **超时异常类型** | `requests.exceptions.ConnectTimeout` / `ReadTimeout` | `geventhttpclient.exceptions.Timeout`（统一异常） |

**实战指引**：

```python
# ✅ HttpUser 推荐写法（精准控制）
class MyHttpUser(HttpUser):
    connection_timeout = 2.0  # 连接快超
    network_timeout = 15.0    # 处理慢接口容忍度高

    @task
    def api(self):
        # 特殊接口：连接3秒，读取30秒（仅 HttpUser 有效）
        self.client.post("/large_upload", timeout=(3.0, 30.0))

# ✅ FastHttpUser 推荐写法（简洁总时长）
class MyFastUser(FastHttpUser):
    network_timeout = 10.0  # 整个请求（连接+读取）最多10秒

    @task
    def api(self):
        # 覆盖总时长为 5 秒
        self.client.get("/fast", timeout=5)
```

### 4.4 连接超时与“全局最大并发”的隐藏关联

- **陷阱**：若 `timeout` 设置过长（如 120s）且目标服务出现故障，所有协程都会卡在 `read()` 上等待超时，**导致有效并发数（活跃 Greenlet）骤降**，即使 `-u` 设了 1000，实际能执行任务的可能只有几十个。
- **策略**：**快速失败（Fail Fast）**。对于非核心接口，将超时设为 3~5 秒，配合 `catch_response` 捕获超时异常并记录失败，然后让该用户继续执行下一个任务（或直接 `raise StopUser()` 释放资源）。

### 4.5 实战：主动捕获超时并优雅降级

结合 `catch_response`，你可以精准处理超时情况，避免协程卡死：

```python
from locust import HttpUser, task
from requests.exceptions import Timeout  # HttpUser 的异常
from geventhttpclient.exceptions import Timeout as GTimeout  # FastHttpUser 的异常

class ResilientUser(HttpUser):
    connection_timeout = 2
    network_timeout = 5

    @task
    def unstable_api(self):
        try:
            with self.client.get("/unstable", catch_response=True, timeout=3) as resp:
                if resp.status_code == 200:
                    resp.success()
                else:
                    resp.failure(f"HTTP {resp.status_code}")
        except Timeout as e:
            # 捕获超时，标记失败但不阻塞用户
            # 注意：在 catch_response 块外捕获异常
            print(f"请求超时，跳过该任务: {e}")
            # 此处无法直接调用 resp.failure，需通过 events 手动记录或忽略
```

**更好的做法**：直接在 `with` 块内处理超时（但 `catch_response` 默认**不会**捕获网络层异常，需结合 `try-except`）：

```python
@task
def safe_request(self):
    try:
        with self.client.get("/api", catch_response=True, timeout=5) as resp:
            # 正常业务校验
            resp.success() if resp.status_code == 200 else resp.failure("业务错")
    except Exception as e:
        # 处理连接超时、DNS错误等底层异常
        # 手动上报失败统计（推荐）
        self.environment.events.request.fire(
            request_type="GET",
            name="/api",
            response_time=0,
            response_length=0,
            exception=e,
            context={},
        )
        # 若连续超时，退出用户避免僵尸
        if getattr(self, '_timeout_count', 0) > 3:
            raise StopUser()
        self._timeout_count = getattr(self, '_timeout_count', 0) + 1
```

### 4.6 全局强制兜底：`--max-rps` 与资源限制

虽然 `timeout` 控制单次请求，但 **`--max-rps`** 可以控制全局最大吞吐量，避免在超时重试时瞬间压垮压测机本身。

- 配合使用：`timeout` 防止协程卡死，`--max-rps` 防止机器网络缓冲区溢出。

### 4.7 快速决策速查表

| 场景描述 | 推荐超时设置 | 理由 |
| :--- | :--- | :--- |
| **健康检查（/health）** | 1~2 秒 | 必须极快响应，超时即代表服务不可用。 |
| **普通查询（GET）** | `connection_timeout=3`，`network_timeout=5` | 平衡用户体验与快速失败。 |
| **下单/支付（POST）** | `timeout=30` 或 60 秒 | 涉及事务、库存扣减，允许较长处理时间。 |
| **大文件下载/导出** | `timeout=120`（或 `stream=True`） | 若使用 `HttpUser`，建议 `stream=True` 配合读取超时。 |
| **压测机性能瓶颈** | 缩短超时（如 3s） | 避免协程堆积在等待上，消耗内存。 |

## 五、文件上传与二进制流处理

在 Locust 中进行文件上传压测，是模拟用户提交表单、上传头像、导入数据等场景的必备技能。这涉及 **`multipart/form-data`（混合表单）** 和 **`application/octet-stream`（纯二进制流）** 两种截然不同的处理方式。

核心挑战在于**内存管理**：如果每个协程都加载大文件到内存，压测机本身会先于目标服务崩溃。同时，`HttpUser` 与 `FastHttpUser` 在该场景下的 API 支持差异极大，选错会导致脚本根本无法运行。

### 5.1 `multipart/form-data`：表单 + 文件混合上传

这是最常见的场景（如上传头像 + 用户ID）。关键在于区分**表单字段**和**文件字段**。

#### A. `HttpUser`：使用 `files` 参数（原生支持，最易用）

`HttpUser` 底层基于 `requests`，支持 `files` 参数，自动处理 `Content-Type` 和边界（boundary）。

```python
from locust import HttpUser, task
import os

class UploadUser(HttpUser):
    # 共享内存中的数据（避免反复读盘）
    _image_data = None

    def on_start(self):
        # 只读一次文件到内存（所有用户共享只读数据）
        if UploadUser._image_data is None:
            with open("test_avatar.jpg", "rb") as f:
                UploadUser._image_data = f.read()

    @task
    def upload_avatar(self):
        # 方式一：简单文件上传（无额外字段）
        files = {"file": ("avatar.jpg", self._image_data, "image/jpeg")}
        self.client.post("/upload", files=files)

    @task
    def upload_with_metadata(self):
        # 方式二：混合表单字段 + 文件
        files = {
            "file": ("report.pdf", self._image_data, "application/pdf"),
            # 注意：这里的 "user_id" 是表单字段，放在 data 中，不要放在 files 里
        }
        data = {
            "user_id": str(self.user_id),
            "category": "profile"
        }
        self.client.post("/upload_meta", files=files, data=data)

    @task
    def upload_multiple_files(self):
        # 方式三：多个文件（键名相同或不同）
        files = [
            ("images", ("img1.jpg", self._image_data, "image/jpeg")),
            ("images", ("img2.jpg", self._image_data, "image/jpeg")),
        ]
        self.client.post("/batch_upload", files=files)
```

#### B. `FastHttpUser`：**不支持 `files` 参数**（需手动构建）

`FastHttpUser` 底层使用 `geventhttpclient`，它是一个轻量级客户端，**没有** `files` 参数。你必须手动构造 `multipart` 请求体并计算 `Content-Length`。

**推荐方案**：使用 `requests_toolbelt` 的 `MultipartEncoder`（它生成流式编码器，且能自动计算长度）或手动拼接字节。

```python
from locust import FastHttpUser, task
from requests_toolbelt.multipart.encoder import MultipartEncoder

class FastUploadUser(FastHttpUser):
    _image_data = None

    def on_start(self):
        if FastUploadUser._image_data is None:
            with open("test.png", "rb") as f:
                FastUploadUser._image_data = f.read()

    @task
    def upload_manually(self):
        # 1. 构建 multipart 编码器（内存中生成，但可迭代）
        encoder = MultipartEncoder(
            fields={
                "user_id": str(self.user_id),
                "file": ("photo.png", self._image_data, "image/png")
            }
        )

        # 2. 设置正确的 Content-Type（包含 boundary）
        headers = {"Content-Type": encoder.content_type}

        # 3. 发送请求（body 可以是编码器对象，它实现了 read()）
        # 注意：FastHttpUser 的 client.post 接受 bytes 或 file-like 对象
        self.client.post(
            "/upload",
            data=encoder,  # 流式读取
            headers=headers
        )
```

> **内存风险**：若文件极大（>10MB），`MultipartEncoder` 仍会占用内存。极大型文件建议直接使用文件对象（`open` 返回的句柄）传给 `data`，配合分块传输。

### 5.2 纯二进制流（`application/octet-stream`）

这种场景常用于上传原始数据（如日志文件、数据库备份）。此时不关心表单字段，直接发送原始字节。

```python
# HttpUser 和 FastHttpUser 通用写法
class BinaryUploadUser(HttpUser):
    def on_start(self):
        # 缓存二进制数据
        self.bin_data = b"\x00\x01\x02" * 1024 * 1024  # 1MB 模拟数据

    @task
    def upload_binary(self):
        headers = {"Content-Type": "application/octet-stream"}
        self.client.post(
            "/binary",
            data=self.bin_data,
            headers=headers,
            name="/binary_upload"
        )
```

### 5.3 内存优化：避免“每个协程复制一份文件”

**反模式**：在 `on_start` 中 `open(file, "rb").read()` 并赋值给 `self.file_data`。如果有 1000 个用户，内存中将存在 1000 份相同的大文件副本，极易导致 OOM（内存溢出）。

**正确策略**（生产级）：
1. **类变量共享只读数据**（如上面的 `_image_data = None`）：所有用户共享同一份字节数据，只读安全。
2. **使用文件句柄流式传输**：对于 >10MB 的大文件，不读入内存，直接传递文件对象（需注意 `seek` 重置）。

```python
class StreamingUploadUser(HttpUser):
    @task
    def upload_large_file(self):
        with open("huge_video.mp4", "rb") as f:
            # 注意：requests 库会读取整个文件到内存吗？
            # 对于 HttpUser：requests 默认会读取整个文件到内存，除非使用生成器。
            # 对于 FastHttpUser：geventhttpclient 支持传入文件对象并分块读取。

            # 最佳实践：对于 HttpUser，手动分块流式上传
            # 使用 data 生成器
            def file_generator():
                with open("huge_video.mp4", "rb") as f2:
                    while chunk := f2.read(8192):
                        yield chunk

            self.client.post("/upload_large", data=file_generator())
```

**更高级的做法**：生成**合成数据**（如 `os.urandom(1024*1024)`）替代读取真实文件，避免磁盘 I/O 成为瓶颈。

### 5.4 关键性能陷阱与超时设置

| 陷阱 | 后果 | 解决方案 |
| :--- | :--- | :--- |
| **超大文件全量加载** | 压测机内存爆满，触发 OOM Killer。 | 使用类变量共享只读数据，或流式传输。 |
| **上传请求超时过长** | 协程长期占用，有效并发数下降。 | 设置 `timeout` 为较大值（如 120s），并配合 `--stop-timeout` 兜底。 |
| **`FastHttpUser` 误用 `files`** | 脚本抛出 `TypeError: got unexpected keyword argument`。 | 切换为手动 `MultipartEncoder` 或改用 `HttpUser`。 |
| **Content-Length 不匹配** | 服务端接收数据截断或超时。 | 使用 `MultipartEncoder` 自动管理长度；若手动拼接，务必计算准确。 |
| **磁盘 I/O 争抢** | 大量协程同时读取同一文件，导致 CPU 等待（wa 升高）。 | 将文件放入内存盘（`/dev/shm`）或使用 `io.BytesIO` 生成虚拟数据。 |

### 5.5 高级技巧：模拟“进度条”与分块上传（Chunked）

部分场景涉及分块上传。此时需将文件切片，并发起多次 `PUT` 请求，需在 `SequentialTaskSet` 中管理状态。

```python
from locust import SequentialTaskSet, task

class ChunkUploadFlow(SequentialTaskSet):
    def on_start(self):
        self.file_data = b"0" * (1024 * 1024 * 10)  # 10MB
        self.chunk_size = 1024 * 1024  # 1MB per chunk
        self.total_chunks = len(self.file_data) // self.chunk_size
        self.upload_id = None

    @task
    def init_upload(self):
        resp = self.client.post("/upload/init", json={"size": len(self.file_data)})
        self.upload_id = resp.json()["upload_id"]

    @task
    def upload_chunks(self):
        # 注意：顺序执行，依赖 self.upload_id
        for i in range(self.total_chunks):
            chunk = self.file_data[i*self.chunk_size:(i+1)*self.chunk_size]
            self.client.put(
                f"/upload/{self.upload_id}/chunk/{i}",
                data=chunk,
                headers={"Content-Type": "application/octet-stream"}
            )
        self.interrupt()
```

### 5.6 终极决策表：该用哪种方案？

| 场景描述 | 推荐 User 类型 | 数据传递方式 | 关键 Headers |
| :--- | :--- | :--- | :--- |
| **小文件 + 表单字段**（<1MB） | `HttpUser` | `files` 参数 + `data` 参数 | 自动生成 |
| **小文件 + 表单字段**（<1MB, 追求极致性能） | `FastHttpUser` | `requests_toolbelt.MultipartEncoder` | `encoder.content_type` |
| **纯二进制上传**（无字段） | 任意 | `data=bytes` | `application/octet-stream` |
| **超大文件**（>50MB） | `FastHttpUser` 或 `HttpUser` + 生成器 | 文件对象 或 生成器（yield chunks） | 建议设置 `Transfer-Encoding: chunked`（若服务端支持） |
| **避免磁盘 I/O** | 任意 | `data=os.urandom(1024*1024)` | 无需，置于内存中 |

## ⚠️ 易错点与限制

| 陷阱 | 错误表现 | 解决方案 |
| :--- | :--- | :--- |
| **`FastHttpUser` 下 Cookie 丢失** | 登录成功，但后续接口返回 401/重定向到登录页。 | 检查是否设置了 `self.client.cookies = CookieJar()`，或手动管理 `Cookie` 头。 |
| **请求级 Headers 误覆盖全局** | 期望全局携带 `X-Version`，但在某个请求中传了空 `headers={}`，导致全局丢失。 | **优先级规则**：请求级 `headers` 会与全局 `headers` **合并**，而非替换。传递 `{}` 不会清除全局头。若要临时清除，需显式传递 `{"X-Version": None}`（仅部分客户端支持）。 |
| **全局 Headers 包含敏感变量** | Token 硬编码在类属性中，多人协作时泄漏。 | 在 `on_start` 中动态获取，或从环境变量读取（`os.getenv("TOKEN")`）。 |
| **Session 状态在 TaskSet 间丢失** | `TaskSet` A 设置了 `self.user.order_id`，`TaskSet` B 读取为 `None`。 | 检查是否使用了不同的 `User` 实例？确保读写都针对 `self.user`（父级引用）。 |
| **重试风暴（Refresh Token 死循环）** | Token 刷新接口本身返回 401，导致无限重试。 | 在刷新逻辑中增加计数器（如 `retry_count`），超过 3 次直接 `raise StopUser()`。 |
| **超时默认 `None`** | 目标服务故障时无限等待，压测机资源耗尽。 | 必须显式设置 `connection_timeout` / `network_timeout`（HttpUser）或 `network_timeout`（FastHttpUser）。 |
| **`FastHttpUser` 传入元组超时** | 抛 `TypeError`。 | 将 `timeout=(c, r)` 拆成单一 `float`（取较大值）。 |
| **长超时导致有效并发骤降** | 即使 `-u` 设了 1000，实际执行任务的可能只有几十个。 | 快速失败，非核心接口超时设为 3~5 秒；长超时业务配合超时计数器，连续 3 次后 `StopUser`。 |

> 文件上传相关陷阱（`FastHttpUser` 误用 `files`、`Content-Length` 不匹配、超大文件全量加载、上传超时过长、磁盘 I/O 争抢）见 [5.4 关键性能陷阱与超时设置](#54-关键性能陷阱与超时设置)。

## ✅ 最佳实践

### 客户端与连接
1. **首选 `FastHttpUser`**：这是获得最佳性能的最简单方法，其内置的连接池和 Keep-Alive 管理已经足够高效，通常无需额外配置。将脚本从 `HttpUser` 迁移到 `FastHttpUser` 是提升压测机性能最直接有效的手段。
2. **避免连接泄漏**：确保请求被正确关闭或复用。使用 `with` 语句管理 `catch_response` 是好的实践。
3. **监控系统资源**：压测时留意 Locust 进程的 CPU 和内存使用情况。如果 CPU 成为瓶颈，说明需要增加 Worker 节点或优化脚本。
4. **设置合理超时**：配置 `connection_timeout` 和 `network_timeout` 防止连接池被慢请求耗尽。

### 状态管理的“黄金法则”
1. **认证信息放 Headers**：`Authorization` 或 `Cookie` 通过 `self.client.headers` 持久化。
2. **业务数据放 `self.user`**：如购物车 ID、当前商品详情，挂载在父级实例上。
3. **大量固定数据放类变量**：如接口 URL 前缀，不需要每个用户独立时使用类属性。
4. **优先使用 `HttpUser` 快速验证**：如果服务器支持，先拿 `HttpUser` 验证状态流转逻辑；确认无误后，为了性能再迁移到 `FastHttpUser`（注意调整 Cookie 管理方式）。

### 超时
1. **务必设置全局默认超时**：无论是 `connection_timeout`/`network_timeout`（HttpUser）还是 `network_timeout`（FastHttpUser），**绝不要留 `None`**，否则生产故障会导致压测机资源耗尽。
2. **区分客户端差异**：若从 `HttpUser` 迁移到 `FastHttpUser`，记得把 `timeout=(c, r)` 拆成单一 `float`（取较大值），否则会抛 `TypeError`。
3. **长超时配合短重试**：若业务必须长超时（如 60s），务必在代码中实现**超时计数器**，连续超时 3 次后主动 `StopUser`，防止资源被“僵尸协程”耗尽。

### 文件上传
1. **小文件用 `HttpUser` + `files`**，开发效率最高，代码最简洁。
2. **追求吞吐量用 `FastHttpUser`**，但必须用第三方库（如 `requests_toolbelt`）手动构建 `multipart`，且需注意 `gevent` 兼容性（`MultipartEncoder` 是纯 Python 实现，兼容良好）。
3. **永远不要**在 `on_start` 中将大文件绑定到 `self`，除非你只有 10 个并发。**类变量共享只读数据**是标准做法。
4. 配合 **`--max-rps`** 限制总上传速率，避免瞬间打满目标服务器的带宽或磁盘队列。

## 🔗 关联笔记
- [[_MOC-locust]]
- [[WebSocket与请求拦截扩展]]
- [[用户模型与任务编排]]
- [[性能瓶颈与稳定性调优]]
