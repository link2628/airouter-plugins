# airouter-plugins

Official pure-white utility plugin market repository (GitHub Releases + `catalog.json`).

## Compliance Scope

This repository hosts **100% pure-white, neutral, self-developed Go utility plugins** (e.g. DDNS sync, Wake-on-LAN, LAN throughput probe, TLS certificate monitor, directory snapshot backup) packaged for `linux/arm64` routers.

## Directory Layout

- `catalog.json`: Standardized remote plugin market index (`schema_version: 1`) using repo-relative `releases/download/...` paths and mandatory 64-char lowercase SHA-256 checksums.
- `plugins/<plugin-id>/`: Plugin manifest (`plugin.json`) and usage documentation (`README.md`).
- GitHub Releases (`v1.0.0`, ...): Pre-built `.tar.gz` plugin archives (`plugin.json` at archive root, `bin/<plugin-id>` static `CGO_ENABLED=0` `linux/arm64` binary).

## Published Plugins (`v1.0.0`)

| ID | Name | Version | Arch | Archive |
| :--- | :--- | :--- | :--- | :--- |
| `native-ddns-sync` | 原生动态域名同步 | `1.0.1` | `arm64` | `native-ddns-sync-arm64.tar.gz` |
| `native-wol-hub` | 局域网设备远程唤醒 | `1.0.1` | `arm64` | `native-wol-hub-arm64.tar.gz` |
| `native-lan-probe` | 局域网吞吐与链路探测 | `1.0.1` | `arm64` | `native-lan-probe-arm64.tar.gz` |
| `native-ssl-watch` | 业务域名与证书巡检 | `1.0.1` | `arm64` | `native-ssl-watch-arm64.tar.gz` |
| `native-backup-sync` | 目录定时快照归档助手 | `1.0.1` | `arm64` | `native-backup-sync-arm64.tar.gz` |

## Theme Packs (`themes/`)

The console theme track reads `<mirror_base_url>/themes/manifest.json`, `<mirror_base_url>/themes/manifest.json.sig` (Ed25519, mandatory) and `<mirror_base_url>/themes/<id>-theme.tar.gz`, so theme archives live in the repository itself rather than in Releases. Use `https://raw.githubusercontent.com/link2628/airouter-plugins/main` as the theme mirror base.

| ID | Name | Version | Mode | Archive |
| :--- | :--- | :--- | :--- | :--- |
| `obsidian-cyan` | 曜石青极客暗色 | `1.1.0` | dark | `obsidian-cyan-theme.tar.gz` |
| `nordic-frost` | 北欧冰川浅色 | `1.1.0` | light | `nordic-frost-theme.tar.gz` |
| `emerald-ops` | 翡翠护航深色 | `1.1.0` | dark | `emerald-ops-theme.tar.gz` |
| `warm-paper` | 暖砂护眼办公 | `1.1.0` | light | `warm-paper-theme.tar.gz` |

Each `theme.json` carries pure colours only (`#rrggbb` / `rgba(r, g, b, a)`), including every `--ui-*` semantic token; see `docs/THEME_PACK_CONTRACT.md` in the core repository.
