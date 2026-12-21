---
tags: [MOC, python]
created: 2026-11-06
updated: 2026-11-05
---

# 🗺️ Python 知识地图

> 已生成语言核心 4 篇、并发与运行时 3 篇；工程化与 Web 后端 5 篇规划中 | 🟡 建设中
>
> 新建笔记使用 [[_模板-Python笔记|Python 笔记模板]]；待补主题见 [[待办/Python-补齐计划|Python 补齐计划]]。

## 📋 大纲
- [[_Python大纲|Python 学习大纲]]

## 🐍 语言核心

| 笔记 | 一句话概括 |
|------|-----------|
| [[Python 数据模型与对象语义]] | 一切皆对象、可变性、is vs == 与深浅拷贝 |
| [[类型注解与静态检查]] | typing、泛型、Protocol、TypedDict 与 mypy/pyright |
| [[函数、闭包与装饰器]] | LEGB、闭包延迟绑定、functools 与装饰器顺序 |
| [[迭代器、生成器与 itertools]] | 迭代器协议、yield、惰性求值与 itertools 工具 |

## ⚙️ 并发与运行时

| 笔记 | 一句话概括 |
|------|-----------|
| [[Python 并发模型与 GIL]] | GIL、线程/进程/协程选型与并发模型决策 |
| [[asyncio 异步编程实战]] | 事件循环、Task/Future、超时取消与同步原语 |
| [[内存管理与垃圾回收]] | 引用计数、分代 GC、pymalloc、weakref 与泄漏排查 |

## 🛠️ 工程化（规划中）

| 计划笔记 | 覆盖内容 | 状态 |
|----------|----------|------|
| 虚拟环境与包依赖管理 | venv、pip/poetry/uv、pyproject.toml、版本锁定 | ⏳ 待生成 |
| 项目结构、配置与日志 | src layout、模块包、配置管理、logging、异常体系 | ⏳ 待生成 |
| Python 测试与质量保障 | pytest 衔接、覆盖率、mock、CI 门禁、类型检查 | ⏳ 待生成 |

## 🌐 Web 后端（规划中）

| 计划笔记 | 覆盖内容 | 状态 |
|----------|----------|------|
| Web 框架选型与 FastAPI 核心 | Django/Flask/FastAPI 对比、路由、依赖注入、Pydantic | ⏳ 待生成 |
| Python 性能剖析与优化 | cProfile/py-spy、数据结构、缓存、多进程、常见瓶颈 | ⏳ 待生成 |

## 🔌 专题地图

| 专题 | 入口 | 篇数 |
|------|------|------|
| ⚡ Locust 性能压测 | [[_MOC-locust|Locust 知识地图]] | 20 |
| 🧪 Pytest 自动化测试 | [[_MOC-pytest|Pytest 知识地图]] | 10 |

## 🔗 关联知识地图

- [[_MOC-testing|🧪 测试基础知识地图]] — 自动化与性能测试方法论
- [[_MOC-linux|🐧 Linux 基础知识地图]] — 运行环境、部署与排障
- [[_MOC-分布式|🔗 分布式知识地图]] — 分布式系统基础
- [[HOME|🏠 TechVault 主页]]
- [[待办/Python-补齐计划|📝 Python 补齐计划]] — 待补主题清单
