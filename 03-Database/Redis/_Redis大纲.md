---
tags: [MOC, redis, database, cache, outline]
category: 03-Database/Redis
created: 2026-11-09
updated: 2026-11-09
---

# Redis 学习大纲

> 定位：面向有后端开发基础、希望系统掌握 Redis 的工程师。覆盖核心原理与数据结构、持久化、高可用与集群、缓存设计、分布式应用、性能排障、运维安全与选型边界。难度标注：入门 = 建立概念与基本操作；中级 = 能独立配置与排障；高级 = 理解设计取舍与生产架构决策。时长为净学习时间（含动手实践），总计约 **116 小时**。
>
> 关联：[[HOME|🏠 知识库首页]]、[[_DevOps大纲|🚀 DevOps 学习大纲]]

## 学习总览

| 部分 | 主题 | 时长 |
|---|---|---|
| 一 | 核心原理与数据结构 | 18h |
| 二 | 持久化 | 10h |
| 三 | 高可用、集群与容灾 | 22h |
| 四 | 缓存设计与数据库一致性 | 10h |
| 五 | 高可用集群运维与选型 | 14h |
| 六 | 分布式应用 | 16h |
| 七 | 稳定性工程 | 16h |
| 八 | 安全、进阶与边界 | 10h |
| **合计** |  | **116h** |

## 设计说明

- **版本与生态**：补 Redis 7.x 的 Redis Functions、Multi-Part AOF、listpack 全面替代 ziplist、Sharded Pub/Sub、Hash 字段级过期，以及 8.x 许可证与 Valkey 分叉的选型背景。
- **服务端协同**：补客户端缓存（`CLIENT TRACKING`、RESP3 失效推送、RESP2 `REDIRECT`、`BCAST/PREFIX`），理解 Redis 不只是被动缓存。
- **高可用纵深**：补 Cluster reshrading 的 `MIGRATING/IMPORTING` 与 `ASK` 语义、跨机房容灾与双活的能力边界。
- **运维深水区**：补 THP 与 fork 延迟、内存碎片与 active-defrag、bigkey/hotkey 治理、Binlog CDC 最终一致性。
- **Streams 可靠性**：把 PEL 作为消费组可靠性的核心讲清（投递≠确认、`XCLAIM`、`min-idle-time`）。

## 第一部分：核心原理与数据结构（难度：入门→中级，约 18h）

| 模块 | 学习目标 | 核心知识点（命令/配置） | 动手实践 | 常见坑 | 难度/时长 |
|---|---|---|---|---|---|
| **1.1 单线程、IO 多路复用与 RESP** | 准确界定“单线程”边界，理解一次命令从 socket 到回复的完整路径 | epoll 事件循环；命令执行串行；bio 线程、AOF fsync 线程不占主线程；RESP 前缀长度编码；`io-threads` 只并行 syscall+parse 不并行执行 | 用 `nc`/`telnet` 手工发送 RESP；`strace -e epoll_wait,read,write` 跟踪 GET；`redis-benchmark` 对比 `io-threads` 开/关 | 以为整个进程只有一个线程；以为 `io-threads` 能让 `KEYS` 变快；主线程执行大集合全量命令阻塞全部客户端 | 入门 / 3h |
| **1.2 五种基本类型与扩展结构** | 按业务语义选型，掌握每种结构的复杂度边界 | String/Hash/List/Set/ZSet 命令族；Bitmap `SETBIT/BITCOUNT/BITFIELD`；HLL `PFADD/PFCOUNT/PFMERGE`（0.81% 误差）；GEO `GEOADD/GEOSEARCH`；Stream `XADD/XREAD` | Bitmap 签到 + `BITCOUNT`；HLL 估算 UV 对比精确 Set；ZSet 滑动窗口雏形 | 用 Set 做亿级 UV；HLL 用于计费；GEO 单位混淆；Stream 不用 `XACK` | 入门 / 4h |
| **1.3 底层编码：SDS/intset/listpack/quicklist/skiplist** | 用 `OBJECT ENCODING` 判断真实编码，预判操作代价 | SDS 预分配与二进制安全；intset 有序整数集；listpack 取消 `prevlen` 解决 ziplist 级联更新，7.0 全面替代；quicklist = listpack 节点双向链表；skiplist 范围与排名；7.x 配置项 `hash-max-listpack-entries/value`、`list-max-listpack-size`、`zset-max-listpack-entries/value` | 逐步写入触发 `listpack→hashtable`/`skiplist`；`MEMORY USAGE` 对比编码内存差；`OBJECT ENCODING` 观察 String `int→embstr→raw` | 只看类型名不看编码；listpack 阈值超限后单操作变重；7.x 仍沿用 `ziplist` 旧配置名 | 中级 / 4h |
| **1.4 过期删除与内存淘汰** | 理解过期不保证立即删除，`maxmemory` 淘汰有策略边界 | 惰性 + 定期抽样双策略；`maxmemory-policy` 八种取值；`volatile-*` 只淘汰有 TTL 的 key；`maxmemory-samples`；`OBJECT FREQ`（LFU） | 小 `maxmemory` 下分别测试 `noeviction`/`allkeys-lru`/`volatile-lru`；`INFO stats` 看 `evicted_keys` | 大量无 TTL key 配 `volatile-*`；`noeviction` 用于纯缓存导致写报错；依赖过期通知做精确业务 | 入门 / 3h |
| **1.5 7.x 数据结构与协议变化** | 知道 6→7 升级中数据结构层发生了什么，迁移时哪些配置/格式要改 | listpack 替代 ziplist 的配置重命名与语义等价；7.2 RDB 格式版本 11 与旧版不兼容；Sharded Pub/Sub；Stream 底层使用 listpack | 从 6.2 配置迁移到 7.x，逐一替换 `*-ziplist-*` 为 `*-listpack-*`；用 `DEBUG OBJECT` 观察编码差异 | 7.2 RDB 降级不可读；旧监控脚本按 `ziplist` 字段解析失败；忽略 Sharded Pub/Sub 在 Cluster 下的频道路由差异 | 中级 / 2h |
| **1.6 Streams 消费组与 PEL** | 掌握“可靠队列”的完整语义：投递 ≠ 确认，PEL 是可靠性的核心 | `XGROUP CREATE`、`XREADGROUP ... STREAMS s >`；消息投递即进入 PEL；`XACK` 移除；`XPENDING` 查看闲置/投递次数；`XCLAIM` 转移所有权，`min-idle-time` 控制抢占阈值；`XAUTOCLAIM`（6.2+）批量认领 | 消费者 A 读取后宕机，B 用 `XPENDING` 发现后 `XCLAIM` 接管；调整 `min-idle-time` 观察抢占行为；对比 `XREAD` 无消费组与 `XREADGROUP` 的 PEL 差异 | 不 `XACK` 导致 PEL 无限增长；`XCLAIM` 阈值为 0 导致频繁抢消息；把 Stream 当精确一次语义使用（Redis 至少一次） | 中级 / 3h |

