---
tags: [linux, virtualization, kvm, libvirt, qemu]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: Linux虚拟化基础.md
---

# Linux虚拟化基础

## 📌 一句话总结

> Linux虚拟化基础笔记系统梳理了KVM/QEMU核心架构、libvirt管理工具、虚拟机创建流程、网络与存储配置、快照克隆操作及性能优化要点，是快速上手Linux虚拟化环境搭建与运维的实操指南。

## 🎯 核心概念

### 1. KVM/QEMU 架构

KVM是Linux内核级虚拟化模块，将CPU扩展为虚拟化能力，直接在宿主机内核层运行虚拟机指令；QEMU作为用户态模拟器，负责模拟虚拟机的外设硬件。二者结合后，虚拟机的CPU指令直接由KVM通过硬件加速执行，外设IO请求由QEMU处理，兼顾性能与硬件兼容性。

| 组件 | 运行层级 | 核心作用 |
| --- | --- | --- |
| KVM | 内核态 | 提供硬件虚拟化支持，创建虚拟机执行上下文 |
| QEMU | 用户态 | 模拟网卡、磁盘、显卡等外设，处理IO请求 |

### 2. libvirt 与 virsh

libvirt是一套通用的虚拟化管理API与守护进程，统一封装了KVM、Xen等多种虚拟化后端的操作接口；virsh是基于libvirt的命令行管理工具，可实现虚拟机全生命周期管理。

```bash
# 安装libvirt并启动服务
yum install libvirt virt-install qemu-kvm -y
systemctl enable --now libvirtd

# 查看当前节点虚拟化能力
virsh nodeinfo
virsh list --all
```

### 3. 虚拟机创建、网络与存储

virt-install是自动化创建虚拟机的命令行工具，可快速指定资源、网络、存储参数完成部署；虚拟化网络分为桥接与NAT两种典型模式，桥接模式让虚拟机直接接入物理局域网，NAT模式让虚拟机通过宿主机共享访问外部网络；存储池用于统一管理虚拟化存储资源，常用磁盘格式包含raw与qcow2。

```bash
# 桥接模式创建虚拟机示例
virt-install \
--name centos7-test \
--memory 4096 --vcpus 2 \
--location /iso/CentOS-7-x86_64.iso \
--disk path=/var/lib/libvirt/images/centos7.qcow2,size=20,format=qcow2 \
--network bridge=br0 \
--graphics vnc,password=test123 \
--console pty,target_type=serial
```

| 磁盘格式 | 特点 | 适用场景 |
| --- | --- | --- |
| raw | 性能高、结构简单，不支持快照精简 | 高IO性能需求的生产业务虚拟机 |
| qcow2 | 支持精简置备、内部快照，占用空间随写入增长 | 测试环境、需要频繁快照的通用虚拟机 |

### 4. 快照与克隆

快照用于保存虚拟机某一时刻的完整状态，包含磁盘数据与运行内存状态；克隆可基于已有虚拟机快速生成配置一致的新虚拟机，大幅减少重复部署时间。

```bash
# 创建、恢复、删除虚拟机磁盘快照
virsh snapshot-create-as --domain centos7-test --name snap01 --description "init install"
virsh snapshot-revert --domain centos7-test --snapshotname snap01
virsh snapshot-delete --domain centos7-test --snapshotname snap01

# 基于已有虚拟机生成完整克隆
virt-clone --original centos7-test --name centos7-clone --file /var/lib/libvirt/images/clone.img
```

### 5. 虚拟化性能与嵌套虚拟化

嵌套虚拟化指在虚拟机内部再次开启硬件虚拟化能力，可在云环境中二次部署虚拟化集群，用于测试虚拟化相关功能。优化虚拟化性能的核心是减少宿主机与虚拟机之间的上下文切换，优先使用半虚拟化驱动替代全模拟外设。

```bash
# 开启宿主机嵌套虚拟化支持
modprobe kvm_intel nested=1
echo "options kvm_intel nested=1" >> /etc/modprobe.d/kvm.conf
# 验证嵌套开启状态
cat /sys/module/kvm_intel/parameters/nested
```

## ⚠️ 易错点与限制

1. 未开启BIOS/UEFI中的Intel VT-x或AMD-V硬件虚拟化扩展，直接启动KVM会报错，无法创建任何虚拟机。
2. 桥接网络配置错误时直接重启网络服务，会导致宿主机远程连接中断，需提前在本地控制台或带外管理环境下操作。
3. 使用raw格式磁盘时无法创建qcow2格式的内部快照，强行执行快照命令会直接抛出参数不支持的错误。
4. 嵌套虚拟化开启后宿主机CPU调度开销会明显上升，不建议在高负载生产业务宿主机上随意开启该功能。
5. 对运行中的虚拟机执行内存快照时，若虚拟机正在进行大量IO写入，快照文件可能出现数据不一致的问题。

## ✅ 最佳实践

1. 生产环境统一使用桥接网络部署业务虚拟机，避免NAT模式下端口转发配置复杂、外部无法直接访问的问题。
2. 虚拟机磁盘优先选择qcow2格式，日常测试环境使用精简置备，生产环境提前预分配全部磁盘空间避免运行中空间不足。
3. 执行虚拟机快照前先暂停关键业务写入，快照完成后及时记录快照版本信息，避免快照堆积占用大量宿主机存储空间。
4. 所有虚拟机的vCPU拓扑绑定到宿主机物理CPU核心上，开启CPU大页分配，可大幅降低虚拟化上下文切换带来的性能损耗。
5. 定期清理过期的虚拟机快照与孤立磁盘文件，统一通过libvirt存储池管理所有虚拟化存储资源，避免零散文件造成磁盘空间混乱。

## 🔗 关联笔记

- [[容器与隔离基础]]
- [[网络配置与连通性诊断]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
- [[_Linux工程化与效率大纲|Linux 工程化与效率 专题大纲]]
