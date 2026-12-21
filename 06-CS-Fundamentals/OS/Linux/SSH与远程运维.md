---
tags: [linux, ssh, security, remote, rsync]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: SSH与远程运维.md
---

# SSH与远程运维

## 📌 一句话总结

> SSH 与远程运维笔记系统梳理密钥认证、sshd 加固、文件传输、端口转发、代理管理及常见故障排查，覆盖日常远程操作的安全配置与效率优化全流程。

## 🎯 核心概念

### 1. 密钥登录与 known_hosts

SSH 密钥登录通过非对称加密替代密码认证，大幅降低暴力破解风险，known_hosts 文件则用于记录已认证服务器的主机公钥，防范中间人攻击。

```bash
# 生成 RSA 4096 位密钥对
ssh-keygen -t rsa -b 4096 -C "ops@workstation" -f ~/.ssh/id_rsa_ops
# 推送公钥到目标服务器
ssh-copy-id -i ~/.ssh/id_rsa_ops.pub root@192.168.1.100
# 手动添加新主机公钥到 known_hosts
ssh-keyscan 192.168.1.100 >> ~/.ssh/known_hosts
```

| 场景 | 处理方式 |
| --- | --- |
| 服务器重装后公钥变更 | 删除对应行 `ssh-keygen -R 192.168.1.100` 后重新连接 |
| 临时信任陌生主机 | 首次连接时手动确认指纹哈希，避免自动跳过校验 |
| 禁用主机密钥检查（仅测试环境） | 追加参数 `-o StrictHostKeyChecking=no` |

### 2. sshd_config 常用加固项

通过修改 SSH 服务端配置文件 `/etc/ssh/sshd_config`，可从根源提升远程访问安全性，修改后需重启 sshd 服务生效。

```ini
# 禁用密码登录，强制使用密钥认证
PasswordAuthentication no
# 禁止 root 用户直接登录
PermitRootLogin no
# 仅允许指定用户通过 SSH 访问
AllowUsers alice bob ops
# 启用公钥认证
PubkeyAuthentication yes
# 禁用空密码用户登录
PermitEmptyPasswords no
```

```bash
# 重启 sshd 服务（CentOS/Ubuntu 通用）
systemctl restart sshd
```

### 3. scp 与 rsync 选择

二者均支持基于 SSH 的远程文件传输，适用场景存在明确差异。

| 特性 | scp | rsync |
| --- | --- | --- |
| 增量同步 | 不支持，全量覆盖 | 支持，仅传输变更部分 |
| 断点续传 | 默认不支持 | 支持，加 `--partial` 参数 |
| 保留权限/时间戳 | 需加 `-p` 参数 | 默认支持完整保留属性 |
| 传输大目录效率 | 较低 | 高，适合定期同步备份 |

```bash
# scp 本地文件推送到远程服务器
scp /data/report.log ops@192.168.1.100:/var/log/
# rsync 拉取远程目录增量同步到本地
rsync -avz --progress ops@192.168.1.100:/data/backup/ /local/backup/
```

### 4. 三类端口转发与跳板机

端口转发可基于 SSH 隧道实现安全的跨网访问，跳板机场景下无需暴露内网主机公网端口。

```bash
# 本地端口转发：将本地 8080 映射到远程内网 192.168.2.20:80
ssh -L 8080:192.168.2.20:80 ops@192.168.1.100
# 远程端口转发：将远程服务器 9000 端口映射到本地 3000 服务
ssh -R 9000:127.0.0.1:3000 ops@public-server.com
# 动态端口转发：本地 1080 作为 SOCKS5 代理，走远程 SSH 出口
ssh -D 1080 ops@192.168.1.100
# 直连跳板机后的内网主机
ssh -J ops@jumper-server:2222 inner-user@192.168.10.50
```

### 5. ssh-agent 与多主机配置

ssh-agent 可缓存解密后的私钥，避免频繁输入密钥密码，结合 `~/.ssh/config` 可实现多主机免配置快速连接。

```bash
# 启动 ssh-agent 后台进程
eval "$(ssh-agent -s)"
# 将私钥添加到 agent 缓存
ssh-add ~/.ssh/id_rsa_ops
```

```ssh-config
Host jumper
  HostName 10.0.0.10
  Port 2222
  User ops
  IdentityFile ~/.ssh/id_rsa_jumper

Host inner-app
  HostName 192.168.20.15
  User appuser
  IdentityFile ~/.ssh/id_rsa_inner
  ProxyJump jumper
```

## ⚠️ 易错点与限制

- 直接修改 sshd_config 后未做配置语法校验，直接重启服务可能导致 SSH 服务中断，彻底失去远程连接能力。
- known_hosts 校验失败时直接全局关闭 StrictHostKeyChecking，长期运行会完全失去中间人攻击防护能力。
- 使用 rsync 同步时源目录末尾漏加斜杠，会在目标路径下额外创建一层同名子目录，破坏原有目录结构。
- PermitRootLogin 设为 without-password 时，仍允许 root 通过密钥登录，并非完全禁止 root 访问，容易被忽略。
- 端口转发时绑定 0.0.0.0 未配置 GatewayPorts yes，外部主机无法访问转发后的端口。
- ssh-agent 仅在当前终端会话生效，新开终端或重启后缓存的私钥会自动清空，不会永久保留。

## ✅ 最佳实践

- 修改 sshd 配置后先执行 `sshd -t` 校验语法，再通过当前连接不中断的方式重启服务，避免远程失联。
- 生产环境所有 SSH 私钥必须设置强密码，配合 ssh-agent 缓存，兼顾密钥安全和操作便捷性。
- 定期清理 ~/.ssh/known_hosts 中的过期主机条目，避免公钥指纹冲突导致正常连接被拦截。
- 大文件传输和目录同步统一使用 rsync，搭配 --delete 参数实现两端目录镜像，避免遗留冗余文件。
- 多主机场景全部通过 ~/.ssh/config 管理连接参数，统一私钥路径、用户名和跳板规则，减少重复输入错误。
- 排查 SSH 故障时优先加 -v 参数开启详细日志输出，可直接定位到密钥匹配、认证协商、连接超时的具体环节。

## 🔗 关联笔记

- [[网络配置与连通性诊断]]
- [[用户组与sudo权限提升]]
- [[文件权限属主与ACL]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
