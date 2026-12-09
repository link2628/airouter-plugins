# native-ssl-watch (业务域名与证书巡检)

纯 Go 标准库实现的 HTTPS/TLS 域名证书巡检插件，仅监听本地回环管理端口 `127.0.0.1:19106`，软内存上限 24 MB。

## 核心能力

- **真实 TLS 叶子证书探测**：基于 `crypto/tls` 与带超时的 `net.Dialer` 建立握手，提取 `subject_cn`、`issuer`、`not_after`、`days_left`、`tls_version`、`dns_names`、`handshake_ms` 与状态分类（`ok` / `expiring` / `expired` / `error`）。
- **域名清单原子持久化**：维护监控域名、端口（默认 `443`）、备注与预警阈值（默认 `14` 天），原子写入插件目录下的 `ssl_targets.json`。
- **定时巡检与告警通知**：支持后台周期巡检、手动全量巡检、单域名即时检测，以及当 `days_left <= warn_days` 时向指定 Webhook URL 推送 JSON 告警。
- **JSON API**：`GET/POST/DELETE ./api/targets`、`POST ./api/targets/delete`、`POST ./api/check`、`GET/POST ./api/config`。
