---
tags: [todo, linux]
created: 2026-11-06
updated: 2026-11-05
---

# 📝 Linux 补齐计划

> 现状：[[_MOC-linux|Linux 基础知识地图]] 已收录 32 篇正文，覆盖系统认知/权限、Shell/文本、进程/服务/存储、网络/日志排障、启动救援/资源诊断、调度远程/数据安全、存储网络内核、容器虚拟化与交付 8 个板块。
>
> 本清单记录待补主题与优先级，完成后同步到 `_MOC-linux.md` 的对应板块。

## 🔴 高优先（体系空白）

- [x] Linux 启动流程与 GRUB — UEFI/BIOS、GRUB、initramfs、systemd target 与启动排障
- [x] 内核参数、救援模式与 chroot — 内核命令行、单用户/紧急模式、root 密码重置
- [x] 性能与资源诊断 — CPU/内存/IO/负载、OOM 与 swap、vmstat/iostat/sar/perf
- [x] ulimit、/proc 与进程资源限制 — 文件句柄、进程数、cgroup 资源约束
- [x] 定时任务与调度 — cron/anacron/at 与 systemd timer 的选型与实战
- [x] SSH 与远程运维 — 密钥登录、sshd 加固、scp/rsync、端口转发与隧道
- [x] 文件查找、归档与备份 — find/locate、tar、rsync 增量同步与恢复
- [x] 安全加固 — SELinux/AppArmor、auditd、capabilities、PAM 与漏洞修补

> 🚀 Linux 运维进阶专题已补齐 8 篇，入口见 [[_MOC-linux#🚀 启动、救援与资源诊断|Linux 知识地图 · 启动与资源诊断]]，大纲见 [[_Linux运维进阶大纲|Linux 运维进阶专题大纲]]。

## 🟡 中优先（工程化补强）

- [x] 存储进阶 — RAID（mdadm）、NFS/SMB、磁盘配额、快照与 fsck 修复
- [x] 网络进阶 — tcpdump 抓包、NAT/端口转发、网络命名空间、TLS/证书
- [x] 内核与模块管理 — sysctl 调优、lsmod/modprobe、udev、内核升级与回滚
- [x] 进程资源控制 — 已由 [[ulimit、proc与进程资源限制]] 覆盖（nice/cgroups/lsof 见该篇）
- [x] 时间同步 — chrony/timedatectl/NTP 与日志时间线校准
- [x] 软件构建与运行库 — gcc/make、动态库 ld.so 与依赖排查
- [x] 容器与隔离基础 — namespace/cgroup、Podman/Docker 与宿主关系

> 🧰 Linux 工程化与效率专题已补齐 10 篇，入口见 [[_MOC-linux#💾 存储、网络与内核|Linux 知识地图 · 存储网络与内核]]，大纲见 [[_Linux工程化与效率大纲|Linux 工程化与效率专题大纲]]。

## 🟢 低优先（效率与场景）

- [x] 终端效率 — tmux/screen 会话管理与 vim 基础
- [x] 系统安装与云初始化 — 最小化安装、cloud-init 与初始化脚本
- [x] 虚拟化基础 — KVM/libvirt 与虚拟机网络
- [x] Shell 进阶 — 函数、数组、here-doc、trap 与复杂脚本组织

## ✅ 结构优化（已完成）

- [x] 新增 `_模板-Linux笔记.md`，统一新笔记的 frontmatter 与章节结构
- [x] Linux MOC / 大纲接入待办清单、模板与上级索引
- [x] 建立 Linux 与 [[_MOC-testing|Testing]] 的双向互链（性能监控、环境准备、日志排障）

## 📌 推进建议

先补 🔴 的启动救援、性能诊断、定时任务、SSH、备份与安全 6 个方向，再补 🟡；每批完成后更新 `_MOC-linux.md` 的索引与统计，并回填相关笔记的「关联笔记」。