## 第二部分：持久化（难度：中级，约 10h）

| 模块 | 学习目标 | 核心知识点 | 动手实践 | 常见坑 | 难度/时长 |
|---|---|---|---|---|---|
| **2.1 RDB 与 fork COW** | 理解 fork 的代价来自页表复制和 COW，能估算内存余量 | `BGSAVE`；`INFO stats` 的 `latest_fork_usec`；COW 在写密集时放大 RSS；`vm.overcommit_memory=1` 避免 fork 失败 | `BGSAVE` 期间持续写入，对比 `used_memory` 与 `used_memory_rss`；记录 `latest_fork_usec` | `maxmemory` 打满物理内存导致 fork OOM；overcommit 关闭时 fork 直接失败 | 中级 / 3h |
| **2.2 AOF、Multi-Part AOF 与混合持久化** | 掌握 7.0 AOF 重构后的文件结构与恢复语义 | `appendfsync always/everysec/no`；`auto-aof-rewrite-percentage`；7.0 `appendonlydir/` 下的 manifest + base RDB + incr AOF；重写不再依赖单一巨型 `aof_rewrite_buf`；`aof-use-rdb-preamble` | 7.x 实例观察 `appendonlydir` 文件轮转；`BGREWRITEAOF` 期间写入并观察 `aof_rewrite_buffer`；`redis-check-aof` 校验 | 用纯 AOF 工具解析 Multi-Part AOF；`appendfsync always` 延迟不可接受；AOF 重写磁盘不足 | 中级 / 4h |
| **2.3 持久化选型与恢复演练** | 能按 RPO 选择 RDB/AOF/混合，并定期做可恢复性验证 | 恢复优先级（AOF 开启时优先 AOF）；`redis-check-rdb`/`redis-check-aof`；备份需覆盖 `dump.rdb` 与 `appendonlydir` | 三种模式分别 `kill -9` 对比丢失量；在独立实例加载备份并抽样校验 | 备份从不恢复演练；只备 RDB 不备 AOF；7.2 RDB 格式与旧版不兼容导致恢复失败 | 中级 / 3h |

## 第三部分：高可用、集群与容灾（难度：中级→高级，约 22h）

