---
title: WordPress 电商独立站搭建与迁移实战
description: 记录在 Ubuntu 上基于 OpenLiteSpeed、MariaDB 与 WordPress（Astra + WooCommerce + Elementor）搭建、迁移、排错及运维电商独立站的完整流程。
pubDate: '2024-07-02T10:00:31.050Z'
lastModDate: '2023-07-05T10:17:01.081Z'
category: tech
tags:
  - wordpress
  - litespeed
  - mariadb
  - woocommerce
  - self-hosted
---

从零搭建一个面向海外访客的电商独立站，既要兼顾页面加载速度，又要能顺滑地完成站点迁移、域名切换和批量商品维护。我在 Ubuntu 服务器上选用了 **OpenLiteSpeed + MariaDB + WordPress** 的组合，配合 **Astra 主题、WooCommerce 电商插件与 Elementor 编辑器** 跑通了整套上线与运维链路。

这篇文章把从底层服务部署、已有站点迁移、高频故障排查到日常数据库运维 SQL 的完整实操记录整理出来，方便后续复盘与复用。

## 基础环境搭建（Ubuntu + OpenLiteSpeed）

以下操作基于 Ubuntu 环境，搭配 OpenLiteSpeed（LSWS）与 PHP 7.4。

### 准备 SSL 证书目录与安装 OpenLiteSpeed

先建好存放 SSL 证书的目录并收紧权限（证书可由主机商提供、自行购买或使用 Cloudflare 源服务器证书，也可以直接放到 `/usr/local/lsws/conf/cert`）：

```bash
sudo mkdir -p /usr/local/ssl
sudo chown -R root:root /usr/local/ssl
sudo chmod -R 400 /usr/local/ssl
```

接着更新系统源，安装 OpenLiteSpeed 及 WordPress 所需的 PHP 7.4 扩展：

```bash
sudo apt-get update
sudo apt-get upgrade

# 安装 OpenLiteSpeed 仓库与主程序
wget -O - https://repo.litespeed.sh | sudo bash
sudo apt-get install openlitespeed

# 安装 PHP 7.4 及常用扩展
sudo apt install lsphp74 lsphp74-common lsphp74-curl lsphp74-imap \
  lsphp74-json lsphp74-mysql lsphp74-opcache lsphp74-imagick
```

### 配置对象缓存与 PHP 参数

如果需要配合 LiteSpeed Cache 开启对象缓存，可以按需安装 Redis 或 Memcached（二选一即可）：

```bash
# 方案一：Redis
sudo apt install lsphp74-redis redis
sudo systemctl start redis-server
sudo systemctl enable redis-server

# 方案二：Memcached
sudo apt install lsphp74-memcached memcached
```

然后编辑 `/usr/local/lsws/lsphp74/etc/php/7.4/litespeed/php.ini`，调高上传限制与内存上限，并启动 `lsws` 服务：

```ini
upload_max_filesize = 50M
post_max_size = 50M
memory_limit = 512M
```

```bash
sudo systemctl start lsws
```

### 安装并初始化 MariaDB

安装 MariaDB 并运行安全初始化向导：

```bash
sudo apt update
sudo apt install mariadb-server
sudo mysql_secure_installation
sudo mysql
```

进入数据库终端后，创建站点库和专用账号（请将占位符替换为实际库名、用户名与强密码）：

```sql
CREATE DATABASE <db_name>;
CREATE USER '<db_user>'@'%' IDENTIFIED BY '<db_password>';
GRANT ALL PRIVILEGES ON <db_name>.* TO '<db_user>'@'localhost';
-- 如需允许远程主机访问，可改为：
-- GRANT ALL PRIVILEGES ON <db_name>.* TO '<db_user>'@'%' IDENTIFIED BY '<db_password>';
FLUSH PRIVILEGES;
```

如果确实需要开放 MariaDB 远程连接，编辑 `/etc/mysql/mariadb.conf.d/50-server.conf`，注释掉本地监听限制并重启数据库：

