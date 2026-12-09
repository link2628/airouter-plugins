# native-backup-sync (目录定时快照归档助手)

纯 Go 标准库实现的目录定时 `.tar.gz` 流式压缩归档、历史份数自动轮转与 SHA-256 归档完整性校验插件，仅监听本地回环管理端口 `127.0.0.1:19113`，内存上限 32 MB。

## 核心能力

- **安全路径边界与符号链接防环保护**：严格拦截系统敏感根目录（`/`、`/proc`、`/sys`、`/dev`、`/run` 等）及归档目录嵌套自引用，遍历目录时自动跳过循环符号链接与越界软链接。
- **流式 `.tar.gz` 归档与清单生成**：基于标准库 `archive/tar` 与 `compress/gzip` 采用固定缓冲区流式写入压缩包，同步计算 SHA-256 摘要清单并支持按后缀名排除临时文件。
- **份数轮转与完整性校验**：按任务设定的 `keep_count` 自动清理超限旧快照；提供归档校验能力（重新计算文件 SHA-256 并逐条遍历校验 gzip/tar 头部与数据流）。
- **JSON API**：`GET ./api/status`、`GET/POST ./api/config`、`GET/POST ./api/tasks`、`POST ./api/tasks/delete`、`POST ./api/tasks/run`、`POST ./api/snapshots/verify`、`POST ./api/snapshots/delete`。
