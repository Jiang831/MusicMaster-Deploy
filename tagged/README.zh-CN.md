# 在群晖显示 MusicMaster 镜像版本

两种配置使用同一对 Docker Hub 镜像。基础模板适合首次安装，进阶模板可预填存储位置、音乐来源和首次使用选项。

| 模板 | 下载 |
| --- | --- |
| 基础 | [compose.yaml](https://raw.githubusercontent.com/Jiang831/MusicMaster-Deploy/main/tagged/basic/compose.yaml) · [.env.example](https://raw.githubusercontent.com/Jiang831/MusicMaster-Deploy/main/tagged/basic/.env.example) · [SHA256SUMS](basic/SHA256SUMS) |
| 进阶 | [compose.yaml](https://raw.githubusercontent.com/Jiang831/MusicMaster-Deploy/main/tagged/advanced/compose.yaml) · [.env.example](https://raw.githubusercontent.com/Jiang831/MusicMaster-Deploy/main/tagged/advanced/.env.example) · [SHA256SUMS](advanced/SHA256SUMS) |

在 `.env` 里设置一个版本，五个容器会一起使用该标签。

- `MUSICMASTER_VERSION=3.1.0` 让群晖镜像列显示 `:3.1.0`。后续可改成想安装的已发布版本号，更新时优先采用该版本发行页的 Compose。
- `MUSICMASTER_VERSION=latest` 让镜像列显示 `:latest`。重新应用项目配置时拉取最新正式镜像。需要在镜像列直接辨认具体版本时，使用固定版本号。

## 已安装的群晖项目

提前备份项目的数据库、Beets、写入目录和音乐快照。基础项目用基础配置，进阶项目用进阶配置。保留原项目名、项目目录、卷和音乐路径。用对应的新版 `compose.yaml` 替换原配置，在已有 `.env` 中增加或更新一行 `MUSICMASTER_VERSION=3.1.0`。已有密码和存储设置沿用原值。

打开 **Container Manager → 项目 → 原项目 → 详情 → YAML 配置**，保存新版 YAML，然后用 **操作 → 构建** 重新应用并启动。重建后在项目详情检查五个容器和镜像标签。使用项目原有的数据卷，避免使用 **清除** 或 **删除**。

Linux 在原项目目录沿用原项目名，先执行 `docker compose pull`，再执行 `docker compose up -d`。新安装直接将同一模板的 `compose.yaml`、填写好的 `.env` 放在同一目录，再按完整说明创建项目。[中文安装、备份及回滚教程](../INSTALL.zh-CN.md)

如果使用 `latest`，升级前记下当前具体发布版，并保留该版的按摘要锁定的 Compose 和配套数据备份。回退时使用这组备份。标签配置的安装、重建和持久化经 Linux Docker 验证，群晖界面显示需在实际更新后确认。