```ini
# bind-address = 127.0.0.1
```

### 部署 WordPress、防火墙与 SSL

下载最新版 WordPress 到站点根目录（以下用 `/usr/local/lsws/<site-name>/html/` 作为站点目录占位符），设置目录与文件权限，并初始化 OpenLiteSpeed 后台管理员密码：

```bash
wget -P /usr/local/lsws/<site-name>/html/ https://wordpress.org/latest.tar.gz
sudo tar xvfz /usr/local/lsws/<site-name>/html/latest.tar.gz -C /usr/local/lsws/<site-name>/html/

sudo chown -R nobody:nogroup /usr/local/lsws/<site-name>/html/wordpress
sudo find /usr/local/lsws/<site-name>/html/wordpress/ -type d -exec chmod 750 {} \;
sudo find /usr/local/lsws/<site-name>/html/wordpress/ -type f -exec chmod 640 {} \;

# 设置 OpenLiteSpeed Web 控制台登录密码
sudo sh /usr/local/lsws/admin/misc/admpass.sh
```

如果需要快速确认 PHP 解析是否正常，可以在 WordPress 目录下放一个临时探针文件（验证完务必及时删除）：

```bash
cd /usr/local/lsws/<site-name>/html/wordpress
echo "<?php phpinfo(); ?>" | sudo tee test.php
sudo chown www-data:www-data test.php
sudo chmod 644 test.php
```

接下来启用 `ufw` 防火墙并放行必要端口：

```bash
sudo apt update && sudo apt install ufw -y
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 7080/tcp   # OpenLiteSpeed 管理控制台
sudo ufw allow 8088/tcp   # 默认测试监听端口
sudo ufw allow 3360/tcp   # 数据库访问端口（默认通常为 3306，按实际配置调整）

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

最后在 Cloudflare 申请源服务器证书（Origin Certificate）并配置到 OpenLiteSpeed 控制面板中，同时将 Cloudflare 的 SSL/TLS 加密模式调整为**完全（严格）**，确保访客到源站全程端到端加密。

## 已有站点迁移与域名变更

如果手里已经有现成的 WordPress 站点，可以通过插件备份恢复，也可以直接手工迁移数据库和文件。

### 通过插件或手动备份迁移

使用 **WP Staging** 插件可以直接从指定版本的备份包中恢复站点。若备份存放在 Google Drive 上，可在新服务器用 `gdown` 直接拉取：

```bash
sudo apt update
sudo apt install python3-pip -y
pip3 install gdown
# 将 <file_id> 替换为 Google Drive 文件的实际 ID
gdown --id <file_id>
```

如果走手工迁移流程，先在原服务器导出数据库并传到新服务器导入：

```bash
# 1. 原服务器导出并压缩
mysqldump -u<old_db_user> -p<old_db_password> <old_db_name> | gzip > /data/wwwroot/www/<db_name>.sql.gz

# 2. 传输到新服务器
scp /data/wwwroot/www/<db_name>.sql.gz root@<new_server_ip>:/root/<db_name>.sql.gz

# 3. 新服务器解压并导入
gunzip < /root/<db_name>.sql.gz | mysql -u<new_db_user> -p<new_db_password> <new_db_name>
```

再同步 WordPress 站点文件：

```bash
scp -r /usr/local/lsws/wordpress root@<new_server_ip>:/usr/local/lsws/wordpress
```

### 域名变更与数据表替换

切换新域名时，按以下三步依次生效：

1. 在 Cloudflare 将 DNS 解析指向新服务器地址。
2. 在 OpenLiteSpeed 控制面板中更新虚拟主机绑定的域名。
3. 更新 WordPress 数据库中的旧域名引用（请将示例域名替换为实际新旧域名）：

```sql
UPDATE wp_posts
SET guid = REPLACE(guid, 'https://old.example.com', 'https://new.example.com')
WHERE guid LIKE 'https://old.example.com%';

