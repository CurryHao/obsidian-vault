---
tags: [linux, install, cloud-init, uefi, provisioning]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: Linux系统安装与cloud-init.md
---

# Linux系统安装与cloud-init

## 📌 一句话总结

> 本文围绕 Linux 最小化系统安装、UEFI 引导分区配置、cloud-init 数据源与用户数据定义，完整覆盖首次启动初始化、镜像模板定制、批量自动化部署的全流程操作与排障要点，帮助实现可复用、可扩展的云主机标准化交付。

## 🎯 核心概念

### 1. 最小化安装与分区方案

最小化安装仅保留系统核心组件，可大幅减少冗余包、攻击面和镜像体积，是云环境部署的标准起点。推荐的通用分区方案如下：

| 分区路径 | 文件系统 | 推荐大小 | 作用说明 |
| --- | --- | --- | --- |
| /boot/efi | vfat | 512MB | UEFI 模式引导分区 |
| /boot | xfs/ext4 | 1GB | 内核与引导加载程序文件 |
| swap | swap | 内存≤16G 时配 4G，内存>16G 时配 2G | 内存溢出保护，云环境可按需关闭 |
| / | xfs | 剩余全部空间 | 根分区，承载系统与大部分业务数据 |

Kickstart 最小化分区配置示例：

```ks
install
text
url --url="https://mirrors.aliyun.com/centos/9-stream/BaseOS/x86_64/os/"
lang zh_CN.UTF-8
keyboard --vckeymap=cn --xlayouts='cn'
timezone Asia/Shanghai --isUtc
clearpart --all --initlabel
part /boot/efi --fstype="efi" --size=512
part /boot --fstype="xfs" --size=1024
part swap --recommended
part / --fstype="xfs" --grow --size=1
%packages
@^minimal-environment
firewalld
vim
%end
```

### 2. UEFI 与引导分区

UEFI 模式下系统不再依赖传统 MBR 引导扇区，必须独立划分 EFI 系统分区，部分发行版还会要求单独的 /boot 分区存放内核。制作支持 UEFI 启动的安装 U 盘时，需确保镜像本身启用了 EFI 引导标识，否则物理机或云实例将无法从该介质启动。 查看当前系统引导模式的命令：

```bash
# 检查是否为 UEFI 启动
[ -d /sys/firmware/efi ] && echo "当前为 UEFI 模式" || echo "当前为 Legacy BIOS 模式"
```

### 3. cloud-init 的 datasource 与 user-data

datasource 是 cloud-init 获取元数据和用户自定义配置的来源，常见类型包括 NoCloud、OpenStack、ConfigDrive、AWS EC2 等，其中 NoCloud 无需云平台支持，可直接通过挂载 iso 镜像注入配置，非常适合本地测试和私有云场景。 典型 user-data 配置示例：

```yaml
#cloud-config
hostname: cloud-template-01
timezone: Asia/Shanghai
users:
  - name: cloudadmin
    groups: wheel
    sudo: ['ALL=(ALL) NOPASSWD:ALL']
    ssh-authorized-keys:
      - ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQ...
packages:
  - nginx
  - git
runcmd:
  - systemctl enable --now nginx
  - echo "Cloud-init 初始化完成" > /var/lib/cloud/init-finished
```

### 4. 首次启动初始化

cloud-init 服务默认在系统进入 multi-user 目标前执行，会自动完成主机名设置、用户创建、SSH 密钥注入、软件包安装等操作，执行完成后会将状态标记写入 `/var/lib/cloud/instance` 目录，避免重复执行初始化逻辑。 查看首次启动初始化完整日志的命令：

```bash
# 查看 cloud-init 执行全日志
cat /var/log/cloud-init.log
# 查看初始化执行状态
cloud-init status --long
```

### 5. 镜像定制与模板化

完成基础系统安装后，需要清理系统的唯一性标识，将其转化为可重复部署的通用模板，避免后续批量生成的实例出现主机名冲突、SSH 密钥重复等问题。 模板清理关键命令：

```bash
# 清理旧的主机名和 hosts 记录
sed -i '/^HOSTNAME/d' /etc/sysconfig/network
truncate -s 0 /etc/hostname
# 清理原有 SSH 主机密钥
rm -f /etc/ssh/ssh_host_*
# 清理 cloud-init 执行缓存
cloud-init clean --logs
# 清空系统日志和历史命令
truncate -s 0 /var/log/messages /var/log/secure
history -c
```

## ⚠️ 易错点与限制

- 在 UEFI 模式下手动删除 /boot/efi 分区内的引导文件，会直接导致系统下次启动失败，无法进入救援模式自动修复。
- 部分轻量云平台的 datasource 配置优先级错误，会导致 cloud-init 优先匹配本地无效数据源，无法拉取平台下发的元数据。
- user-data 内容超过 64KB 时，部分旧版本 cloud-init 会出现截断问题，导致后半段自定义脚本完全不执行。
- 模板制作前没有执行 `cloud-init clean`，会导致后续所有新实例复用第一次初始化的主机名和用户配置，无法完成个性化初始化。
- XFS 文件系统的根分区在没有开启 `growpart` 模块的情况下，即使云平台调整了磁盘大小，系统内也无法自动扩容到目标容量。

## ✅ 最佳实践

- 制作通用模板时，直接将 cloud-init 的默认 datasource 列表限制为业务实际使用的类型，避免启动时无效扫描多个数据源，大幅缩短初始化耗时。
- 在 user-data 中优先使用 cloud-init 内置模块完成配置，不要大量自定义 runcmd 脚本，配置可读性和可维护性会显著提升。
- 模板制作完成后，先在本地使用 NoCloud 模式挂载 iso 镜像测试初始化流程，确认所有配置项生效后再上传到云平台作为正式模板。
- 批量部署前统一在模板内关闭 swap 分区，同时开启 firewalld 基础防护，避免批量实例出现性能抖动和基础安全漏洞。
- 部署排障时优先执行 `cloud-init analyze show` 查看各阶段耗时明细，快速定位是数据源拉取失败还是自定义脚本执行报错，大幅降低排查时间。

## 🔗 关联笔记

- [[Linux启动流程与GRUB]]
- [[磁盘文件系统与容量管理]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
- [[_Linux工程化与效率大纲|Linux 工程化与效率 专题大纲]]