| 模块 | 学习目标 | 核心知识点 | 动手实践 | 常见坑 | 难度/时长 |
|---|---|---|---|---|---|
| **3.1 主从复制** | 理解全量/增量切换条件与复制延迟的量化 | `PSYNC` + `repl_backlog`；`repl-backlog-size`（默认 1MB）；`INFO replication` 的 offset 差；`repl-diskless-sync` | 断从节点，调小 backlog 制造全量复制；用 offset 差观察延迟 | backlog 太小频繁全量；从节点 `read-only no` 写入分叉 | 中级 / 4h |
| **3.2 Sentinel** | 理解 sdown/odown、Raft 选举与故障转移的判定链 | `sentinel monitor ... <quorum>`；客观下线需 quorum；leader 选举；`+switch-master` | 3 Sentinel + 1 主 2 从，手动 `SHUTDOWN` 主；调 quorum 观察 | quorum 不合理无法 odown；客户端缓存旧主地址 | 中级 / 4h |
| **3.3 Cluster 分片与槽路由** | 掌握 16384 槽、Gossip、`MOVED`/`ASK` 语义 | `CLUSTER KEYSLOT/SLOTS/NODES`；`{hash tag}` 同槽；`CROSSSLOT` 限制；Cluster 总线端口 | 3 主 3 从搭建；`MGET` 跨槽报错并用 hash tag 修复 | 客户端不处理重定向；Gossip 端口未开放 | 中级 / 4h |
| **3.4 Cluster 扩缩容与 resharding** | 能安全执行扩缩容，理解迁移中的槽状态与客户端重定向 | `redis-cli --cluster reshard`；`CLUSTER SETSLOT` 的 `MIGRATING/IMPORTING`；迁移期间 `ASK`；降容先迁槽再删节点；迁移流量控制（低峰、限速） | 扩容新主并 reshard 部分槽；降容迁空一个主节点后删除；观察迁移期间客户端 `ASK` | 迁移中大批 key 导致阻塞；降容顺序错导致槽丢失；忽略迁移带宽对主节点延迟的影响 | 高级 / 5h |
| **3.5 跨机房容灾与双活** | 区分“主从异地”“Active-Active/CRDT”“客户端双写”的能力边界，不把异步复制当双活 | 原生主从为单向异步，跨机房 RPO > 0；Redis Enterprise Active-Active 基于 CRDT + Multi-Master Replication，按数据类型语义解决冲突，非简单 last-writer-wins；开源栈跨机房常见模式：同城主从 + 异地只读副本、单元化路由、业务层双写（需处理冲突） | 用 `WAIT` 观察跨节点同步副本数；画出一条“同城双活 + 异地灾备”的 RPO/RTO 链路图；评估当前业务是否真的需要双活写 | 把跨机房异步复制当“双活”；双写无冲突解决导致数据互相覆盖；忽略跨机房延迟对同步复制的影响 | 高级 / 5h |

## 第四部分：缓存设计与数据库一致性（难度：入门→中级，约 10h）

| 模块 | 学习目标 | 核心知识点 | 动手实践 | 常见坑 | 难度/时长 |
|---|---|---|---|---|---|
| **4.1 穿透、击穿、雪崩** | 区分三者触发条件，组合防护 | 布隆过滤器；空值短 TTL；`SET NX PX` 重建锁；逻辑过期；TTL 随机偏移；多级缓存 | 布隆拦截不存在 ID；击穿互斥锁验证单请求回源；TTL 随机化 | 空值 TTL 过长；锁未 `finally` 释放；只随机 TTL 不做高可用 | 入门 / 3h |
| **4.2 Cache Aside 与延迟双删** | 理解“先更 DB 再删缓存”的时序漏洞，知道延迟双删的局限 | 写路径删缓存而非更新缓存；极端并发下“读未命中→查旧值→写回缓存”覆盖新值；延迟双删的 sleep 无法精准评估且高并发仍有窗口 | 模拟并发读写交叉复现脏数据；加入延迟双删观察是否消除 | 更新缓存而非删除；延迟时间拍脑袋 | 中级 / 3h |
| **4.3 Binlog CDC + MQ 最终一致性** | 掌握业务无侵入的工业级方案及其代价 | Canal 伪装从库拉取 ROW Binlog → Kafka/RocketMQ → 消费者删缓存；失败重试与幂等；架构复杂度与延迟的权衡 | 用 Canal + Kafka + 消费者搭建最小链路；模拟消费者宕机验证重试 | 把 CDC 当强一致；消息重复消费未幂等；Binlog 格式非 ROW | 高级 / 4h |

## 第五部分：高可用集群运维与选型（难度：中级→高级，约 14h）