UPDATE wp_posts
SET post_content = REPLACE(post_content, 'https://old.example.com', 'https://new.example.com')
WHERE post_content LIKE '%https://old.example.com%';

UPDATE wp_postmeta
SET meta_value = REPLACE(meta_value, 'old.example.com', 'new.example.com')
WHERE meta_value LIKE '%old.example.com%';
```

## 迁移与运行期常见问题排查

### 访问页面 404 或保存时报错“此响应不是合法的 JSON 响应”

这通常是伪静态（URL Rewrite）规则未生效或权限异常导致的，按顺序排查：

1. 确认 Web 服务器已正确启用 WordPress 伪静态转发规则。
2. 进入后台 **设置 -> 固定链接结构**，重新保存链接格式并清空缓存，再测试新建或访问页面。
3. 检查或清理 WordPress 根目录下的 `.htaccess` 文件，同时务必确认站点目录权限正确。
4. 若修改完配置仍未生效，重启 OpenLiteSpeed 服务。

### 换完新域名后依然 301 重定向回旧域名

通常是对象缓存或页面缓存残留了旧的 `siteurl` / `home` 配置：

- 如果启用了 Redis 对象缓存，登录 Redis 服务端清空缓存。
- 若排查期间不想把 PHP 报错直接暴露到前端，可以编辑站点根目录的 `wp-config.php`，开启错误日志记录同时关闭前端错误输出（上传修改后的文件后同样要确认文件权限）：

```php
define('WP_DEBUG', true);          // 启用调试模式
define('WP_DEBUG_LOG', true);      // 将错误写入 wp-content/debug.log
define('WP_DEBUG_DISPLAY', false); // 禁止在前端页面显示错误
@ini_set('display_errors', 0);     // 禁止 PHP 错误直接输出
```

### Elementor 编辑器打不开

遇到 Elementor 加载卡住或报错时，按以下顺序定位：

1. 测试开启 Elementor 安全模式后是否能打开页面。
2. 测试新建一个空白页面是否能正常进入编辑器。
3. 打开浏览器开发者工具查看控制台报错信息。
4. 检查数据库 `wp_postmeta` 表中对应页面的 `elementor_data` 字段，确认存储的 JSON 结构是否损坏。

### 删除已有管理员/编辑用户的影响

在 WordPress 后台删除已有用户时要格外小心：如果没有做好内容归属转移，直接删除该用户可能导致其此前上传或创建的媒体图片和文章资源不可见。

## 站点初始化与电商插件配置

WordPress 本身是 CMS 内容管理系统，并不原生带电商交易能力，搭建独立站需要围绕核心插件进行组合。

### 核心插件与基础设置

- **概念区分**：`页面` 是单个地址可访问的独立内容页；`站点` 是发布后面向访客的前台；`后台` 是供管理员使用的管理端。
- **核心三件套**：使用适合电商场景的 **Astra** 主题，集成 **WooCommerce** 实现商品与交易能力，搭配 **Elementor** 做落地页可视化搭建。
- **站点与后台地址**：除了在后台设置站点标题、前台客户语言与后台管理员语言外，也可以直接通过 SQL 校准 `home`（站点访问地址）与 `siteurl`（管理端访问地址）：

```sql
UPDATE wp_options SET option_value = 'https://example.com' WHERE option_name = 'home';
UPDATE wp_options SET option_value = 'https://example.com' WHERE option_name = 'siteurl';
```

- **用户与权限**：在 WordPress 设置中关闭所有人自由注册；需要精细划分后台角色时，可安装“用户角色编辑”类插件；如需心愿单能力，可通过 **YITH** 插件开启或关闭 WooCommerce 的 Wishlist 功能。

### 主题、编辑器与多语言

- **Astra 主题自定义**：重点配置全局按钮字体与样式、页眉（标题、Logo、菜单、小组件）、页脚布局，以及 WooCommerce 相关的商店、商品详情、购物车与结账页布局。
- **WooCommerce 设置**：编辑商品时完善分类、标签和评论开关；按需开启 WooCommerce 会员注册，并配置好订单通知电子邮件。
- **Gutenberg 编辑器与侧边栏**：需要先在页面属性或 Astra 主题中确认该页面启用了侧边栏布局，再到小工具面板自定义侧边栏内容；在古腾堡编辑器中可以结合 [WooCommerce 简码教程](https://loyseo.com/tutorial/woocommerce/woocommerce-shortcodes/#ftoc-heading-15) 快速插入商品模块。
- **多语言支持**：使用 **Polylang** 插件管理多语言站点，在多语言菜单中翻译自定义文本，并为每个页面维护对应的多语言版本。

### 统计分析与推广对接

站点上线后，数据追踪与流量接入主要包含以下几步：

- 在 **Google Search Console** 提交站点收录。
- 创建 **Google Analytics（GA4）** 数据流，并将其绑定到 **Google Tag Manager（GTM）**，按业务转化节点配置自定义 GA Event。
- 在 WordPress 中安装 **Site Kit** 插件统一接入 Google 系列统计工具。
- 广告投放渠道方面，主要对接 TikTok、Meta 和 Pinterest。

## 日常运维常用 SQL

处理批量商品调价、清理测试订单或排查数据异常时，直接查库往往比在后台逐条点高效得多。下面整理了日常维护中用过的几组 SQL，**执行 `DELETE` 或 `UPDATE` 前务必先做数据库备份，并在事务中验证影响行数后再提交**。

### 查询与清理用户、订单和文章

查询特定角色（如订阅者）的用户 ID：

```sql
SELECT u.ID
FROM wp_users u
INNER JOIN wp_usermeta um ON u.ID = um.user_id
WHERE um.meta_key = 'wp_capabilities'
  AND um.meta_value LIKE '%subscriber%';
