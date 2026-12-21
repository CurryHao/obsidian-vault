---
tags: [linux, systemd, systemctl, unit, journalctl, service]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-03
updated: 2026-11-03
status: 🟡 学习中
source: systemd服务管理.md
---

# systemd服务管理

## 📌 一句话总结

> systemd 是 Linux 主流的新一代初始化与服务管理体系，通过 Unit 抽象统一管理服务、定时任务、挂载等资源，替代传统 SysVinit 实现并行启动、依赖自动调度与统一日志归集，大幅提升系统运维效率。

## 🎯 核心概念

### 1. systemd 与传统 SysVinit 的核心区别

两者的核心差异集中在启动逻辑、资源抽象和运维能力上，对比如下：

| 维度 | SysVinit | systemd |
| --- | --- | --- |
| 启动方式 | 串行逐个执行启动脚本，启动速度慢 | 基于依赖关系并行启动服务，大幅缩短系统启动耗时 |
| 配置方式 | 零散的 Shell 脚本分布在 `/etc/init.d/` 目录 | 统一使用声明式 Unit 文件，无零散脚本 |
| 状态追踪 | 无法精准追踪进程生命周期，容易出现孤儿进程 | 基于 cgroup 追踪整个服务的所有子进程，资源管控更精准 |
| 日志管理 | 各服务独立输出日志，无统一归集 | 通过 journald 实现全系统日志统一采集、分级检索 |

### 2. 常见 Unit 类型说明

systemd 把所有系统资源都抽象为 Unit，最常用的5种类型如下：

- `.service`：最常用的服务单元，用于定义后台运行的应用程序，比如 Nginx、MySQL 服务
- `.target`：目标单元，用于对服务进行分组，定义系统的启动运行级别，比如 `multi-user.target` 对应多用户无图形界面模式
- `.timer`：定时任务单元，替代传统 cron 实现定时触发指定 Unit 运行，支持更灵活的时间规则
- `.socket`：套接字单元，实现端口延迟绑定，先监听端口再按需启动对应服务
- `.mount`：挂载单元，替代传统 fstab 配置，统一管理文件系统挂载规则

### 3. 核心 systemctl 操作命令

这几个命令是日常服务管理的基础，覆盖启停、自启配置和状态查询全流程：

```bash
# 立即启动指定服务
sudo systemctl start nginx.service
# 停止指定运行中的服务
sudo systemctl stop nginx.service
# 设置服务开机自动启动
sudo systemctl enable nginx.service
# 同时实现立即启动+设置开机自启
sudo systemctl enable --now nginx.service
# 查看服务的完整运行状态、日志尾部和错误信息
systemctl status nginx.service
```

### 4. Unit 文件标准三段结构

常规的 `.service` Unit 文件分为三个核心配置段，示例如下：

```ini
[Unit]
# 服务的可读描述
Description=My Custom Python Web Service
# 该服务需要在网络服务启动之后再启动
After=network.target
# 启动该服务前必须满足的前置依赖
Requires=network.target

[Service]
# 服务运行身份，避免使用 root 权限运行非必要服务
User=appuser
# 服务进程的启动命令
ExecStart=/usr/bin/python3 /opt/app/main.py
# 服务崩溃后自动重启策略
Restart=always
# 工作目录，指定程序运行的根路径
WorkingDirectory=/opt/app

[Install]
# 该服务会被关联到 multi-user.target 的启动组中
WantedBy=multi-user.target
```

### 5. 依赖规则、日志检索与 Timer 对比 Cron

- 依赖与启动顺序：`After=` 仅定义启动的先后顺序，不会强制启动依赖服务；`Requires=` 定义强依赖，依赖的服务启动失败时当前服务也会终止；`Wants=` 定义弱依赖，依赖服务启动失败不影响当前服务正常运行。
- 服务专属日志查询：使用 `journalctl -u` 可以精准过滤单个 Unit 的所有日志，支持追加参数筛选时间范围：

```bash
# 查看 nginx 服务的所有历史日志
journalctl -u nginx.service
# 只查看今天生成的 nginx 服务日志
journalctl -u nginx.service --since today
```

- Timer 与 Cron 差异：Timer 是 systemd 原生定时方案，相比 Cron 支持更灵活的时间规则、定时任务运行状态追踪、错过执行时间后的补跑策略，同时可以把定时逻辑和执行程序解耦，独立管理两个 Unit。

## ⚠️ 易错点与限制

1. `systemctl enable` 不等于 `systemctl start`：enable 仅配置开机自启，不会改变当前服务的运行状态，很多新手配置完自启就以为服务已经运行，导致业务访问失败。
2. 修改 Unit 文件后必须执行 `systemctl daemon-reload`：直接改完配置就重启服务，systemd 不会加载新的配置内容，修改不会生效，必须重载 Unit 元数据后再操作服务。
3. 不要在 `ExecStart` 中直接使用 Shell 管道符：systemd 默认不调用 Shell 解析命令，管道、重定向符号不会生效，需要手动指定 `ExecStart=/bin/bash -c "cmd1 | cmd2"` 才能正常运行。
4. 避免在 Unit 里写过长的启动脚本：复杂逻辑建议独立封装为专用脚本，再在 `ExecStart` 中调用，否则 Unit 文件会变得难以维护。

## ✅ 最佳实践

1. 自定义的业务服务 Unit 统一放在 `/etc/systemd/system/` 目录下，不要修改系统默认目录 `/usr/lib/systemd/system/` 里的文件，避免系统包更新时覆盖自定义配置。
2. 所有对外暴露的业务服务，都通过 `User=` 和 `Group=` 指定低权限运行身份，禁止直接使用 root 运行，降低安全风险。
3. 排查服务启动失败问题时，先执行 `systemctl status xxx.service` 看状态摘要，再用 `journalctl -u xxx.service -f` 实时跟踪日志，快速定位报错原因。
4. 替换 Cron 迁移定时任务时，同时创建 `.service` 和 `.timer` 两个独立 Unit，把执行逻辑和定时规则解耦，后续可以单独手动触发执行该服务单元，调试更方便。

## 🔗 关联笔记
- [[进程信号与作业控制]]
- [[日志体系与journalctl]]
- [[性能测试环境与数据准备]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