| 模块 | 学习目标 | 核心知识点 | 动手实践 | 常见坑 | 难度/时长 |
|---|---|---|---|---|---|
| **5.1 Redis on Kubernetes** | 判断何时该上 K8s、何时不该，理解 StatefulSet/Operator 的分工 | StatefulSet 提供稳定标识（redis-0/1）和 PVC；Operator 通过 CRD + 控制循环做故障转移与扩缩容；Cluster 总线与 Pod IP 变动的冲突；网络卷 RDB 加载延迟对冷启动的影响 | 用 Operator 部署一主两从 + Sentinel；`kubectl delete pod` 观察自动重建与主从切换；对比单 StatefulSet 手动切换 | 把 Redis 当无状态服务滚动升级导致缓存全冷；Cluster 在 K8s 中 IP 漂移破坏 Gossip；PVC 性能不足拖慢恢复 | 高级 / 5h |
| **5.2 代理方案与 Cluster 取舍** | 能在“客户端直连 Cluster”“代理 + 后端分片”“Sentinel + 代理”之间做有依据的选型 | Twemproxy：一致性哈希、不支持 Cluster、基本停更；Codis：自有分片模型、需修改版 Redis、难跟进社区；Predixy：支持 Cluster/Sentinel、多线程、活跃度有限；`redis-cluster-proxy` 实验性质；原生 Cluster 无中间层但客户端需处理重定向 | 用 Predixy 代理一个 Cluster，对比直连的客户端代码复杂度；用 Twemproxy 做一次静态分片 demo 并记录其局限 | 为“兼容老客户端”引入代理却增加故障点；Codis 锁死旧版 Redis；代理层单点/瓶颈 | 高级 / 4h |
| **5.3 Valkey 分叉与许可证** | 理解 2024 年后 Redis 生态的许可证格局，能在新项目中做合规选型 | Redis 7.4+ 为 RSALv2/SSPLv1（8.0 增 AGPLv3）；Valkey 从 7.2.4 分叉、BSD-3-Clause、Linux Foundation 治理；协议/命令/客户端兼容，RDB 可迁移；分叉后多线程 I/O 等路线独立演进 | 用同一 `redis-cli` 连接 Redis 与 Valkey 验证协议兼容；对比两者 `INFO server` 版本与 `INFO memory` 字段；整理一张“当前使用模块是否受影响”的合规表 | 只看功能不看许可证（SSPL 对托管服务有传染性）；假设 Valkey 与 Redis 未来功能持续同步；迁移后仍依赖 Redis Stack 独占模块 | 中级 / 3h |
| **5.4 Redis vs Memcached 选型** | 在“纯 KV 缓存”场景判断 Memcached 是否更合适，不被“Redis 万能”带偏 | Memcached 多线程、无持久化、仅 String（value ≤1MB）、客户端分片、CAS；Redis 单线程命令执行 + 多线程 I/O、丰富结构、持久化/复制/Cluster/Lua；Memcached 在多核简单 KV 上线程扩展性好，Redis 在复杂操作上减少 read-modify-write | 同一简单 KV 场景分别压测 Memcached 与 Redis，对比多核利用率；用 Memcached 实现一个 CAS 计数器对比 Redis `INCR` | 在需要 Hash/ZSet 的场景硬用 Memcached + 序列化；在纯 KV 场景无谓引入 Redis 复杂度却不用其能力；忽略 Memcached value 大小限制 | 入门 / 2h |

## 第六部分：分布式应用（难度：中级→高级，约 16h）

| 模块 | 学习目标 | 核心知识点 | 动手实践 | 常见坑 | 难度/时长 |
|---|---|---|---|---|---|
| **6.1 Pipeline、事务与 WATCH** | 分清“省 RTT”“原子执行”“乐观并发”三种语义 | Pipeline 不保证原子性；`MULTI/EXEC/DISCARD`；`WATCH` 被改则 `EXEC` 返回 nil；事务运行时错误不回滚已执行命令 | Pipeline 批量写对比逐条；`WATCH` 并发修改观察 nil | 把 Pipeline 当原子；事务运行时错误误以为回滚 | 中级 / 3h |
| **6.2 Lua 与 Redis Functions** | 掌握服务端原子逻辑的两种形态，理解 Functions 对 `EVAL` 的替代关系 | `EVAL/EVALSHA/SCRIPT LOAD`；`NOSCRIPT` fallback；Functions 7.0+：`FUNCTION LOAD`/`FCALL`，持久化到 RDB/AOF、自动复制到从节点、库内多命名函数，不再依赖客户端维护脚本源码；Functions 当前仅支持 Lua | 用 Lua 实现“匹配 token 才删锁”；用 Functions 重写同一逻辑，重启 Redis 验证函数仍在；对比 `EVALSHA` 与 `FCALL` 的部署差异 | Lua 长循环阻塞主线程；`EVALSHA` 不 fallback；Cluster 中脚本 key 跨槽；把 Functions 当多语言执行引擎（当前仅 Lua） | 中级 / 4h |
| **6.3 分布式锁** | 实现安全释放、可续期、能应对时钟/分区争议的锁 | `SET NX PX` + 唯一 token；Lua 比较 token 后删除；watchdog 续期；Redlock 的多数派与争议边界 | 模拟锁过期后原持有者释放被 token 拦截；实现看门狗续期；压测业务超 TTL 场景 | 无 TTL 死锁；不校验 token 误删；业务超时无续期 | 高级 / 4h |
| **6.4 限流** | 掌握固定窗口、滑动窗口、令牌桶在 Redis 上的实现与边界 | `INCR+EXPIRE` 固定窗口临界突刺；ZSet 滑动窗口 `ZREMRANGEBYSCORE+ZADD+ZCARD+PEXPIRE`；Lua 令牌桶；`CL.THROTTLE`（RedisBloom）可选 | ZSet 滑动窗口压测临界突刺；Lua 令牌桶对比滑动窗口的平滑性 | ZSet 不清理导致无限增长；固定窗口双倍突刺；限流 key 无 TTL | 中级 / 3h |
| **6.5 客户端缓存与 Keyspace 通知** | 理解服务端辅助客户端缓存的工作模式，以及 keyspace 通知的 fire-and-forget 边界 | `CLIENT TRACKING ON` + RESP3 同连接失效推送；RESP2 用 `REDIRECT`；`BCAST` + `PREFIX` 广播；`OPTIN/OPTOUT/NOLOOP`；`tracking-table-max-keys`（默认 100 万）；keyspace 通知 `notify-keyspace-events Ex`，过期事件不保证准时/送达 | 用 RESP3 客户端开启 tracking，修改 key 观察 `invalidate` 推送；用 RESP2 + `REDIRECT` 到专用连接；对比 tracking 与 keyspace 通知的触发条件差异 | 把 keyspace 通知当可靠消息；tracking 失效表过大；RESP2 忘记 `REDIRECT` 连接管理 | 高级 / 2h |

