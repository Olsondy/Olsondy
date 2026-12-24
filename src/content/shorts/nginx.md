---
title: CentOS 源码编译安装 Nginx 脚本速查
description: CentOS 下基于离线源码依赖和 yum 依赖两种方式源码编译安装 Nginx 的 Shell 脚本速查。
pubDate: '2025-05-12T16:00:31.050Z'
lastModDate: '2025-07-25T06:00:01.081Z'
category: tech
tags:
  - linux
  - centos
  - nginx
---

创建脚本文件 `nginx.sh`，按需选用下面任意一种编译方式并执行即可。

## 离线依赖源码包编译安装

无需通过系统包管理器安装 OpenSSL / Zlib / PCRE 开发库，直接随 Nginx 一并从源码编译：

```bash
#!/bin/bash
# author : Jalright

# modify the version variable ,there you need !
nginx_version="1.28.0"
openssl_version="3.0.12"
zlib_version="1.3.1"
pcre_version="8.45"

# the default install path , you can change it here
install_path="/usr/local/nginx"

# check file if exists , if not exit script.
function checkFile() {
    if [ ! -f "$1" ]; then
        echo "$1 is not exitst"
        exit 1
    fi
}

# install compile tools
yum -y install gcc gcc-c++ make wget tar

# temp dir
mkdir -p /tmp/make_nginx

cd /tmp/make_nginx

# download nginx
wget -c -t 0 -T 1200 http://nginx.org/download/nginx-${nginx_version}.tar.gz
checkFile nginx-${nginx_version}.tar.gz

# download openssl
wget -c -t 0 -T 1200 https://www.openssl.org/source/openssl-${openssl_version}.tar.gz
checkFile openssl-${openssl_version}.tar.gz

# download zlib for gzip
wget -c -t 0 -T 1200 http://zlib.net/zlib-${zlib_version}.tar.gz
checkFile zlib-${zlib_version}.tar.gz

# download pcre for regular expression
if [ ! -f "pcre-${pcre_version}.tar.gz" ]; then
    wget -c -t 0 -T 1200 https://sourceforge.net/projects/pcre/files/pcre/${pcre_version}/pcre-${pcre_version}.tar.gz/download -O pcre-${pcre_version}.tar.gz
fi
checkFile pcre-${pcre_version}.tar.gz

# Don't need install the dependent packages , we just need source code .
# When we compile nginx , it will compile with other dependent source code auto.
tar zxf openssl-${openssl_version}.tar.gz || { echo "unpack openssl fail"; exit 1; }

tar zxf zlib-${zlib_version}.tar.gz

tar zxf pcre-${pcre_version}.tar.gz

tar zxf nginx-${nginx_version}.tar.gz

cd nginx-${nginx_version}

# default compile with http2 module 、ssl、status ...  If you need other module , you can modify it here.
./configure --prefix=${install_path} --user=www --group=www --with-http_ssl_module --with-http_v2_module --with-http_gzip_static_module --with-stream --with-http_stub_status_module --with-openssl=../openssl-${openssl_version} --with-pcre=../pcre-${pcre_version} --with-zlib=../zlib-${zlib_version} || exit 1

make

make install

# create work user
useradd -M -s /sbin/nologin www

# /usr/local/nginx/sbin/nginx -V
```

## 使用 yum 安装依赖后编译

通过 `yum` 直接安装依赖开发包，仅源码编译 Nginx 本体：

```bash
#!/bin/bash
# author : Olsond

# modify the version variable ,there you need !
nginx_version="1.28.0"

# the default install path , you can change it here
install_path="/usr/local/nginx"

# check file if exists , if not exit script.
function checkFile() {
    if [ ! -f "$1" ]; then
        echo "$1 is not exitst"
        exit 1
    fi
}

# install compile tools
yum -y install gcc gcc-c++ make wget tar pcre pcre-devel zlib zlib-devel openssl openssl-devel

# temp dir
mkdir -p /tmp/make_nginx

cd /tmp/make_nginx

# download nginx
wget -c -t 0 -T 1200 http://nginx.org/download/nginx-${nginx_version}.tar.gz
checkFile nginx-${nginx_version}.tar.gz

tar zxf nginx-${nginx_version}.tar.gz

cd nginx-${nginx_version}

mkdir -p /var/log/nginx /usr/local/nginx/logs
# default compile with http2 module 、ssl、status ...  If you need other module , you can modify it here.
./configure --prefix=${install_path} --user=nginx --group=nginx --with-http_ssl_module --with-http_v2_module --with-http_gzip_static_module --with-stream --with-http_stub_status_module --pid-path=/var/run/nginx/nginx.pid --lock-path=/var/lock/nginx.lock --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --http-client-body-temp-path=/var/temp/nginx/client --http-proxy-temp-path=/var/temp/nginx/proxy --http-fastcgi-temp-path=/var/temp/nginx/fastcgi --http-uwsgi-temp-path=/var/temp/nginx/uwsgi --http-scgi-temp-path=/var/temp/nginx/scgi
make && make install

# create work user
useradd -M -s /sbin/nologin nginx

/usr/local/nginx/sbin/nginx -V

# run nginx
cd /usr/local/nginx/sbin
./nginx -c /usr/local/nginx/conf/nginx.conf
```

## 配置全局命令软链接

```bash
ln -fs /usr/local/nginx/sbin/nginx /usr/bin/nginx

nginx -v
```
