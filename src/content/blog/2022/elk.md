---
title: macOS 下 Elasticsearch 7.16 与 Kibana 入门记录
description: macOS 下使用 Homebrew 安装 Elasticsearch 7.16 与 Kibana、离线安装 IK 分词插件及基础 REST API 操作记录。
pubDate: '2021-12-17T11:00:01.050Z'
lastModDate: '2023-09-25T06:00:01.081Z'
category: tech
tags:
  - database
  - elasticsearch
  - kibana
---

## 环境准备与安装

> 版本：Elasticsearch 7.16.1、Kibana 7.x

- 本地安装均为单机模式，用于学习 Elasticsearch 与 Kibana 基础概念，集群搭建可参考官方文档。

### 环境信息

- macOS Catalina 10.15.4
- Homebrew v3.3.8

### 安装步骤

- Elasticsearch 安装参考 [Elasticsearch Homebrew 官方文档](https://www.elastic.co/guide/en/elasticsearch/reference/current/brew.html)。
- 在终端新窗口执行以下命令安装 Kibana：

```bash
brew install elastic/tap/kibana-full
```

等待安装完成，终端会提示启动方式（Elasticsearch 同理）：

```text
To have launchd start elastic/tap/kibana-full now and restart at login:
  brew services start elastic/tap/kibana-full
Or, if you don't want/need a background service you can just run:
  kibana
```

### 常见问题

> 使用 `elastic/tap` 安装时若遇到 GitHub 443 连接超时，可在网络通畅时重试或配置代理后再安装。

## 配置与常用操作

### Elasticsearch

先不要急于启动，前往安装目录调整基础配置：

- 打开 `/usr/local/etc/elasticsearch/elasticsearch.yml`，按需调整端口、集群名与节点名。
- 打开 `jvm.options`，调整堆内存大小（如 `-Xms2g -Xmx2g`）。
- 启动服务：

```bash
elasticsearch
```

浏览器访问 `http://localhost:9200/` 或在终端执行 `curl http://localhost:9200`，返回类似以下 JSON 表示启动成功：

```json
{
  "name": "node-1",
  "cluster_name": "elasticsearch_local",
  "cluster_uuid": "<cluster-uuid>",
  "version": {
    "number": "7.16.1",
    "build_flavor": "default",
    "build_type": "tar",
    "build_hash": "5b38441b16b1ebb16a27c107a4c3865776e20c53",
    "build_date": "2021-12-11T00:29:38.865893768Z",
    "build_snapshot": false,
    "lucene_version": "8.10.1",
    "minimum_wire_compatibility_version": "6.8.0",
    "minimum_index_compatibility_version": "6.0.0-beta1"
  },
  "tagline": "You Know, for Search"
}
```

### REST API 基础操作

> REST API 差异随版本较大，建议直接查阅对应版本的 [Elasticsearch REST API 官方文档](https://www.elastic.co/guide/en/elasticsearch/reference/current/rest-apis.html)。

#### 新增索引

```bash
curl -XPUT "http://localhost:9200/twitter"
# 返回结果：
# {"acknowledged":true,"shards_acknowledged":true,"index":"twitter"}
```

#### 初始化 Mapping 信息

```bash
curl -XPUT "http://localhost:9200/twitter" -H 'Content-Type: application/json' -d'
{
  "mappings": {
    "properties": {
      "name": { "type": "text" },
      "datetime": { "type": "date" },
      "email": { "type": "keyword" }
    }
  }
}'
```

> 7.x 版本已移除 mapping type，配置方式与旧版中文教程不同，详见 [Removal of mapping types](https://www.elastic.co/guide/en/elasticsearch/reference/current/removal-of-types.html)。

#### 新增单个 Mapping 字段

不要重复调用上面的索引初始化接口（会触发索引已存在错误），应使用 `_mappings` 接口追加字段：

```bash
curl -XPUT "http://localhost:9200/twitter/_mappings?include_type_name=false&pretty" \
  -H 'Content-Type: application/json' -d'
{
  "properties": {
    "desc": {
      "type": "text"
    }
  }
}'
# 返回结果：
# { "acknowledged" : true }
```

#### 设置中文分词属性与安装 IK 插件

若未安装分词插件直接指定 `ik_smart`：

```bash
curl -XPUT "http://localhost:9200/twitter/_mappings?include_type_name=false&pretty" \
  -H 'Content-Type: application/json' -d'
{
  "properties": {
    "message": {
      "type": "text",
      "analyzer": "ik_smart"
    }
  }
}'
```

会返回 400 错误提示未配置对应 analyzer，此时需要先检查并安装 IK 分词插件：

```bash
# 查看已安装插件（输出为空表示未安装）
curl -XGET "http://localhost:9200/_cat/plugins"
```

从 [elasticsearch-analysis-ik Releases](https://github.com/medcl/elasticsearch-analysis-ik/releases) 获取与当前 ES 版本一致的压缩包。如果线上安装因网络超时失败：

```bash
elasticsearch-plugin install https://github.com/medcl/elasticsearch-analysis-ik/releases/download/v7.16.1/elasticsearch-analysis-ik-7.16.1.zip
```

可改为离线手动解压到插件目录：

```bash
cd /usr/local/var/elasticsearch/plugins/
mkdir ik
mv /path/to/elasticsearch-analysis-ik-7.16.1.zip /usr/local/var/elasticsearch/plugins/ik/
cd ik
unzip elasticsearch-analysis-ik-7.16.1.zip
```

重启 `elasticsearch` 后再次设置分词 mapping 并检查索引结构：

```bash
curl -XPUT "http://localhost:9200/twitter/_mappings?include_type_name=false&pretty" \
  -H 'Content-Type: application/json' -d'
{
  "properties": {
    "message": {
      "type": "text",
      "analyzer": "ik_smart"
    }
  }
}'

# 确认 mapping 已更新
curl -XGET "http://localhost:9200/twitter?pretty"
```

> 注意：已存在的字段 mapping 不支持直接删除或原地修改类型。

#### 新增或更新文档

根据 `/_doc/{_id}` 匹配：已存在对应 ID 时更新，不存在则新增（7.x 中 `/_doc` 路径固定）：

```bash
curl -XPUT "http://localhost:9200/twitter/_doc/demo" \
  -H 'Content-Type: application/json' -d'
{
  "name": "demo",
  "datetime": "2021-12-16",
  "email": "user@example.com"
}'
```

#### 列出所有索引与调整单机副本数

```bash
curl -XGET "http://localhost:9200/_cat/indices?v"
```

单机模式下索引若因未分配副本显示 `yellow` 状态，可将副本数设为 `0`：

```bash
curl -XPUT "http://localhost:9200/_settings" \
  -H 'Content-Type: application/json' -d'
{
  "number_of_replicas": 0
}'
```

### Kibana

> Kibana 本地启动后会自动连接本机 Elasticsearch，无需额外修改基础连接地址。

- 浏览器访问 `http://localhost:5601` 确认启动成功，可按需在配置文件中设置中文界面（`i18n.locale: "zh-CN"`）。
