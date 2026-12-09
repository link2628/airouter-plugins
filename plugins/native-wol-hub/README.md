# native-wol-hub (局域网远程开机助手)

纯 Go 标准库实现的 Wake-on-LAN (WOL) 局域网远程唤醒插件，仅监听本地回环管理端口 `127.0.0.1:19103`，内存上限 24 MB。

## 核心能力

- **标准 Magic Packet 构造**：生成 `6 × 0xFF + 16 × MAC`（102 字节）标准唤醒帧并通过 UDP 广播发送（支持全局或子网定向广播地址与自定义端口）。
- **设备清单持久化**：维护保存设备列表（名称、MAC、广播地址、端口、最近唤醒时间、累计唤醒次数），支持快速唤醒与临时 MAC 快速唤醒。
- **JSON API**：`GET/POST/DELETE ./api/devices`、`POST ./api/wake`、`GET/POST ./api/config`。
