---
tags: [todo, python]
created: 2026-11-06
updated: 2026-11-05
---

# 📝 Python 补齐计划

> 现状：`02-Backend/Python` 已有 [[_MOC-locust|Locust]]（20 篇）与 [[_MOC-pytest|Pytest]]（10 篇）两个专题；语言核心 4 篇、并发与运行时 3 篇已生成，工程化与 Web 后端 5 篇待补。
>
> 规划：[[_Python大纲|Python 学习大纲]] 共 12 篇，完成情况同步到 [[_MOC-python|Python 知识地图]]。

## 🔴 第一批：语言核心

- [x] Python 数据模型与对象语义 — 可变/不可变、引用、`is` vs `==`、深浅拷贝、对象协议
- [x] 类型注解与静态检查 — typing、泛型、Protocol、TypedDict、mypy/pyright
- [x] 函数、闭包与装饰器 — 作用域、闭包、高阶函数、functools、装饰器实战
- [x] 迭代器、生成器与 itertools — iter/next、yield、生成器表达式、惰性求值

## 🟡 第二批：并发与运行时

- [x] Python 并发模型与 GIL — 线程/进程/协程选型、GIL、concurrent.futures
- [x] asyncio 异步编程实战 — 事件循环、Task/Future、超时取消、同步原语、反模式
- [x] 内存管理与垃圾回收 — 引用计数、循环 GC、内存池、泄漏排查、弱引用

> 🐍 语言核心与并发运行时已补齐 7 篇，入口见 [[_MOC-python#🐍 语言核心|Python 知识地图 · 语言核心]]，大纲见 [[_Python大纲|Python 学习大纲]]。

## 🟡 第三批：工程化

- [ ] 虚拟环境与包依赖管理 — venv、pip/poetry/uv、pyproject.toml、版本锁定
- [ ] 项目结构、配置与日志 — src layout、模块包、配置管理、logging、异常体系
- [ ] Python 测试与质量保障 — pytest 衔接、覆盖率、mock、CI 门禁、类型检查

## 🟢 第四批：Web 后端

- [ ] Web 框架选型与 FastAPI 核心 — Django/Flask/FastAPI 对比、路由、依赖注入、Pydantic
- [ ] Python 性能剖析与优化 — cProfile/py-spy、数据结构、缓存、多进程、常见瓶颈

## ✅ 结构优化（已完成）

- [x] 新增 [[_MOC-python|Python 知识地图]]，聚合语言、工程化与两个专题
- [x] 新增 [[_Python大纲|Python 学习大纲]]，规划 12 篇正文与四批推进顺序
- [x] 新增 [[_模板-Python笔记|Python 笔记模板]]
- [x] Pytest / Locust MOC 回链 Python 父级索引

## 📌 推进建议

按四批顺序生成，每批完成后更新 `_MOC-python.md` 中对应的「状态」列，并回填相关笔记的「关联笔记」。专题自身的缺口（如 Pytest 插件生态、并发测试）继续记录在各自 MOC 的「待补充」中。
