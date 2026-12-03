# MusicMaster 3.1.0 进阶两文件配置

进阶配置与公开正式版使用同一对按摘要锁定的镜像。安装目录存放同批生成的 `compose.yaml` 和 `.env`。将 `.env.example` 复制为 `.env` 后，先填音乐目录、运行账户的 UID 和 GID、MusicMaster 密码、Beets Web Manager 密码。其余选项可以留空，也可以在启动前按实际环境填好。

## 两种首次使用方式

- 保留 `MM_PUBLIC_AUTO_SETUP=0`，在网页查看七项检查并完成首次引导。
- 设置 `MM_PUBLIC_AUTO_SETUP=1`，网页服务启动时执行同样的七项检查。只有全部通过才会记录引导完成，首次登录直接进入主页。若权限、数据库或 Beets 协调仍有问题，网页引导会保留。

自动完成引导涉及环境检查。添加音乐、整理、替换母版等操作继续使用原有确认流程。外部集成凭据留空时基础音乐库仍可使用。实际接入第三方服务时，请填写自己的凭据，并在对应功能里验证连接。

## 从旧配置迁移

| 选项 | 进阶配置的用法 |
| --- | --- |
| `MM_MUSIC_ROOT`、`MM_MUSIC_SOURCE_2` 至 `_4` | 填已存在的宿主机音乐路径。留空的额外来源使用空命名卷。 |
| `MM_V3_DATA_DIR`、`MM_BEETS_DIR`、`MM_V3_RECOVERY_DIR`、`MM_V3_INCOMING_DIR`、`MM3_BEETS_WEB_DATA_DIR` | 留空使用命名卷。可填写宿主机绝对路径或 `./data` 这类项目相对路径。先创建目录并将所有者设为运行使用的 UID/GID。Beets 自定义目录中的已有配置会继续使用。 |
| `MM_WRITE_MUSIC_MODE` | 控制额外音乐来源。主音乐目录单独用 `MM_PUBLIC_MUSIC_READ_ONLY=true` 设置只读。 |
| `MM_V3_APP_DIR`、`MM3_TOOLS_DIR` | 应用和工具随锁定镜像提供。 |
| `MM3_BEETS_IMAGE`、`AI_PROVIDER` | 镜像摘要固定在 Compose，Beets 的 AI 服务使用 DeepSeek。可预填 API Key、接口地址和模型。 |

已有部署升级先备份数据库、Beets 和音乐。沿用原项目名称，保留原 `.env` 的有效配置。将存储从命名卷换到宿主机时，先复制并验证原数据，再填写新路径。改 `.env` 后需要用新环境重新创建相关容器，单独重启会继续使用原容器的环境。
