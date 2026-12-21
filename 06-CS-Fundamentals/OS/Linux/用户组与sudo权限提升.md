---
tags: [linux, user, group, sudo, sudoers, security]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-03
updated: 2026-11-03
status: 🟡 学习中
source: 用户组与sudo权限提升.md
---

# 用户组与sudo权限提升

## 📌 一句话总结

> Linux 用户组与 sudo 权限体系通过 passwd/shadow/group 三个核心文件完成身份存储，配合用户/组管理命令实现主附加组的权限隔离，再通过 sudoers 规则实现最小化权限提升，是替代直接 root 登录、避免系统权限失控的核心安全机制。

## 🎯 核心概念

### 1. 三大核心身份配置文件

三个文件共同构成 Linux 系统的用户与组身份基础存储，关键信息如下：

| 文件路径 | 核心作用 | 关键字段示例说明 |
| --- | --- | --- |
| /etc/passwd | 存储所有用户的基础身份信息 | 每行格式为 `用户名:x:UID:GID:注释:家目录:登录Shell`，UID 为0的用户默认拥有root权限 |
| /etc/shadow | 存储用户加密密码与过期策略 | 仅root可读，第二字段为SHA-512等哈希加密后的密码，禁止明文存储密码 |
| /etc/group | 存储用户组的基础信息 | 每行格式为 `组名:x:GID:附加组成员列表`，多个附加组用户用逗号分隔 |

基础查看命令示例：

```bash
# 查看当前用户的passwd记录
grep $(whoami) /etc/passwd
# 查看当前用户所属的所有组
groups $(whoami)
```

### 2. 用户与组管理基础命令

日常运维中用于新增、修改、删除用户和组的核心命令，覆盖常见操作场景：

```bash
# 新增用户dev，指定主组为devgroup，家目录为/opt/dev
useradd -m -d /opt/dev -g devgroup dev
# 新增运营组opgroup
groupadd opgroup
# 将用户dev追加到opgroup附加组，不覆盖原有附加组
usermod -aG opgroup dev
# 完全删除用户dev及其家目录和邮件缓存
userdel -r dev
```

### 3. 主组与附加组的区别

每个用户有且仅有一个主组，用户创建文件时，文件的默认所属组就是当前用户的主组；附加组是用户额外加入的权限组，用于让用户获得多个组的资源访问权限，无需切换身份即可访问对应组授权的目录或文件。

示例场景：

- 用户dev的主组为devgroup，创建的代码文件默认属组为devgroup
- 将dev加入docker附加组后，dev无需sudo即可直接操作/var/run/docker.sock，避免频繁输入密码

### 4. su 与 sudo 的核心差异

两者均用于切换身份执行命令，但权限控制逻辑完全不同：

- su：需要知道目标用户的完整密码，直接切换到目标身份的完整环境，权限范围无任何限制，易造成密码泄露风险
- sudo：当前普通用户仅需输入自身密码（或配置免密），可被管理员精确限定仅能执行指定命令，全程可审计操作日志，不会泄露高权限账号密码

### 5. sudoers 配置与 visudo 机制

/etc/sudoers 是 sudo 的核心规则配置文件，直接编辑容易出现语法错误导致所有 sudo 权限失效，因此必须使用 visudo 命令编辑，该命令会自动进行语法校验，保存前会提示语法错误，避免配置文件损坏。 基础配置示例：

```bash
# 允许dev用户以root身份执行apt、systemctl命令，无需输入密码
dev ALL=(root) NOPASSWD: /usr/bin/apt, /usr/bin/systemctl
```

## ⚠️ 易错点与限制

1. 直接手动修改/etc/passwd文件的UID字段，容易导致已存在的用户文件权限不匹配，出现文件无法访问的问题，必须配套执行chown递归修正属主
2. sudo -i 会完整切换到root用户的家目录、环境变量与Shell配置，而非仅临时获取root权限，容易误执行root家目录下的危险脚本
3. 配置NOPASSWD时如果未精确限定命令路径，配置为`ALL=(ALL) NOPASSWD: ALL`会让用户直接获得完整root权限，完全失去权限隔离作用
4. 手动直接编辑/etc/sudoers文件，一旦出现语法错误保存退出后，所有用户的sudo操作都会直接报错，无法再用sudo修复配置
5. 把普通用户直接加入wheel或sudo系统组，未做命令范围限制，等同于给该用户开放了几乎全部的系统管理权限

## ✅ 最佳实践

1. 严格遵循最小权限原则，每一条sudo规则都精确指定允许执行的命令完整绝对路径，禁止使用ALL作为命令匹配项
2. 禁止开启root账号密码登录，在sshd_config中配置`PermitRootLogin no`，仅允许普通用户通过SSH密钥登录后，再通过sudo执行高权限操作
3. 所有sudo操作默认保留密码验证环节，仅对自动化运维账号在严格限定命令范围的前提下，才允许配置NOPASSWD规则
4. 定期通过`visudo -c`校验sudoers配置文件语法合法性，同时定期审计/var/log/auth.log下的sudo操作日志，及时发现异常权限调用
5. 新增用户时提前规划主组与附加组的权限边界，业务开发账号仅加入代码仓库、容器操作相关的附加组，不赋予多余的系统管理类附加组权限

## 🔗 关联笔记
- [[文件权限属主与ACL]]
- [[网络配置与连通性诊断]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
