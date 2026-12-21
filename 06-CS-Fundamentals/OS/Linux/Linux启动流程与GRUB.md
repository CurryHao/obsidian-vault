---
tags: [linux, boot, grub, systemd, troubleshooting]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: Linux启动流程与GRUB.md
---

# Linux启动流程与GRUB

## 📌 一句话总结

> Linux 从硬件上电到用户登录的完整流程，是 UEFI/BIOS 硬件初始化、GRUB2 引导加载、内核与 initramfs 临时根文件系统接力、最终由 systemd 按目标单元完成系统初始化的分层链路，同时涉及 MBR/GPT 分区规范、GRUB 配置生成逻辑与常见启动故障的标准化排查方法。

## 🎯 核心概念

### 1. 完整启动链路时序

整个启动流程按硬件到用户空间的顺序逐层执行，各阶段的核心职责不可跳过，具体执行逻辑如下：

```mermaid
flowchart LR
A[UEFI/BIOS 硬件自检] --> B[识别存储设备, 读取 bootloader]
B --> C[GRUB2 加载内核 vmlinuz 与 initramfs 镜像到内存]
C --> D[内核解压启动, 挂载 initramfs 作为临时根文件系统]
D --> E[执行 initramfs 内工具, 加载磁盘驱动, 切换到真实 rootfs]
E --> F[启动 systemd PID 1 进程, 按 target 完成系统服务初始化]
```

### 2. MBR/GPT 分区规范与 ESP 分区

传统 MBR 与现代 GPT 是两种主流磁盘分区表格式，二者的启动相关特性差异直接影响 bootloader 的部署方式，关键参数对比如下：

| 特性 | MBR | GPT |
| --- | --- | --- |
| 最大磁盘容量 | 2TiB | 9.4ZiB |
| 分区表备份位置 | 仅磁盘头部扇区 | 头部+磁盘尾部双备份 |
| 启动分区要求 | 需设置活动可引导标志 | 无需活动标志, 保留 BIOS Boot 分区用于 GRUB 嵌入 |
| ESP 分区支持 | 可手动创建但非强制标准 | UEFI 模式下强制要求, 格式为 FAT32, 挂载点固定为 /boot/efi |

ESP 分区的标准挂载配置示例，存放在 `/etc/fstab` 中：

```fstab
UUID=XXXX-XXXX  /boot/efi  vfat  defaults,noatime  0  2
```

### 3. GRUB2 配置文件生成逻辑

GRUB2 不直接手动编辑 `grub.cfg`，而是通过两层配置源动态生成最终引导菜单，三者的依赖关系完全遵循固定流程：

1. `/etc/default/grub` 存放全局参数，比如内核默认参数、超时时间、默认启动项
2. `/etc/grub.d/` 目录下的脚本按数字顺序执行，生成自定义菜单项、系统内核项、memtest 等内容
3. 执行生成命令后，合并所有内容输出到最终的引导配置文件

```bash
# 基于配置源生成新的 grub.cfg
grub2-mkconfig -o /boot/grub2/grub.cfg   # BIOS 模式路径
grub2-mkconfig -o /boot/efi/EFI/redhat/grub.cfg  # UEFI 模式 RHEL 系路径
```

### 4. 内核与 initramfs 更新流程

内核包安装或硬件驱动变更后，需要同步生成匹配当前内核版本的 initramfs 镜像，避免启动时缺失磁盘驱动导致根文件系统无法挂载，标准操作如下：

```bash
# RHEL/CentOS 系生成指定内核版本的 initramfs
dracut -f /boot/initramfs-$(uname -r).img $(uname -r)

# Debian/Ubuntu 系自动更新所有内核的 initramfs
update-initramfs -u -k $(uname -r)
```

### 5. systemd Target 与启动状态流转

systemd 使用 target 替代传统 SysV 的运行级别，不同 target 对应不同的系统启动状态，常用 target 与旧运行级别的映射关系如下：

```bash
# 查看当前默认启动目标
systemctl get-default

# 修改默认启动为多用户文本模式
systemctl set-default multi-user.target

# 常用映射：rescue.target=单用户, multi-user.target=文本多用户, graphical.target=图形桌面
```

## ⚠️ 易错点与限制

1. MBR 模式下 GRUB 嵌入的 bootloader 代码仅能存放在 MBR 后的 63 个扇区内，若磁盘第一个分区起始位置偏移过大，会导致 GRUB 安装失败，出现“no space left”报错。
2. 手动直接修改 `grub.cfg` 后执行 `grub2-mkconfig` 会覆盖所有手动改动，自定义内容会完全丢失，无法回溯恢复。
3. initramfs 镜像大小不能超过内核在启动阶段预留的内存解压上限，过大的镜像会触发“kernel too big”报错，直接导致内核无法解压启动。
4. UEFI 模式下修改 ESP 分区后必须执行 `efibootmgr` 更新 NVRAM 启动项，仅复制 EFI 文件不会被 UEFI 识别为可引导条目。
5. systemd 的 emergency.target 依赖根文件系统的基础工具库，若根文件系统本身文件系统损坏，emergency 模式也无法正常进入，直接触发内核 panic。

## ✅ 最佳实践

1. 安装系统时 GPT 分区必须提前划分 1MiB 大小的 BIOS Boot 分区和 512MiB 以上的 FAT32 格式 ESP 分区，同时关闭磁盘的 RAID 模式切换为 AHCI，避免启动阶段识别不到存储控制器。
2. 修改 `/etc/default/grub` 和 `/etc/grub.d` 脚本后，先备份原有 grub.cfg 再执行生成命令，生成后用 `cat` 校验内核参数和菜单项是否符合预期，再重启验证。
3. 内核更新前保留至少 2 个旧内核版本在系统中，新内核启动验证无业务异常后再清理历史内核，避免新内核驱动不兼容导致系统无法启动。
4. 遇到 grub rescue 场景时，先通过 `ls` 命令遍历所有分区找到包含 `/boot/grub2` 目录的分区，依次执行 `set root=(hdX,gptY)`、`prefix=(hdX,gptY)/boot/grub2`、`insmod normal`、`normal` 命令即可临时引导进入系统，后续重新安装 GRUB 修复即可。
5. 遇到根文件系统挂载失败进入 emergency 模式时，先输入 root 密码进入环境，执行 `journalctl -xb -p err` 查看启动日志定位 UUID 不匹配、文件系统未标记 0 校验等问题，修复完成后执行 `systemctl daemon-reload` 重载配置再重启验证。

## 🔗 关联笔记

- [[内核参数、救援模式与chroot]]
- [[systemd服务管理]]
- [[磁盘文件系统与容量管理]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