```

清理测试订单、订单备注、回收站内容或特定作者文章（按需替换条件，谨慎执行）：

```sql
-- 清理订单备注、订单元数据与订单主记录
DELETE FROM wp_comments WHERE comment_type = 'order_note';
DELETE FROM wp_postmeta WHERE post_id IN (SELECT ID FROM wp_posts WHERE post_type = 'shop_order');
DELETE FROM wp_posts WHERE post_type = 'shop_order';

-- 清理订单明细表（全表清空，仅限清测试数据时使用）
DELETE FROM wp_woocommerce_order_itemmeta;
DELETE FROM wp_woocommerce_order_items;

-- 清理回收站内容与指定作者文章
DELETE FROM wp_posts WHERE post_status = 'trash';
DELETE FROM wp_posts WHERE post_type = 'post' AND post_author = <author_id>;
```

日常排查页面、元数据或域名残留的常用查询：

```sql
SELECT * FROM wp_posts WHERE post_type = 'page' AND post_status = 'publish';
SELECT * FROM wp_postmeta WHERE post_id = '<post_id>';
SELECT * FROM wp_options WHERE option_id IN (1, 2);
SELECT * FROM wp_posts WHERE guid LIKE 'https://example.com%';
SELECT * FROM wp_posts WHERE post_content LIKE '%us.example.com%';
SELECT * FROM wp_postmeta WHERE meta_value LIKE '%us.example.com%';
```

### WooCommerce 单品与可变商品价格排查

做批量汇率换算或调价前，建议先分别查清楚单品（`post_parent = 0`）和可变商品（`product_variation`）的价格记录与区间表：

```sql
-- 查询单品价格元数据
SELECT *
FROM wp_postmeta
WHERE post_id IN (
    SELECT id FROM wp_posts
    WHERE post_type = 'product'
      AND post_parent = '0'
      AND guid LIKE '%us.example.com%'
      AND id NOT IN ('<exclude_product_id>')
  )
  AND meta_key LIKE '%price%'
  AND meta_value != '';

