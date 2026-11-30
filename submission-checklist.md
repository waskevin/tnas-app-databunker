# Databunker 运行检查

- `docker compose ps` 显示 `databunker` 正常运行。
- NAS 宿主端口 `10621` 可访问 API 或管理界面。
- `./data` 目录可写，并在容器重启后保留数据。
- 使用固定镜像版本，不在公开文件中写入令牌或私钥。

