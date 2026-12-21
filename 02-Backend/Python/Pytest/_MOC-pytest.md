---
tags: [MOC, pytest, testing]
created: 2026-07-29
updated: 2026-11-06
---

# 🗺️ Pytest 知识地图

> 共 10 篇主题笔记（由原 38 篇碎片笔记合并）| 🟡 持续完善中

## 🌱 入门与执行基础

| 笔记 | 覆盖内容 |
|------|----------|
| [[Pytest入门、框架对比与迁移]] | 设计哲学、与 unittest/doctest/nose 对比、渐进式迁移策略 |
| [[自动发现、命令行与执行顺序]] | 命名约定与收集规则、CLI 参数、默认执行顺序、收集钩子与排序插件 |

## 🔧 Fixture 与扩展机制

| 笔记 | 覆盖内容 |
|------|----------|
| [[Fixture依赖、作用域与内置Fixture]] | Fixture 依赖注入、工厂模式、五级作用域、tmp_path/capsys/request 等内置 Fixture |
| [[conftest、插件机制与Hook开发]] | conftest 共享与隔离、插件发现与安装、Hook 函数类型与自定义插件 |

## ⚡ 参数化与标记

| 笔记 | 覆盖内容 |
|------|----------|
| [[参数化与数据驱动]] | 单/多参数笛卡尔积、堆叠与动态生成、indirect、自定义 ID、数据驱动与测试工厂 |
| [[标记系统与条件执行]] | 内置标记、自定义标记注册、类/模块级继承、`-m` 条件过滤与套件预设 |

## 🎯 断言、隔离与模拟

| 笔记 | 覆盖内容 |
|------|----------|
| [[断言、异常与警告]] | assert 重写与增强输出、pytest.raises、pytest.warns、自定义断言辅助与插件 |
| [[Mock与外部依赖模拟]] | pytest-mock/mocker、monkeypatch、环境变量/时间/随机数、HTTP/DB 等外部依赖模拟 |

## 🚀 执行、覆盖率与 CI

| 笔记 | 覆盖内容 |
|------|----------|
| [[测试组织与并行执行]] | Arrange-Act-Assert、pytest-xdist 并行与分片、测试套件动态拆分 Pipeline |
| [[覆盖率、质量门禁与CI]] | pytest-cov 多模式报告、排除代码与阈值、增量覆盖率门禁、GitHub/GitLab/Jenkins 模板 |

---

## 📌 学习路径建议

```text
新手入门 →
  Pytest入门、框架对比与迁移
  → 自动发现、命令行与执行顺序
  → Fixture依赖、作用域与内置Fixture
  → 参数化与数据驱动
  → 标记系统与条件执行
  → 断言、异常与警告

进阶提升 →
  conftest、插件机制与Hook开发
  → Mock与外部依赖模拟
  → 测试组织与并行执行

高级实战 →
  覆盖率、质量门禁与CI
```

## ⚔️ 对比选型

| 对比主题 | 相关笔记 |
|----------|----------|
| pytest vs unittest | [[Pytest入门、框架对比与迁移]] |
| Fixture 直接依赖 vs 工厂模式 | [[Fixture依赖、作用域与内置Fixture]] |
| skip vs xfail | [[标记系统与条件执行]] |
| monkeypatch vs pytest-mock | [[Mock与外部依赖模拟]] |
| pytest.raises vs xfail(raises=...) | [[断言、异常与警告]] |
| 并行执行 vs 测试分片 | [[测试组织与并行执行]] |

## 🔮 待补充（知识缺口）

- [ ] Pytest 插件生态推荐（pytest-sugar, pytest-html, pytest-timeout 等）
- [ ] 测试分层策略（单元/集成/E2E 在 pytest 中的组织）
- [ ] 异步测试（pytest-asyncio）
- [ ] 性能测试与基准测试（pytest-benchmark）
- [ ] Django/Flask/FastAPI 应用的测试实践

## 🔗 关联知识地图

- [[_MOC-python|🐍 Python 知识地图]] — 上级索引
- [[_MOC-testing|🧪 测试基础知识地图]] — 自动化测试方法论
- [[待办/Python-补齐计划|📝 Python 补齐计划]] — 语言与工程化待补主题
