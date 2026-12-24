---
title: Linux 服务器初始化与 Podman 容器环境搭建
description: Linux 云服务器初始化、SSH 端口调整及基于 Podman 与 podman-compose 搭建容器环境的运维记录。
pubDate: '2025-07-12T10:20:12.050Z'
lastModDate: '2025-12-26T13:53:01.081Z'
category: tech
tags:
  - centos
  - linux
  - devops
  - podman
---

## 云服务器基础初始化

- 云服务器系统：CentOS 8.x（部分命令附 Ubuntu / Debian 差异说明）

### 修改 SSH 端口

```bash
# 添加自定义端口，例如：Port <custom-ssh-port>
vi /etc/ssh/sshd_config
# Port <custom-ssh-port>
# ClientAliveInterval 60     # 服务器每 60 秒检测一次客户端
# ClientAliveCountMax 3      # 允许 3 次检测无响应
sudo service sshd restart
sudo systemctl restart sshd

# 若系统通过 ssh.socket 监听，同步修改 ListenStream=<custom-ssh-port>
vi /etc/systemd/system/sockets.target.wants/ssh.socket
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```

### 新增普通用户并配置 sudo 权限

```bash
sudo adduser <your-user>
sudo passwd <your-user>

# Ubuntu
sudo usermod -aG sudo <your-user>

# Debian 默认可能未安装 sudo
apt update && apt install sudo

visudo
# 追加配置：
# <your-user> ALL=(ALL) NOPASSWD: ALL

# 验证登录
ssh <your-user>@<server-ip> -p <custom-ssh-port>
```

## 安装与配置 Podman 容器环境

### 创建容器数据工作目录

```bash
mkdir -p /home/<your-user>/podman_data && cd /home/<your-user>/podman_data
```

### 安装 Podman 与 podman-compose

```bash
# CentOS
sudo dnf install podman podman-compose

# Ubuntu（注意核对 podman 与 podman-compose 的版本兼容性）
sudo apt-get update && sudo apt-get install podman podman-compose

# 启用 rootless socket
systemctl --user enable --now podman.socket
systemctl --user start podman.socket
systemctl --user status podman.socket
ls -l /run/user/$(id -u)/podman/
```

配置镜像源（rootless 路径为 `~/.config/containers/registries.conf`，root 路径为 `/etc/containers/registries.conf`，权限设为 `644`）：

```toml
unqualified-search-registries = ["docker.io"]

[[registry]]
prefix = "docker.io"
location = "docker.1ms.run"

[[registry]]
prefix = "docker.io"
location = "docker-0.unsee.tech"
```

配置存储目录（`~/.config/containers/storage.conf`）：

```bash
mkdir -p ~/.config/containers
mkdir -p ~/.local/run/containers/storage
```

```toml
[storage]
driver = "overlay"
# runroot = "/home/$USER/.local/run/containers/storage"
graphroot = "/home/$USER/.local/share/containers/storage"
```

执行 `podman info` 验证配置是否生效。

### 初始化 Nginx 与 Portainer 目录

```bash
# 初始化目录
mkdir -p /home/<your-user>/podman_data/postgresql
mkdir -p /home/<your-user>/podman_data/nginx && cd /home/<your-user>/podman_data/nginx

# 启动临时 Nginx 容器拷贝默认配置
podman run --name nginx -p 18080:80 -d nginx:latest
podman cp nginx:/etc/nginx/nginx.conf /home/<your-user>/podman_data/nginx/
podman cp nginx:/etc/nginx/conf.d /home/<your-user>/podman_data/nginx/conf.d
podman cp nginx:/usr/share/nginx/html /home/<your-user>/podman_data/nginx/html

# 清理临时容器
podman stop nginx
podman rm nginx

# Portainer 数据目录
mkdir -p ~/podman_data/portainer/data
```

### `podman-compose` 常用命令

```bash
podman-compose -f <compose-file>.yml up -d
podman-compose -f <compose-file>.yml down

# 按服务名启停
podman-compose -f compose.yml up -d <service-name>
podman-compose -f compose.yml down <service-name>

podman container ls -a
podman image prune -a
podman system prune -a
```

### 生成用户 UID / GID 环境变量脚本

```bash
#!/bin/bash
cat << EOF > .env
# 自动生成用户权限设置
CURRENT_UID=$(id -u)
CURRENT_GID=$(id -g)

# 应用特定设置
EOF
```

### `podman-compose.yml` 示例

```yaml
version: '3'
services:
  # 数据库服务（PostgreSQL）
  db:
    image: postgres:13
    container_name: postgresql
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: <db-user>
      POSTGRES_PASSWORD: <db-password>
      POSTGRES_DB: <db-name>
      LANG: C.UTF-8
    volumes:
      - ./postgresql/data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U <db-user> -d <db-name>"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - app_net
  # Nginx 服务（按需取消注释启用）
  # nginx:
  #   image: nginx:latest
  #   container_name: nginx
  #   ports:
  #     - "8080:80"    # HTTP 端口
  #     - "8443:443"   # HTTPS 端口
  #   volumes:
  #     - ./nginx/nginx.conf:/etc/nginx/nginx.conf
  #     - ./nginx/ssl:/etc/nginx/ssl
  #     - ./nginx/conf.d:/etc/nginx/conf.d
  #     - ./nginx/html:/usr/share/nginx/html
  #     - ./nginx/log:/var/log/nginx
  #   restart: always
  #   networks:
  #     - app_net
  portainer_ce:
    image: portainer/portainer-ce:latest
    container_name: portainer
    ports:
      # 注意：官方教程中 9443 端口用于 HTTPS，无证书时请使用 HTTP UI 端口 9000
      - "9001:9000"
      - "8000:8000"
    volumes:
      - ./podman_data/portainer/data:/data
      - /run/user/${CURRENT_UID}/podman/podman.sock:/var/run/docker.sock
    restart: always
    privileged: true
    networks:
      - app_net
networks:
  app_net:
    driver: bridge
    name: app_net
```

## 常见问题排查

- **运行容器提示 `write /run/user/1000/libpod/tmp/events/events.log: no space left on device`**
  > 磁盘空间或日志满载，清理对应日志文件，使用 `df -h` 或 `du -h --max-depth=1` 排查占用空间。
- **报错 `setting up Pasta: could not find pasta, the network namespace can't be configured: exec: "pasta": executable file not found in $PATH`**
  > 新版本 Podman 默认使用 rootless 网络工具 `pasta`，缺少可执行文件时安装即可：`sudo dnf install passt`。
- **`podman.socket` 套接字路径被错误创建为目录，导致容器管理工具连接失败**

```bash
# 停止所有相关服务
systemctl --user stop podman.socket podman.service

# 确认当前用户 ID
echo "用户 ID: $(id -u)"

# 删除异常目录
rm -rf /run/user/$(id -u)/podman/podman.sock

# 重新启用并启动用户级 socket 服务
systemctl --user enable podman.socket
systemctl --user start podman.socket
systemctl --user status podman.socket

ls -l /run/user/$(id -u)/podman/
# 正常输出以 s 开头表示套接字文件：
# srw-rw----. 1 user user 0 Jul 28 10:00 podman.sock

# 按需重新启动 Portainer 连接
podman run -d \
  --name portainer \
  -p 9001:9000 \
  -p 8000:8000 \
  -v /run/user/$(id -u)/podman/podman.sock:/var/run/docker.sock \
  -v ./podman_data/portainer/data:/data \
  --net app_net \
  portainer/portainer-ce:latest
```
