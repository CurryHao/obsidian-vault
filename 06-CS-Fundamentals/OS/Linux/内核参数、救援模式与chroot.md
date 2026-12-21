---
tags: [linux, rescue, chroot, sysctl, troubleshooting]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: 内核参数、救援模式与chroot.md
---

# 内核参数、救援模式与chroot

## 📌 一句话总结

> 本文系统梳理Linux下通过GRUB修改内核命令行、不同救援模式的适用边界、Live介质chroot修复流程、root密码重置方法与sysctl参数持久化手段，同时明确操作风险与可落地的回滚策略。

## 🎯 核心概念

### 1. GRUB 临时与永久内核命令行

临时修改仅在本次启动生效，适合单次调试场景；永久修改会写入GRUB配置文件，重启后持续生效。

```bash
# 临时修改：GRUB启动菜单按e进入编辑模式，在linux行末尾追加参数，按Ctrl+X启动
# 示例追加：rw init=/bin/bash

# 永久修改（RHEL/CentOS Stream/Fedora）
vim /etc/default/grub
# 在GRUB_CMDLINE_LINUX行末尾追加目标参数
GRUB_CMDLINE_LINUX="rhgb quiet net.ifnames=0"
# 重新生成GRUB配置
grub2-mkconfig -o /boot/grub2/grub.cfg
```

### 2. 单用户、emergency/rescue 模式与 rd.break 的区别

三种模式的挂载权限、可用工具集与触发时机存在明显差异，适用不同故障场景。

| 模式类型 | 触发方式 | 根分区挂载状态 | 可用工具范围 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| 单用户模式 | GRUB内核行追加 `single` 或 `1` | 默认只读挂载系统根 | 完整系统工具集 | 普通服务故障、简单配置回滚 |
| emergency模式 | GRUB内核行追加 `emergency` | 仅挂载最小根文件系统 | 基础shell命令，无网络支持 | 系统根分区文件系统严重损坏 |
| rd.break 模式 | GRUB内核行linux行追加 `rd.break` | 初始ramdisk被拦截 | dracut内置工具，未挂载系统根 | 系统根分区未完成挂载前的紧急修复 |

### 3. Live 介质挂载根分区并 chroot 修复

该流程是系统无法通过本地救援模式启动时的标准修复路径，可完整接管目标系统环境。

```bash
# 1. 识别目标系统根分区
lsblk
# 2. 挂载根分区，若有单独的/boot分区需额外挂载
mount /dev/mapper/rhel-root /mnt/sysimage
mount /dev/sda1 /mnt/sysimage/boot
# 3. 挂载系统运行所需的虚拟文件系统
mount --bind /proc /mnt/sysimage/proc
mount --bind /sys /mnt/sysimage/sys
mount --bind /dev /mnt/sysimage/dev
# 4. 进入目标系统chroot环境
chroot /mnt/sysimage
```

### 4. 重置 root 密码的典型操作

结合rd.break或chroot场景，可快速完成root密码重置，适配不同系统故障程度。

```bash
# rd.break场景下操作
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
# 关闭SELinux重新标记，避免重启后权限异常
touch /.autorelabel
exit
reboot
```

### 5. sysctl 与 /etc/sysctl.d 持久化

sysctl用于实时调整内核运行参数，通过配置目录可实现参数开机持久化生效。

```bash
# 临时修改内核参数（立即生效，重启失效）
sysctl -w net.ipv4.ip_forward=1
# 查看当前所有生效内核参数
sysctl -a
# 持久化配置：在/etc/sysctl.d下新建自定义配置文件
vim /etc/sysctl.d/99-custom-forward.conf
# 写入参数
net.ipv4.ip_forward=1
# 加载所有持久化配置使其立即生效
sysctl --system
```

## ⚠️ 易错点与限制

1. GRUB永久修改后未执行grub2-mkconfig生成新配置，重启后参数不生效，部分UEFI系统需指定`/boot/efi/EFI/redhat/grub.cfg`作为输出路径。
2. rd.break模式下默认/sysroot为只读状态，未执行remount重新挂载为可写时，无法修改任何系统文件。
3. chroot修复时遗漏挂载/proc、/sys、/dev三个虚拟文件系统，会导致后续grub重装、密码修改等操作执行失败。
4. 直接修改/etc/sysctl.conf主文件容易被系统包更新覆盖，自定义参数应统一放在/etc/sysctl.d下的独立文件中。
5. 单用户模式默认未开启SELinux上下文重置，修改系统关键文件后未执行autorelabel，会导致重启后部分服务无法正常启动。

## ✅ 最佳实践

1. 修改GRUB内核参数前，先备份原有的/boot/grub2/grub.cfg文件，避免配置生成失败导致系统完全无法启动。
2. 优先根据故障严重程度选择救援模式：普通配置错误用单用户模式，initramfs加载阶段故障用rd.break，文件系统严重损坏时再使用Live介质chroot。
3. chroot修复完成后，先执行两次exit退出chroot与挂载环境，再执行umount /mnt/sysimage/*卸载所有分区，避免直接重启导致文件系统元数据损坏。
4. 新增自定义sysctl参数时，配置文件命名以数字开头，数字越大加载优先级越高，避免被低优先级的系统默认配置覆盖。
5. 所有救援操作前，先通过只读方式挂载根分区，执行fsck检查文件系统完整性，确认无严重块损坏后再进行可写挂载修改。

## 🔗 关联笔记

- [[Linux启动流程与GRUB]]
- [[文件权限属主与ACL]]
- [[用户组与sudo权限提升]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
