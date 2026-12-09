# native-ddns-sync (智能动态域名同步)

纯 Go 标准库实现的轻量动态域名同步插件，仅监听本地回环管理端口 `127.0.0.1:19101`，不修改系统防火墙或 DNS 配置。

## 核心能力

- **IPv4 / IPv6 公网地址探测**：支持可配置的 HTTP/HTTPS 探测地址与地址校验。
- **多 DNS 提供商**：原生支持 Cloudflare API v4、AliDNS（HMAC-SHA1 签名）、通用 HTTP Webhook（可选 HMAC-SHA256 签名）及只探测不推送的 `dry-run` 模式。
- **定时调度与历史审计**：支持后台周期轮询与控制台快速触发同步，持久化记录最近 50 次同步历史。

## 环境变量契约

- `PLUGIN_ID`（默认 `native-ddns-sync`）
- `PLUGIN_DIR`（插件目录，默认配置目录）
- `PLUGIN_CONFIG`（配置文件路径，默认 `$PLUGIN_DIR/user_config.json`）
- `PLUGIN_UI_PORT`（默认 `19101`）
