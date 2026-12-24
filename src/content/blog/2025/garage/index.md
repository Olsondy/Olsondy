---
title: 低配服务器自建 S3 存储：Garage 部署与使用
description: 记录在低配云主机上选择并部署轻量级 S3 兼容对象存储 Garage 的过程、域名配置踩坑及 Web UI / AWS CLI 接入方法。
pubDate: '2025-12-12T10:20:12.050Z'
lastModDate: '2025-12-26T16:53:01.081Z'
category: tech
tags:
  - linux
  - devops
  - s3
  - self-hosted
---

手头有一台配置不高的云主机，想给自己的一些项目搭一套兼容 S3 协议的对象存储。

动手前把常见方案过了一遍：用 Nginx 反代静态资源缺少标准 S3 接口；云厂商 COS/OSS 省心，但需要操心流量计费与防刷；而自建 MinIO 或 Ceph 对一台低配主机来说又显得过重。对比下来，我最后选了 **Garage**——一个定位轻量、兼容 S3 协议、能在较低配置服务器上稳定运行的开源对象存储。

这篇文章记录从准备配置文件、通过 `podman-compose` 拉起服务，到用 Web UI 初始化并接入 AWS CLI 的完整过程。

## 准备工作

开始之前只需要三样东西：

- 一个可配泛解析的域名
- 一台云主机或云服务器
- 已安装 Docker 或 Podman

## 准备核心配置与一个域名坑

部署 Garage 和 Web UI 前，先准备一份 `garage.toml`（存放位置可自定义，关键配置项可参考 [Garage 官方配置文档](https://garagehq.deuxfleurs.fr/documentation/reference-manual/configuration/#s3_root_domain)）：

```toml
metadata_dir = "/var/lib/garage/meta"
data_dir = "/var/lib/garage/data"
db_engine = "sqlite"

replication_factor = 1

rpc_bind_addr = "[::]:3901"
rpc_public_addr = "localhost:3901"
rpc_secret = "<replace-with-64-hex-secret>"

[s3_api]
s3_region = "garage"
api_bind_addr = "[::]:3900"
root_domain = ".s3-garage.example.com"

[s3_web]
bind_addr = "[::]:3902"
root_domain = ".web-garage.example.com"
index = "index.html"

[admin]
api_bind_addr = "[::]:3903"
admin_token = "<replace-with-admin-token>"
metrics_token = "<replace-with-metrics-token>"
```

这里有一个亲自踩过的配置坑，建议提前注意：

> `[s3_api]` 中的 `root_domain` 决定了后续访问存储桶的域名形式。Garage 约定按 `<bucket>.s3-garage.example.com` 的格式访问——比如新建一个 `test` 桶，访问地址就是 `test.s3-garage.example.com`。我之前试过直接配成一级域名，结果无法访问，**必须使用带前缀的二级域名**。

另外，上面的 `rpc_secret`、`admin_token` 和 `metrics_token` 请用随机十六进制字符串替换（例如通过 `openssl rand -hex 32` 生成），切勿直接复用示例值或将真实密钥提交到公开仓库。

## 用 Compose 一键启动

为了顺便获得图形化管理界面，我在同一个 `podman-compose.yml` 里把 [garage-webui](https://github.com/khairul169/garage-webui) 也配了进去（Docker Compose 同样适用）。

先创建工作目录：

```bash
mkdir -p /podman_data/garage
```

再编写编排文件：

```yaml
version: '3'
services:
  # 存储服务
  garage:
    image: dxflrs/garage:v1.1.0
    container_name: garage
    restart: unless-stopped
    ports:
      - '3900:3900' # S3 API
      - '3901:3901' # RPC
      - '3902:3902' # S3 Web
      - '3903:3903' # Admin API & '/metrics' for Prometheus
    volumes:
      - ./garage/garage.toml:/etc/garage.toml
      - ./garage/meta:/var/lib/garage/meta
      - ./garage/data:/var/lib/garage/data
    environment:
      - TZ=Asia/Shanghai
    networks:
      - techwork_net

  # Garage UI 界面
  webui:
    image: khairul169/garage-webui:latest
    container_name: garage-webui
    restart: unless-stopped
    ports:
      - '3909:3909'
    volumes:
      - ./garage/garage.toml:/etc/garage.toml:ro
    environment:
      API_BASE_URL: 'http://garage:3903'
      S3_ENDPOINT_URL: 'http://garage:3900'
    networks:
      - techwork_net

networks:
  techwork_net:
    driver: bridge
```

启动服务后，在浏览器访问 `http://<你的服务器IP>:3909` 即可进入控制台。

## 用 Web UI 完成初始化

Web UI 本质上是把 Garage 的命令行操作简化成了页面点击（如果不装 UI，也完全可以用 `garage` CLI 完成）。首次进入后按以下四步操作即可：

### 关联节点

![](./image.png)

![](./image-1.png)

### 创建 Key

![](./image-2.png)

### 创建 Bucket

![](./image-3.png)

### 授权读写

![](./image-4.png)

## 接入 AWS CLI 客户端

由于 Garage 兼容 S3 协议，支持 S3 的客户端工具（比如 MinIO Client 或 Amazon S3 Client）都可以直接对接。这里以安装和配置 AWS CLI v2 为例：

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo yum install unzip
unzip awscliv2.zip
sudo ./aws/install
```

接着可以通过 `aws configure` 交互式配置，注意两处参数：

- **AWS Access Key ID / Secret Access Key**：填入上面在 Garage 中生成的 `Key ID` 与 `Secret key`
- **Default region name**：必须填 `garage`（与配置保持一致）
- **Default output format**：推荐填 `json`，方便脚本解析输出

配置会保存在 `~/.aws/credentials` 和 `~/.aws/config` 中。如果同时要管理多个环境，也可以把环境变量写进独立的 `~/.awsrc`，用时执行 `source ~/.awsrc`：

```bash
export AWS_ACCESS_KEY_ID="<put-your-key-id>"
export AWS_SECRET_ACCESS_KEY="<put-your-secret-key>"
export AWS_DEFAULT_REGION="garage"
export AWS_ENDPOINT_URL="http://localhost:3900" # 替换为你的 Garage 实际地址和端口
```

## 小结

用 `podman-compose` 把 Garage 本体与 `garage-webui` 一起跑起来之后，在低配云主机上就能得到一套标准、好管理的对象存储服务：网页端初始化节点和权限，客户端侧直接沿用熟悉的 AWS CLI 或其他 S3 SDK，唯一要提前避开的坑就是 `root_domain` 必须使用带前缀的二级域名。如果你也需要一套轻量自建 S3 方案，这套配置可以直接作为起点。
