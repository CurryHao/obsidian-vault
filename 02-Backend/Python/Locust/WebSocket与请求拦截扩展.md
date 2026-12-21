---
tags: [locust, WebSocket, BaseClient, 拦截器, hook]
category: 02-Backend/Python/Locust
created: 2026-07-30
updated: 2026-11-03
status: 🟡 学习中
source: WebSocket与请求拦截扩展.md
---
# WebSocket与请求拦截扩展

## 📌 一句话总结
> 用自定义客户端封装 WebSocket 并手动触发 `events.request` 上报统计，用包装 `self.client` 或框架原生拦截器实现请求级横切逻辑，是 Locust 扩展非 HTTP 协议与统一治理的核心方式。

## 🧭 内容导航
- [一、WebSocket 压测整体设计](#一websocket-压测整体设计)
- [二、WebSocket 客户端实现](#二websocket-客户端实现)
- [三、WebSocket 用户类与任务编写](#三websocket-用户类与任务编写)
- [四、拦截器与预处理钩子概念](#四拦截器与预处理钩子概念)
- [五、原生请求钩子与 HTTP 包装](#五原生请求钩子与-http-包装)
- [六、gRPC 拦截器](#六grpc-拦截器)
- [七、组合模式与选型](#七组合模式与选型)
- [⚠️ 易错点与限制](#⚠️-易错点与限制)
- [✅ 最佳实践](#✅-最佳实践)

## 一、WebSocket 压测整体设计

通过继承 `User` 类来实现自定义客户端，是 Locust 支持非 HTTP 协议（如 WebSocket）的官方方式。其核心在于，通过**手动触发 `events.request` 事件**，将 WebSocket 操作的性能数据纳入 Locust 的统计系统。

下面是完整、可直接运行的实现方案。

### 1. 核心设计模式：Client-Wrapper + User

为 WebSocket 编写自定义客户端遵循一个标准模式：

1. **客户端封装类（`WebSocketClient`）**：负责管理 WebSocket 连接的生命周期，并封装发送/接收消息的逻辑。其关键职责是**在操作前后记录时间，并手动触发 `events.request` 事件**来上报成功或失败。
2. **用户类（`WebsocketUser`）**：继承自 `locust.User`，并实例化上面的客户端类，将其赋值给 `self.client` 属性。
3. **任务集（`@task`）**：在用户类的任务方法中，通过 `self.client` 调用 WebSocket 操作方法。

## 二、WebSocket 客户端实现

这是整个方案的核心。以下代码使用 `websocket` 库中的 `WebSocketApp`，因为它能很好地与 `gevent` 的协作式调度兼容。

```python
# websocket_client.py
import time
import json
import threading
from locust import events
from websocket import WebSocketApp

class WebSocketClient:
    def __init__(self, host, environment):
        self.host = host
        self.environment = environment
        self.ws = None
        self.connected = False
        # 用于在建立连接时同步的锁
        self._connect_event = threading.Event()

    def connect(self, timeout=10):
        """建立 WebSocket 连接并等待连接成功"""
        self._connect_event.clear()
        self.ws = WebSocketApp(
            self.host,
            on_open=self._on_open,
            on_message=self._on_message,
            on_error=self._on_error,
            on_close=self._on_close,
        )

        # WebSocketApp.run_forever() 会阻塞，需在独立线程中运行
        thread = threading.Thread(target=self.ws.run_forever)
        thread.daemon = True
        thread.start()

        # 等待连接建立或超时
        if not self._connect_event.wait(timeout):
            raise ConnectionError(f"WebSocket connection to {self.host} timed out after {timeout}s")

    def _on_open(self, ws):
        """连接成功回调：记录成功事件并释放锁"""
        self.connected = True
        events.request.fire(
            request_type="WEBSOCKET",
            name="connect",
            response_time=0,  # 连接耗时在上层记录更准确
            response_length=0,
            exception=None,
            context={}
        )
        self._connect_event.set()

    def _on_message(self, ws, message):
        """收到消息的回调：记录接收事件"""
        # 注意：此处的 response_time 为0，因为消息是异步推送的
        # 如果要测量从发送到接收的往返时间，需要更复杂的请求-响应关联机制
        events.request.fire(
            request_type="WEBSOCKET",
            name="receive",
            response_time=0,
            response_length=len(message),
            exception=None,
            context={}
        )

    def _on_error(self, ws, error):
        """错误回调：记录失败事件"""
        events.request.fire(
            request_type="WEBSOCKET",
            name="error",
            response_time=0,
            response_length=0,
            exception=error,
            context={}
        )

    def _on_close(self, ws, close_status_code, close_msg):
        """连接关闭回调"""
        self.connected = False
        events.request.fire(
            request_type="WEBSOCKET",
            name="close",
            response_time=0,
            response_length=0,
            exception=None,
            context={}
        )

    def send(self, message, name="send"):
        """
        发送消息，并上报请求耗时。
        此方法会阻塞，直到消息被发送或超时。
        """
        start_time = time.perf_counter()
        exception = None
        try:
            # 如果 message 是 dict，自动转为 JSON 字符串
            if isinstance(message, dict):
                message = json.dumps(message)
            self.ws.send(message)
        except Exception as e:
            exception = e

        # 计算耗时并触发事件
        response_time = (time.perf_counter() - start_time) * 1000
        events.request.fire(
            request_type="WEBSOCKET",
            name=name,
            response_time=response_time,
            response_length=len(message) if isinstance(message, str) else 0,
            exception=exception,
            context={}
        )

        if exception:
            raise exception

    def close(self):
        """关闭连接"""
        if self.ws:
            self.ws.close()
```

## 三、WebSocket 用户类与任务编写

### 1. 创建 WebSocket 用户类（`WebsocketUser`）

创建一个抽象基类，封装客户端的初始化逻辑。后续具体的测试用户只需继承此类。

```python
# websocket_user.py
from locust import User
from .websocket_client import WebSocketClient

class WebsocketUser(User):
    # 声明为抽象类，防止 Locust 直接实例化它
    abstract = True

    def __init__(self, environment):
        super().__init__(environment)
        # 在 __init__ 中初始化客户端并建立连接
        self.client = WebSocketClient(host=self.host, environment=environment)
        self.client.connect()
```

### 2. 编写测试任务（`locustfile.py`）

现在，你可以像使用 `HttpUser` 一样，继承 `WebsocketUser` 并编写具体的压测任务。

```python
# locustfile.py
from locust import task, between
from .websocket_user import WebsocketUser

class ChatUser(WebsocketUser):
    # 用户执行完一个任务后的等待时间
    wait_time = between(1, 5)
    # 目标 WebSocket 服务器地址
    host = "ws://localhost:8765"

    def on_start(self):
        """用户启动时执行，例如发送登录消息"""
        self.client.send({"action": "login", "username": f"user_{self.user_id}"}, name="login")

    @task(3)
    def send_message(self):
        """发送聊天消息"""
        self.client.send({
            "action": "message",
            "room": "general",
            "content": f"Hello from {self.user_id}"
        }, name="chat_message")

    @task(1)
    def send_ping(self):
        """发送心跳 Ping"""
        self.client.send({"action": "ping"}, name="ping")

    def on_stop(self):
        """用户停止时执行，例如关闭连接"""
        self.client.close()
```

### 3. 运行测试

和普通的 Locust 测试一样，通过命令行启动即可。

```bash
# 启动 Web UI
locust -f locustfile.py

# 无界面模式运行
locust -f locustfile.py --headless -u 100 -r 10 -t 1m
```

## 四、拦截器与预处理钩子概念

请求拦截器（Interceptor）与预处理钩子（Pre-processing Hooks）是 Locust 中实现**非侵入式横切关注点**（Cross-Cutting Concerns）的核心机制。它们让你能在不修改 `@task` 业务代码的前提下，统一处理认证注入、请求日志、失败重试、自定义统计等通用逻辑。

### 1. 概念对比：拦截器 vs. 钩子

| 维度 | **拦截器（Interceptor）** | **预处理钩子（Pre-processing Hook）** |
| :--- | :--- | :--- |
| **触发时机** | **请求执行前/后**，包裹具体请求 | **请求执行前**，仅做前置处理 |
| **控制能力** | 可**修改请求参数**、**中断请求**、**重试** | 只能**读取或修改请求参数**，不能中断 |
| **作用范围** | 通常绑定到**特定客户端**（如 gRPC Stub） | **全局**（通过 `events` 事件监听） |
| **典型场景** | gRPC 元数据注入、HTTP 请求签名、统一超时设置 | 全局日志记录、请求头标准化、统计上报 |
| **实现方式** | 继承客户端框架的拦截器接口（如 `grpc.ClientInterceptor`） | 使用 Locust 的 `@events.request.add_listener` |

## 五、原生请求钩子与 HTTP 包装

### 1. 原生支持：`@events.request` 请求监听器（预处理钩子）

这是 Locust **最常用**的全局钩子，在每次请求完成后触发，可用于记录、修改或过滤统计数据。

```python
from locust import events

# ===== 全局请求前置处理（修改参数） =====
@events.request.add_listener
def on_request(request_type, name, response_time, response_length, response, exception, context, **kwargs):
    """每次请求完成后执行（不支持中断请求）"""
    if exception:
        print(f"[ERROR] {name} 失败: {exception}")
    
    # 可以修改统计上下文（如动态调整 name）
    # 注意：无法修改已发出的请求本身

# ===== 更精细的预处理：使用 Session 级别的钩子 =====
class MyUser(HttpUser):
    def on_start(self):
        # 在用户级别设置请求拦截（通过 mock client 方法）
        original_get = self.client.get
        
        def wrapped_get(url, **kwargs):
            # 请求前置处理：注入追踪 ID
            if 'headers' not in kwargs:
                kwargs['headers'] = {}
            kwargs['headers']['X-Trace-Id'] = f"trace_{self.user_id}"
            # 调用原始方法
            return original_get(url, **kwargs)
        
        self.client.get = wrapped_get
```

**局限性**：`@events.request` 是**事后**触发，无法在请求前修改参数或中断请求。

### 2. 高级拦截器：自定义客户端包装（HTTP）

如果你需要**请求级预处理**（如统一签名、自动重试），推荐包装 `self.client` 的方法。

```python
class SmartUser(HttpUser):
    def on_start(self):
        # 包装 client.get 方法
        original_get = self.client.get
        
        def get_with_retry(url, **kwargs):
            max_retries = kwargs.pop('retries', 3)
            for attempt in range(max_retries):
                resp = original_get(url, **kwargs)
                if resp.status_code < 500:
                    return resp
                # 服务端错误，等待后重试
                gevent.sleep(2 ** attempt)
            return resp  # 返回最后一次失败结果
        
        self.client.get = get_with_retry
    
    @task
    def unstable_api(self):
        # 自动带有重试能力
        self.client.get("/unstable", retries=3)
```

## 六、gRPC 拦截器

gRPC 原生支持 `ClientInterceptor`，是压测中最常见的拦截器应用场景。**核心价值**：自动上报 RPC 耗时到 Locust 统计，业务代码零侵入。

```python
import time
import grpc
from locust import events

# ===== 实现 gRPC 统计拦截器 =====
class LocustStatsInterceptor(grpc.UnaryUnaryClientInterceptor):
    def __init__(self, environment):
        self.environment = environment

    def intercept_unary_unary(self, continuation, client_call_details, request):
        start = time.perf_counter()
        exception = None
        try:
            response = continuation(client_call_details, request)
            return response
        except Exception as e:
            exception = e
            raise
        finally:
            response_time = (time.perf_counter() - start) * 1000
            # 上报到 Locust 统计系统
            events.request.fire(
                request_type="GRPC",
                name=client_call_details.method,  # 方法名
                response_time=response_time,
                response_length=0,
                exception=exception,
                context={}
            )

# ===== 在 User 中注册拦截器 =====
class GrpcUser(User):
    abstract = True
    
    def __init__(self, environment):
        super().__init__(environment)
        # 启用 gevent 兼容
        import grpc.experimental.gevent as grpc_gevent
        grpc_gevent.init_gevent()
        
        # 创建带拦截器的 Channel
        interceptor = LocustStatsInterceptor(environment)
        self.channel = grpc.intercept_channel(
            grpc.insecure_channel(self.host),
            interceptor
        )
        # 初始化 Stub
        self.stub = MyServiceStub(self.channel)
    
    def on_stop(self):
        self.channel.close()

# ===== 业务代码完全不受影响 =====
class MyGrpcUser(GrpcUser):
    @task
    def get_data(self):
        # 拦截器自动统计此次调用的耗时
        self.stub.GetData(GetDataRequest(id=1))
```

## 七、组合模式与选型

### 1. 实战：组合模式（预处理 + 后处理）

有时需要**前置注入 Token**，**后置校验业务码**。可以通过组合 `on_start` + 拦截器实现。

```python
class AdvancedUser(HttpUser):
    def on_start(self):
        # 前置：获取 Token 并注入到 Headers
        resp = self.client.post("/auth", json={"user": "test"})
        self.token = resp.json()["access_token"]
        self.client.headers.update({"Authorization": f"Bearer {self.token}"})
        
        # 拦截器：包装 post 方法进行业务码校验
        original_post = self.client.post
        
        def post_with_biz_check(url, **kwargs):
            with original_post(url, catch_response=True, **kwargs) as resp:
                if resp.status_code == 200:
                    biz_code = resp.json().get("code")
                    if biz_code != 0:
                        resp.failure(f"业务码错误: {biz_code}")
                return resp
        
        self.client.post = post_with_biz_check
    
    @task
    def order(self):
        # 自动带有 Token + 业务码校验
        self.client.post("/order", json={"product": "book"})
```

### 2. 快速选型决策表

| 需求场景 | 推荐方案 |
| :--- | :--- |
| **全局日志/统计**（不改请求） | `@events.request` 监听器 |
| **HTTP 统一加 Header** | `on_start` 中设置 `self.client.headers` |
| **HTTP 统一签名/重试** | 包装 `self.client.get/post` 方法 |
| **gRPC 统一统计/元数据注入** | 实现 `grpc.ClientInterceptor` |
| **WebSocket 消息过滤** | 在 `WebSocketClient` 的 `send` 方法中包装 |
| **按用户类型动态修改超时** | `on_start` 中设置 `self.client.timeout` |

## ⚠️ 易错点与限制

| 陷阱 | 现象 | 解决方案 |
| :--- | :--- | :--- |
| **拦截器内再次触发事件** | 造成 `events.request` 死循环 | 在拦截器中设置标志位（如 `_in_interceptor = True`）避免递归。 |
| **gRPC 拦截器未启用 gevent 兼容** | 请求阻塞整个进程 | 务必在创建 Channel **之前**执行 `grpc.experimental.gevent.init_gevent()`。 |
| **包装方法导致类型提示丢失** | IDE 无法自动补全 | 使用 `functools.wraps(original_get)` 保留元数据。 |
| **拦截器内长时间阻塞** | 拖慢所有协程 | 拦截器中**禁止**执行 I/O 或 `time.sleep`，仅做轻量计算。 |
| **修改 `client.headers` 后未合并** | 请求级 Headers 覆盖全局 | 理解优先级：请求级 > 会话级。若需合并，手动 `headers.update(self.client.headers)`。 |

### WebSocket 专属限制

- **`@events.request` 是事后触发**：无法在请求前修改参数或中断请求，只能用于记录、修改统计上下文或过滤统计。
- **推送消息的 `response_time` 通常为 0**：WebSocket 是全双工通信，服务器主动推送的消息（`on_message`）不是由客户端请求触发的。若要测量“发送到接收”的往返时间，需要更复杂的请求-响应关联机制（如消息 ID 关联）。
- **连接事件的时间开销不精确**：示例中 `connect`、`receive`、`error`、`close` 事件的 `response_time` 为 0；连接耗时在上层记录更准确。
- **每个用户维持一个长连接**：会消耗服务器和客户端的文件描述符等资源。大规模压测时需注意操作系统的 `ulimit -n` 限制。
- **WebSocket 库必须具备 gevent 兼容性**：确保使用的库（如 `websocket-client`）可以被 `gevent` 猴子补丁（monkey-patch），避免阻塞整个 Locust 进程；`websocket-client` 库是兼容的。

## ✅ 最佳实践

### WebSocket

- **长连接管理**：WebSocket 是长连接，应在 `WebsocketUser.__init__()` 或 `on_start()` 中建立，在 `on_stop()` 中关闭。示例在 `__init__` 中建立连接，确保每个虚拟用户启动时就完成握手。
- **区分事件驱动与请求-响应**：对服务器主动推送的消息使用 `response_time=0`；对请求-响应模式，使用消息 ID 等机制关联并测量真实往返时间。
- **控制资源占用**：评估文件描述符上限（`ulimit -n`），按目标并发规划客户端与服务器资源。
- **善用现有轮子**：复杂场景（如 Socket.IO）可先评估社区插件，例如 `locust-plugins` 中的 `WebsocketUser`，再决定是否自行实现。

### 钩子与拦截器

- **预处理钩子（`@events.request`）**：适合**全局统计**和**轻量日志**，但无法修改请求。
- **拦截器**：通过**包装客户端方法**或**框架原生接口**，实现**请求级细粒度控制**，是生产级压测脚本的标准实践。
- **黄金法则**：拦截器**必须保持轻量**（微秒级执行），任何可能阻塞的操作（如网络请求）必须移至 `on_start` 或 `@task` 内部。
- **自定义协议扩展**：实现 MQTT、数据库等协议的拦截器时，核心思路是**在客户端的 `send`/`execute` 方法外层包裹统计逻辑**，与包装 HTTP `get` 方法的原理一致。

## 🔗 关联笔记
- [[_MOC-locust]]
- [[HTTP请求与连接管理]]
- [[请求回调与自定义统计扩展]]
- [[用户模型与任务编排]]
