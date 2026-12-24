---
title: 国产麒麟 Sword 系统安装 Docker 记录
description: 国产麒麟（Kylinos-server 兆芯版）系统离线/在线安装 Docker 与常用运维命令记录
pubDate: '2022-11-08T05:36:29.557Z'
lastModDate: '2022-11-15T10:19:11.496Z'
category: tech
tags:
  - linux
  - kylin
  - docker
---

## 环境说明

- 系统版本：Kylinos-server（兆芯版）for Ubuntu 64
- 登录账号：`<username>/<password>`（已脱敏）

确认系统版本与架构：

```bash
cat /etc/kylin-release
uname -p
```

## 安装 Docker

若可联网，可从 [Docker 静态二进制列表](https://download.docker.com/linux/static/stable) 下载对应版本（离线环境可跳过下载步骤，直接上传压缩包）：

```bash
wget https://download.docker.com/linux/static/stable/x86_64/docker-20.10.9.tgz
tar -zxvf docker-20.10.9.tgz
mv docker/* /usr/bin
```

## 注册 systemd 服务

创建 `/usr/lib/systemd/system/docker.service`：

```ini
[Unit]
Description=Docker Application Container Engine
Documentation=https://docs.docker.com
After=network-online.target firewalld.service
Wants=network-online.target

[Service]
Type=notify
ExecStart=/usr/bin/dockerd
ExecReload=/bin/kill -s HUP $MAINPID
LimitNOFILE=infinity
LimitNPROC=infinity
TimeoutStartSec=0
Delegate=yes
KillMode=process
Restart=on-failure
StartLimitBurst=3
StartLimitInterval=60s

[Install]
WantedBy=multi-user.target
```

赋予执行权限并配置镜像加速（注意：部分早期公共镜像源现已停服，实际使用需替换为当前可用源）：

```bash
chmod +x /usr/lib/systemd/system/docker.service
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": [
    "<your-registry-mirror>"
  ]
}
EOF
```

## 防火墙与启动

开启转发并启动 Docker 服务：

```bash
firewall-cmd --query-masquerade
firewall-cmd --add-masquerade --permanent
firewall-cmd --permanent --add-port=22/tcp
firewall-cmd --reload

sudo systemctl daemon-reload
sudo systemctl start docker
sudo systemctl enable docker.service
```

## 常用运维命令

```bash
# 创建自定义桥接网桥（示例网段）
docker network create --driver bridge --subnet 172.18.0.0/24 --gateway 172.18.0.1 poc_net

# 导入、运行与进入容器
docker load --input <image-name.tar>
docker run --name <container-name> -itd <image-id|repo:tag>
docker exec -it <container-name> /bin/bash

# 镜像打标与容器清理
docker tag <image-id> <repo:tag>
docker stop $(docker ps -a -q)
docker container prune
docker rmi -f <image-id|repo:tag>
docker logs --since 30m <container-id>
```
