---
tags: [linux, security, selinux, apparmor, audit]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: Linux安全加固.md
---

# Linux安全加固

## 📌 一句话总结

> Linux安全加固通过收敛攻击面、强化强制访问控制、全链路审计追踪、收缩特权边界、收紧认证流程并结合持续补丁与基线校验，系统性降低未授权访问、权限逃逸与入侵驻留的风险。

## 🎯 核心概念

### 1. 最小权限与攻击面收敛

核心原则是默认关闭所有不必要服务、端口与账号，仅授予业务运行必需的最小权限，从源头减少可被利用的入口。

| 收敛维度 | 操作方式 | 预期效果 |
| --- | --- | --- |
| 系统服务 | 禁用非必要systemd服务，如`postfix`、`avahi-daemon` | 减少后台进程暴露点 |
| 监听端口 | 使用ss命令核查，关闭业务无关TCP/UDP监听 | 缩小网络攻击面 |
| 账号管理 | 删除闲置账号，锁定长期未使用账号 | 降低暴力破解可能性 |
| 文件权限 | 目录权限默认不高于755，敏感文件如/etc/shadow设为600 | 防止越权读取敏感信息 |

### 2. SELinux 与 AppArmor 强制访问控制

SELinux 是 RHEL 系发行版默认集成的强制访问控制模块，三种运行模式直接决定其防护强度；AppArmor 是 Debian/Ubuntu 系主流实现，通过配置文件定义进程可访问的资源边界。

```bash
# 查看当前SELinux运行模式
sestatus

# 临时切换为强制 enforcing 模式
setenforce 1

# 永久修改SELinux模式，编辑/etc/selinux/config设置
SELINUX=enforcing
```

### 3. auditd 审计规则配置

auditd 是 Linux 原生的用户空间审计框架，可记录文件访问、系统调用、用户行为等全链路操作，为入侵溯源提供核心依据。

```bash
# 监控/etc/sudoers文件的所有修改操作
-w /etc/sudoers -p rwxa -k sudoers_modify

# 监控passwd命令相关的权限变更操作
-a always,exit -F path=/usr/bin/passwd -F perm=x -k passwd_audit

# 查看已加载的审计规则与最近审计日志
auditctl -l
ausearch -m avc -ts recent
```

### 4. 文件 capabilities 与 setuid 风险管控

传统setuid二进制文件会授予普通用户进程完全的root权限，存在极高的权限逃逸风险；capabilities将root权限拆分为多个细粒度子集，可实现最小特权的精准分配。

```bash
# 排查系统中所有setuid根权限文件
find / -perm -4000 -type f 2>/dev/null

# 给ping命令仅授予原始套接字权限，替代传统setuid配置
setcap cap_net_raw+ep /usr/bin/ping

# 验证文件当前的capabilities配置
getcap /usr/bin/ping
```

### 5. PAM 认证流程加固

PAM 是Linux可插拔认证模块，接管了几乎所有本地与远程登录的认证校验逻辑，通过修改对应模块配置可大幅提升身份认证的安全强度。

```ini
# /etc/pam.d/sshd 中配置密码复杂度校验
auth required pam_pwquality.so retry=3 minlen=10 difok=3 ucredit=-1 lcredit=-1 dcredit=-1

# 配置失败登录锁定策略，5次失败后锁定300秒
auth required pam_faillock.so preauth silent audit deny=5 unlock_time=300
```

## ⚠️ 易错点与限制

- 直接将SELinux从disabled切换为enforcing后重启系统，未提前排查业务依赖的SELinux上下文规则，会直接导致服务启动失败。
- auditd规则配置过多过细，未做日志轮转上限限制，短时间内会生成大量审计日志，快速占满系统分区引发业务中断。
- 盲目批量删除所有setuid文件，会导致ping、su等基础系统工具无法正常运行，破坏基础系统可用性。
- 直接修改PAM配置文件后未保留可用远程会话，一旦配置错误会直接把所有用户锁在系统外，无法登录修复。
- 把AppArmor的enforce模式直接套用到所有自定义业务进程，未提前在complain模式下调试规则，会直接拦截业务正常请求。

## ✅ 最佳实践

- 上线前先将SELinux/AppArmor切换到permissive/complain模式运行3-7天，通过审计日志收集所有合法访问行为，补全规则后再开启强制模式。
- auditd配置文件中设置`max_log_file = 20`、`num_logs = 5`，同时配置远程日志服务器，避免本地日志被篡改或占满磁盘。
- 每季度执行一次全系统setuid/setgid文件巡检，移除业务完全不需要的特权文件，用细粒度capabilities替代剩余的全局root授权。
- 修改PAM配置时，保持一个活跃的本地控制台会话不退出，验证远程登录完全正常后再关闭会话，避免配置失误导致完全锁机。
- 加固完成后执行完整回归验证：覆盖服务可用性、远程登录权限、特权命令执行、审计日志生成四个核心场景，确认加固规则未引入业务阻断。

## 🔗 关联笔记

- [[文件权限属主与ACL]]
- [[用户组与sudo权限提升]]
- [[SSH与远程运维]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
