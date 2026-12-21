---
tags: [MOC, linux]
created: 2026-11-03
updated: 2026-11-05
---

# 🗺️ Linux 基础 知识地图

> 共 32 篇正文笔记 + 3 篇大纲 | 🟡 持续完善中
>
> 新建笔记使用 [[_模板-Linux笔记|Linux 笔记模板]]；待补主题见 [[待办/Linux-补齐计划|Linux 补齐计划]]。

## 📋 大纲
- [[_Linux基础大纲|Linux 基础学习大纲]]
- [[_Linux运维进阶大纲|Linux 运维进阶专题大纲]] — 启动救援、资源诊断、调度远程、备份加固
- [[_Linux工程化与效率大纲|Linux 工程化与效率专题大纲]] — 存储网络、内核运行库、容器虚拟化、安装与终端效率

## 🧱 系统认知与权限

| 笔记 | 一句话概括 |
|------|-----------|
| [[Linux内核发行版与设计哲学]] | 内核与发行版边界、家族设计与 POSIX 生态 |
| [[FHS目录结构与文件类型]] | FHS 目录职责、7 种文件类型与 inode |
| [[文件权限属主与ACL]] | rwx、umask、特殊位与 ACL 细粒度授权 |
| [[用户组与sudo权限提升]] | passwd/shadow/group、主附加组与 sudoers |

## 🐚 Shell 与文本处理

| 笔记 | 一句话概括 |
|------|-----------|
| [[Shell管道重定向与环境变量]] | 标准流、管道、重定向与 PATH 加载顺序 |
| [[文本三剑客grep-sed-awk]] | grep/sed/awk 的分工、正则与日志组合 |
| [[Bash脚本基础与健壮性]] | shebang、引号、严格模式与 trap 清理 |

## ⚙️ 进程、服务与存储

| 笔记 | 一句话概括 |
|------|-----------|
| [[进程信号与作业控制]] | PID/PPID、前后台作业、信号与僵尸进程 |
| [[systemd服务管理]] | unit 类型、systemctl、依赖与 journalctl |
| [[包管理与软件源]] | apt/dnf/rpm、镜像源、版本锁定与离线安装 |
| [[磁盘文件系统与容量管理]] | 分区挂载、df/du、inode、LVM 与清理 |

## 🌐 网络、日志与排障

| 笔记 | 一句话概括 |
|------|-----------|
| [[网络配置与连通性诊断]] | ip/ss/curl/dig 分层诊断与防火墙 |
| [[日志体系与journalctl]] | syslog、journald、logrotate 与检索 |
| [[Linux日志查询与过滤实战]] | 分层日志检索、journalctl 过滤与排障组合 |

## 🚀 启动、救援与资源诊断

| 笔记 | 一句话概括 |
|------|-----------|
| [[Linux启动流程与GRUB]] | UEFI→GRUB2→内核→initramfs→systemd 启动链路与故障排查 |
| [[内核参数、救援模式与chroot]] | 内核命令行、单用户/紧急模式、rd.break 与 chroot 修复 |
| [[Linux性能与资源诊断]] | 负载/CPU/内存/IO 指标与 vmstat/iostat/sar/perf 排查路径 |
| [[ulimit、proc与进程资源限制]] | 软硬限制、limits.conf、LimitNOFILE、cgroup 与句柄泄漏 |

## 🛠️ 调度、远程与数据安全

| 笔记 | 一句话概括 |
|------|-----------|
| [[Linux定时任务与调度]] | cron/anacron/at 与 systemd timer 的选型、陷阱与排障 |
| [[SSH与远程运维]] | 密钥登录、sshd 加固、rsync、端口转发与连接排查 |
| [[文件查找、归档与备份]] | find/locate、tar、rsync 增量与 3-2-1 恢复演练 |
| [[Linux安全加固]] | SELinux/AppArmor、auditd、capabilities、PAM 与基线核查 |

## 💾 存储、网络与内核

| 笔记 | 一句话概括 |
|------|-----------|
| [[Linux存储进阶：RAID、NFS与快照]] | mdadm RAID、NFS/SMB、磁盘配额、LVM 快照与 fsck |
| [[Linux网络进阶：抓包、NAT与命名空间]] | tcpdump、iptables/nftables NAT、netns/veth/bridge 与 TLS 检查 |
| [[Linux内核与模块管理]] | 内核与 /boot、模块依赖、sysctl、udev、升级回滚与 dkms |
| [[Linux时间同步与时间线校准]] | UTC/时区、timedatectl、chrony/NTP、RTC 与日志时间对齐 |
| [[Linux软件构建与运行库]] | gcc/make、动态库、ld.so、ldd/readelf、rpath 与依赖冲突 |

## 📦 容器、虚拟化与交付

| 笔记 | 一句话概括 |
|------|-----------|
| [[容器与隔离基础]] | namespace、cgroup、镜像分层、Docker/Podman 与安全边界 |
| [[Linux虚拟化基础]] | KVM/QEMU、libvirt、virt-install、网络与存储池、快照 |
| [[Linux系统安装与cloud-init]] | 最小化安装、分区、cloud-init user-data 与批量部署 |
| [[Linux终端效率与tmux]] | tmux 会话/窗口/面板、断线恢复、配置与 vim 基础 |
| [[Shell进阶：函数、数组与trap]] | 函数、数组、here-doc、trap、getopts 与严格模式 |

## 🔗 关联知识地图

- [[_MOC-testing|🧪 测试基础知识地图]] — 性能监控、环境准备与日志排障
- [[_MOC-locust|⚡ Locust 知识地图]] — 压测节点部署与系统调优
- [[_MOC-cs-fundamentals|🧭 计算机基础知识地图]] — 上级索引
- [[待办/Linux-补齐计划|📝 Linux 补齐计划]] — 待补主题清单
