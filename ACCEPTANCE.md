# MusicMaster Docker 3.1.0 公开发行验收

Build ID `3.1.0+c8af38afc854`，平台 `linux/amd64`。公开发行验证通过。

## 安装与维护验收

| 验收项 | 实际结果 |
| --- | --- |
| 匿名获取 | Docker Hub 两只镜像在空登录配置下实际拉取成功，摘要与正式候选一致 |
| Linux 两文件新装 | 从只有 `compose.yaml` 和 `.env` 的部署目录启动五服务，版本一致，七项首次引导通过 |
| 群晖图形化试装 | 用公开下载的两文件配置通过 DSM 7.2.2 Container Manager 新装和重启，首次引导及 Beets 健康通过 |
| 持久化 | 容器重建后保留首次引导状态、Beets 配置及待入库数据，SQLite 完整性通过 |
| 备份恢复 | 在隔离 Docker 环境停写备份，向新的项目卷恢复，原引导状态、待入库数据和 Beets 配置一致 |
| 版本标签 | 两只镜像的版本标签、Build ID 标签和 `stable` 均检验为记录的镜像摘要 |

## 镜像摘要和配置校验

- Runtime `docker.io/hliyh831/musicmaster-runtime@sha256:97aba0009fb9c9af7085c4af29c0828b805ab3a0a86c08749d5d3771120e9bf8`
- Beets `docker.io/hliyh831/musicmaster-bwm@sha256:bea3421129851d94f6c6024f69456b436675209106da78a6955b620f91b15a5b`
- `compose.yaml` `sha256:68d4be3ca56fd17164fb26fd6ec1c101488cf6598346845653aa0a02c2f00ccd`
- `.env.example` `sha256:07a8d3673622e605e0ff6d39a1e24b8403744db462c45cc5f4d6073606dd4e59`

逐镜像摘要可在 Docker Hub 查看。安装、更新和回滚可使用公开仓库所对应的发行标签。

[中文部署与维护说明](INSTALL.zh-CN.md) · [校验清单](SHA256SUMS)
