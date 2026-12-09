# CozyWeb Git

CozyWeb 的自托管 Git 服务，基于 Gitea。仓库保留上游源码，并提供运行 `git.cozyweb.cloud` 所用的 rootless Docker Compose 模板。

[![部署镜像 Gitea 28.3.0 rootless](https://img.shields.io/badge/Gitea-28.3.0--rootless-609926)](deploy/cozyweb/compose.yaml)
[![上游许可证 MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

[上游 README](README.upstream.md) · [原版简体中文](README.zh-cn.md) · [原版繁體中文](README.zh-tw.md)

## 启动本地实例

需要 Docker 和 Docker Compose。将数据目录的写权限授予容器运行用户后，运行以下命令。

```sh
cd deploy/cozyweb
cp .env.example .env
mkdir -p state/data state/config
docker compose config --quiet
docker compose up -d
```

打开 `http://127.0.0.1:3002` 完成安装并创建管理员。SQLite 数据和 Gitea 配置分别写入 `state/data` 与 `state/config`。SSH 入口绑定在本地端口 2222。

## 部署到 CozyWeb

部署说明覆盖初始化锁、SSH 主机名和 Caddy 反向代理。站点模板关闭公开注册，并要求登录后查看站点。生产仓库、账号和密钥由实例的持久化目录管理。[部署说明](deploy/cozyweb/README.md)

## 上游与许可

上游项目维护 Gitea 的应用代码与发行版。本仓库随源码保留 MIT 许可证。[Gitea 上游](https://github.com/go-gitea/gitea) · [许可证](LICENSE)
