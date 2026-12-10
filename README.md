# 个人主页 Docker 部署实践

## 项目说明

用纯 HTML 写个人简介页，使用 nginx 镜像构建并运行；再用 Docker Compose 启动 web 和 proxy 两个容器，由 proxy 反向代理到 web。

## 项目结构

- `index.html`：个人简介页
- `Dockerfile`：构建 web 镜像
- `docker-compose.yml`：启动 web 和 proxy
- `proxy/default.conf`：proxy 的 nginx 反向代理配置
- `screenshot.png`：访问截图

## 单容器运行

```bash
docker build -t profile-web:1.0 .
docker run -d --name my-web -p 12312:80 profile-web:1.0