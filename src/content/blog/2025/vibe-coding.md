---
title: 用 AI 从 0 到 1 搭全栈项目：技术选型与两个小坑
description: 使用 Antigravity IDE + Nuxt.js 进行全栈 Vibe Coding 的技术栈组合、基础设施取舍与踩坑记录。
pubDate: '2025-12-25T17:20:12.050Z'
lastModDate: '2026-01-26T13:10:03.081Z'
category: tech
tags:
  - genai
  - prompt
  - frontend
  - vuejs
---

用 **Antigravity IDE** 配合 **Nuxt.js** 从 0 到 1 跑通一个全栈项目，和传统从零手写脚手架的体验不太一样：代码生成变快之后，真正决定项目能不能顺利上线的，反而变成了**外围基础设施怎么选、以及那些文档里不会直说的环境小坑**。

## 这套全栈技术栈怎么拼

整个项目以 Nuxt.js 作为全栈主框架，围绕认证、存储、邮件和风控几块高频需求，拼出了一套尽量轻量的外部服务组合：

- **数据库与认证**：使用 Supabase PostgreSQL + Nuxt/Auth（按需搭配 Redis）；社交登录接入 Google（含 Google One Tap）与 Twitter (X) OAuth。
- **邮件与验证码**：使用 Resend 发送邮件与 Email OTP。
- **对象存储与图片处理**：Cloudflare R2 负责文件存储，配合 Imgix 做图片处理。
- **限流与防刷**：使用 Upstash（可选 Redis）配合 Cloudflare Turnstile 做人机验证。
- **辅助工具**：Dicebear 生成头像，Zod 负责入参校验。

把这些成熟托管服务串起来之后，AI Agent 可以把主要精力放在业务逻辑本身，不用在基础设施维护上分神。

## 踩过的两个配置坑

真正在本地和云端把链路串起来时，有两处细节容易卡住：

### Cloudflare R2 的访问与跨域

新建存储桶只是第一步，真正让前端和后端都能读写之前，有三件事缺一不可：

1. 在存储主页右下角进入管理页，创建 **Account API Access**，拿到 `AccountId`、Access Key 和 Secret Key。
2. 绑定并配置自定义访问域名。
3. **设置好 CORS 规则**，否则浏览器端直传或访问资源会被拦截。

### Supabase 直连的 IPv6 门槛

连接 Supabase 数据库时需要注意：默认的 **Direct（直连）模式**要求本地网络环境支持 **IPv6**。如果本机或部署环境只有 IPv4，连库阶段就会直接卡住，需要提前留意网络环境或切换对应的连接方式。

## 小结

回过头看，用 AI IDE 做全栈项目时，挑一套边界清晰、接入成本低的 SaaS 底座（认证、对象存储、邮件、风控各司其职）能让迭代顺畅很多；而把 R2 的权限/CORS、Supabase 的连接网络要求这类“容易遗漏的前置坑”记录下来，下次再从 0 到 1 起新项目时就能直接绕开。
