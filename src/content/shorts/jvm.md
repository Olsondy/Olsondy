---
title: JVM 线程与内存排查常用命令速查
description: Linux 下排查 Java 进程资源占用、线程堆栈、GC 与堆内存的常用 JVM 命令速查。
pubDate: '2023-12-04T12:00:31.050Z'
lastModDate: '2023-12-12T17:00:01.081Z'
category: tech
tags:
  - jvm
  - linux
  - java
---

## 查看 Java 进程的资源使用情况

```bash
top
ps aux
```

## 查看指定 Java 进程的线程、GC 与堆内存情况

```bash
# 查看进程内各线程的 CPU 占用
top -Hp <pid>
ps -mp <pid> -o THREAD,tid,time

# 将十进制线程 ID 转为十六进制（用于匹配 jstack 中的 nid）
printf "%x\n" <tid-dec>

# 输出指定线程堆栈（tid 为 0x 开头的十六进制线程 ID，-A 30 输出后续 30 行）
jstack -l <pid> | grep <tid-hex> -A 30

# 查看 GC 情况：各代内存使用大小 / 占用百分比
jstat -gc <pid>
jstat -gcutil <pid>

# 查看 JVM 配置以及堆各区域使用情况
jmap -heap <pid>

# 查看堆中对象占用情况（加 :live 仅统计活跃对象）
jmap -histo <pid>
jmap -histo:live <pid>

# 导出堆转储文件（后缀通常使用 .hprof 或 .dump）
jmap -dump:format=b,file=<dump-file>.hprof <pid>
```
