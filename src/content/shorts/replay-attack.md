---
title: HTTP 接口重放攻击与防重放方案
description: 使用 Timestamp、Nonce 与请求签名防止 HTTP 接口重放攻击的通用方案。
pubDate: '2023-12-04T12:00:31.050Z'
lastModDate: '2023-12-12T17:00:01.081Z'
category: tech
tags:
  - security-web
  - java
---

## 介绍

> API 重放攻击（Replay Attacks）又称重播攻击、回放攻击，指攻击者通过网络监听或其他方式截获合法 API 请求，经一定处理或原样重复发送给服务端，以达到欺诈或恶意操作的目的。

## 防护思路

在请求中引入 `X-Ca-Timestamp` 和 `X-Ca-Nonce`（`nonce`：number used once）两个 HTTP Header，客户端调用 API 时同时携带并参与签名计算，即可有效防止请求被重放。

## 解决方案

- `X-Ca-Timestamp`：发起请求时的时间戳（取自客户端本地时间）。网关收到请求后会校验时间有效性，与服务端时间误差不得超过指定阈值（如 15 分钟）。
- `X-Ca-Nonce`：请求的唯一标识，一般使用 UUID 生成。网关收到请求后会校验其唯一性，相同值在指定时间窗口（如 15 分钟）内只允许使用一次。
- **签名校验**：将 `X-Ca-Timestamp`、`X-Ca-Nonce` 以及其他请求参数一并纳入签名计算，任何篡改都会导致签名校验失败。
