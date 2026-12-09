# native-lan-probe (局域网带宽实测探针)

纯 Go 标准库实现的局域网带宽与延迟抖动实测插件，仅监听本地回环管理端口 `127.0.0.1:19102`，采用定长复用缓冲区流式收发，在 48 MB 内存限制下即可稳定完成百兆/千兆局域网压测。

## 核心端点

- `GET ./api/ping`：高精度时间戳 RTT/Jitter 采样端点
- `GET ./api/download?mb=16`：流式下行吞吐端点（定长 64 KiB 复用分片输出）
- `POST ./api/upload`：零落盘上行吞吐接收端点
- `GET ./api/status` / `GET,POST ./api/history` / `GET,POST ./api/config`
