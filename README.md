# MusicMaster 3.1

MusicMaster 是自托管音乐库管理工具，可以扫描和搜索已有音乐、试听、创建歌单、添加新歌，并在执行前预览目录整理方案。

## 安装

可选用在群晖镜像列显示版本的两文件配置，默认跟随下载时的固定版本，也可在 `.env` 里选择 `latest`。提供基础和进阶参数模板。[镜像标签版配置与操作步骤](tagged/README.zh-CN.md)

1. 从发行页把 `compose.yaml` 和 `.env.example` 下载到同一个新目录。Docker 镜像支持 `linux/amd64`，可从 Docker Hub 匿名拉取。[下载固定版本](https://github.com/Jiang831/MusicMaster-Deploy/releases/latest)
2. 将 `.env.example` 复制为 `.env`。填写音乐库绝对路径、拥有该目录权限的运行用户数字 UID 和 GID，以及 MusicMaster 和 Beets 的两套网页登录密码。先用独立测试目录试装。
3. 群晖打开「Container Manager → 项目 → 新增」，选择这两个文件的目录，使用现有 Compose 配置并启动。Linux 在同目录执行 `docker compose up -d`。
4. 五个服务就绪后，打开 `http://NAS地址:58095`。默认登录用户名为 `admin`，密码使用 `.env` 中的 `WEB_PASSWORD`。按网页首次使用引导完成检查。

如需额外的音乐来源，在 `.env` 中填写 `MM_MUSIC_SOURCE_2`、`MM_MUSIC_SOURCE_3` 或 `MM_MUSIC_SOURCE_4` 对应的宿主机绝对路径。应用会自动提供未填写来源所需的空卷。

音乐目录保留在宿主机。数据库、Beets、待入库和恢复记录保存在 Compose 管理的持久化卷中。重启或更新时继续使用同一个项目名和卷，升级前备份音乐及数据卷。已有正式实例的用户应保留原项目和备份，在新目录验证后再进行迁移。

## 进阶配置预览

完整环境模板支持自选数据目录、额外音乐源和可选集成。可保留网页引导，也可在七项检查全部通过后自动完成引导。两种方式均已通过 Linux Docker 实装和重建验证。群晖实机新装仍待验收。[进阶预览下载](https://github.com/Jiang831/MusicMaster-Deploy/releases/tag/docker-v3.1.0-advanced-preview.1) · [完整配置说明](advanced/README.zh-CN.md)

## 更新

备份后下载新版本的 Compose，保留 `.env` 和原项目名。每个版本的 Compose 都锁定两只镜像摘要。[完整中文安装、更新、备份及回滚教程](INSTALL.zh-CN.md) · [正式发行验收](ACCEPTANCE.md)

## 镜像

`musicmaster-runtime` 提供主界面和后台服务，`musicmaster-bwm` 提供 Beets 服务。通过 Compose 启动完整项目时，两只镜像会自动下载。[Runtime](https://hub.docker.com/r/hliyh831/musicmaster-runtime) · [Beets](https://hub.docker.com/r/hliyh831/musicmaster-bwm)

## 第三方组件

镜像包含 Beets、Beets Web Manager 以及 Debian 打包的 FFmpeg。FFmpeg 对应源码和许可信息可按 Debian 包版本 `7:5.1.9-0+deb12u1` 查阅。[Beets](https://github.com/beetbox/beets) · [Beets Web Manager](https://github.com/Iranman/beets-web-manager) · [FFmpeg Debian 源码与许可](https://sources.debian.org/src/ffmpeg/7%3A5.1.9-0%2Bdeb12u1/)
