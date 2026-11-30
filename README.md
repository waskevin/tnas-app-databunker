# Databunker for TerraMaster TOS

Databunker 是面向 TerraMaster TOS 的安全个人数据存储 API 与管理界面说明。

## 应用简介

Databunker 是一个可在自有 NAS 上运行的安全个人数据令牌化与存储服务。

- 上游项目：https://databunker.org/
- Docker 镜像：securitybunker/databunker:0.8.40
- 项目仓库：https://github.com/waskevin/tnas-app-databunker

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 0.8.40，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

API 与管理界面映射到 NAS 宿主端口 `10621`（容器端口 `3000`）。

## 配置与数据

- 数据目录通过 `./data:/databunker/data` 持久化到 NAS。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Databunker 上游项目许可证为准。

## 相关链接

- 上游：https://databunker.org/
- 镜像：https://hub.docker.com/r/securitybunker/databunker

## 仓库文件

- README.md：项目说明与双架构部署说明。
- app-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
