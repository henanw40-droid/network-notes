# 命令小抄（安卓虚拟机测试夜）

## 身份与权限
- su —— 切 root。真机没 root 敲了没用
- id —— 看自己是谁。uid=0 是 root，uid=10xxx 是普通 App

## 进程相关
- ps -A —— 列出所有进程，配合 grep 找目标
- kill -9 PID —— 强杀进程，9 是最狠的信号
- grep 关键词 —— 过滤，只显示包含关键词的行

例：`ps -A | grep youlong`

## 包管理
- pm list packages —— 列出所有已装包名
- pm dump 包名 —— 看包的底细（权限、服务、安装时间）
- pm path 包名 —— 看 APK 装在哪个路径

例：`pm dump com.youlong.hd | grep -i -B2 -A8 BIND_ACCESSIBILITY_SERVICE`

## 系统设置
- settings get secure 键名 —— 读系统设置
- settings put secure 键名 值 —— 写系统设置（某些 ROM 会拦/回滚）
- dumpsys accessibility —— 查无障碍服务状态

## 其他
- logcat -d | grep 关键词 —— 看系统日志
- rm -rf 路径 —— 删文件目录（危险）
- ls —— 列目录

## 红线记忆
- 真机没 root，su 没反应是正常的
- Shizuku = 临时 shell 权限，不是 root
- 真机不装来路不明 App，不随便开无障碍
