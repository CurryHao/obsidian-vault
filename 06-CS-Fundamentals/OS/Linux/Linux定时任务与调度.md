---
tags: [linux, cron, systemd, scheduling, automation]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: Linux定时任务与调度.md
---

# Linux定时任务与调度

## 📌 一句话总结

> 本文系统梳理 Linux 生态下 cron、crontab、anacron、at、systemd timer 等定时调度机制的语法、目录差异、适用边界，同时覆盖环境变量陷阱、日志排查与常见故障定位方法，帮助开发者在不同场景下选择稳定可靠的定时任务方案。

## 🎯 核心概念

### 1. cron 与 crontab 字段语法

crontab 是 cron 调度器的配置入口，每条规则由 5 个时间字段 + 执行命令组成，支持通配符、步长、列表与范围写法。

| 字段位置 | 含义 | 合法取值范围 |
| --- | --- | --- |
| 第1位 | 分钟 | 0–59 |
| 第2位 | 小时 | 0–23 |
| 第3位 | 日期 | 1–31 |
| 第4位 | 月份 | 1–12 |
| 第5位 | 星期 | 0–7（0和7均为周日） |

```bash
# 每天凌晨2点10分执行备份脚本
10 2 * * * /opt/backup.sh

# 每2小时执行一次健康检查
0 */2 * * * /opt/health_check.sh

# 每周一到周五的9点和18点执行报表生成
0 9,18 * * 1-5 /opt/report.sh
```

### 2. /etc/cron.d、cron.daily 与用户 crontab 的差异

三者属于不同层级的定时任务入口，权限、执行时机和适用场景有明确区别。

| 类型 | 配置位置 | 执行身份 | 触发逻辑 |
| --- | --- | --- | --- |
| 用户 crontab | /var/spool/cron/用户名 | 对应用户身份 | 由 crontab -e 管理，时间精确到分钟 |
| /etc/cron.d | /etc/cron.d/自定义文件 | 支持指定用户 | 系统级托管，适合打包部署的定时规则 |
| cron.daily | /etc/cron.daily/脚本 | 默认 root 身份 | 按天批量执行，默认在凌晨特定时段运行 |

```bash
# 查看当前用户的 crontab 内容
crontab -l

# 编辑当前用户的 crontab
crontab -e
```

### 3. anacron 与 at 的适用场景

anacron 面向非7×24运行的主机，专门补跑错过的周期任务；at 面向一次性延迟任务，不做重复调度。

```bash
# 查看 anacron 全局配置，默认周期为天/周/月
cat /etc/anacrontab

# 30分钟后执行一次性导出任务
at now + 30 min <<EOF
/usr/bin/mysqldump -u root db > /data/backup.sql
EOF

# 列出当前待执行的 at 任务
atq
```

### 4. systemd timer 与 OnCalendar

systemd timer 是现代发行版推荐的调度方案，通过 unit 文件实现定时触发，支持更灵活的时间语法和依赖控制。

```ini
# 示例：backup.timer
[Unit]
Description=Daily backup timer

[Timer]
OnCalendar=daily
Persistent=true
Unit=backup.service

[Install]
WantedBy=timers.target
```

常用 OnCalendar 写法示例：`Mon-Fri *-*-* 09:00:00` 表示工作日9点执行，`*-*-* 02/04:00:00` 表示从2点开始每4小时执行一次。

## ⚠️ 易错点与限制

- crontab 默认 PATH 仅包含 `/usr/bin:/bin`，直接写相对路径的命令大概率找不到执行文件，容易出现脚本手动执行正常、定时执行失败的问题。
- 日期和星期字段同时指定时，不是“且”逻辑而是“或”逻辑，只要其中一个条件满足就会触发任务，容易导致任务执行频率超出预期。
- anacron 没有分钟级调度能力，最小粒度为天，无法替代高频分钟级 cron 任务。
- systemd timer 中 Persistent 参数未开启时，如果主机在定时点处于关机状态，错过的任务不会自动补跑。
- crontab 中命令包含 % 符号时必须转义，否则会被识别为换行分隔符，导致命令执行异常。

## ✅ 最佳实践

- 所有定时任务中的命令、脚本、依赖文件全部写绝对路径，同时在脚本头部显式声明 PATH 环境变量，彻底规避路径陷阱。
- 定时任务默认标准输出和错误输出重定向到指定日志文件，追加输出内容而非直接覆盖，便于后续回溯执行细节。
- 重要定时任务配置执行锁，使用 flock 或文件锁防止上一轮任务未结束时新一轮任务重复拉起，避免资源冲突。
- 优先使用 systemd timer 托管长期运行的服务类定时任务，依托 systemd 自带的重启、日志和依赖管理能力提升稳定性。
- 定期通过 `journalctl -u cron` 和 `/var/log/cron` 检查定时任务执行日志，提前发现静默失败的异常任务。

## 🔗 关联笔记

- [[systemd服务管理]]
- [[Bash脚本基础与健壮性]]
- [[日志体系与journalctl]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
