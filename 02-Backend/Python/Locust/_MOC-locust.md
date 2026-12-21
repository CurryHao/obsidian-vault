---
tags: [MOC, locust, performance-testing]
created: 2026-07-30
updated: 2026-11-06
---

# 🗺️ Locust 知识地图

> 共 20 篇主题笔记（由原 71 篇碎片笔记合并）| 🟡 持续完善中

## 🌱 基础与模型

| 笔记 | 覆盖内容 |
|------|----------|
| [[Locust入门、架构与工具选型]] | Master-Worker 拓扑、gevent 协程、与 JMeter/Gatling 差异、HttpUser/FastHttpUser 选型 |
| [[用户模型与任务编排]] | User 属性、HttpUser、@task 权重、类权重、动态任务选择与跳过 |
| [[TaskSet、标签与数据驱动]] | TaskSet 嵌套、SequentialTaskSet、@tag 过滤、CSV/JSON 参数化 |
| [[等待策略与用户节奏基础]] | between / constant / constant_pacing / constant_throughput 与用户思考时间 |
| [[高级流量节奏、分布与限流]] | users 与 wait_time 协同、均匀/指数分布、自定义等待函数、精确 RPS 限流 |

## 🔌 客户端与执行控制

| 笔记 | 覆盖内容 |
|------|----------|
| [[HTTP请求与连接管理]] | Headers/Cookie/Token、连接池与 Keep-Alive、三级超时、文件与二进制上传 |
| [[WebSocket与请求拦截扩展]] | BaseClient/WebSocketApp 长连接压测、请求拦截器与预处理钩子 |
| [[生命周期与全局事件]] | on_start/on_stop、init/清理、用户退出、test_start/test_stop |
| [[请求回调与自定义统计扩展]] | 成功/失败回调、events Hook、自定义 StatsEntry 与指标上报 |
| [[断言、失败处理与SLA校验]] | 状态码校验、catch_response、失败重试/停止、SLA 阈值与异常定位 |

## 📈 负载形状与运行控制

| 笔记 | 覆盖内容 |
|------|----------|
| [[LoadTestShape与经典负载曲线]] | tick() 机制、阶梯式/波浪式/脉冲式负载曲线 |
| [[复杂与外部驱动负载形状]] | 时间维度多阶段、Prometheus/Redis/CSV/DB 驱动、自定义 CLI 参数 |
| [[命令行与运行控制]] | CLI 参数、headless、分布式启动、Web UI 动态调整、自动停止与退出码 |

## 🌐 分布式与可观测性

| 笔记 | 覆盖内容 |
|------|----------|
| [[分布式架构、通信与一致性]] | ZeroMQ 通信、5557/5558 端口、心跳容灾、统计归并与数据一致性 |
| [[分布式节点运维与容量规划]] | Worker 数量计算、哈希分片、注册/注销事件、异常节点隔离 |
| [[监控仪表盘与实时分析]] | Web 仪表盘 RPS/响应时间/并发、实时折线图与 P50/P95/P99 |
| [[报告生成与持久化存储]] | HTML/CSV 报告、Prometheus/Grafana、InfluxDB 历史趋势 |

## 🚀 部署、CI 与调优

| 笔记 | 覆盖内容 |
|------|----------|
| [[容器化与Kubernetes部署]] | docker-compose 编排、K8s ConfigMap/Deployment/Ingress/HPA |
| [[CI-CD与压测调度]] | GitHub Actions/GitLab CI/Jenkins、MR 门禁、夜间回归、基准阈值 |
| [[性能瓶颈与稳定性调优]] | CPU/内存/网络瓶颈、GIL、ulimit、内存泄漏与长时稳定性 |

## 🔗 关联知识地图

- [[_MOC-python|🐍 Python 知识地图]] — 上级索引
- [[_MOC-testing|🧪 测试基础知识地图]] — 性能测试方法论
- [[待办/Python-补齐计划|📝 Python 补齐计划]] — 语言与工程化待补主题
