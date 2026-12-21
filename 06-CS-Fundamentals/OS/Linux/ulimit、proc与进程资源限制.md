---
tags: [linux, ulimit, cgroup, resource, troubleshooting]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: ulimit、proc与进程资源限制.md
---

# ulimit、proc与进程资源限制

## 📌 一句话总结

> 本文系统梳理 Linux 下 ulimit、proc 文件系统、systemd 配置与 cgroup 协同完成进程资源限制的完整机制，覆盖软硬限制定义、常见配置入口、关键 proc 节点用途、文件句柄与进程数约束逻辑，以及 Too many open files 典型问题的定位与修复方法。

## 🎯 核心概念

### 1. 软限制与硬限制

Linux 将进程资源限制分为两层，所有非 root 进程仅能在硬限制范围内自行调整软限制，root 进程可修改全局硬限制。两者核心差异如下表：

| 类型 | 作用范围 | 调整权限 | 生效时机 |
| --- | --- | --- | --- |
| 软限制 | 内核当前实际强制执行的阈值 | 任意进程可自行调低或调高至硬限制 | 立即生效 |
| 硬限制 | 软限制的上限值 | 仅 root 进程可修改，普通进程无法抬高 | 修改后新进程继承 |

查看当前会话软硬限制的命令示例：

```bash
# 同时查看软硬文件句柄限制
ulimit -Sn  # 软限制
ulimit -Hn  # 硬限制
```

### 2. ulimit、/etc/security/limits.conf 与 systemd LimitNOFILE 的优先级

三个常见配置入口分属不同作用域，不存在全局统一覆盖关系，实际生效优先级按进程启动链路区分：

```bash
# 1. 临时修改当前 shell 会话的文件句柄软限制
ulimit -n 65535

# 2. limits.conf 持久化配置示例（重启后生效，仅作用于 PAM 登录会话）
cat /etc/security/limits.d/99-nofile.conf
* soft nofile 65535
* hard nofile 65535

# 3. systemd 服务配置示例（覆盖 limits.conf 配置，作用于该 systemd 托管进程）
cat /etc/systemd/system/nginx.service.d/override.conf
[Service]
LimitNOFILE=1048576
```

不同场景的生效优先级规则：systemd 托管进程的 LimitNOFILE > /etc/security/limits.conf 登录会话配置 > 普通 shell 会话内 ulimit 临时修改。

### 3. /proc/<pid>/ 关键节点用途

proc 文件系统为每个运行中的进程暴露实时资源视图，三个核心节点的用途如下：

```bash
# 查看进程 PID 1234 的当前实时资源限制（比 ulimit 更精准，不受会话环境变量影响）
cat /proc/1234/limits

# 查看进程当前打开的所有文件句柄符号链接，统计实际占用数量
ls -l /proc/1234/fd/ | wc -l

# 查看进程的最大文件句柄数、当前线程数等核心资源快照
grep 'Max open files' /proc/1234/status
```

| 节点路径 | 核心用途 |
| --- | --- |
| /proc/<pid>/limits | 显示内核当前对该进程强制执行的所有软硬资源限制 |
| /proc/<pid>/fd | 枚举进程当前已打开的所有文件描述符 |
| /proc/<pid>/status | 以可读文本输出进程运行状态、资源占用统计 |

### 4. cgroup v1/v2 资源约束差异

cgroup 作为内核级资源隔离机制，可在 ulimit 之外实现更粗粒度的批量进程资源管控，v1 和 v2 的核心差异如下：

```bash
# cgroup v1 查看某进程文件句柄统计（需挂载 pids 子系统）
cat /sys/fs/cgroup/pids/nginx/pids.current

# cgroup v2 配置进程数限制 unified 层级示例
echo 10000 > /sys/fs/cgroup/system.slice/nginx.service/pids.max
```

| 特性 | cgroup v1 | cgroup v2 |
| --- | --- | --- |
| 挂载方式 | 多独立子系统分别挂载 | 统一单层级挂载 |
| 进程数限制接口 | pids 子系统下 pids.max | unified 层级下 pids.max |
| 文件句柄统计能力 | 需额外挂载 debug 子系统 | 原生支持 fd 全局统计 |

## ⚠️ 易错点与限制

1. /etc/security/limits.conf 仅对通过 PAM 登录的会话生效，直接由 systemd 启动的服务不会继承该配置，很多服务修改 limits.conf 后限制仍不生效，本质是未补充 systemd 的 LimitNOFILE 参数。
2. ulimit 修改仅对当前 shell 及其后续派生的子进程生效，退出 shell 后所有临时修改全部丢失，无法影响已经启动的后台进程。
3. 全局内核参数 fs.file-max 是整个系统所有进程能打开的总文件句柄上限，单个进程的 ulimit nofile 不能超过该值，否则内核会直接拒绝进程启动。
4. cgroup v2 中不能再单独给某个进程设置独立的资源限制，必须通过将进程移入对应 cgroup 目录的方式完成管控，无法像 v1 那样零散配置子系统。
5. /proc/<pid>/fd 目录下的 fd 数量包含标准输入输出、socket、管道等所有类型的文件描述符，不能仅把普通文件打开数当成实际占用的句柄总量。

## ✅ 最佳实践

1. 线上服务统一通过 systemd 的 override.conf 设置 LimitNOFILE，避免依赖 limits.conf 的 PAM 登录逻辑，确保服务启动时直接加载正确的文件句柄限制。
2. 排查 Too many open files 问题时，先通过 ls /proc/<pid>/fd | wc -l 统计实际句柄占用，再对比 /proc/<pid>/limits 中的 Max open files 阈值，快速定位是进程泄漏还是配置阈值不足。
3. 高并发服务器提前将 fs.file-max 内核参数调整至内存大小的 10 倍以上，同时将全局 limits.conf 中的 nofile 软硬限制统一设置为 65535，避免全局资源池提前耗尽。
4. 容器化部署场景优先使用 cgroup v2 配置 pids.max 和文件句柄配额，替代容器内的 ulimit 修改，避免宿主机层面出现进程数溢出导致系统雪崩。
5. 定期通过 lsof -n | awk '{print $2}' | sort | uniq -c | sort -nr 统计全系统进程的文件句柄占用排行，提前发现潜在的句柄泄漏风险。

## 🔗 关联笔记

- [[Linux性能与资源诊断]]
- [[进程信号与作业控制]]
- [[systemd服务管理]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
