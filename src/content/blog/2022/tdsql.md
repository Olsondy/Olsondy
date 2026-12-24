---
title: TDSQL 部署手册
description: TDSQL 多节点集群部署步骤与 Ansible 配置记录
pubDate: '2022-12-10T06:38:45.401Z'
lastModDate: '2023-04-25T05:58:25.682Z'
category: tech
tags:
  - database
  - tdsql
---

## 节点规划

- 主节点：`<node1-ip>`（`mac1`）
- 从节点：`<node2-ip>`（`mac2`）、`<node3-ip>`（`mac3`）、`<node4-ip>`（`mac4`）
- 网卡：`ens33`

## 所有节点基础准备（mac1 ~ mac4）

1. 配置主机名与 `/etc/hosts` 映射：

```bash
hostnamectl set-hostname mac1 # 各节点分别设为 mac1 ~ mac4
cat >> /etc/hosts << EOF
<node1-ip> mac1
<node2-ip> mac2
<node3-ip> mac3
<node4-ip> mac4
EOF
```

2. 开启 NTP 时间同步并创建存储目录：

```bash
yum -y -C install ntp
# 主节点使用本地时钟（127.127.1.0 iburst），从节点指向 <node1-ip>
systemctl restart ntpd.service

mkdir -p /data /data1
```

## 主节点初始化与 Ansible 配置（mac1）

1. 配置免密登录至各节点：

```bash
ssh-keygen -t rsa
for ip in <node1-ip> <node2-ip> <node3-ip> <node4-ip>; do
  ssh-copy-id -i /root/.ssh/id_rsa.pub "$ip"
done
```

2. 编写主机清单 `/root/tdsql_10.3.17.3.0/tdsql_install/tdsql_hosts`（按角色分别填入 `<node1-ip>` ~ `<node4-ip>`）。

3. 编写全局变量 `/root/tdsql_10.3.17.3.0/tdsql_install/group_vars/all`（关键凭证字段已脱敏）：

```yaml
---
tdsql_sche_netif: ens33
tdsql_os_pass: <replace-with-os-password>
tdsql_zk_rootdir: /tdsqlzk
tdsql_zk_domain_name: tdsql_test_zk
tdsql_zk_clientport: 2118
tdsql_zk_serverport1: 2338
tdsql_zk_serverport2: 2558

tdsql_metadb_ip: <node1-ip>
tdsql_metadb_port: 15001
tdsql_metadb_ip_bak: <node1-ip>
tdsql_metadb_port_bak: 15001
tdsql_metadb_user: <metadb-user>
tdsql_metadb_password: <replace-with-metadb-password>

tdsql_hdfs_ssh: 22
tdsql_hdfs_datadir: /data2/hdfs,/data3/hdfs,/data4/hdfs
tdsql_kafka_logdir: /data2/kafka,/data3/kafka,/data4/kafka
tdsql_consumer_netif: ens33
tdsql_es7_mem: 4
tdsql_es7_base_path: /data1/es
tdsql_helper_cluster_name: tdsql
tdsql_mc_netif: ens33
update_tdsqlinstall_packet: mysqlagent
```

## 安装与赤兔初始化

```bash
cd /root/tdsql_10.3.17.3.0/tdsql_install/scripts
source environment_set
sh install_ansible.sh

cd /root/tdsql_10.3.17.3.0/tdsql_install
ansible-playbook -i tdsql_hosts playbooks/tdsql_part1_site.yml
```

完成后访问赤兔控制台：`http://<node1-ip>/tdsqlpcloud`。

> 参考文档：[CSDN 原文参考](https://blog.csdn.net/maibaizhou/article/details/124509511)
