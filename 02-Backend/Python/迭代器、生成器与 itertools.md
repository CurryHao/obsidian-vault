---
tags: [python, iterator, generator, itertools, lazy-evaluation]
category: 02-Backend/Python
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: 迭代器、生成器与 itertools.md
---

# 迭代器、生成器与 itertools

## 📌 一句话总结

> 迭代器、生成器与 itertools 是 Python 实现惰性序列处理的核心机制，通过统一的迭代器协议实现按需生成数据，大幅降低大规模序列操作的内存占用，同时借助标准库工具可以高效完成复杂的流式数据组合与变换。

## 🎯 核心概念

### 1. 可迭代对象与迭代器协议

Python 中支持 `for` 循环遍历的对象都属于可迭代对象，迭代器协议定义了二者的约束关系：

| 类型 | 核心方法 | 特性说明 |
| --- | --- | --- |
| 可迭代对象 | 实现 `__iter__()` 方法 | 可被重复遍历，本身不保存迭代状态 |
| 迭代器 | 实现 `__next__()` 方法 | 内部维护遍历位置指针，遍历完成后抛出终止信号 |

```python
# 自定义可迭代对象
class CustomRange:
    def __init__(self, end):
        self.end = end
    def __iter__(self):
        return CustomRangeIterator(self.end)

class CustomRangeIterator:
    def __init__(self, end):
        self.current = 0
        self.end = end
    def __iter__(self):
        return self
    def __next__(self):
        if self.current >= self.end:
            raise StopIteration
        val = self.current
        self.current += 1
        return val
```

### 2. iter/next 内置函数与 StopIteration

`iter()` 可以将可迭代对象转换为迭代器，`next()` 用于手动获取迭代器的下一个元素，当迭代器遍历结束时会主动抛出 `StopIteration` 异常，这也是 `for` 循环内部自动捕获的终止信号。

```python
nums = [1, 2, 3]
it = iter(nums)  # 列表转迭代器
print(next(it))  # 输出 1
print(next(it))  # 输出 2
print(next(it))  # 输出 3
try:
    next(it)
except StopIteration:
    print("迭代已完成")
```

### 3. yield 生成器与 send/throw/close

生成器是一种特殊的迭代器，通过包含 `yield` 关键字的函数创建，不需要手动实现迭代器协议，同时支持三个专属交互方法：

- `send(value)`：向生成器的 yield 表达式发送值，作为当前暂停位置的返回结果
- `throw(exception)`：在生成器暂停处抛出指定异常
- `close()`：提前终止生成器，后续迭代直接抛出 `StopIteration`

```python
def echo_generator():
    msg = yield "start"
    yield f"received: {msg}"
    yield "end"

g = echo_generator()
print(next(g))       # 输出 start
print(g.send("hello"))  # 输出 received: hello
g.close()
```

### 4. 生成器表达式与惰性求值

生成器表达式是生成器的简洁写法，语法类似列表推导式，只是将方括号替换为圆括号，它不会一次性生成所有数据，而是在每次迭代时按需计算，也就是惰性求值，内存占用不会随数据量增大而上升。

```python
# 列表推导式：直接生成全量列表，占用完整内存
list_comp = [x * 2 for x in range(1000000)]
# 生成器表达式：仅生成迭代器对象，内存占用<100B
gen_exp = (x * 2 for x in range(1000000))
```

### 5. itertools 常用核心工具

itertools 标准库提供了一系列面向迭代器的高效组合工具，常用工具的典型用法如下：

```python
import itertools

# chain：拼接多个可迭代对象，无需全量加载
list(itertools.chain([1,2], "abc"))  # [1,2,'a','b','c']

# islice：对迭代器做切片，支持跳过元素、限制长度
list(itertools.islice(range(10), 2, 7, 2))  # [2,4,6]

# groupby：按连续相同值分组，需提前对序列排序
data = [("a",1),("a",2),("b",3)]
for k, g in itertools.groupby(data, key=lambda x:x[0]):
    print(k, list(g))

# product：生成笛卡尔积，等价于多层嵌套循环
list(itertools.product("AB", [1,2]))  # [('A',1),('A',2),('B',1),('B',2)]

# tee：将单个迭代器克隆为多个独立迭代器
it1, it2 = itertools.tee(iter([1,2,3]), 2)
```

## ⚠️ 易错点与限制

1. 生成器和迭代器只能单次遍历，遍历完成后内部指针已走到末尾，后续再次迭代不会返回任何元素，不会自动重置。
2. `groupby` 只能对**连续相同的元素**分组，若未提前按分组键排序，会出现同键被拆分为多个不同分组的情况。
3. 对生成器使用 `len()`、切片索引这类序列操作会直接报错，它不属于序列类型，不支持随机访问。
4. `send(None)` 是生成器的首次合法调用，首次传入非 None 值会直接抛出 TypeError。
5. `tee` 克隆出的多个迭代器共享原迭代器，若原迭代器在克隆后被修改或遍历，会导致克隆出的迭代器数据不一致。

## ✅ 最佳实践

1. 处理大文件、流式日志等超大规模数据时，优先用生成器替代列表推导，避免内存溢出，例如逐行读取大文件时直接用生成器做行处理，无需将全量文件加载到内存。
2. 多个 itertools 工具可以链式组合，将复杂的多步数据变换封装成纯流式处理，全程不生成中间列表，性能和内存表现远优于分步列表操作。
3. 当需要重复遍历同一个生成器时，不要尝试手动重置指针，优先通过 `itertools.tee` 提前克隆多份迭代器，或者重新调用生成器函数生成新实例。
4. 自定义流式数据处理逻辑时，优先用 `yield` 生成器实现，无需手动维护迭代状态，代码可读性和可维护性远高于手动实现迭代器协议。
5. 对不确定长度的外部数据流（如接口分页返回、实时传感器数据），用 `itertools.islice` 限制最大处理条数，避免程序陷入无限迭代。

## 🔗 关联笔记

- [[函数、闭包与装饰器]]
- [[Python 并发模型与 GIL]]
- [[_MOC-python|🗺️ Python 知识地图]]
- [[_Python大纲|Python 学习大纲]]