## 第七部分：稳定性工程：性能、内核与容量（难度：中级→高级，约 16h）

| 模块 | 学习目标 | 核心知识点 | 动手实践 | 常见坑 | 难度/时长 |
|---|---|---|---|---|---|
| **7.1 慢查询与延迟定位** | 区分“Redis 慢”“链路慢”“系统固有延迟” | `slowlog-log-slower-than`；`LATENCY LATEST/HISTORY`（`command`/`fork`/`expire-cycle`）；`redis-cli --latency`/`--intrinsic-latency`；`INFO commandstats/latencystats` | 调低 slowlog 阈值抓 `HGETALL` 大 hash；`DEBUG SLEEP` 观察 slowlog + latency；`--intrinsic-latency 5` 测宿主机 | 只看 slowlog 漏 fork/过期事件；生产 `KEYS *`；把客户端 RTT 当 Redis 慢 | 中级 / 3h |
| **7.2 THP 与 fork 延迟** | 从内核层解释持久化延迟尖峰，能在部署基线中关闭 THP | THP 使 fork/COW 阶段以 2MB 页为单位复制，延迟尖峰显著放大；`/sys/kernel/mm/transparent_hugepage/enabled` 和 `defrag` 都需设为 `never`；`vm.overcommit_memory=1`；正常 fork 约 10–20ms，THP 下可飙升至数百 ms | 在开启/关闭 THP 的机器上分别 `BGSAVE` 并对比 `latest_fork_usec`；用 `LATENCY HISTORY fork` 记录尖峰 | 只关 `enabled` 不关 `defrag`；容器内 THP 由宿主机控制；忽略 `overcommit_memory` 导致 fork 失败 | 高级 / 3h |
| **7.3 内存碎片与 active defrag** | 区分“数据多”与“碎片多”，知道 defrag 的代价与启用时机 | `mem_fragmentation_ratio`（RSS/used）；`activedefrag yes`；`active-defrag-ignore-bytes`、`threshold-lower/upper`、`cycle-min/max`；jemalloc 分配器 | 构造碎片后开启 defrag，观察 ratio 与 `active_defrag_running`；对比业务高峰/低峰的延迟 | ratio 高直接扩容；高峰开 defrag 导致抖动；忽略 `used_memory` 只看 ratio | 中级 / 3h |
| **7.4 bigkey / hotkey 探测与治理** | 形成“发现→拆分/本地缓存/读写分离”的闭环，而非只跑一条命令 | `--bigkeys`（按类型 Top1）、`--memkeys`、`--hotkeys`（需 LFU）；`MEMORY USAGE key SAMPLES n`；`UNLINK` 异步删除；大 Hash 按 `hash tag`/时间分片；热 key 本地缓存 + 读分离 | 大 Hash `UNLINK` vs `DEL` 对比阻塞；`--hotkeys` 发现 LFU 热点后加本地缓存；按 `{shard:N}` 拆分大 Hash | `--bigkeys` 只采样；`DEL` 大 key 阻塞；热 key 发现后不治理只告警 | 高级 / 4h |
| **7.5 容量规划与备份恢复** | 按内存、QPS、连接、磁盘四维留余量，备份必须可恢复 | `maxmemory` 设物理内存 70%–75%；预留 COW/复制缓冲区/碎片；`connected_clients`/`blocked_clients`/`rejected_connections`；备份需覆盖 RDB + `appendonlydir`，恢复前 `redis-check-*` | 输出一份基线报告；模拟磁盘满观察 AOF 行为；在测试实例完成一次完整恢复 | `maxmemory` 100% 物理内存；备份不校验；只看数据量不看峰值增长 | 中级 / 3h |

## 第八部分：安全、进阶与边界（难度：中级→高级，约 10h）

| 模块 | 学习目标 | 核心知识点 | 动手实践 | 常见坑 | 难度/时长 |
|---|---|---|---|---|---|
| **8.1 ACL、TLS 与危险命令** | 建立最小权限、加密传输、危险命令可控的生产基线 | `ACL SETUSER ... ~pattern +@read -@dangerous`；`ACL LOG`；`tls-port`/`tls-cert-file`/`tls-ca-cert-file`；`rename-command` 与 ACL 的取舍；`protected-mode` + `bind` | 创建只读 ACL 用户验证写/`FLUSHALL` 被拒；测试 TLS 连接；`ACL LOG` 审计 | ACL key 模式 `~*` 等于全权限；只设密码不限 bind；变更 ACL 锁死自己 | 中级 / 3h |
| **8.2 模块与扩展边界** | 知道 Redis 的能力边界，不把模块和内存数据库当万能存储 | RedisBloom/RediSearch/RedisJSON 的运维复杂度；命令执行串行对超大 value 的约束；Redis 不适合做主账本/复杂事务型业务 | 用 RedisBloom 做布隆 demo；写一份“当前业务中 Redis 不应承担的部分”清单 | 存数 MB 级 value；把 Redis 当唯一数据库且无备份；模块锁定版本 | 中级 / 3h |
| **8.3 版本演进与生态决策** | 能在 Redis 7.x/8.x 与 Valkey 之间做出面向未来的技术选型 | 7.0 Multi-Part AOF/Functions/listpack；7.2 RDB v11；7.4 Hash 过期/内存优化；8.x 许可证多选项；Valkey 8.x 多线程 I/O 独立路线；客户端兼容性与 RDB 迁移路径 | 搭建 Redis 7.4 与 Valkey 8.x 各一实例，跑同一组命令与压测，记录差异；整理许可证合规矩阵 | 假设分叉后功能永久同步；忽略 RDB 版本与模块兼容性；只看性能不看治理与支持 | 高级 / 4h |

