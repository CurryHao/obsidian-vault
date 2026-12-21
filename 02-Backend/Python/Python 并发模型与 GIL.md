---
tags: [python, gil, concurrency, threading, multiprocessing]
category: 02-Backend/Python
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: Python 并发模型与 GIL.md
---

# Python 并发模型与 GIL

## 📌 一句话总结

> Python 中 GIL 限制了单解释器进程内多线程的 CPU 并行能力，因此 CPU 密集任务适合用多进程绕开 GIL，IO 密集任务适合用多线程或 asyncio 协程，最终通过任务类型、共享状态和启动开销综合选型，实现并发效率最优。

## 🎯 核心概念

### 1. GIL 的原理与影响

GIL 即全局解释器锁，是 CPython 解释器层面的互斥锁，核心规则为同一时刻一个进程内只能有一个线程执行 Python 字节码。它不会禁止多线程交替调度，只会让单进程下的多线程无法实现真正的 CPU 核心并行，仅能在 IO 等待时让出执行权。

| 场景 | 单线程表现 | 多线程（同进程）表现 |
| --- | --- | --- |
| CPU 密集计算 | 占满1个核心跑满速度 | 仍占满1个核心，多线程切换后速度反而略降 |
| 网络IO密集 | 大部分时间在等待响应，CPU利用率低 | 多个线程可在IO等待时切换，整体吞吐量明显提升 |

### 2. 任务类型与并发模型适配

Python 并发的选型基础是区分 CPU 密集与 IO 密集任务，不同任务的并发收益差异极大。

```python
# CPU 密集示例：质数累加计算
def cpu_bound_task(n):
    total = 0
    for i in range(n):
        if all(i % j != 0 for j in range(2, int(i**0.5)+1)):
            total += 1
    return total

# IO 密集示例：批量HTTP请求
import requests
def io_bound_task(url):
    resp = requests.get(url, timeout=10)
    return resp.status_code
```

### 3. threading 与 multiprocessing 家族

threading 是原生线程模块，ThreadPoolExecutor 是基于它封装的池化实现；multiprocessing 是原生进程模块，ProcessPoolExecutor 对应池化实现，二者分别用于线程级和进程级并发。

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

# 线程池处理IO密集任务
with ThreadPoolExecutor(max_workers=8) as pool:
    results = list(pool.map(io_bound_task, ["https://example.com"] * 20))

# 进程池处理CPU密集任务
with ProcessPoolExecutor(max_workers=4) as pool:
    results = list(pool.map(cpu_bound_task, [10_000_000] * 4))
```

### 4. asyncio 的适用边界

asyncio 是单线程内的协作式协程模型，所有任务在同一个事件循环中主动让出执行权，完全无线程切换开销，仅适合全链路都支持异步的 IO 密集场景。

```python
import asyncio
import aiohttp

async def async_io_task(session):
    async with session.get("https://example.com") as resp:
        return resp.status

async def main():
    async with aiohttp.ClientSession() as session:
        tasks = [async_io_task(session) for _ in range(20)]
        await asyncio.gather(*tasks)

asyncio.run(main())
```

### 5. 线程/进程/协程选型决策表

| 模型 | 绕开GIL | 切换开销 | 适合任务类型 | 最大并发数参考 | 共享状态难度 |
| --- | --- | --- | --- | --- | --- |
| 多线程 | 否 | 低 | IO密集、同步阻塞IO | 几十~几百 | 需加锁，难度中等 |
| 多进程 | 是 | 高 | CPU密集 | 等于CPU核心数 | 需用IPC，难度高 |
| asyncio协程 | 否 | 极低 | 全异步IO密集 | 几千~几万 | 无竞争，难度极低 |

## ⚠️ 易错点与限制

1. 多线程无法加速CPU密集任务：很多新手误以为开更多线程能让计算变快，实际在GIL限制下，多线程的CPU密集任务只会频繁发生线程切换，最终耗时比单线程还长。
2. 协程内不能调用同步阻塞函数：如果在asyncio协程里直接用`requests`这种同步IO库，会直接阻塞整个事件循环，所有其他协程都会被卡住，完全失去并发效果。
3. 多进程的全局变量不会共享：每个进程拥有独立的Python解释器地址空间，主进程定义的全局变量在子进程中是独立副本，子进程修改后不会同步回主进程。
4. GIL不会被多进程自动消除：多进程只是每个进程各自持有一个独立的GIL，每个进程依然只能单线程执行Python字节码，并不是单个进程内就没有GIL了。
5. 线程池max_workers设置过大：IO密集场景下线程数超过几百后，操作系统的线程调度开销会急剧上升，反而会让整体吞吐量下降。

## ✅ 最佳实践

1. CPU密集任务直接固定用ProcessPoolExecutor，最大worker数设置为当前机器的CPU核心数，避免创建超过核心数的进程带来额外切换开销。
2. IO密集任务优先判断依赖库是否有异步版本：如果所有IO操作都有asyncio兼容的异步库，优先用asyncio实现；如果只能用同步阻塞库，直接用ThreadPoolExecutor封装即可，不要强行改协程。
3. 线程间共享可变状态时，必须用`threading.Lock`做互斥保护，禁止在无锁情况下多线程同时修改同一个全局可变对象，避免出现数据竞争导致的结果异常。
4. 进程间优先用multiprocessing.Queue做通信，不要用共享内存传递复杂对象，序列化和同步的维护成本远高于消息队列，稳定性也更差。
5. 混合场景采用“进程池+线程池”双层架构：外层用和CPU核心数相等的进程池绕开GIL处理计算逻辑，每个进程内部再开线程池处理内部的IO请求，兼顾CPU并行和IO并发的效率。

## 🔗 关联笔记

- [[asyncio 异步编程实战]]
- [[内存管理与垃圾回收]]
- [[_MOC-python|🗺️ Python 知识地图]]
- [[_Python大纲|Python 学习大纲]]
