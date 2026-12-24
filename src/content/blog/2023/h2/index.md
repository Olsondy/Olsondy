---
title: H2 嵌入式数据库模式与 Spring Boot 集成
description: 介绍 H2 嵌入式数据库的典型使用场景、TCP Server 与 Embedded 连接模式、Spring Boot 集成配置，以及低版本下 MySQL 建表语法不兼容的排查过程。
pubDate: '2023-12-04T12:00:31.050Z'
lastModDate: '2023-12-12T17:00:01.081Z'
category: tech
tags:
  - java
  - h2
  - database
  - spring-boot
---

在写 Java 单元测试、做本地原型验证，或者给小型应用内嵌本地结构化存储时，单独拉起一套 MySQL 实例往往显得太重。**H2** 是一个用 Java 编写的开源嵌入式关系型数据库引擎，本身只是一个轻量级 `jar` 包，可以直接嵌入应用运行，也不受操作系统平台限制。

这篇文章整理了 H2 的常见使用场景、两种核心连接模式、与 **Spring Boot** 的集成配置，以及我在实际使用时踩过的建库与 MySQL 语法兼容坑。

## 典型应用场景

- **随应用打包发布**：直接嵌入项目内部，用来存储少量本地结构化数据，免去额外部署数据库服务的成本。
- **单元测试隔离**：在测试阶段作为内存数据库运行，启动快、用完即毁，不污染外部测试环境。
- **轻量缓存层**：在需要用 SQL 查询临时数据的场景里，可以当作内存数据库使用。

## 两种核心连接模式

H2 支持多种运行与连接方式，日常最常用的是 **服务器模式（Server Mode）** 与 **内嵌模式（Embedded Mode）**。

### 服务器模式（TCP Server Mode）

在服务器模式下，H2 作为独立进程运行，其他应用通过 TCP 协议远程或本地连接它，适合多个客户端同时访问同一份数据的场景。

通过以下命令可以直接将 H2 以 Server 模式启动，并同时开启 Web 控制台：

```bash
java -classpath h2-2.1.212.jar org.h2.tools.Server \
  -ifNotExists \
  -tcp -tcpPort 9092 -tcpAllowOthers \
  -web -webPort 8092 -browser -webAllowOthers
```

常用启动参数说明：

- `-ifNotExists`：当目标数据库不存在时允许自动创建
- `-tcp`：开启 TCP 服务模式，允许外部应用通过 TCP 连接
- `-tcpPort`：指定 TCP 监听端口
- `-tcpAllowOthers`：允许远程或其他客户端通过 TCP 连接
- `-web`：启动内置 Web 管理控制台
- `-webPort`：指定 Web 控制台端口
- `-browser`：启动后自动打开浏览器访问控制台
- `-webAllowOthers`：允许其他主机访问 Web 控制台

使用 TCP 模式时有几个文件位置需要留意：

- 必须先用上述命令拉起 H2 服务端，客户端才能通过 `jdbc:h2:tcp://...` 正常连接。
- 建库成功后，会在 JDBC URL 指定的目录下生成两个文件：`*.mv.db`（数据存储文件）和 `*.trace.db`（运行日志文件）。
- H2 还会在当前用户主目录（`~`）下生成 `.h2.server.properties` 配置记录文件（Windows 下在 `C:\Users\<用户名>\`，macOS 下在 `/Users/<用户名>/`，Linux 下在 `/home/<用户名>/`）。

### 内嵌模式（Embedded Mode）

内嵌模式下，应用与数据库运行在同一个 JVM 进程内，通过 JDBC 直接连接。它既支持纯内存运行，也支持文件持久化，性能表现最好，但同一时间只允许单个客户端连接。

![H2 内嵌模式连接示意](./embed-me.png)

## 与 Spring Boot 集成

在 Spring Boot 项目中集成 H2 非常直接。下面以内存模式为例展示 `application.yml` 的核心配置（注释中同时保留了文件模式与 TCP 模式的 JDBC URL 写法，按需切换即可）：

```yaml
spring:
  datasource:
    # 内存模式（mem）
    url: jdbc:h2:mem:chore;MODE=MySQL;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
    # 文件模式（file）
    # url: jdbc:h2:file:~/chore;MODE=MySQL;AUTO_SERVER=true
    # TCP 服务模式（tcp）
    # url: jdbc:h2:tcp://localhost/~/h2-data/chore;MODE=MySQL;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
    driver-class-name: org.h2.Driver
    username: <your-username>
    password: <your-password>
    # Spring Boot 2.5.x 以下版本使用：
    # schema: classpath:db/schema.sql

  # Spring Boot 2.5.x 及以上版本已弃用 spring.datasource.schema，改用 spring.sql.init
  sql:
    init:
      mode: always
      schema-locations: ['classpath:db/schema.sql']
      data-locations: ['classpath:db/init.sql']

  h2:
    console:
      enabled: true # 开启内置 Web 控制台
      path: /h2-console
```

启动 Spring Boot 服务后，在浏览器访问 `http://<ip>:<port>/h2-console`，填入配置文件中相同的 `spring.datasource.url` 与账号密码，即可在 Web 控制台里直接查看和调试内存中的 H2 数据库：

![H2 Web 控制台登录界面](./embed.png)

![H2 Web 控制台查询界面](./embed-web.png)

## 常见问题与踩坑排查

### 首次连接提示数据库不存在

在以 TCP 服务模式启动 H2 时，**务必加上 `-ifNotExists` 参数**，否则首次通过客户端连接尚未创建的数据库时会直接报错提示数据库文件不存在。

### MySQL 建表语法不兼容

我在应用启动时通过 `schema.sql` 自动执行建表脚本，DDL 使用了 MySQL 风格的列注释语法：

```sql
DROP TABLE IF EXISTS TEST;
CREATE TABLE TEST (
  ID INT PRIMARY KEY comment '主键',
  NAME VARCHAR(255) NOT NULL comment '名字'
);
```

尽管连接串已经显式配置了 `MODE=MySQL`（如 `jdbc:h2:tcp://localhost/~/h2-data/chore;MODE=MySQL`），启动和在 Web 控制台手动执行时依然报错。排查后发现当时使用的依赖版本偏旧（`h2-1.4.199.jar`）：

![H2 低版本执行 MySQL DDL 报错](./ddl-error.png)

这个问题有两种解决思路：

1. **调整为标准 H2 注释语法**：将表注释和列注释改用 `COMMENT ON` 单独声明（注意表注释本身就需要单独用 `COMMENT ON TABLE` 声明）：

```sql
DROP TABLE IF EXISTS TEST;
CREATE TABLE TEST (
  ID INT PRIMARY KEY,
  NAME VARCHAR(255) NOT NULL
);

COMMENT ON TABLE TEST IS 'demo';
COMMENT ON COLUMN TEST.ID IS '主键';
COMMENT ON COLUMN TEST.NAME IS '名字';
```

2. **升级 H2 版本（推荐）**：将依赖升级到较新版本（实测 `h2-2.1.212.jar`），即使不额外配置 `MODE=MySQL` 也能直接兼容上述 MySQL 建表语法，说明确实是旧版本的语法解析限制导致的。

![升级 H2 版本后建表成功](./ddl-success.png)

## 小结

H2 的核心价值在于“零外部依赖即可跑标准 SQL”，在本地开发、单元测试与轻量嵌入场景中非常好用。实际落地时，按需在 **Embedded** 与 **TCP Server** 模式间做取舍，启动服务端记得带上 `-ifNotExists`，并与 Spring Boot 搭配较新版本的 H2 驱动，就能避开大部分环境与语法兼容坑。
