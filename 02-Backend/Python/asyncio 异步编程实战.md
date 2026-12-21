---
tags: [python, asyncio, coroutine, concurrency, async]
category: 02-Backend/Python
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: asyncio 异步编程实战.md
---

# asyncio 异步编程实战

## 📌 一句话总结

> asyncio 是 Python 原生的事件驱动异步编程框架，通过协程、任务调度与异步同步原语实现 I/O 密集型场景下的高并发处理，同时提供线程桥接能力兼容存量阻塞代码，是构建高性能异步服务的核心工具。

## 🎯 核心概念

### 1. 事件循环

事件循环是 asyncio 的核心调度器，负责管理所有协程的注册、事件监听与执行切换，是整个异步程序的运行中枢。它会在单线程内循环检查就绪的 IO 事件，自动切换可执行的协程，避免多线程的上下文切换开销。

```python
import asyncio

async def demo_task():
    print("任务开始执行")
    await asyncio.sleep(1)
    print("任务执行完成")

# 获取当前线程的事件循环
loop = asyncio.new_event_loop()
asyncio.set_event_loop(loop)
loop.run_until_complete(demo_task())
loop.close()
```

### 2. async/await 与协程

使用 `async def` 定义的函数会自动被标记为协程函数，调用该函数不会立即执行内部逻辑，而是返回一个暂停状态的协程对象。`await` 关键字用于标记协程的主动让出点，只有在遇到可等待对象时，事件循环才会切换执行其他就绪任务。

| 概念 | 核心作用 | 注意事项 |
| --- | --- | --- |
| 协程函数 | 定义异步逻辑的载体 | 直接调用不会执行代码，仅返回协程对象 |
| 可等待对象 | 能被 await 修饰的对象 | 包含协程、Task、Future 三类 |
| await 关键字 | 主动让出执行权 | 只能在 async 修饰的函数内部使用 |

### 3. Task、Future 与 asyncio.gather

Future 是异步操作的底层占位符，代表一个尚未完成的异步执行结果；Task 是 Future 的子类，用于将协程包装为可被事件循环独立调度的执行单元。`asyncio.gather` 可以批量接收多个协程/Task，统一等待所有任务执行完成并按输入顺序返回结果。

```python
async def fetch_data(url: str):
    await asyncio.sleep(0.5)
    return f"获取 {url} 的数据完成"

async def batch_run():
    # 并行启动3个任务，总耗时约0.5秒而非1.5秒
    results = await asyncio.gather(
        fetch_data("https://api1.example.com"),
        fetch_data("https://api2.example.com"),
        fetch_data("https://api3.example.com")
    )
    for res in results:
        print(res)
```

### 4. 超时控制与任务取消

`asyncio.wait_for` 可以为单个异步任务设置最大执行时长，超时后会自动抛出 `TimeoutError` 并终止任务；也可以通过 Task 对象的 `cancel()` 方法主动终止正在运行的任务，被取消的任务会抛出 `CancelledError` 异常。

```python
async def long_running_task():
    await asyncio.sleep(10)
    return "长时间任务完成"

async def control_demo():
    try:
        # 设置3秒超时
        result = await asyncio.wait_for(long_running_task(), timeout=3)
    except asyncio.TimeoutError:
        print("任务执行超时，已自动终止")
```

### 5. 异步同步原语与阻塞兼容

asyncio 提供了原生的异步队列、锁和信号量，避免多线程同步原语在异步场景下的死锁问题；针对无法直接改造的阻塞同步库，`asyncio.to_thread` 可以将其放到独立线程中运行，不阻塞事件循环的调度。

```python
import asyncio
import requests  # 经典阻塞同步库

def blocking_http_get(url: str):
    return requests.get(url, timeout=10).status_code

async def async_compatible_get():
    # 把阻塞请求放到线程中执行，不卡住事件循环
    status = await asyncio.to_thread(blocking_http_get, "https://www.example.com")
    print(f"响应状态码: {status}")
```

## ⚠️ 易错点与限制

1. 协程中不能直接调用 time.sleep 等阻塞函数，否则会直接卡住整个事件循环，所有其他异步任务都会被暂停执行，直到阻塞操作完成。
2. 不要在普通同步函数中直接 await 协程，也不能跨不同事件循环的线程直接调用异步对象，会触发线程安全异常。
3. asyncio.gather 默认只要有一个任务抛出异常，所有未执行完成的任务都会被取消，不会继续保留运行状态。
4. 异步锁 asyncio.Lock 不支持重入，同一个协程重复执行 acquire 操作会直接造成死锁，程序永久卡住。
5. 没有被 await 或者加入事件循环调度的协程不会被执行，只会抛出协程未被等待的警告，不会自动运行内部逻辑。

## ✅ 最佳实践

1. 所有 I/O 密集型操作优先使用对应的异步库，比如用 aiohttp 替代 requests，用 aiomysql 替代同步的 MySQL 驱动，最大化异步调度的收益。
2. 使用 `asyncio.Semaphore` 限制并发任务的数量，避免无限制启动大量异步请求打满下游服务的连接池，造成资源耗尽。
3. 对所有批量异步任务统一添加异常处理，使用 `asyncio.gather(..., return_exceptions=True)` 可以让异常作为结果返回，不会中断整个批量任务的执行。
4. 程序退出前通过 `asyncio.all_tasks()` 遍历所有未完成的任务，统一执行 await 回收，避免出现任务被强制终止导致的资源泄漏。
5. 不要在异步回调和协程内部执行超过100ms的纯 CPU 密集计算，这类任务建议直接放到进程池中执行，避免占用事件循环调度时间。

## 🔗 关联笔记

- [[Python 并发模型与 GIL]]
- [[迭代器、生成器与 itertools]]
- [[_MOC-python|🗺️ Python 知识地图]]
- [[_Python大纲|Python 学习大纲]]
