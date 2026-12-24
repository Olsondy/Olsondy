---
title: Linux 下 Java JAR 应用启动脚本速查
description: Linux 环境下通过内置多环境 profile 或指定外置配置文件启动 Spring Boot JAR 应用的常用脚本。
pubDate: '2022-11-12T16:00:31.050Z'
lastModDate: '2023-04-25T06:00:01.081Z'
category: tech
tags:
  - linux
  - java
  - spring-boot
---

## 多环境启动脚本

使用 JAR 包内置的多环境配置文件（通过 `--spring.profiles.active` 指定环境，并按需配置堆内存、OOM 转储与远程调试参数）：

```bash
#!/bin/sh
JAVA_HOME=/opt/jdk
CLASSPATH=.:$JAVA_HOME/lib/tools.jar
PATH=$JAVA_HOME/bin:$PATH
export JAVA_HOME CLASSPATH PATH

mkdir -p /app/logs/app
cd /app/logs/app || exit 1

nohup java -Xms2048m -Xmx2048m \
  -XX:+UseParallelGC \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/tmp/app-dump.hprof \
  -Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=<debug-port> \
  -jar /app/app.jar \
  --spring.profiles.active=dev > /app/logs/app/app.log 2>&1 &
```

> 若使用 JDK 8 及以下版本，可按需保留 `-XX:MaxPermSize=512M`（JDK 8+ 已替换为 `-XX:MaxMetaspaceSize`）。

## 指定外置配置文件启动

直接通过命令行参数加载外部配置文件：

```bash
java -Dfile.encoding=UTF-8 -jar ./app.jar --spring.config.location=./application.yaml
```