## 难度与时长汇总

| 部分 | 模块数 | 难度跨度 | 预计时长 |
|---|---|---|---|
| 一、核心原理与数据结构 | 6 | 入门→中级 | 18h |
| 二、持久化 | 3 | 中级 | 10h |
| 三、高可用、集群与容灾 | 5 | 中级→高级 | 22h |
| 四、缓存设计与数据库一致性 | 3 | 入门→高级 | 10h |
| 五、高可用集群运维与选型 | 4 | 入门→高级 | 14h |
| 六、分布式应用 | 5 | 中级→高级 | 16h |
| 七、稳定性工程 | 5 | 中级→高级 | 16h |
| 八、安全、进阶与边界 | 3 | 中级→高级 | 10h |
| **合计** | **34** | — | **约 116h** |

> 建议按“一→二→三→四→六→五→七→八”的顺序推进：先建立单机与持久化/复制的底层直觉，再进入缓存设计与分布式应用，然后把运维选型（K8s、代理、Valkey、Memcached）作为架构视野展开，最后以稳定性工程和生态决策收束。若时间有限，优先保证 1.1、1.3、2.2、3.3、3.4、4.3、6.2、6.3、7.2、7.4 这十个模块的动手实践。

## 笔记落库清单

# Redis 知识库落库结构

### 分区一：核心原理与数据结构

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| Redis 单线程与 IO 多路复用 | epoll 事件循环；命令执行串行；bio/AOF fsync 线程边界；`io-threads` 只并行 syscall+parse | 入门 | 操作系统 socket 基础 |
| RESP 协议与命令生命周期 | 前缀长度编码；一次命令从 socket 到回复的路径；RESP2/RESP3 差异 | 入门 | Redis 单线程与 IO 多路复用 |
| 五种基本数据类型 | String/Hash/List/Set/ZSet 命令族与复杂度；业务选型边界 | 入门 | RESP 协议与命令生命周期 |
| Bitmap 与位图统计 | `SETBIT/GETBIT/BITCOUNT/BITOP/BITFIELD`；签到、在线状态、多 bit 字段打包 | 入门 | 五种基本数据类型 |
| HyperLogLog 基数估算 | `PFADD/PFCOUNT/PFMERGE`；约 12KB、0.81% 误差；只适合估算非精确去重 | 入门 | 五种基本数据类型 |
| GEO 地理位置 | `GEOADD/GEOSEARCH/GEODIST`；geohash 与 ZSet 底层；单位与边界精度 | 入门 | 五种基本数据类型 |
| Stream 基础与消费组 | `XADD/XREAD/XGROUP/XREADGROUP`；append-only 与消费组语义 | 中级 | 五种基本数据类型 |
| Stream PEL 与消息认领 | PEL 机制；`XACK/XPENDING/XCLAIM/XAUTOCLAIM`；`min-idle-time` 与至少一次语义 | 中级 | Stream 基础与消费组 |
| 底层编码与对象转换 | SDS/intset/listpack/quicklist/skiplist；`OBJECT ENCODING`；listpack 阈值配置 | 中级 | 五种基本数据类型 |
| 过期删除与内存淘汰 | 惰性+定期抽样；`maxmemory-policy` 八种策略；`volatile-*` 边界；`OBJECT FREQ` | 入门 | 五种基本数据类型 |
| 7.x 数据结构与协议演进 | listpack 全面替代 ziplist；RDB v11；Sharded Pub/Sub；旧配置迁移 | 中级 | 底层编码与对象转换 |

