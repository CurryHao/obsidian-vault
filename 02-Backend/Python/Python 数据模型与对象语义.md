---
tags: [python, object-model, mutability, copy, magic-methods]
category: 02-Backend/Python
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: Python 数据模型与对象语义.md
---

# Python 数据模型与对象语义

## 📌 一句话总结

> Python 数据模型定义了所有对象的统一语义规则，从“一切皆对象”的底层身份机制，到可变不可变、赋值引用、拷贝逻辑、魔术方法等上层行为约定，是理解Python运行时行为、避开隐式陷阱的核心基础。

## 🎯 核心概念

### 1. 一切皆对象与 type/id 机制

Python 中所有实体都是一等对象，包括数字、字符串、函数、类甚至类型本身。`id()` 返回对象在内存中的唯一身份标识，CPython 中对应对象的内存起始地址；`type()` 返回对象所属的类型对象，类型本身的类型是 `type`，构成类型系统的闭环。

```python
a = 42
def foo(): pass

print(id(a), type(a))       # 输出类似 140708952124944 <class 'int'>
print(id(foo), type(foo))   # 输出类似 140708957234128 <class 'function'>
print(type(type(a)))       # <class 'type'>
```

### 2. 可变与不可变对象语义

不可变对象创建后内部状态无法修改，可变对象则允许原地修改内容，两类对象的操作行为存在本质差异：

| 类型分类 | 代表类型 | 原地修改特性 | 内存行为特征 |
| --- | --- | --- | --- |
| 不可变对象 | int、float、str、tuple、bytes | 不允许修改内部元素 | 修改操作会生成新对象，原对象不变 |
| 可变对象 | list、dict、set、自定义类实例 | 支持直接修改内部元素/属性 | 所有引用该对象的变量同步感知变化 |

```python
# 不可变对象“修改”实际生成新对象
s = "hello"
s_new = s.replace("h", "H")
print(id(s), id(s_new))  # 两个id完全不同，是两个独立对象

# 可变对象原地修改所有引用同步变化
lst = [1, 2, 3]
lst2 = lst
lst.append(4)
print(lst2)  # [1, 2, 3, 4]，lst2也被同步修改
```

### 3. 赋值、引用与绑定 + is 与 == 的区别

Python 赋值操作不会复制对象，只是将变量名绑定到目标对象的引用上。`is` 比较两个对象的身份（即 `id()` 返回值是否相等），`==` 比较两个对象的内容相等性，其行为由对象的 `__eq__` 魔术方法控制。

```python
a = [1, 2, 3]
b = a
c = [1, 2, 3]

print(a is b)  # True，指向同一个对象
print(a == c)  # True，内容相等
print(a is c)  # False，是两个不同的内存对象
```

### 4. 浅拷贝与深拷贝（copy 模块）

浅拷贝仅复制容器本身，不会递归复制容器内部的子对象，新容器和原容器共享内部子对象；深拷贝会递归遍历所有子对象并生成完全独立的副本，完全切断与原对象的身份关联。

```python
import copy

original = [1, [2, 3], 4]
shallow = copy.copy(original)
deep = copy.deepcopy(original)

shallow[1].append(99)
print(original)  # [1, [2, 3, 99], 4]，原对象内部列表被修改
deep[1].append(100)
print(original)  # [1, [2, 3, 99], 4]，原对象不受深拷贝修改影响
```

### 5. 核心魔术方法语义

Python 通过魔术方法重载对象的核心行为，几个高频核心方法的作用与约定如下：

```python
class Demo:
    def __init__(self, value):
        self.value = value

    # 定义 == 的比较逻辑，未重写时默认比较对象身份
    def __eq__(self, other):
        return isinstance(other, Demo) and self.value == other.value

    # 定义对象哈希值，__eq__被重写后必须同步重写__hash__，否则对象无法放入集合/作为字典键
    def __hash__(self):
        return hash(self.value)

    # 定义对象的官方字符串表示，要求可被 eval() 还原为等价对象
    def __repr__(self):
        return f"Demo({self.value!r})"

    # 定义对象的迭代行为，返回一个迭代器
    def __iter__(self):
        yield from self.value

d1 = Demo([1,2,3])
print(d1)       # Demo([1, 2, 3])
print(list(d1)) # [1, 2, 3]
```

## ⚠️ 易错点与限制

1. 小整数驻留仅覆盖 [-5, 256] 区间，超出该范围的整数即使数值相等，也可能是不同的独立对象，使用 `is` 判断数值相等会得到非预期结果。
2. 字符串驻留并非全局生效，仅对编译期确定的合法标识符字符串触发驻留，动态拼接生成的相同内容字符串可能拥有不同身份。
3. 函数的可变默认值仅在函数定义阶段初始化一次，每次函数调用都会复用同一个默认对象，多次调用会共享该可变对象的状态。
4. 重写 `__eq__` 后如果未将类标记为不可哈希（设置 `__hash__ = None`），会导致实例无法放入 set 或作为 dict 的 key，运行时直接抛出 TypeError。
5. 深拷贝无法处理线程锁、文件句柄等不可被序列化的对象，强行拷贝会直接抛出运行时异常。

## ✅ 最佳实践

1. 所有场景下判断数值、内容相等统一使用 `==`，仅当需要严格校验两个变量是否指向同一个内存对象时，才使用 `is` 进行判断。
2. 函数定义中永远不要使用 list、dict 等可变对象作为默认值，改用 None 作为占位符，在函数内部动态初始化可变对象。
3. 自定义类如果需要作为字典键或存入集合，必须同时保证重写的 `__eq__` 和 `__hash__` 逻辑自洽：相等的实例必须拥有完全相同的哈希值。
4. 面向用户调试输出优先实现 `__repr__` 而非仅实现 `__str__`，保证在交互式环境和日志中能清晰还原对象的核心状态。
5. 拷贝嵌套层级浅的容器时可手动使用列表推导、字典推导完成浅拷贝，仅当容器包含多层可变子对象时，再显式引入 copy 模块的深拷贝能力。

## 🔗 关联笔记

- [[类型注解与静态检查]]
- [[函数、闭包与装饰器]]
- [[_MOC-python|🗺️ Python 知识地图]]
- [[_Python大纲|Python 学习大纲]]
