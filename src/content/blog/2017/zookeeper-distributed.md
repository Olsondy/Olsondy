---
title: 基于 ZooKeeper 的分布式应用集中配置管理
description: 记录使用 ZooKeeper 伪分布式集群与 Config Toolkit 实现分布式应用配置集中管理与 Spring 集成的搭建过程。
pubDate: '2017-07-27T13:00:31.050Z'
lastModDate: '2023-09-25T06:00:01.081Z'
category: tech
tags:
  - linux
  - zookeeper
  - java
---

在大型集群和分布式应用中，如果配置文件分散在各个节点上，不仅维护成本高，还很难保证一致性。这篇文章记录如何使用 ZooKeeper 搭建伪分布式协调集群，并借助开源工具包 Config Toolkit 完成配置的集中管理、Web 界面维护以及与 Spring 应用的集成。

## ZooKeeper 简介与集群搭建

[Apache ZooKeeper](http://zookeeper.apache.org) 是为分布式应用设计的高性能协调服务，提供了命名服务、配置管理、分布式锁和分组服务等通用能力，并封装为易用接口，适合共识达成、分组管理与领导者选举等场景。

### 快速解压

上传安装包并解压：

```bash
cd /usr
rz -by
tar -xvf zookeeper-3.4.10.tar.gz
```

### 单机模式

1. 将解压目录下 `conf/zoo_sample.cfg` 复制一份到同目录并重命名为 `zoo.cfg`，按需调整 `dataDir` 属性。
2. 执行解压目录下的 `bin/zkServer.sh start` 启动 ZooKeeper。
3. 执行 `bin/zkCli.sh -server 127.0.0.1:2181` 连接验证。

### ZooKeeper 伪分布式集群安装

伪分布式集群是指在同一台服务器上启动多个 ZooKeeper 实例来模拟集群环境。

**1. 创建实例配置文件**

```bash
cd zookeeper-3.4.10/conf
cp zoo_sample.cfg zoo1.cfg
cp zoo_sample.cfg zoo2.cfg
cp zoo_sample.cfg zoo3.cfg
```

**2. 修改各实例配置**

实例 1（`zoo1.cfg`）：

```ini
tickTime=2000
initLimit=10
syncLimit=5
dataDir=/tmp/zookeeper/datas/data_1
clientPort=2181
dataLogDir=/usr/zookeeper-3.4.10/logs/logs_1
server.1=localhost:2887:3887
server.2=localhost:2887:3888
server.3=localhost:2887:3889
```

实例 2（`zoo2.cfg`）：

```ini
tickTime=2000
initLimit=10
syncLimit=5
dataDir=/tmp/zookeeper/datas/data_2
clientPort=2182
dataLogDir=/usr/zookeeper-3.4.10/logs/logs_2
server.1=localhost:2887:3887
server.2=localhost:2887:3888
server.3=localhost:2887:3889
```

实例 3（`zoo3.cfg`）：

```ini
tickTime=2000
initLimit=10
syncLimit=5
dataDir=/tmp/zookeeper/datas/data_3
clientPort=2183
dataLogDir=/usr/zookeeper-3.4.10/logs/logs_3
server.1=localhost:2887:3887
server.2=localhost:2887:3888
server.3=localhost:2887:3889
```

**3. 准备数据目录与 `myid`**

```bash
mkdir -p /tmp/zookeeper/datas/data_1 \
  /tmp/zookeeper/datas/data_2 \
  /tmp/zookeeper/datas/data_3

mkdir -p /usr/zookeeper-3.4.10/logs/logs_1 \
  /usr/zookeeper-3.4.10/logs/logs_2 \
  /usr/zookeeper-3.4.10/logs/logs_3

echo "1" > /tmp/zookeeper/datas/data_1/myid
echo "2" > /tmp/zookeeper/datas/data_2/myid
echo "3" > /tmp/zookeeper/datas/data_3/myid
```

**4. 启动集群并检查进程**

```bash
/usr/zookeeper-3.4.10/bin/zkServer.sh start zoo1.cfg
/usr/zookeeper-3.4.10/bin/zkServer.sh start zoo2.cfg
/usr/zookeeper-3.4.10/bin/zkServer.sh start zoo3.cfg

jps
```

看到类似以下输出（3 个 `QuorumPeerMain` 进程）即表示 3 个实例均启动成功：

```text
13419 QuorumPeerMain
13460 QuorumPeerMain
13561 Jps
13392 QuorumPeerMain
```

### Java 客户端测试

编写简单的 Java 测试程序验证节点增删改查：

```java
import org.apache.zookeeper.CreateMode;
import org.apache.zookeeper.WatchedEvent;
import org.apache.zookeeper.Watcher;
import org.apache.zookeeper.ZooKeeper;
import org.apache.zookeeper.ZooDefs.Ids;

public class ZooKeeperClient {
    public static void main(String[] args) throws Exception {
        Watcher watcher = new Watcher() {
            @Override
            public void process(WatchedEvent event) {
                System.out.println(event.toString());
            }
        };

        ZooKeeper zk = new ZooKeeper("<your-zk-host>:2181", 3000, watcher);
        System.out.println("====创建节点");
        zk.create("/demoProject", "/demoModule".getBytes(), Ids.OPEN_ACL_UNSAFE, CreateMode.PERSISTENT);
        System.out.println("====查看节点是否安装成功");
        System.out.println(new String(zk.getData("/demoProject", false, null)));
        System.out.println("====修改节点的数据");
        zk.setData("/demoProject", "test".getBytes(), -1);
        System.out.println("====查看修改的节点是否成功");
        System.out.println(new String(zk.getData("/demoProject", false, null)));
        System.out.println("====删除节点");
        zk.delete("/demoProject", -1);
        System.out.println("====查看节点是否被删除");
        System.out.println("节点状态：" + zk.exists("/demoProject", false));
        zk.close();
    }
}
```

运行结果示例：

```text
====创建节点
WatchedEvent state:SyncConnected type:None path:null
====查看节点是否安装成功
/demoModule
====修改节点的数据
====查看修改的节点是否成功
test
====删除节点
====查看节点是否被删除
节点状态：null
```

## Config Toolkit 集成与使用

Config Toolkit 是用于简化本地配置文件向 ZooKeeper 迁移的分布式配置管理工具包。

### 核心模块与特性

主要包含两个模块：

- **Config Toolkit**：封装应用属性配置的获取及更新。
- **ConfigWeb**：提供 Web 界面维护属性配置，支持配置的导入与导出。

核心特性：

- 集中管理集群配置，支持配置热更新。
- 多配置源支持，内置支持 ZooKeeper、本地文件与 HTTP 协议。
- 支持 Spring 集成与本地配置覆盖。
- 提供 Web 管理界面，支持版本控制、灰度发布以及为配置项添加注释。

### 构建与初始化

**1. 编译部署 Web 管理端**

下载源码并编译，将生成的 `config-web.war` 部署到 Tomcat：

```bash
git clone https://github.com/dangdangdotcom/config-toolkit.git
cd config-toolkit/config-zk-web
mvn package
```

**2. 创建初始权限根节点**

通过 ZooKeeper 命令行创建配置根节点。根节点密码默认采用 SHA-1 加密（如需明文密码，可自行修改 `config-zk-web` 鉴权代码）。以根路径 `/demoProject/demoModule`、演示密码 `1` 为例：

```bash
# 使用 Python 计算示例密码的 SHA-1 值
python -c "import hashlib; print hashlib.sha1('1').hexdigest();"
# 输出示例：356a192b7913b04c54574d18c28d46e6395428ab

# 连接 ZooKeeper 创建节点
zkCli.sh -server localhost:2181
create /demoProject 1
create /demoProject/demoModule 356a192b7913b04c54574d18c28d46e6395428ab
```

**3. 在 ConfigWeb 中创建示例配置**

1. 访问 `http://localhost:8080/config-web`。
2. 点击「切换根节点」，输入根路径（如 `/projectx/modulex`）与密码。
3. 点击「新建版本」，输入版本号 `1.0.0`。
4. 在左侧组管理中输入 `demoPropertyGroup`，点击「创建」。
5. 在右侧添加配置项，例如 `test=cool`。

**4. 在项目中引入 Maven 依赖**

```xml
<dependency>
  <groupId>com.dangdang</groupId>
  <artifactId>config-toolkit</artifactId>
  <version>3.2.3-RELEASE</version>
</dependency>
```

### 结合 Spring SpEL 注入配置

在 `applicationContext.xml` 中引入命名空间 Schema：

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:util="http://www.springframework.org/schema/util"
       xmlns:config="https://crnlmchina.github.io/config"
       xsi:schemaLocation="
         http://www.springframework.org/schema/beans
         http://www.springframework.org/schema/beans/spring-beans-4.0.xsd
         http://www.springframework.org/schema/util
         http://www.springframework.org/schema/util/spring-util-4.0.xsd
         https://crnlmchina.github.io/config
         https://crnlmchina.github.io/config/config.xsd">
```

结合 Spring SpEL 声明配置组并注入业务 Bean：

```xml
<!-- SpringUtil Web Configuration -->
<util:properties id="configToolkitConfigs" location="classpath*:config.properties" />

<!-- SpEL ZooKeeper 集成 -->
<config:profile connect-str="#{configToolkitConfigs['zk.address']}"
                root-node="/demoProject/demoModule"
                version="#{configToolkitConfigs['zk.configs.version']}" />
<config:group id="demoPropertyGroup" node="demoProperty-group" />

<!-- 业务 Bean 注入示例 -->
<!--
<bean class="...">
  <property name="name" value="#{demoPropertyGroup['key']}" />
</bean>
-->
```

### 通过 Java 代码获取配置

直接使用 API 读取配置：

```java
ZookeeperConfigProfile configProfile = new ZookeeperConfigProfile(
    "<your-zk-host>:2181",
    "/demoProject/demoModule",
    "1.0.0"
);
GeneralConfigGroup group = new ZookeeperConfigGroup(configProfile, "demoPropertyGroup");

String stringProperty = group.get("test");
Preconditions.checkState("cool".equals(stringProperty));
```

或在 Spring 管理的 Bean 中直接注入 `ZookeeperConfigGroup`：

```java
@Resource
private ZookeeperConfigGroup configGroup;

System.out.println(configGroup.get("test"));
```

## 小结

通过 ZooKeeper 提供可靠的分布式节点存储，再配合 Config Toolkit 提供的 Web 管理台与 Spring 集成能力，可以较低成本将原本散落在各应用节点中的配置文件收拢到统一入口进行版本化管理和动态下发。