### 分区二：持久化与高可用

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| RDB 与 fork COW | `BGSAVE`；`latest_fork_usec`；COW 写放大 RSS；`vm.overcommit_memory=1` | 中级 | Redis 单线程与 IO 多路复用 |
| AOF 与 Multi-Part AOF | `appendfsync` 三档；`auto-aof-rewrite-*`；7.0 `appendonlydir` manifest+base+incr；`aof-use-rdb-preamble` | 中级 | RDB 与 fork COW |
| 混合持久化与恢复演练 | 恢复优先级；`redis-check-rdb/aof`；备份覆盖 RDB 与 appendonlydir；定期可恢复性验证 | 中级 | AOF 与 Multi-Part AOF |
| 主从复制与 PSYNC | 全量/增量切换；`repl-backlog-size`；offset 差量化延迟；`repl-diskless-sync` | 中级 | 混合持久化与恢复演练 |
| Sentinel 故障转移 | sdown/odown 与 quorum；Raft 选举 leader；`+switch-master`；客户端重连 | 中级 | 主从复制与 PSYNC |
| Cluster 槽与路由 | 16384 槽；Gossip；`MOVED`/`ASK`；`{hash tag}` 同槽；`CROSSSLOT` | 中级 | 主从复制与 PSYNC |
| Cluster 扩缩容与 resharding | `--cluster reshard`；`SETSLOT` 的 MIGRATING/IMPORTING；迁移期 `ASK`；降容先迁槽再删节点 | 高级 | Cluster 槽与路由 |
| 跨机房容灾与双活 | 异步复制 RPO>0；Active-Active/CRDT 属企业能力；开源栈同城+异地只读、单元化、双写冲突 | 高级 | Cluster 扩缩容与 resharding |

### 分区三：缓存与分布式应用

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| 缓存穿透击穿雪崩 | 布隆过滤器；空值短 TTL；`SET NX PX` 重建锁；逻辑过期；TTL 随机偏移；多级缓存 | 入门 | 过期删除与内存淘汰 |
| Cache Aside 与延迟双删 | 先更 DB 再删缓存；并发读写脏窗口；延迟双删的局限；更新缓存 vs 删除缓存 | 中级 | 缓存穿透击穿雪崩 |
| Binlog CDC 最终一致性 | Canal 伪装从库拉 ROW Binlog→MQ→删缓存；幂等与重试；架构代价与延迟 | 高级 | Cache Aside 与延迟双删 |
| Pipeline 与事务 | Pipeline 不保证原子；`MULTI/EXEC/DISCARD`；`WATCH` 乐观锁；运行时错误不回滚 | 中级 | RESP 协议与命令生命周期 |
| Lua 脚本与 Redis Functions | `EVAL/EVALSHA/SCRIPT LOAD`；`NOSCRIPT` fallback；7.0 `FUNCTION LOAD/FCALL` 持久化+自动复制；仅 Lua | 中级 | Pipeline 与事务 |
| 分布式锁 | `SET NX PX` + 唯一 token；Lua 校验释放；watchdog 续期；Redlock 争议与边界 | 高级 | Lua 脚本与 Redis Functions |
| 限流算法实现 | 固定窗口 `INCR+EXPIRE` 临界突刺；ZSet 滑动窗口四步；Lua 令牌桶 | 中级 | Lua 脚本与 Redis Functions |
| 客户端缓存与追踪 | `CLIENT TRACKING`；RESP3 同连接失效推送；RESP2 `REDIRECT`；`BCAST/PREFIX`；`tracking-table-max-keys` | 高级 | RESP 协议与命令生命周期 |
| Keyspace 通知 | `notify-keyspace-events` 标志位；`Ex` 过期事件；fire-and-forget 与不保证准时送达 | 中级 | 过期删除与内存淘汰 |

### 分区四：性能排障与运维

| 笔记标题 | 核心要点 | 难度 | 前置知识 |
|---|---|---|---|
| 慢查询与延迟定位 | `slowlog-*`；`LATENCY LATEST/HISTORY`；`--latency/--intrinsic-latency`；`INFO commandstats/latencystats` | 中级 | Redis 单线程与 IO 多路复用 |
| THP 与 fork 延迟 | THP 放大 COW 延迟尖峰；`enabled` 与 `defrag` 均设 never；`vm.overcommit_memory=1`；`LATENCY HISTORY fork` | 高级 | RDB 与 fork COW |
| 内存碎片与 active-defrag | `mem_fragmentation_ratio`；`activedefrag` 与 threshold/cycle 参数；jemalloc；低峰启用 | 中级 | 过期删除与内存淘汰 |
| bigkey 探测与拆分 | `--bigkeys/--memkeys`；`MEMORY USAGE`；`UNLINK` 异步删除；hash tag/时间分片 | 高级 | 底层编码与对象转换 |
| hotkey 探测与治理 | `--hotkeys`（LFU）；`MONITOR` 短采样；本地缓存+读分离+分片 | 高级 | bigkey 探测与拆分 |
| 容量规划与备份恢复 | `maxmemory` 70%–75%；COW/复制缓冲/碎片预留；连接与磁盘指标；基线报告与恢复演练 | 中级 | 混合持久化与恢复演练 |
| ACL 与 TLS 安全基线 | `ACL SETUSER` 按命令类/key 模式；`ACL LOG`；`tls-port` 与 CA；`protected-mode`+`bind` | 中级 | RESP 协议与命令生命周期 |
| 危险命令与模块边界 | `rename-command` 与 ACL 取舍；RedisBloom/RediSearch/RedisJSON 运维代价；Redis 能力边界 | 中级 | ACL 与 TLS 安全基线 |
| Redis on Kubernetes | StatefulSet 稳定标识+PVC；Operator 控制循环；Cluster 总线与 Pod IP 漂移冲突；网络卷冷启动 | 高级 | Cluster 槽与路由 |
| 代理方案与 Cluster 取舍 | Twemproxy 停更/不支持 Cluster；Codis 需修改版；Predixy 支持 Cluster；原生 Cluster 无中间层 | 高级 | Cluster 扩缩容与 resharding |
| Valkey 分叉与许可证 | Redis 7.4+ RSALv2/SSPLv1（8.0 增 AGPLv3）；Valkey 7.2.4 分叉 BSD-3；协议兼容与路线分叉 | 中级 | 7.x 数据结构与协议演进 |
| Redis 与 Memcached 选型 | Memcached 多线程纯 KV、1MB 限制、CAS；Redis 丰富结构+持久化+Cluster；多核简单 KV 对比 | 入门 | 五种基本数据类型 |

