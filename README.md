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
访问地址：http://localhost:12312

Compose 运行
bash
docker compose up -d --build
访问地址：http://localhost:12312

访问截图
https://./screenshot.png

任务三：Dockerfile 与运行问题
1. Dockerfile 里需要哪些指令？每一行分别做什么？
FROM nginx:1.27-alpine：指定基础镜像为官方 nginx 1.27 的 Alpine 版本。

COPY index.html /usr/share/nginx/html/index.html：把页面复制到 nginx 默认站点目录。

EXPOSE 80：声明容器内监听 80 端口，但不等于发布端口。

CMD ["nginx", "-g", "daemon off;"]：容器启动时前台运行 nginx。

2. 为什么选 nginx 作为基础镜像？页面文件应该放进容器里的哪个目录？
nginx 是轻量、常用、稳定的静态文件服务器，官方镜像成熟，适合只托管 HTML 页面。nginx 默认网站根目录是 /usr/share/nginx/html，所以把 index.html 放到 /usr/share/nginx/html/index.html。

3. EXPOSE 声明的端口，和运行时把端口映射到宿主机，有什么区别？
EXPOSE 80：只是声明“容器内服务使用 80 端口”，是镜像元数据/文档，不会让宿主机访问到。

-p 12312:80：真正把宿主机 12312 端口映射到容器 80 端口，浏览器才能通过宿主机访问。

4. 修改页面后为什么要重新构建镜像？只重启容器行不行？
因为 COPY 已经把页面复制进镜像层，容器运行时使用的是镜像里的文件。只重启容器仍然使用旧镜像，页面不会更新，所以必须要重新 docker build。

5. Dockerfile 里的 ENV 是什么？
ENV 用于在镜像中设置环境变量，例如：ENV APP_ENV=production。需要设置环境变量的典型场景：区分开发/生产配置、设置时区、传入密钥等。

任务四：镜像仓库、命名空间和版本选择
本项目选择：docker.io/library/nginx:1.27-alpine
理由：

docker.io：Docker Hub，最常用。

library：官方镜像命名空间，library/nginx 就是 Docker 官方维护的 nginx。

1.27-alpine：固定到 1.27 版本，避免 latest 漂移；Alpine 基础系统体积小，适合静态页面。

nginx:1.27-alpine 和 nginx:latest 有什么区别？
1.27-alpine：版本明确、可复现。

latest：浮动标签，可能随官方更新指向不同版本，不利于复现实验环境。

alpine、slim、bookworm 代表什么？
alpine：基于 Alpine Linux，体积小。

slim：通常是 Debian 系精简版，比完整 Debian 小。

bookworm：Debian 12 的代号，表示基于 Debian 12。

library/nginx 和 bitnami/nginx 有什么区别？
library/nginx：Docker Hub 官方命名空间下的 nginx，最标准。

bitnami/nginx：Bitnami 维护的镜像，安全策略和默认配置可能不同（通常加固过）。

任务五：Compose 两容器与网络
1. docker-compose 是什么？和手动起单个容器相比有什么好处？
Compose 用 YAML 描述多容器应用，可以一条命令创建网络、启动多个服务。相比手动 docker run，它更容易复现、维护和同时管理 web、proxy 两个容器。

2. Compose 文件里怎么定义两个服务？哪个服务需要发布端口？
定义 web 和 proxy 两个 service。只有 proxy 需要发布宿主机端口（ports: - "12312:80"），web 不需要。

3. proxy 如何用服务名访问 web？为什么 web 不需要发布端口？
proxy 配置中写 proxy_pass http://web:80;。Compose 会为服务创建 DNS 名称，web 会解析到 web 容器 IP。因为它们在同一个 Docker 网络中，proxy 可以直接访问 web:80。

4. 两个容器默认在什么网络里？服务名怎么解析成 IP？
Compose 默认会创建 <项目名>_default bridge 网络。Docker 内置 DNS 会把服务名 web 解析为 web 容器的网络 IP。

5. depends_on 能保证 web 已经准备好接收请求吗？
不能仅靠普通 depends_on 保证。它只保证启动顺序。还需要配合 healthcheck 检查，或者在代理层做重试。