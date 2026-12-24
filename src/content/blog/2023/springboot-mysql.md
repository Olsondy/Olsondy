---
title: Spring Boot 连接 MySQL 慢 14 小时的时区排查
description: 排查 Spring Boot + Docker 部署 MySQL 场景下数据时间慢 14 小时（UTC-6）的四个关键检查点。
pubDate: '2023-12-04T12:00:31.050Z'
lastModDate: '2023-12-12T17:00:01.081Z'
category: tech
tags:
  - spring-boot
  - mysql
  - java
  - docker
---

在容器化环境里跑 **Spring Boot + MySQL** 时，踩过一个挺经典的时间问题：应用写入数据库后，时间字段慢了整整 **14 个小时**——相当于原本期望的东八区（`UTC+8`），最终落库变成了西六区（`UTC-6`，美洲中部时间）。

出现这种跨越四个层级的时区偏差，单改某一个地方往往排查不彻底。下面是我从宿主机、容器、MySQL 实例到应用层逐一核对的排查步骤。

## 排查宿主机系统时间

先把最底层的服务器时区排除掉。登录宿主机检查当前时间与时区：

```bash
date
date -R
```

如果看到的不是 `CST` 时区，可以通过 `tzselect` 选择对应地区，或直接软链/覆盖上海时区文件并同步硬件时钟：

```bash
cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
sudo hwclock -w
hwclock -r
```

## 检查容器的时区挂载

因为 MySQL 跑在容器里，即使宿主机时区对了，容器内部如果没有同步环境变量和 `/etc/localtime`，依然可能走默认时区。启动容器时建议显式挂载宿主机时间文件并传入 `TZ`：

```bash
podman run -p 3307:3306 --name mysql -e MYSQL_ROOT_PASSWORD=<your-password> \
  --restart always \
  -e TZ=Asia/Shanghai \
  -v /etc/localtime:/etc/localtime:ro \
  -v /path/to/mysql/data:/var/lib/mysql \
  -v /path/to/mysql/conf/my.cnf:/etc/mysql/conf.d/my.cnf \
  -v /path/to/mysql/logs:/mysql/logs \
  -itd mysql:latest \
  --lower_case_table_names=1 \
  --character-set-server=utf8mb4 \
  --collation-server=utf8mb4_unicode_ci
```

## 核对 MySQL 实例时区

容器启动后，连进数据库看看 MySQL 自己认定的当前时间和时区变量：

```sql
-- 查看数据库当前时间
select now();
-- 查看 time_zone 与 system_time_zone
show variables like "%time_zone%";
```

如果 `time_zone` 为 `SYSTEM` 而 `system_time_zone` 显示 `CST`，在部分 JDBC 驱动版本下会因为 `CST` 存在歧义（既可指中国标准时间 `UTC+8`，也可指美国中部时间 `UTC-6`）导致 14 小时偏差。

可以临时在会话或全局设置 `+8:00` 验证：

```sql
set global time_zone = '+8:00';
set time_zone = '+8:00';
```

要永久生效，建议直接写进 MySQL 配置文件 `my.cnf` 并**重启 MySQL 容器**：

```ini
[mysqld]
default-time-zone = '+08:00'
character-set-server = utf8mb4
```

## 校准应用层连接与序列化

数据库侧对齐之后，再检查 Spring Boot 应用本身的两处配置：

1. **JDBC 连接串**：显式带上 `serverTimezone=Asia/Shanghai` 参数。
2. **Jackson 序列化**：确认全局时间格式与时区配置明确指向东八区（`GMT+8`）：

```yaml
spring:
  jackson:
    date-format: 'yyyy-MM-dd HH:mm:ss'
    time-zone: 'GMT+8'
```

## 小结

“差 14 小时”本质上是东八区（`UTC+8`）与西六区（`UTC-6`）在 `CST` 时区名称歧义下撞到了一起。按**宿主机 → 容器挂载 → MySQL 配置 → JDBC / Jackson** 这四步由下往上把时区全部显式锁定为东八区，就能稳定避免写入和读取出现跨天错位。