## 学习路径建议

### 路径一：后端开发

| 阶段 | 笔记顺序 | 目标 |
|---|---|---|
| 基础 | Redis 单线程与 IO 多路复用 → RESP 协议与命令生命周期 → 五种基本数据类型 → 底层编码与对象转换 → 过期删除与内存淘汰 | 选型不踩编码与淘汰的坑 |
| 数据设计 | Bitmap 与位图统计 → HyperLogLog 基数估算 → GEO 地理位置 → Stream 基础与消费组 → Stream PEL 与消息认领 | 能按业务语义选结构，Stream 能当可靠队列用 |
| 缓存 | 缓存穿透击穿雪崩 → Cache Aside 与延迟双删 → Binlog CDC 最终一致性 | 能设计三剑客防护与一致性链路 |
| 分布式 | Pipeline 与事务 → Lua 脚本与 Redis Functions → 分布式锁 → 限流算法实现 | 原子逻辑、锁、限流能落地 |
| 排障 | 慢查询与延迟定位 → bigkey 探测与拆分 → hotkey 探测与治理 | 能定位自己写的慢命令与大 key |
| 可选 | 主从复制与 PSYNC → Cluster 槽与路由 | 理解客户端重定向与多 key 限制 |

### 路径二：SRE / 运维

| 阶段 | 笔记顺序 | 目标 |
|---|---|---|
| 原理基线 | Redis 单线程与 IO 多路复用 → 过期删除与内存淘汰 → 底层编码与对象转换 | 能解释延迟与内存来源 |
| 持久化 | RDB 与 fork COW → AOF 与 Multi-Part AOF → 混合持久化与恢复演练 | 按 RPO 配置并做恢复演练 |
| 高可用 | 主从复制与 PSYNC → Sentinel 故障转移 → Cluster 槽与路由 → Cluster 扩缩容与 resharding | 能搭建、切换、扩缩容 |
| 稳定性 | 慢查询与延迟定位 → THP 与 fork 延迟 → 内存碎片与 active-defrag → 容量规划与备份恢复 | 建立内核与容量基线 |
| 治理 | bigkey 探测与拆分 → hotkey 探测与治理 | 能发现并治理倾斜 |
| 安全 | ACL 与 TLS 安全基线 → 危险命令与模块边界 | 生产最小权限基线 |
| 部署 | Redis on Kubernetes → 代理方案与 Cluster 取舍 → 跨机房容灾与双活 | 选部署形态与容灾方案 |

### 路径三：架构 / 中间件

| 阶段 | 笔记顺序 | 目标 |
|---|---|---|
| 全貌 | 全部核心原理笔记快速过一遍 | 建立端到端心智模型 |
| 高可用纵深 | 主从复制与 PSYNC → Sentinel 故障转移 → Cluster 槽与路由 → Cluster 扩缩容与 resharding → 跨机房容灾与双活 | 能设计 RPO/RTO 与容灾边界 |
| 一致性 | Cache Aside 与延迟双删 → Binlog CDC 最终一致性 → 客户端缓存与追踪 → Keyspace 通知 | 能权衡一致性与架构复杂度 |
| 分布式原语 | Lua 脚本与 Redis Functions → 分布式锁 → 限流算法实现 → Stream PEL 与消息认领 | 能评估自研中间件原语 |
| 选型 | Redis 与 Memcached 选型 → Valkey 分叉与许可证 → 代理方案与 Cluster 取舍 → Redis on Kubernetes | 能输出选型决策与合规矩阵 |
| 稳定性 | THP 与 fork 延迟 → 内存碎片与 active-defrag → 容量规划与备份恢复 → bigkey/hotkey 治理 | 能把稳定性要求写进架构约束 |

## 验收标准

- 能按业务语义选对数据结构，并说明底层编码与复杂度边界（何时会从 listpack 退化为 hashtable/skiplist）。
- 能根据 RPO 选择 RDB/AOF/混合持久化，并完成一次可恢复性演练。
- 能设计并解释一套缓存一致性方案（Cache Aside / 延迟双删 / Binlog CDC）的取舍与失效窗口。
- 能说清"什么情况下不用 Redis"——何时该用 Memcached、何时需要更强隔离的存储、Valkey 与 Redis 的选型依据。

## 🔗 关联笔记

- [[HOME|🏠 知识库首页]]
- [[_DevOps大纲|🚀 DevOps 学习大纲]]
