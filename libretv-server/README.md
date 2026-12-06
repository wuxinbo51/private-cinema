# 私人影院 · LibreTV 服务端

使用 LibreTV 官方镜像运行完整程序，而非静态网页仿制。上游源码和 AGPL-3.0 协议：https://github.com/LibreSpark/LibreTV

家庭局域网部署：在安装 Docker Compose 的电脑上进入本目录，将 .env.example 复制为 .env，填写独立的强访问密码和随机签名密钥，再运行 docker compose up -d。用 http://localhost:8080 检查服务。同一可信家庭网络的设备可以通过电脑局域网 IP 的 8080 端口访问（取决于防火墙）。不要将端口转发到公网；公网部署必须使用 HTTPS。不要提交 .env。

本配置不内置影视采集站或直播订阅，仅可添加具有合法播放权限的来源。推荐与播放功能由官方程序提供。

现有 GitHub Pages 首页保持不变。GitHub Pages 不能运行此服务端；迁移首页前须验证独立服务正常。此配置未实际启动验证。
