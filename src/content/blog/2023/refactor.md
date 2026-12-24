---
title: 旧项目重构常见问题排查记录
description: 旧项目重构过程中遇到的 Nginx 代理、Oracle CHAR 字段、Jasypt 加密与 Shiro 过滤器等问题记录。
pubDate: '2023-05-10T16:00:31.050Z'
lastModDate: '2023-09-25T06:00:01.081Z'
category: tech
tags:
  - coding
  - refactor
  - java
---

## 前端问题

- 部署 Vue 项目并使用 Nginx 反向代理转发后端时，页面提示 `We're sorry but xxx doesn't work properly without JavaScript enabled. Please enable it to continue.`
  - 根因在于 Nginx `location` 匹配规则优先级配置有误，与前端路由 `history` 模式无关。

## 后端问题

- Oracle 的 `CHAR` 类型字段配合 MyBatis 查询时需要使用 `TRIM` 函数：当写入内容不足定义长度时，Oracle 会自动在末尾补齐空格。
- Jasypt 加密实现受 JDK 版本及 JCE 策略影响，可参考 [Stack Overflow 相关讨论](https://stackoverflow.com/questions/15544266/org-jasypt-exceptions-encryptionoperationnotpossibleexception)。
- 集成 Shiro 权限框架时，若需重复读取请求体或自定义包装请求，Shiro Filter 需要相应调整过滤链调用中的 `HttpServletRequestWrapper`。
