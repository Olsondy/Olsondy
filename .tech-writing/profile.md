---
site:
  name: Olsond
  url: https://olsond.me
wechat:
  account: 寻径笔记
  author: Olsond
  scanDirs:
    - src/content/blog
---

# 项目档案

## 已有规范

仓库根目录 `AGENTS.md` 是本项目的维护规范（技术栈、目录、命令、front-matter、Git 约定），与本档案冲突时以它为准。本档案只补充写作和改写时容易出错的部分。

## 内容集合与 URL

| 集合 | 目录 | URL | 说明 |
| --- | --- | --- | --- |
| 正式文章 | `src/content/blog/<YYYY>/` | `/post/<YYYY>/<slug>` | 带图片时用 `<slug>/index.md` + 同目录图片，URL 不变 |
| 公开短笔记 | `src/content/shorts/` | `/shorts/<slug>` | **公开集合**：有路由，并参与 Pagefind 全站搜索，不是私人备忘 |
| 不公开 | 留在 Obsidian，或 `draft: true` | — | `draft: true` 只在本地开发可见，构建、RSS、OG 图都会排除 |

- 新建的正式文章默认 `draft: true`，作者确认后再发布。
- 仓库在 Obsidian vault 内，文章常在 Obsidian 中编辑；改文件前确认没有作者未提交的改动。

## Front-matter

- 权威源：`src/content/schema.ts` 的 `postSchema`（`blog` 与 `shorts` 共用），未知字段会被静默丢弃。
- 必填：`title`（≤ 60 字符）、`pubDate`（修改旧文时必须保留首次发布时间，按需更新 `lastModDate`）。
- 常用：`description`、`category`（`tech` / `life` / `essay`，见 `src/config.ts`）、`tags`（小写连字符，优先复用已有标签）、`draft`。
- 不得删除已有的合法字段（如 `subtitle`、`cover`、`coverAlt`、`ogImage`、`toc`、`share`、`redirect`）。
- 修改旧文时顺手清理 Hexo 残留字段：`date`、`updated`、`categories`、`keywords`、`comments`。

## URL 变更与重定向

- URL 由文件路径决定，改 `title` 不影响链接。
- 重定向写在 `public/_redirects`（Netlify 格式）。已有的旧 Hexo 链接 `/articles/...` → `/post/...` 的 301 规则不得删除。
- 评论系统 giscus 目前关闭；将来启用且按标题映射时，改已发布文章的标题前要留意。

## 公众号版

- `_wechat.md` 放在文章目录内。content collection 的 glob 是 `**/[^_]*.{md,mdx}`，会排除 `_` 开头的文件，所以它不会被当成文章发布。
- 扁平文章（`<YYYY>/<slug>.md`）要发公众号时，先改成 `<YYYY>/<slug>/index.md`，URL 不变。
- 「阅读原文」：`https://olsond.me/post/<YYYY>/<slug>`。

## 交付检查

- `pnpm check`：存在约 62 个模板遗留的类型错误，改动不得新增。
- `pnpm build`：必须通过；本机网络受限导致远程资源失败时说明情况，不算通过。
