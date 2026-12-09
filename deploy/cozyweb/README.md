# CozyWeb Git 服务部署

模板使用 Gitea 28.3.0 rootless 镜像和 SQLite。网页端口 3002 和 SSH 端口 2222 默认仅监听宿主机的回环地址。

使用 Docker 和 Docker Compose。在一个新实例上运行以下命令，并让 Gitea 的运行用户可以写入两个挂载目录。

```sh
cd deploy/cozyweb
cp .env.example .env
mkdir -p state/data state/config
docker compose config --quiet
docker compose up -d
```

在 `http://127.0.0.1:3002` 完成初始安装并创建管理员。将 `.env` 中的 `GITEA_INSTALL_LOCK` 设为 `true` 后重新运行 `docker compose up -d`。恢复现有实例时，先恢复数据和配置，并在首次启动前设置该值。

域名入口需要将 Caddy 接入 `gitea_private`，再导入 [站点示例](Caddyfile.example)。如用 SSH 隧道访问，将 `GITEA_SSH_HOST` 调整为客户端实际使用的 SSH 主机名。
