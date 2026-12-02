# MusicMaster Docker 安装与维护

## 下载两个文件

从同一个版本下载 `compose.yaml`、`.env.example` 和可选的 `SHA256SUMS`。Docker Hub 镜像可以匿名拉取。首次安装建议使用 `linux/amd64` 的 Docker 主机或装有 Container Manager 的 x86-64 群晖。[公开版本](https://github.com/Jiang831/MusicMaster-Deploy/releases) · [Docker Hub 项目](https://hub.docker.com/u/hliyh831)

把两个配置文件放到独立目录，复制 `.env.example` 为 `.env`。展开系统隐藏文件和文件扩展名后，确认没有附加 `.txt`。保留示例默认账号与端口时，只需填写以下五项。

| 字段 | 填什么 |
| --- | --- |
| `MM_MUSIC_ROOT` | 已存在的宿主机音乐目录绝对路径，例如 `/volume1/music`。首次可指向独立测试目录 |
| `RUN_UID` 与 `RUN_GID` | 对音乐目录有适当权限的普通账户数字 UID/GID。Linux 可用 `id -u 用户名` 和 `id -g 用户名` 查询。群晖可沿用管理员确认的运行身份 |
| `WEB_PASSWORD` | MusicMaster 网页密码 |
| `BEETS_WEB_PASSWORD` | Beets Web Manager 网页密码 |

`WEB_USERNAME` 和 `BEETS_WEB_USERNAME` 默认均为 `admin`，可分别修改。默认端口是 `58095` 和 `8337`。可选的 `MM_MUSIC_SOURCE_2` 至 `MM_MUSIC_SOURCE_4` 接受各自的宿主机目录绝对路径。`.env` 和包含它的备份存放在仅管理员有权读取的位置。

如果下载了校验清单，可在 Linux 执行 `sha256sum --check SHA256SUMS`。Windows 可通过 `Get-FileHash -Algorithm SHA256 .\compose.yaml` 与清单逐项核对。[Docker Compose 环境文件](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)

## 群晖 Container Manager 图形化安装

1. 在 File Station 下准备项目目录，例如 `/volume1/docker/musicmaster310`，把 `compose.yaml` 和本机的 `.env` 放在同一层。
2. 打开 **Container Manager → 项目 → 新增**。项目名例为 `musicmaster310`，路径选刚准备好的目录。向导识别到 Compose 时选择 **使用现有配置创建项目**。需要上传时选择已有的 `compose.yaml`。
3. 使用默认的 Web Station 选项，确认项目名称和路径，启用 **创建项目后立即启动**。
4. 在项目详情检查五个服务。网页和 Beets 通过健康检查后，打开 `http://NAS地址:58095`，登录并完成首次使用引导。Beets 页面默认位于 `http://NAS地址:8337`。如果端口已经占用，在 `.env` 改 `WEB_PORT` 或 `MM3_BEETS_WEB_PORT` 后重新构建并启动同一项目。[Synology 项目操作](https://kb.synology.com/en-global/DSM/help/ContainerManager/docker_project)

## Linux 命令安装

从存有两个文件的目录执行下列命令。复制后用编辑器填写 `.env`，再执行后两条。`musicmaster310` 是项目名，后续维护沿用同一个值。

```sh
umask 077
cp .env.example .env
docker compose -p musicmaster310 up -d
docker compose -p musicmaster310 ps
```

看到 `music-master-web`、`music-master-worker`、`music-master-artist-fetch`、`music-master-quality` 和 `beets-web-manager` 后，访问主界面并完成首次引导。用 `docker compose -p musicmaster310 logs --tail 80` 查看启动日志。

## 第一次使用

1. 在「音乐总览」点「检查音乐库」，先用少量测试歌曲。在「全部歌曲」搜索并试听，确认音乐目录挂载正确。
2. 在「添加音乐」上传歌曲，再按「选择 → 核对 → 确认」入库。需要审批时按页面提示处理。在「任务中心」查看结果。
3. 在「歌单中心」创建歌单，选入已可播放的歌曲并保存。在「整理中心」先核对源路径和目标路径，再确认目录整理。

群晖如果提示缺少 `MM_MUSIC_ROOT` 或密码，检查 `.env` 和 `compose.yaml` 是否在同一层，以及文件名末尾是否有 `.txt`。如果首次引导发现音乐目录不可写，在 File Station 核对 `RUN_UID` 和 `RUN_GID` 所属账号的共享文件夹权限。镜像拉取中断后，可以从同一项目重新构建，Linux 可运行 `docker compose -p musicmaster310 pull` 后重复启动。

## 备份

音乐原文件在 `MM_MUSIC_ROOT` 和额外来源目录，使用 DSM 快照或其他文件备份工具单独备份。项目状态包括应用数据库、Beets、待入库、恢复记录和 Beets Web Manager 配置。等待应用的文件写入任务完成，再停止本项目的容器，以得到一致的数据库备份。

在能管理这个 Docker 项目的 NAS 或 Linux shell 中进入部署目录。按实际项目名修改第一行，然后运行。每次备份使用一个新目录。采用群晖图形化管理时，日常启停可通过 **项目 → 停止 / 启动** 完成。

```sh
project=musicmaster310
umask 077
backup="./musicmaster-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -m 700 "$backup" || exit 1
cp compose.yaml .env "$backup/" || exit 1
docker compose -p "$project" stop --timeout 60 || exit 1
docker compose -p "$project" run --rm --no-deps -T --entrypoint tar \
  beets-web-manager -C / -cf - config web-manager-data downloads mm31-data mm31-recovery \
  > "$backup/data.tar"
backup_result=$?
docker compose -p "$project" start || exit 1
[ "$backup_result" -eq 0 ] || exit "$backup_result"
(cd "$backup" && sha256sum compose.yaml .env data.tar > SHA256SUMS)
```

将完成校验的目录保存到单独的备份位置。群晖项目的 **清除** 和 **删除** 操作可能移除数据卷。[Docker 命名卷备份与恢复](https://docs.docker.com/engine/storage/volumes/#back-up-restore-or-migrate-data-volumes) · [Synology 项目操作](https://kb.synology.com/en-global/DSM/help/ContainerManager/docker_project)

## 更新到固定版本

1. 为现有项目状态和真实音乐建立备份，保留当前使用的 `compose.yaml` 和 `.env`。
2. 从目标版本下载安装配置和校验清单，核对摘要。在原项目目录用新版本 `compose.yaml`，继续使用当前 `.env` 和项目名。
3. 群晖在 **项目 → 详情 → YAML 配置** 用新版本配置部署。需要单独操作时，停止项目、保存配置，再通过 **操作 → 构建** 和 **启动** 重新应用。同一项目的命名卷继续挂载。Linux 执行 `docker compose -p musicmaster310 up -d`。
4. 核对网页版本、五个服务和原歌曲、歌单。涉及真实文件变更时，核对文件快照和任务中心后再决定回退。[Compose 更新行为](https://docs.docker.com/reference/cli/docker/compose/up/)

## 从备份回滚

备份目录中的 `compose.yaml` 按摘要锁定原镜像。正式数据回滚时，应使用备份时的镜像、数据和音乐目录快照。下面把状态恢复到**全新的项目名及数据卷**，以便先验收。执行前将 `.env` 指向对应的音乐快照，并使用另外两个空闲宿主端口，避免影响当前项目。备份归档应来自上面的备份步骤并完成 SHA-256 校验。

```sh
# 改成备份的绝对路径，并在一个新建的回滚目录执行。
backup=/绝对路径/musicmaster-backup-20261202-120000
recovery=musicmaster310-restore
(cd "$backup" && sha256sum --check SHA256SUMS) || exit 1
umask 077
cp "$backup/compose.yaml" "$backup/.env" . || exit 1
# 现在编辑 .env，填写音乐快照路径和空闲端口，再执行下面三条命令。
docker compose -p "$recovery" pull || exit 1
docker compose -p "$recovery" run --rm --no-deps -T --entrypoint tar \
  beets-web-manager --numeric-owner -xpf - -C / \
  config web-manager-data downloads mm31-data mm31-recovery < "$backup/data.tar" || exit 1
docker compose -p "$recovery" up -d --pull never
```

确认回滚实例版本、数据库、歌单和试听都正常，再安排正式切换。切换前保持原项目、旧数据卷和备份可用。
