---
tags: [linux, network, tcpdump, nat, netns]
category: 06-CS-Fundamentals/OS/Linux
created: 2026-11-05
updated: 2026-11-05
status: 🟡 学习中
source: Linux网络进阶：抓包、NAT与命名空间.md
---

# Linux网络进阶：抓包、NAT与命名空间

## 📌 一句话总结

> 本篇围绕Linux网络进阶核心能力，系统覆盖tcpdump精准抓包、iptables/nftables NAT配置、路由转发控制、network namespace隔离与连通，以及TLS证书快速校验，帮助你快速定位复杂网络场景下的连通性与转发故障。

## 🎯 核心概念

### 1. tcpdump 过滤表达式与抓包分析

常用组合过滤规则直接定位目标流量，避免海量无效报文干扰：

```bash
# 抓取指定网卡、目标端口且不含ARP的TCP流量，保存到pcap文件
tcpdump -i eth0 tcp port 8080 and not arp -w web_service.pcap

# 读取pcap并过滤源IP为192.168.1.100的HTTP响应包
tcpdump -r web_service.pcap src host 192.168.1.100 and 'tcp[13] & 8 != 0' -A
```

常见过滤维度参考表：

| 过滤类型 | 表达式示例 | 作用 |
| --- | --- | --- |
| 主机过滤 | `host 10.0.0.5` | 匹配源或目的IP为10.0.0.5的所有报文 |
| 端口过滤 | `dst port 443` | 仅匹配目的端口为443的报文 |
| 协议过滤 | `icmp` | 匹配所有ICMP报文 |
| 组合过滤 | `net 192.168.2.0/24 and udp` | 匹配192.168.2.0/24网段内的UDP报文 |

### 2. iptables/nftables NAT 与端口转发

SNAT实现内网主机共享公网IP上网，DNAT将外部访问转发到内网服务：

```bash
# iptables 配置SNAT：内网192.168.3.0/24通过eth0公网IP出网
iptables -t nat -A POSTROUTING -s 192.168.3.0/24 -o eth0 -j SNAT --to-source 203.0.113.45

# iptables 配置DNAT：将公网80端口访问转发到内网192.168.3.20的8080端口
iptables -t nat -A PREROUTING -d 203.0.113.45 -p tcp --dport 80 -j DNAT --to-destination 192.168.3.20:8080
```

nftables 等价简化配置：

```nft
table ip nat {
    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
        oifname "eth0" ip saddr 192.168.3.0/24 snat to 203.0.113.45
    }
    chain prerouting {
        type nat hook prerouting priority dstnat; policy accept;
        iifname "eth0" tcp dport 80 dnat to 192.168.3.20:8080
    }
}
```

### 3. ip_forward 与路由控制

Linux主机默认关闭IP转发，开启后才能作为网关转发跨网段流量：

```bash
# 临时开启IP转发，重启后失效
sysctl -w net.ipv4.ip_forward=1

# 永久开启，写入sysctl配置文件
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf && sysctl -p
```

添加静态路由实现指定网段的流量定向转发：

```bash
# 配置到10.10.0.0/16的流量通过网关192.168.1.1转发
ip route add 10.10.0.0/16 via 192.168.1.1 dev eth1
```

### 4. network namespace、veth 与 bridge

通过网络隔离与虚拟设备组合，构建独立的虚拟网络环境：

```bash
# 创建两个独立网络命名空间
ip netns add ns1
ip netns add ns2

# 创建一对veth虚拟网卡，分别移入两个命名空间
ip link add veth0 type veth peer name veth1
ip link set veth0 netns ns1
ip link set veth1 netns ns2

# 为命名空间内网卡配置IP并启用
ip netns exec ns1 ip addr add 172.16.1.10/24 dev veth0
ip netns exec ns1 ip link set veth0 up
ip netns exec ns2 ip addr add 172.16.1.11/24 dev veth1
ip netns exec ns2 ip link set veth1 up

# 创建网桥并绑定物理网卡，实现命名空间与主机外网连通
ip link add br0 type bridge
ip link set eth0 master br0
ip link set br0 up
```

### 5. TLS 证书 openssl 检查

快速验证远程服务TLS证书有效期、域名匹配度与链路上的合法性：

```bash
# 抓取443端口完整证书链，输出有效期与签发信息
openssl s_client -connect example.com:443 -showcerts < /dev/null | openssl x509 -noout -dates -subject -issuer

# 本地校验证书与私钥的匹配一致性
openssl x509 -in server.crt -noout -modulus | md5sum
openssl rsa -in server.key -noout -modulus | md5sum
```

两段输出的MD5值完全一致，即可确认证书与私钥配对正确。

## ⚠️ 易错点与限制

1. tcpdump 普通用户直接运行会丢失部分内核报文，必须加sudo执行，且抓包看到的是内核转发前的原始报文，不代表报文最终能成功到达应用层。
2. 配置DNAT时如果未同步开启ip_forward，外部转发流量会被内核直接丢弃，无法到达内网目标服务。
3. network namespace内默认没有本地路由表和DNS配置，直接ping公网域名会报“名称或服务未知”，需手动配置resolv.conf和默认网关。
4. iptables NAT规则仅对跨网段转发的流量生效，本机进程访问本机公网IP的流量不会经过nat表的PREROUTING链，DNAT规则对这类场景无效。
5. openssl s_client默认不会自动补全SNI信息，访问绑定多域名的HTTPS服务时，必须加上`-servername 目标域名`参数，否则会拿到默认的无效证书。

## ✅ 最佳实践

1. 复杂场景抓包时先限定网卡、协议和端口三个核心维度，过滤掉广播、ARP等冗余流量，排查问题时优先用`tcpdump -nn`禁用域名解析，避免抓包过程被DNS请求拖慢。
2. 生产环境优先使用nftables替代传统iptables，规则结构更清晰，支持原子性更新，避免频繁追加iptables规则导致的顺序冲突问题。
3. 网络命名空间排障时，先在ns内部执行`ip link`确认网卡状态，再用`ip route`检查默认网关，最后用`ip netns exec nsX ping 网关IP`逐层验证连通性，不要直接跳过基础步骤直接抓包。
4. 定期用openssl脚本巡检所有线上TLS证书，提前30天触发告警，避免证书过期导致业务HTTPS访问中断。
5. 配置路由转发时，不要随意清空主机所有路由表，先执行`ip route save > route_backup.bak`备份配置，调整异常后可快速恢复原有网络连通性。

## 🔗 关联笔记

- [[网络配置与连通性诊断]]
- [[SSH与远程运维]]
- [[_MOC-linux|🗺️ Linux 基础 知识地图]]
- [[_Linux工程化与效率大纲|Linux 工程化与效率 专题大纲]]
