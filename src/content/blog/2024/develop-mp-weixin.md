---
title: 基于 uni-app CLI 的微信小程序脚手架实践
description: 基于 uni-app CLI、Vue 3、Vite 与 UnoCSS 搭建微信小程序脚手架的目录规范、页面布局约定及常见样式兼容性要点。
pubDate: '2024-01-02T10:00:31.050Z'
lastModDate: '2025-12-25T10:17:01.081Z'
category: tech
tags:
  - uni-app
  - wechat-miniprogram
  - vue3
  - typescript
  - vite
---

开发微信小程序时，如果既想沿用 **Vue 3 + Vite + TypeScript** 的现代前端工程化体验，又希望通过 CLI 脱离对特定 IDE 的强绑定，用 **uni-app CLI** 搭一套约定清晰的脚手架会省心不少。

这篇文章整理了我在实际项目中沉淀的一套微信小程序脚手架方案，涵盖技术栈选型、目录划分、页面与布局约定，以及小程序开发过程中容易踩到的样式与运行时注意点。

## 技术栈与核心特性

整套脚手架要求 **Node.js 20+** 环境，核心技术组合如下：

- **跨端框架**：[uni-app CLI](https://uniapp.dcloud.net.cn/)，命令行驱动构建，便于集成到常规前端工作流
- **核心生态**：[Vue 3](https://github.com/vuejs/core)（采用 [`<script setup>`](https://github.com/vuejs/rfcs/pull/227) 语法）、[Vite](https://github.com/vitejs/vite)、[pnpm](https://pnpm.io/) 与 [esbuild](https://github.com/evanw/esbuild)
- **工程约定**：基于 `src/pages` 的文件路由、`src/components` 组件自动导入以及 `src/layouts` 统一布局系统
- **样式与图标**：[UnoCSS](https://github.com/antfu/unocss) 按需原子化 CSS 引擎，配合 [preset-icons](https://github.com/antfu/unocss/tree/main/packages/preset-icons) 使用纯 CSS 图标集
- **代码质量**：[TypeScript](https://www.typescriptlang.org/) 搭配 [ESLint](https://eslint.org/) 约束类型与规范

## 项目目录结构

目录按职责拆分，入口配置集中在项目根目录，业务模块统一收口在 `src/` 下：

```text
├── src
│   ├── api             # 后端交互接口统一定义
│   ├── components      # 组件模块
│   │   ├── states      # 公共状态组件
│   │   ├── ui          # 公共 UI 组件
│   │   └── view        # pages 页面相关子模块
│   ├── composables     # 组合式函数
│   ├── http            # 请求封装
│   ├── layouts         # 页面布局方案
│   ├── locale          # 国际化资源
│   ├── pages           # 页面定义文件
│   ├── static          # 静态资源
│   ├── store           # 应用状态与缓存
│   ├── style           # 自定义样式
│   ├── uni_modules     # uni-app 插件目录
│   ├── App.vue         # 应用入口与生命周期
│   ├── main.ts         # 主入口 TypeScript
│   └── types.ts        # 全局类型定义
├── eslint.config.mjs   # 代码规范配置
├── manifest.config.ts  # uni-app 运行与打包配置
├── package.json        # 依赖与脚本管理
├── pages.config.ts     # 页面路由配置
├── unocss.config.ts    # UnoCSS 配置
└── vite.config.ts      # Vite 构建配置
```

## 环境准备与常用命令

如果本地尚未安装 `pnpm`，可以先全局安装：

```bash
npm install -g pnpm
# 或在 POSIX 环境下通过官方脚本安装
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

如果使用 WebStorm 开发，建议在 `Settings > Plugins` 中搜索安装 **UnoCSS** 与 **Uniapp-Tool** 插件以获得原子类和页面提示。

进入项目目录后，安装依赖并按目标端运行对应命令：

```bash
# 安装依赖
pnpm install

# H5 本地预览
pnpm run dev:h5

# 微信小程序开发模式
pnpm run dev:mp-weixin

# 微信小程序生产构建
pnpm run build:mp-weixin
```

## 页面、布局与路由约定

脚手架已内置小程序主页面框架，包含页面主题样式、底部与顶部导航以及全局背景。新增业务页面时遵循以下约定即可保持整体一致。

### 页面注册与命名规范

在 `src/pages` 目录下新建 `.vue` 页面文件，然后在 `pages.config.ts` 中注册访问路径：

```typescript
{
  path: 'pages/qa', // 与约定目录对应的访问路径
  type: 'page',
}
```

文件命名统一采用以下风格：

- `src/pages` 中的页面文件以**小写字母开头**，与路由 `path` 保持对应，风格贴近 RESTful。
- `src/components` 中的组件文件使用**大驼峰（PascalCase）**命名。
- 普通 `.ts` 模块使用**小驼峰（camelCase）**命名。

### 布局加载与导航栏适配

页面通过 `<route lang="json">` 块声明布局参数，框架会按 **layout → page → component** 的顺序动态加载（例如入口页的加载链为 `/layout/main.vue -> /pages/index.vue -> /frame/Entry.vue -> /frame/sidebar/index.vue`）：

```vue
<!-- uni-pages 布局参数，留空时默认使用 default 布局 -->
<route lang="json">
{}
</route>
```

项目内置 `default` 和 `main` 两套布局（可参考 `/pages/qa.vue`、`/pages/access.vue`、`/pages/index.vue`）。在自定义布局或单页适配时，常见有两处尺寸处理：

1. **动态适配不同机型的可视高度**：

```vue
<script setup lang="ts">
const windowHeight = ref(uni.getWindowInfo().windowHeight)
</script>

<template>
  <view :style="{ height: `${windowHeight}px` }" />
</template>
```

2. **对齐微信小程序右上角胶囊菜单栏**（后续已封装成通用顶部导航组件，可按参数动态控制显示，参考 `/pages/qa.vue`）：

```typescript
const navBarTop = ref(30) // 顶部内边距高度（px）
const navBarHeight = ref(70) // 导航栏高度（px）

onMounted(() => {
  // #ifdef MP-WEIXIN
  // 编译到微信小程序时与胶囊按钮位置对齐
  const menuButtonInfo = uni.getMenuButtonBoundingClientRect()
  navBarTop.value = menuButtonInfo.top
  navBarHeight.value = menuButtonInfo.height
  // #endif
})
```

### 页面跳转与国际化

日常页面路由主要使用两种方式：

- `uni.reLaunch({ url: '/pages/xxx' })`：关闭其他页面并重新加载目标页（需要注意，禁止回退在 App 端与小程序端表现存在差异，小程序环境并不会完全屏蔽返回首页入口）。
- `uni.navigateTo({ url: '/pages/xxx' })`：保留当前页面并跳转到新页面，支持返回上一页。

国际化资源放在 `src/locale` 下，脚本和模板中的调用方式如下：

```typescript
// 在 TypeScript 中使用
import { useI18n } from 'vue-i18n'

const { t } = useI18n()
const text: string = t('translate.key')
```

```vue
<!-- 在模板中使用 -->
<template>
  <label>{{ $t('translate.key') }}</label>
  <!-- 带参数占位 -->
  <label>{{ $t('translate.key', [params]) }}</label>
</template>
```

## 小程序开发与样式兼容性注意

在把 Vue 3 + UnoCSS 习惯带进微信小程序时，下面几个细节最容易出错：

- **生命周期差异**：页面与组件的钩子执行顺序与纯 Web Vue 项目不同，建议随时对照 [uni-app Vue 3 页面及组件生命周期文档](https://zh.uniapp.dcloud.io/tutorial/page.html#vue3-lifecycle-flow)。
- **UnoCSS 动态图标与单位换算**：需要动态拼接图标类名时，务必先在 `unocss-icon.ts` 中显式声明（原因见 [unocss#829](https://github.com/unocss/unocss/issues/829)）。此外默认根字体大小为 `16px`（`1rem = 16px`），因此 UnoCSS 的 `1` 个尺寸单位换算为 `4px`（例如 `w-1` 等于 `0.25rem`，即 `4px`）。
- **导入来源注意**：在 `<script setup>` 中常规业务代码直接从 `vue` 导入（`import { ref } from 'vue'`），不要误写成 `@vue/runtime-core`——后者仅用于开发自定义 Vue 生态工具或渲染器。
- **背景图限制**：小程序样式中的背景图不支持直接引用本地图片，应使用网络地址（对象存储或静态 CDN）。
- **伪类与事件绑定**：小程序原生不支持部分 CSS 伪类样式（属于平台限制，与 uni-app 本身无关）；另外无论是 Vue 事件还是自定义事件，尽量避免直接挂在自定义子组件标签上触发异常。
- **样式穿透配置**：默认情况下父子组件样式隔离，各自仅受自身 WXSS 影响。若需要父组件样式影响子组件，在子组件中开启 `styleIsolation: 'shared'`：

```vue
<script lang="ts">
export default {
  options: { styleIsolation: 'shared' },
}
</script>
```

## 常用开发参考

- [Wot Design Uni（基于京东风格的 uni-app UI 库）](https://wot-design-uni.cn/)
- [UnoCSS 规则交互式查询](https://unocss.dev/interactive/) 与 [UnoCSS Playground](https://unocss.antfu.me/play/)
- [Tailwind CSS 样式文档](https://tailwindcss.com/)
- [Icônes 图标库（Carbon 图标集）](https://icones.js.org/collection/carbon?s=home&icon=carbon:home)
- [Regex101 正则测试](https://regex101.com/)
- [WebStorm Vue Language Service 异常追踪（WEB-67807）](https://youtrack.jetbrains.com/issue/WEB-67807/Vue-Language-Service-always-terminated-even-after-restarting-it)
- [MDN Web 开发手册](https://developer.mozilla.org/zh-CN/docs/Web)

## 小结

用 **uni-app CLI + Vue 3 + UnoCSS** 搭起脚手架后，微信小程序的开发体验已经非常接近常规现代前端工程；真正需要持续留意的，主要是小程序平台本身的边界——比如胶囊导航对齐、背景图外链、动态图标预声明以及组件样式隔离。把这些规范和示例沉淀在脚手架文档里，团队协作起新页面就能少走不少弯路。
