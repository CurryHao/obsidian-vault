---
tags: [MOC, linux, outline]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
---

# 🧭 Linux 运维进阶 专题大纲

> 对应待办：[[待办/Linux-补齐计划|📝 Linux 补齐计划]] · 🔴 高优先（体系空白）
>
> 规划 8 篇正文，按「启动救援 → 资源诊断 → 调度与远程 → 数据安全 → 加固」推进。

## 1. 启动与救援

| 笔记 | 核心要点 |
|------|----------|
| [[Linux启动流程与GRUB]] | UEFI/BIOS → GRUB2 → 内核 → initramfs → systemd；分区与 grub.cfg 生成；启动故障排查 |
| [[内核参数、救援模式与chroot]] | 内核命令行、单用户/紧急模式、rd.break、live 介质 chroot 修复、root 密码重置 |

## 2. 资源与诊断

| 笔记 | 核心要点 |
|------|----------|
| [[Linux性能与资源诊断]] | 负载 vs CPU、内存/IO/网络指标、vmstat/iostat/sar/perf、OOM 与瓶颈定位 |
| [[ulimit、proc与进程资源限制]] | 软硬限制、limits.conf、systemd LimitNOFILE、/proc、cgroup、句柄泄漏排查 |

## 3. 调度与远程

| 笔记 | 核心要点 |
|------|----------|
| [[Linux定时任务与调度]] | cron/crontab、anacron、at、systemd timer、环境变量陷阱与排障 |
| [[SSH与远程运维]] | 密钥登录、sshd 加固、scp/rsync、端口转发与跳板、连接故障排查 |

## 4. 数据与安全

| 笔记 | 核心要点 |
|------|----------|
| [[文件查找、归档与备份]] | find/locate、tar、rsync 增量、3-2-1 策略、校验与恢复演练 |
| [[Linux安全加固]] | SELinux/AppArmor、auditd、capabilities、PAM、补丁与基线核查 |

## 📌 学习路径建议

```text
启动流程与 GRUB → 救援模式与 chroot
  → 性能与资源诊断 → ulimit 与进程限制
  → 定时任务与调度 → SSH 与远程运维
  → 查找归档与备份 → 安全加固
```

## 🔗 关联笔记

- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
- [[待办/Linux-补齐计划|📝 Linux 补齐计划]]
- [[_Linux基础大纲|Linux 基础学习大纲]]
