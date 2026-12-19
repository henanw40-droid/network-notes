# Linux 第二课 + 思科 IOS 命令手册

> 整理：2026-12-16
> 用途：上机实操 + 网络竞赛备考

---

## 第一部分：Linux 进阶

### 1. 常用参数

- `ls -l`：详细列表（权限、大小、时间）
- `ls -a`：显示隐藏文件（以 . 开头的）
- `ls -lh`：人类可读的大小（K/M/G）
- `rm -rf 目录`：强删目录（重武器！）
- `cp -r 目录 目标`：复制整个目录
- `mkdir -p a/b/c`：一口气建多层目录

### 2. 路径

- `/`：根目录
- `~`：家目录
- `.`：当前目录
- `..`：上一级目录
- 绝对路径：`/home/user/test.txt`
- 相对路径：`./test.txt`

### 3. 看文件

- `cat 文件`：整个倒出来
- `less 文件`：翻页看（q 退出）
- `head -n 10 文件`：看开头 10 行
- `tail -f 文件`：实时跟踪末尾（看日志神器）
- `grep 关键词 文件`：从文件里搜关键词

### 4. 管道和重定向

- `|`：管道，把左边的输出喂给右边：`cat a.txt | grep 关键词`
- `>`：覆盖写入：`echo hello > a.txt`
- `>>`：追加写入：`echo world >> a.txt`

### 5. 权限（竞赛必考）

- `ls -l` 第一列形如 `drwxr-xr-x`，分四段：
  - 第 1 位：d=目录，-=文件
  - 后 9 位三三一组：属主 / 属组 / 其他人，每组 r(读)=4 w(写)=2 x(执行)=1
- `chmod 755 文件`：属主全权(7)，组和其他人可读可执行(5)
- `chmod +x 脚本`：加执行权限
- `whoami`：我是谁
- `sudo 命令`：以管理员身份跑

### 6. 进程

- `ps aux`：看所有进程
- `top`：实时看 CPU/内存占用（q 退出）
- `kill 进程号`：结束进程，`kill -9` 强杀

### 7. 网络

- `ip a`：看本机 IP（老命令是 ifconfig）
- `ping 地址`：通不通
- `ss -tlnp`：看哪些端口在监听
- `curl 网址`：命令行访问网页

### 8. 包管理（Debian/Ubuntu 系）

- `sudo apt update`：刷新软件列表
- `sudo apt install 软件名`：装软件
- `sudo apt upgrade`：升级所有软件
- 装完第一件事：把 apt 源换成国内镜像源

---

## 第二部分：思科 IOS 基础命令

### 1. 四种模式

| 模式 | 提示符 | 怎么进 |
|---|---|---|
| 用户模式 | `Router>` | 登录就是 |
| 特权模式 | `Router#` | 敲 `enable` |
| 全局配置 | `Router(config)#` | 敲 `configure terminal` |
| 接口配置 | `Router(config-if)#` | 敲 `interface f0/1` |

退出：`exit` 退一级，`end` 直接退回特权模式。

### 2. 基本配置套路

```
enable                          ← 进特权模式
configure terminal              ← 进全局配置
hostname R1                     ← 改名
interface f0/1                  ← 进接口
ip address 192.168.1.1 255.255.255.0   ← 配 IP
no shutdown                     ← 开启接口
end                             ← 退回特权
```

### 3. 查看命令（排障全靠它们）

- `show running-config`：看当前配置
- `show ip interface brief`：看接口状态和 IP
- `show vlan brief`：看 VLAN
- `show mac address-table`：看交换机 MAC 表
- `show ip route`：看路由表

### 4. 密码和远程登录

```
enable password 密码            ← 明文密码
enable secret 密码              ← 加密密码（优先）
line vty 0 4                    ← 进远程登录线路
password 密码
login
```

### 5. 静态路由

```
ip route 目的网段 子网掩码 下一跳地址
例：ip route 192.168.2.0 255.255.255.0 192.168.1.2
默认路由：ip route 0.0.0.0 0.0.0.0 下一跳
```

### 6. 保存配置

```
copy running-config startup-config
或老设备直接敲：write
```
不保存，一重启配置全没！

---

## 第三部分：必背清单 + 口诀

### 必须背的四块

1. **权限数字**：r=4、w=2、x=1；755 = 属主全权，组和其他人可读可执行
2. **思科四种模式提示符**：`>` 用户、`#` 特权、`(config)#` 全局配置、`(config-if)#` 接口
3. **静态路由格式**：`ip route 网段 掩码 下一跳`
4. **默认路由**：`0.0.0.0 0.0.0.0`

### 口诀

- **权限**：读四写二执行一，加满七是全都齐
- **模式**：箭头是用户，井号是特权，挂上 config 是全局，再加 if 进接口
- **静态路由**：ip route 三件套——网段、掩码、下一跳
- **默认路由**：四个零接四个零，查不到路它兜底
- **交换机三动作**：学习、转发、查不到就泛洪
- **双工**：单工只听广播，半双工对讲机，全双工打电话
- **保存**：配完不 write，重启全白配

其余内容不用背：参数随用随查（`man` 或翻手册），老网工也天天查。
