---
title: Docker 与 Podman 常用命令速查
description: Docker / Podman 镜像备份恢复、容器运行参数与常见中间件启动命令速查（已脱敏）。
pubDate: '2023-04-24T16:00:31.050Z'
lastModDate: '2023-10-19T14:32:34.081Z'
category: tech
tags:
  - linux
  - docker
---

## 镜像与容器导出导入

```bash
# 镜像重命名
docker tag <image-id> <repository>:<tag>

# 备份与恢复镜像
docker save -o "$(pwd)/myimage.tar" <repository>:<tag>
docker load -i "$(pwd)/myimage.tar"

# 导出与导入容器快照
docker export -o "$(pwd)/mycontainer.tar" <container-name>
docker import "$(pwd)/mycontainer.tar" <new-repo>:<tag>
```

## `docker run` 常用参数

```text
-d, --detach=false        后台运行容器（默认 false）
-i, --interactive=false   保持 STDIN 打开
-t, --tty=false           分配伪终端
-p, --publish=[]          端口映射（宿主机端口:容器端口）
-v, --volume=[]           挂载宿主机目录或卷
-e, --env=[]              注入环境变量
--name=""                 指定容器名称
--net="bridge"            网络模式（bridge / host / container:NAME / none）
--restart="no"            重启策略（no / on-failure / always / unless-stopped）
--rm=false                容器退出后自动清理（不与 -d 同用）
--privileged=false        是否以特权模式运行
```

## 网络与路由示例

```bash
# 容器访问宿主机（macOS / Windows）：使用 host.docker.internal

# 添加自定义桥接网桥
docker network create --driver bridge --subnet 172.19.0.0/24 --gateway 172.19.0.1 dev_net

# Windows 下按需添加容器网段路由（示例占位地址）
route -p add 172.17.0.0 mask 255.255.0.0 <gateway-ip>
```

## 常见服务快速启动模板

### MySQL

```bash
mkdir -p /path/to/mysql/{data,logs,conf}
touch /path/to/mysql/conf/my.cnf

docker run -p 3307:3306 --name mysql --restart always \
  -e MYSQL_ROOT_PASSWORD=<your-password> \
  -e TZ=Asia/Shanghai \
  -v /etc/localtime:/etc/localtime:ro \
  -v /path/to/mysql/data:/var/lib/mysql \
  -v /path/to/mysql/conf/my.cnf:/etc/mysql/conf.d/my.cnf \
  -v /path/to/mysql/logs:/mysql/logs \
  -itd mysql:latest \
  --lower_case_table_names=1 \
  --character-set-server=utf8mb4 \
  --collation-server=utf8mb4_unicode_ci \
  --default-time_zone='+8:00'
```

### Redis

```bash
mkdir -p /path/to/redis/{conf,data}
docker run --name redis -p 6379:6379 \
  -v /path/to/redis/data:/data \
  -v /path/to/redis/conf:/etc/redis/conf \
  -d redis:latest redis-server /etc/redis/conf/redis.conf
```

### PostgreSQL

```bash
docker run --name postgres \
  -e POSTGRES_PASSWORD=<your-password> \
  -p 5433:5432 \
  -v /path/to/postgres/data:/var/lib/postgresql/data \
  -d postgres
```

### RabbitMQ

```bash
podman run -d --name rabbitmq -p 5673:5672 -p 15673:15672 \
  -v /path/to/rabbitmq:/var/lib/rabbitmq \
  -e RABBITMQ_DEFAULT_VHOST=/chat \
  -e RABBITMQ_DEFAULT_USER=<your-user> \
  -e RABBITMQ_DEFAULT_PASS=<your-password> \
  rabbitmq:3.8.34-management
```

### Memos

```bash
podman run --privileged -d --name memos -p 5230:5230 \
  -v /path/to/memos/.memos:/var/opt/memos \
  docker.io/neosmemo/memos:latest
```

### Elasticsearch & Kibana（7.x 单机）

```bash
echo "http.host: 0.0.0.0" >> /path/to/es/config/elasticsearch.yml
docker run --name es -p 9200:9200 -p 9300:9300 \
  -e ES_JAVA_OPS="-Xms256m -Xmx256m" \
  -e "discovery.type=single-node" \
  -v /path/to/es/config/elasticsearch.yml:/usr/share/elasticsearch/config/elasticsearch.yml \
  -v /path/to/es/data:/var/lib/elasticsearch/data \
  -d elasticsearch:7.17.7
```

### Portainer（Podman / Docker）

```bash
# Podman rootless 需要先启用 socket
systemctl --user enable --now podman.socket

podman run -d --privileged -p 9001:9000 -p 8000:8000 \
  --name portainer --restart=always \
  -v /run/user/$(id -u)/podman/podman.sock:/var/run/docker.sock \
  -v /path/to/portainer_data:/data \
  portainer/portainer-ee:2.18.3
```
