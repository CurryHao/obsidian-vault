---
tags: [MOC, python, outline]
category: 02-Backend/Python
created: 2026-11-06
updated: 2026-11-06
---

# 🗺️ Python 学习大纲

> 规划补充 **12 篇正文笔记**，覆盖语言核心、并发运行时、工程化与 Web 后端。正文尚未生成，完成情况见 [[待办/Python-补齐计划|Python 补齐计划]]；完整索引见 [[_MOC-python|Python 知识地图]]。

## 🐍 语言核心

| 计划笔记 | 核心要点 | 建议批次 |
|----------|----------|----------|
| Python 数据模型与对象语义 | 可变/不可变、引用与对象身份、`is` vs `==`、深浅拷贝、常见对象协议 | 第一批 |
| 类型注解与静态检查 | typing 基础、泛型、Protocol、TypedDict、mypy/pyright 落地 | 第一批 |
| 函数、闭包与装饰器 | 作用域与 LEGB、闭包、高阶函数、functools、装饰器与类装饰器 | 第一批 |
| 迭代器、生成器与 itertools | iter/next 协议、yield、生成器表达式、惰性求值、常用迭代工具 | 第一批 |

## ⚙️ 并发与运行时

| 计划笔记 | 核心要点 | 建议批次 |
|----------|----------|----------|
| Python 并发模型与 GIL | GIL 原理与影响、线程/进程/协程选型、concurrent.futures、I/O 与 CPU 密集场景 | 第二批 |
| asyncio 异步编程实战 | 事件循环、协程、Task/Future、超时与取消、同步原语、常见反模式 | 第二批 |
| 内存管理与垃圾回收 | 引用计数、循环垃圾回收、内存池、弱引用、内存泄漏排查 | 第二批 |

## 🛠️ 工程化

| 计划笔记 | 核心要点 | 建议批次 |
|----------|----------|----------|
| 虚拟环境与包依赖管理 | venv、pip/poetry/uv、pyproject.toml、版本锁定、私有源与离线安装 | 第三批 |
| 项目结构、配置与日志 | src layout、模块与包、配置分层、logging、异常体系、代码规范 | 第三批 |
| Python 测试与质量保障 | pytest 衔接、覆盖率、mock、类型检查、CI 质量门禁 | 第三批 |

## 🌐 Web 后端

| 计划笔记 | 核心要点 | 建议批次 |
|----------|----------|----------|
| Web 框架选型与 FastAPI 核心 | Django/Flask/FastAPI 对比、路由、依赖注入、Pydantic 校验、异步接口 | 第四批 |
| Python 性能剖析与优化 | cProfile/py-spy、数据结构与算法、缓存、多进程、常见性能瓶颈 | 第四批 |

## 📌 学习路径建议

```text
语言核心
  → 数据模型与对象语义 → 类型注解与静态检查
  → 函数/闭包/装饰器 → 迭代器/生成器/itertools
并发与运行时
  → 并发模型与 GIL → asyncio 异步编程 → 内存管理与垃圾回收
工程化
  → 虚拟环境与依赖管理 → 项目结构/配置/日志 → 测试与质量保障
Web 后端
  → 框架选型与 FastAPI 核心 → 性能剖析与优化
```

## 🔗 相关索引

- [[_MOC-python|🗺️ Python 知识地图]]
- [[待办/Python-补齐计划|📝 Python 补齐计划]]
- [[_MOC-pytest|🧪 Pytest 知识地图]]
- [[_MOC-locust|⚡ Locust 知识地图]]
- [[_MOC-testing|🧪 测试基础知识地图]]