-- 查询可变商品的价格元数据
SELECT *
FROM wp_postmeta
WHERE post_id IN (
    SELECT w.id FROM wp_posts w
    JOIN wp_posts w1 ON w1.id = w.post_parent
    WHERE w1.post_type = 'product'
      AND w.post_type = 'product_variation'
      AND w.guid LIKE '%us.example.com%'
      AND w.post_parent NOT IN ('<exclude_product_id>')
  )
  AND meta_key LIKE '%price%'
  AND meta_value != '';

-- 查询可变商品在 lookup 表中的价格区间
SELECT *
FROM wp_wc_product_meta_lookup
WHERE product_id IN (
    SELECT w.id FROM wp_posts w
    JOIN wp_posts w1 ON w1.id = w.post_parent
    WHERE w1.post_type = 'product'
      AND w.post_type = 'product_variation'
      AND w.guid LIKE '%us.example.com%'
      AND w.post_parent NOT IN ('<exclude_product_id>')
  );
```

### 批量调整商品价格并清除价格区间缓存

当需要按比例（例如示例中的除以 `20` 取整）批量调整单品与可变商品价格时，必须同时更新 `wp_postmeta`、`wp_wc_product_meta_lookup`，并删除 `wp_options` 里的可变商品价格区间瞬态缓存（`_transient_wc_var_prices_*`），否则前台仍会展示旧价格区间：

```sql
-- 1. 批量更新单品价格
UPDATE IGNORE wp_postmeta
SET meta_value = ROUND(CAST(meta_value AS INTEGER) / 20, 0)
WHERE post_id IN (
    SELECT id FROM wp_posts
    WHERE post_type = 'product'
      AND post_parent = 0
      AND guid LIKE '%us.example.com%'
      AND id NOT IN ('<exclude_product_id>')
  )
  AND meta_key LIKE '%price%'
  AND meta_value != '';

-- 2. 批量更新可变商品价格
UPDATE IGNORE wp_postmeta
SET meta_value = ROUND(CAST(meta_value AS DECIMAL) / 20, 0)
WHERE post_id IN (
    SELECT w.id FROM wp_posts w
    JOIN wp_posts w1 ON w1.id = w.post_parent
    WHERE w1.post_type = 'product'
      AND w.post_type = 'product_variation'
      AND w.guid LIKE '%us.example.com%'
      AND w.post_parent NOT IN ('<exclude_product_id>')
  )
  AND meta_key LIKE '%_price%'
  AND meta_value != '';

-- 3. 同步更新可变商品价格区间
UPDATE IGNORE wp_wc_product_meta_lookup
SET min_price = ROUND(CAST(min_price AS DECIMAL) / 20, 0),
    max_price = ROUND(CAST(max_price AS DECIMAL) / 20, 0)
WHERE product_id IN (
    SELECT w.id FROM wp_posts w
    JOIN wp_posts w1 ON w1.id = w.post_parent
    WHERE w1.post_type = 'product'
      AND w.post_type = 'product_variation'
      AND w.guid LIKE '%us.example.com%'
      AND w.post_parent NOT IN ('<exclude_product_id>')
  );

-- 4. 清除可变商品价格区间瞬态缓存
DELETE FROM wp_options
WHERE option_name IN (
  SELECT DISTINCT CONCAT('_transient_wc_var_prices_', w.post_parent)
  FROM wp_posts w
  JOIN wp_posts w1 ON w1.id = w.post_parent
  WHERE w1.post_type = 'product'
    AND w.post_type = 'product_variation'
    AND w.guid LIKE '%us.example.com%'
    AND w.post_parent NOT IN ('<exclude_product_id>')
);
```

## 小结

用 **OpenLiteSpeed + MariaDB + WordPress** 搭起独立站并不复杂，真正容易耗费时间的是迁移后的缓存残留、伪静态与目录权限，以及 WooCommerce 多表联动的价格和瞬态缓存。把部署步骤、常见排错路径和数据库维护 SQL 整理成固定清单，后面再做站点迁移或批量运维时心里就会有底很多。
