---
tags: [linux, log, journalctl, rsyslog, logrotate, troubleshooting]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-03
updated: 2026-11-03
status: 🟡 学习中
source: 日志体系与journalctl.md
---

# 日志体系与journalctl

## 📌 一句话总结

> 现代Linux日志体系由传统rsyslog写入/var/log分类文件、systemd-journald做结构化索引共同构成，掌握journalctl的过滤语法、rsyslog规则与logrotate轮转，能快速定位90%以上的系统与服务故障。

## 🎯 核心概念

### 1. /var/log 核心分类与分工

传统Linux日志默认落地在/var/log目录下，三个最核心的日志文件分工明确，日常排查故障优先从这里切入：

| 日志文件 | 核心内容 | 典型排查场景 |
| --- | --- | --- |
| /var/log/syslog | 全局系统通用日志，不含专属分类的常规消息 | 系统启动后非内核的常规异常、定时任务执行报错 |
| /var/log/auth.log | 所有认证、授权相关的操作记录 | SSH登录暴力破解、sudo提权失败、权限篡改行为审计 |
| /var/log/messages | 内核相关消息与系统关键进程的通知 | 硬件IO错误、内核模块加载失败、文件系统异常 |

### 2. rsyslog 基础配置规则

rsyslog是多数发行版默认的传统日志采集服务，主配置文件路径为`/etc/rsyslog.conf`，自定义规则可放在`/etc/rsyslog.d/`目录下。最核心的配置语法为「日志级别.动作 落地路径」，示例配置如下：

```ini
# 把info级别以上、排除debug的所有非认证日志写入syslog
*.info;mail.none;authpriv.none;cron.none    /var/log/syslog
# 所有认证相关的日志单独写入auth.log
authpriv.*                                  /var/log/auth.log
# 内核关键消息写入messages
kern.*                                      /var/log/messages
```

修改配置后执行`systemctl restart rsyslog`即可生效，新生成的日志会按规则写入对应文件。

### 3. journald 与 journalctl 常用指令

systemd-journald是随systemd默认部署的结构化日志服务，所有被systemd管理的服务日志都会被它统一采集，无需额外配置。三个最高频的指令用法如下：

```bash
# -u 筛选指定服务的全量日志，比如查看nginx服务的所有记录
journalctl -u nginx.service
# -f 实时跟踪日志输出，替代传统tail -f的用法，服务重启也不会断流
journalctl -u nginx.service -f
# --since 按时间范围过滤，仅查看近1小时的服务日志
journalctl -u nginx.service --since "1 hour ago"
```

### 4. 日志级别与检索过滤

所有系统日志统一遵循8级标准优先级，从高到低依次为：emerg(0)、alert(1)、crit(2)、err(3)、warning(4)、notice(5)、info(6)、debug(7)。 除了时间过滤，journalctl还支持关键字快速检索，无需grep遍历全量文本：

```bash
# 筛选err级别及以上的所有系统日志
journalctl -p err
# 直接检索包含"error"关键字的全量日志，比grep遍历速度快3-5倍
journalctl -g "error"
```

### 5. logrotate 日志轮转机制

日志文件不会无限膨胀，logrotate是默认的日志轮转工具，通过压缩旧日志、删除超期归档避免磁盘占满。针对/var/log/messages的默认轮转配置示例如下：

```conf
/var/log/messages {
    daily           # 每天执行一次轮转
    rotate 7        # 最多保留7份历史归档
    compress        # 对旧日志启用gzip压缩
    missingok       # 日志文件不存在时不报错
    postrotate
        /usr/bin/systemctl reload rsyslog > /dev/null 2>&1 || true
    endscript
}
```

## ⚠️ 易错点与限制

1. 只看/var/log/messages排查所有故障：认证失败、应用自定义分类的日志根本不会写入messages，只会遗漏关键线索。
2. 默认journal日志不持久化：默认配置下journald的日志仅存在内存中，系统重启后所有历史日志会被清空，无法排查重启前的故障。
3. 混淆rsyslog与journald的采集范围：rsyslog只负责写入传统文本日志，journalctl读取的是journald的结构化索引，二者的日志保留周期、存储路径完全独立。
4. 直接用vim打开超大日志文件：超过2GB的日志文件直接打开会占用大量内存，还可能触发会话卡顿，应优先用journalctl过滤或者less分段查看。

## ✅ 最佳实践

1. 开启journal持久化：创建`/var/log/journal`目录，修改journald配置`Storage=persistent`，设置最大占用空间不超过磁盘的10%，重启服务后日志重启也不会丢失。
2. 排查故障的固定顺序：先`journalctl -u 目标服务名`定位服务专属日志，再用`--since`缩小时间范围，最后去/var/log下的对应分类文件补充审计。
3. 自定义服务日志规则：如果是自研systemd托管服务，不要自己写文件落地日志，直接输出到stdout/stderr，由journald统一采集，天然支持结构化过滤。
4. 定期验证轮转规则：修改完logrotate配置后，执行`logrotate -d /etc/logrotate.conf`做干运行校验，避免配置错误导致日志文件永远不轮转。

## 🔗 关联笔记
- [[systemd服务管理]]
- [[进程信号与作业控制]]
- [[性能监控与瓶颈定位]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
