---
tags: [MOC, linux, outline]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
---

# 🧭 Linux 工程化与效率 专题大纲

> 对应待办：[[待办/Linux-补齐计划|📝 Linux 补齐计划]] · 🟡 中优先 + 🟢 低优先
>
> 规划 10 篇正文。原「进程资源控制」已由 [[ulimit、proc与进程资源限制]] 覆盖，不再重复生成。

## 1. 存储与网络进阶

| 笔记 | 核心要点 |
|------|----------|
| [[Linux存储进阶：RAID、NFS与快照]] | mdadm RAID、NFS/SMB、磁盘配额、LVM 快照与 fsck |
| [[Linux网络进阶：抓包、NAT与命名空间]] | tcpdump、iptables/nftables NAT、netns/veth/bridge、TLS 检查 |

## 2. 内核与运行环境

| 笔记 | 核心要点 |
|------|----------|
| [[Linux内核与模块管理]] | 内核与 /boot、模块依赖、sysctl、udev、升级回滚与 dkms |
| [[Linux时间同步与时间线校准]] | UTC/时区、timedatectl、chrony/NTP、RTC 与日志时间对齐 |
| [[Linux软件构建与运行库]] | gcc/make、动态库、ld.so、ldd/readelf、rpath 与依赖冲突 |

## 3. 容器与虚拟化

| 笔记 | 核心要点 |
|------|----------|
| [[容器与隔离基础]] | namespace、cgroup、镜像分层、Docker/Podman 与安全边界 |
| [[Linux虚拟化基础]] | KVM/QEMU、libvirt、virt-install、网络与存储池、快照 |

## 4. 安装与效率

| 笔记 | 核心要点 |
|------|----------|
| [[Linux系统安装与cloud-init]] | 最小化安装、分区、cloud-init user-data 与批量部署 |
| [[Linux终端效率与tmux]] | tmux 会话/窗口/面板、断线恢复、配置与 vim 基础 |
| [[Shell进阶：函数、数组与trap]] | 函数、数组、here-doc、trap、getopts 与严格模式 |

## 📌 学习路径建议

```text
存储进阶 → 网络进阶 → 内核与模块 → 时间同步
  → 软件构建与运行库 → 容器与隔离 → 虚拟化基础
  → 系统安装与 cloud-init → 终端效率 → Shell 进阶
```

## 🔗 关联笔记

- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
- [[待办/Linux-补齐计划|📝 Linux 补齐计划]]
- [[_Linux运维进阶大纲|Linux 运维进阶专题大纲]]
