---
title: Docker 搭建 Confluence 企业 Wiki
description: 记录在 CentOS 7 上通过 Docker 与 MySQL 5.7 搭建 Confluence 7.9.3 企业内部 Wiki 的完整步骤与常见问题。
pubDate: '2023-09-24T16:00:31.050Z'
lastModDate: '2023-10-19T14:32:34.081Z'
category: tech
tags:
  - linux
  - docker
  - wiki
  - confluence
---

在企业内部协作中，文档、方案设计、会议纪要和项目规格往往分散在各处。借助 Confluence 搭建内部 Wiki，团队可以在统一平台上创建、分享和讨论文档，便于知识沉淀与跨小组协同。

本文记录在 CentOS 7 服务器上通过 Docker 部署 Confluence 7.9.3 并接入 MySQL 5.7 的完整过程。

## 环境准备

本次部署使用的基础环境与组件版本如下：

- CentOS 7
- Docker
- MySQL 5.7
- Confluence 7.9.3

## 安装部署

### 构建 Confluence 镜像

准备离线代理包 `atlassian-agent-v1.2.3.zip` 并解压出 `atlassian-agent.jar`，编写 `Dockerfile` 将其打包进 Confluence 镜像并配置启动参数：

```dockerfile
# 使用 Confluence 镜像
FROM cptactionhank/atlassian-confluence:latest
USER root

# 将代理包加入容器
COPY "atlassian-agent.jar" /opt/atlassian/confluence/

# 设置启动时加载代理包
RUN echo 'export CATALINA_OPTS="-javaagent:/opt/atlassian/confluence/atlassian-agent.jar ${CATALINA_OPTS}"' >> /opt/atlassian/confluence/bin/setenv.sh
```

在 `Dockerfile` 所在目录构建镜像：

```bash
docker build -t confluence:latest .
```

### 启动 Confluence 容器

挂载宿主机数据目录并映射服务端口启动容器：

```bash
docker run -d --name confluence \
  --restart always \
  -p 23915:8090 \
  -e TZ="Asia/Shanghai" \
  -v /home/docker-data/confluence:/var/atlassian/confluence \
  confluence:latest
```

### 部署 MySQL 5.7

先创建宿主机上的数据、日志与配置目录，再拉起 MySQL 5.7 容器（启动命令中的密码请替换为实际强密码）：

```bash
mkdir -p /home/docker-data/mysql-5.7/mysql_data \
  /home/docker-data/mysql-5.7/logs \
  /home/docker-data/mysql-5.7/conf

docker run -itd --name mysql \
  -p 3308:3306 \
  -e MYSQL_ROOT_PASSWORD=<your-mysql-root-password> \
  -e MYSQL_ROOT_HOSTS=% \
  -v /etc/localtime:/etc/localtime:ro \
  -v /home/docker-data/mysql-5.7/mysql_data:/var/lib/mysql \
  -v /home/docker-data/mysql-5.7/conf:/etc/mysql/conf.d \
  -v /home/docker-data/mysql-5.7/logs:/mysql/logs \
  mysql:5.7 --lower_case_table_names=1
```

## 初始化配置

### 生成并填入激活码

访问已部署好的 Confluence 域名或地址，按页面引导进入授权配置步骤。在本地找到 `atlassian-agent.jar`，可以先查看参数说明：

```bash
java -jar /path/to/atlassian-agent.jar
```

关键参数包括：

- `-d`：Data Center 授权模式
- `-m`：授权邮箱
- `-n`：授权名称
- `-o`：组织名称或站点地址
- `-p`：产品标识（Confluence 对应 `conf`）
- `-s`：页面显示的 Server ID

按实际信息生成 Confluence 激活码：

```bash
java -jar /path/to/atlassian-agent.jar \
  -d \
  -m <your-email> \
  -n <your-org-name> \
  -p conf \
  -o http://<your-host> \
  -s <your-server-id>
```

将生成的激活码复制到初始化页面对应的输入框中继续下一步：

![Confluence 激活码配置页面](./confluence01.png)

### 创建数据库与授权

进入 MySQL 执行以下 SQL，创建 `utf8mb4` 编码的数据库与专属账号，并将全局事务隔离级别调整为 `READ-COMMITTED`（Confluence 7.x 对字符集和隔离级别有明确要求）：

```sql
DROP DATABASE IF EXISTS confluence;

-- 1. 创建数据库，Confluence 7.x 需指定 utf8mb4 编码
CREATE DATABASE IF NOT EXISTS confluence
  DEFAULT CHARACTER SET utf8mb4
  COLLATE utf8mb4_bin;

-- 2. 创建 Confluence 专属账号（请替换为强密码）
CREATE USER 'confluence_user'@'%' IDENTIFIED BY '<your-db-password>';

-- 3. 授予数据库权限
GRANT ALL PRIVILEGES ON confluence.* TO 'confluence_user'@'%' WITH GRANT OPTION;

-- 4. 调整事务隔离级别为 READ-COMMITTED
SHOW VARIABLES LIKE 'transaction%';
SET GLOBAL tx_isolation = 'READ-COMMITTED';
FLUSH PRIVILEGES;
```

在 Confluence 初始化向导中填入对应的数据库连接信息，完成初始化：

![Confluence 数据库配置页面](./confluence02.png)

## 常见问题

实际部署过程中比较容易踩到以下两个坑：

- **中文乱码问题**：除了建库时指定 `utf8mb4` 外，在 Confluence 的 JDBC 数据库连接串中也要确认显式配置了字符编码参数。
- **Docker 网络连通性问题**：如果初始化时无法连接数据库，可以先进入 Confluence 容器内测试能否访问宿主机对应端口，排查防火墙或容器网络配置。

完成以上步骤后，一套基于 Docker 的 Confluence 内部 Wiki 就可以正常运行并交付团队使用了。
