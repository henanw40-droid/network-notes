# ZZ016 网络建设与运维 赛题拆解与备赛计划

- 赛项：全国职业院校技能大赛 · 网络建设与运维（ZZ016）
- 题本：第一套（最基础）
- 拆解时间：2026-12-04

## 一、赛题结构

| 模块 | 内容 | 占比 |
|------|------|------|
| A 理论测试 | 选择 70 道 + 判断 30 道 | 约 20% |
| B 网络建设与调试 | 交换、路由、无线、安全 | 约 40% |
| C 服务搭建与运维 | Windows 云服务、Linux 云服务、网络运维 | 约 40% |

## 二、技术全景

- **交换**：VLAN、trunk、链路聚合 LACP、VRF 隔离、SNMPv3、UDLD、LLDP、DHCP snooping
- **路由**：OSPFv2/v3、RIP/RIPng、ISIS、BGP、路由策略、MPLS VPN、NAT/NAT64、DHCP
- **无线**：AC+AP 注册、SSID、WPA 认证、MAC 黑名单、带宽限制、信道调整
- **安全**：防火墙策略、NAT 池、IPSec VPN、GRE、iQoS、邮件过滤
- **Windows**：AD 域、DNS、证书服务、组策略、DFS、NLB、IIS/ASP、PowerShell、KVM、RAID5
- **Linux**：Rocky 安装、bind DNS、NTP、SSH 密钥、CA 证书、ansible、apache、nginx+tomcat、samba、NFS+krb5、kubernetes、vsftpd、iSCSI+LVM、MySQL、docker、shell 脚本
- **网络运维**：三层排错、Wireshark 取证、webshell 应急响应

## 三、4 天突击路线

### Day 1：理论题库
- 理论题占 20%，背了必得分
- 重点：网工基础、TCP/IP、OSI、子网划分、交换路由概念

### Day 2：交换基础 + Linux 基础
- 交换：VLAN 划分、access/trunk、链路聚合 LACP、二层安全
- Linux：Termux 练习文件权限、vim、systemctl、yum/dnf、shell 脚本

### Day 3：服务器服务基础
- DNS（bind）、DHCP、Web（apache/nginx）、FTP（vsftpd）、MySQL 增删改查

### Day 4：模拟验收
- 理论模拟卷 1 套（100 题）
- 实操挑 shell 脚本 + MySQL + DNS 三个走一遍
- 标记长期攻坚项（BGP/MPLS/K8s/AD 域）

## 四、练习环境

| 练习内容 | 用什么 |
|----------|--------|
| 理论/题库/拓扑图 | 手机 |
| Linux 命令/服务 | Termux |
| 交换机路由器模拟 | Packet Tracer / eNSP |
| 完整赛题环境 | 学校机房 |

## 五、长期攻坚清单

- BGP + MPLS VPN
- ISIS、OSPF 多区域细节
- Kubernetes、ansible
- Windows AD 域
- Wireshark 取证 + webshell 应急响应
