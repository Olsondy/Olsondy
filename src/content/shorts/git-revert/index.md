---
title: git revert 后再次合并同一分支失效怎么办
description: 当 A 分支合入 dev 后被 revert，后续再次合并 A 分支时为何丢失旧提交以及如何恢复。
pubDate: '2023-12-04T12:00:31.050Z'
lastModDate: '2023-12-12T17:00:01.081Z'
category: tech
tags:
  - git
  - workspace
---

## 场景

1. 将 `A` 分支合并到 `dev`（产生提交 `commit A`）。
2. 发现问题后在 `dev` 上执行 `git revert <commit-A>` 回滚，生成一条新的提交 `commit B`。
3. 在 `A` 分支继续开发并再次向 `dev` 发起合并时，发现之前 `commit A` 包含的改动没有一起合回来。

## 原因分析

`git revert` 并不是把 `commit A` 从历史中抹掉，而是在 `dev` 上追加了一条“反向抵消改动”的新提交 `commit B`。

当再次从 `A` 分支合并到 `dev` 时，Git 会看到 `commit A` 已经存在于 `dev` 的提交祖先中，且 `commit B` 的时间线在后，因此不会重新应用 `commit A` 里的旧代码。

## 解决办法

在 `dev`（或基于 `dev` 的新分支）上再次对 `commit B` 执行一次 revert，即“反转那次反转提交”，把原先的改动恢复出来后再继续合并新提交：

```bash
git revert <commit-B>
```

![](./git-revert.png)
