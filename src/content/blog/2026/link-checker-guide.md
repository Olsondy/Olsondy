---
title: Python 与 Playwright 站内链接检查指南
description: 使用 Python 轻量脚本与 Playwright 无头浏览器检测站点内部链接有效性的双版本工具指南，覆盖 HTML、Markdown、RSC Payload 与客户端渲染链接。
pubDate: '2026-02-07T02:43:00.000Z'
lastModDate: '2026-02-07T02:43:00.000Z'
category: tech
tags:
  - seo
  - tools
  - automation
  - testing
  - python
  - playwright
---

维护内容站点时，随着页面和内容不断迭代，内部链接失效（死链）既影响访问体验，也会直接拖累 SEO 表现。为了在发布前自动排查 `Creation Lab` 内容（Prompts、Skills、Workflows）里的失效内链，我们准备了一套双版本的内链检查工具。

这套工具覆盖四类常见的站内链接场景：

- 标准 HTML 中的 `<a>` 标签
- **React Server Components（RSC）Payload** 中的 JSON 数据链接
- Markdown 正文里的 `[text](url)` 格式链接
- **客户端渲染（CSR）**完成后动态生成的 DOM 链接（由 Playwright 版本覆盖）

## 两个版本如何选择

在 `scripts/creation-lab/` 目录下提供了两个版本的检测脚本，可以按检测速度与深度需求切换：

| 工具 | 文件名 | 适用场景 | 依赖 | 主要优势 |
| :--- | :--- | :--- | :--- | :--- |
| **Python 版** | `check-links.py` | 快速、轻量扫描 | Python 3、`requests` | 速度快，无需安装浏览器 |
| **Playwright 版** | `check-links-playwright.js` | 精准、深度检测 | Node.js、`playwright` | 模拟真实用户行为，可检测 JS 渲染内容与控制台错误 |

如果日常只是快速过一遍静态路由和服务端输出，优先跑 Python 版；需要确认前端水合（Hydration）后的最终页面表现时，再切到 Playwright 版。

## Python 轻量扫描脚本

`check-links.py` 是一个基于多线程并发的轻量级爬虫脚本，针对 Next.js 的 RSC Payload 和 Markdown 链接做了正则提取优化，适合高频巡检。

### 安装依赖

确保本地已安装 Python 3，并安装 `requests` 库：

```bash
pip install requests
```

### 常用运行方式

直接运行脚本会按默认配置开始扫描（本地开发环境常见端口为 `http://localhost:4000`）：

```bash
# 基本用法
python scripts/check-links.py

# 指定起始扫描页面
python scripts/check-links.py --start /example/page1

# 开启详细输出，查看每个扫描到的链接
python scripts/check-links.py -v
```

### 参数说明

- `--url`：指定基础 URL（默认为 `http://localhost:3000`，开发环境通常需按实际端口调整为 `http://localhost:4000`）
- `--start`：指定起始扫描路径
- `--workers`：并发线程数（默认 `10`）
- `--timeout`：单个请求超时时间（单位：秒）
- `-v` / `--verbose`：开启详细模式

## Playwright 无头浏览器脚本

`check-links-playwright.js` 基于无头浏览器真实渲染页面，等待 React Hydration 完成后再提取 DOM 里的链接，检测结果更接近 Googlebot 与真实浏览器的访问体验。

### 安装依赖

需要本地具备 Node.js 环境。如果项目内未单独安装 `playwright`，可以先全局安装：

```bash
npm install -g playwright
```

### 运行方式

在 Windows PowerShell 中调用全局安装的 `playwright` 时，通常需要先设置 `NODE_PATH` 指向全局 `node_modules` 目录：

```powershell
# 设置全局模块路径（请替换为本机实际的全局 node_modules 路径）
$env:NODE_PATH="<你的全局 node_modules 路径>"

# 运行深度检测脚本
node scripts/check-links-playwright.js --start /example/page1 --max 20 -v
```

### 参数说明

- `--url`：基础 URL（默认 `http://localhost:4000`）
- `--start`：起始路径（默认 `/`）
- `--max`：最大扫描页面数，防止无限爬取（默认 `30`）
- `--timeout`：页面加载超时时间（单位：毫秒）
- `-v` / `--verbose`：详细模式，输出已访问的页面列表

## 脚本下载与结果验证

两个版本的脚本已经打包整理在一起，可以直接下载使用：

- **[check-links.zip](/downloads/check-links.zip)**：内含 `check-links.py`（Python 版本）与 `check-links-playwright.js`（Playwright 版本）

如果调整了 SSR 配置或修复了页面内链，可以用上述任意一个脚本重新扫描目标详情页。只要扫描报告中包含该页面内部的链接（即有效链接数量大于 `0`），就说明 SSR 输出与链接结构正常，符合基本的 SEO 抓取预期。

## 小结

检查站内链接不必在速度和精度之间二选一：日常提交前用 `check-links.py` 跑一遍轻量并发扫描，上线前或涉及动态渲染页面时再用 `check-links-playwright.js` 补做真实渲染校验，就能把大部分隐蔽死链拦截在发布之前。
