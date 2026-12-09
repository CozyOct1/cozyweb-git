# CozyWeb Git

CozyWeb 的自托管 Git 服务，基于 Gitea，为团队和个人提供代码托管与仓库管理。

[访问站点](https://git.cozyweb.cloud/) · [部署说明](deploy/cozyweb/README.md) · [简体中文上游文档](README.zh-cn.md) · [繁體中文上游文件](README.zh-tw.md)

## 快速开始

需要 Docker 和 Docker Compose。以下步骤用于新实例。Gitea rootless 镜像以 UID 和 GID `1000:1000` 运行。

```sh
cd deploy/cozyweb
cp .env.example .env
mkdir -p state/data state/config
```

如果这两个目录在 Linux 宿主机上不可由该账户写入，执行 `sudo chown 1000:1000 state/data state/config`，然后启动服务。

```sh
docker compose config --quiet
docker compose up -d
```

打开 `http://127.0.0.1:3002` 完成安装并创建管理员。SSH 入口默认监听本地端口 2222。

## 部署与维护

SQLite 数据和 Gitea 配置默认分别保存在 `state/data` 与 `state/config`。初始化完成后，将 `.env` 中的 `GITEA_INSTALL_LOCK` 设为 `true`，然后重新运行 `docker compose up -d`。站点模板关闭公开注册，并要求登录后查看站点。

如需接入域名，将 Caddy 加入 `gitea_private` 网络。SSH 主机名、已有实例恢复和数据目录配置见部署文档。[Docker Compose](deploy/cozyweb/compose.yaml) · [Caddy 示例](deploy/cozyweb/Caddyfile.example) · [部署说明](deploy/cozyweb/README.md)

## 上游与许可

部署模板使用 Gitea **28.3.0 rootless** 镜像。仓库保留该版本上游源码及 MIT 许可证，CozyWeb 部分提供部署模板和部署文档。[Gitea 上游](https://github.com/go-gitea/gitea) · [上游 README](README.upstream.md) · [许可证](LICENSE)
