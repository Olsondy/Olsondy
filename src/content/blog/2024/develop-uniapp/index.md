---
title: Vue 3 开发 uni-app iOS 应用踩坑记录
description: 记录从 Vue 3 + TypeScript + Pinia + Vite 迁移到 uni-app 开发 iOS 应用时的工程搭建、真机兼容踩坑，以及 HBuilderX 打包与 App Store 提审注意事项。
pubDate: '2024-01-02T10:00:31.050Z'
lastModDate: '2025-01-10T10:17:01.081Z'
category: tech
tags:
  - uni-app
  - vue3
  - typescript
  - vite
  - ios
---

将现有的 **Vue 3 + TypeScript + Pinia + Vite** 前端项目迁移到 **uni-app** 并打包发布到 iOS 端时，虽然表面上还是熟悉的 Vue 语法，但从本地构建、样式渲染到真机交互和 App Store 提审，每个环节都有不少与 Web 端截然不同的坑。

这篇文章按从初始化、编码联调到打包上架的顺序，把这次踩过的坑和最终可行的配置记录下来。

## 项目初始化与目录结构

脚手架和本地开发环境建议按下面的基础配置准备：

- **脚手架选择**：使用官方 `uni-preset-vue-vite-ts` 或社区的 `uni-vitesse` 模板。
- **运行环境与包管理**：Node.js 选用 `16.20.0` 及以上的 LTS 版本，依赖管理使用 `pnpm`（`npm install pnpm -g` 后执行 `pnpm install`）。
- **编辑器插件**：使用 VS Code 开发时安装 `uni-helper`、`uni-create-view` 等扩展。
- **核心依赖与配置**：配置 `vite.config.js` 与 `tsconfig.json`，按项目需要接入 `pinia` 状态管理和 `axios` 请求模块。
- **页面与布局插件**：引入 `@uni-helper/vite-plugin-uni-pages` 与 `@uni-helper/vite-plugin-uni-layouts`，通过插槽方式嵌入原有 Vue SFC 组件作为页面，无需大改原有布局结构。
- **样式适配**：引入 Tailwind CSS，并配合 `@uni-helper/vite-plugin-uni-tailwind` 和 `tailwindcss-rem2px-preset` 处理小程序与 App 端的样式及 `rem` 单位转换。

迁移完成后的项目整体目录结构如下：

![uni-app 项目目录结构一](./stranger-uni-01.png)

![uni-app 项目目录结构二](./stranger-uni-02.png)

## 环境与构建配置踩坑

项目刚跑起来时，最先遇到的是依赖版本、编辑器提示以及 Vite 插件冲突问题。

### Pinia 报错 `hasInjectionContext`

运行阶段如果出现 `pinia export named 'hasInjectionContext'` 错误，通常是版本范围自动升级导致的。需要将 `pinia` 锁定在 `2.0.x` 固定版本，不要在 `package.json` 里写 `^2.0.x`。该问题在 Web 端不会复现，但在 uni-app 环境下会直接报错。

### VS Code 依赖导入提示异常

如果 VS Code 里频繁提示 `import xxx` 编译错误，可以通过 `Command + Shift + P` 打开命令面板，输入 `TypeScript` 并选择使用工作区的 TypeScript 版本。若没有弹出 Volar 相关提示，需要先安装 `TypeScript Vue Plugin (Volar)` 或完整版 `Vue Volar extension Pack`。

### Vite 插件与多端编译限制

启动项目时如果报错：

```text
[plugin:vite:vue] At least one <template> or <script> is required in a single file component.
```

检查 `vite.config.js`，把原本用于普通 Vue 项目的 `vue()` 插件去掉，只保留 `@dcloudio/vite-plugin-uni` 即可。

另外，在编译到 iOS 端时还有几项常见不兼容点需要提前规避：

- 报 `globalThis` 错误时，一般是因为引入了不兼容的第三方组件或写法，需要用排除法定位替换。
- iOS 平台不支持直接渲染 SVG，建议替换为字体图标（Font Icon）。
- 运行环境不存在 `window` 对象，涉及浏览器的 API 需要做条件编译或替换。
- uni-app 不支持部分 Vue 3 的 `Transition` 过渡动画，可能触发 `TypeError: undefined is not an object (evaluating 'i.classList.add')`。

## iOS 真机调试与兼容性处理

很多在 H5 预览里正常的功能，一上 iOS 真机就会暴露问题，主要集中在样式布局、内置组件交互和 WebSocket 回调行为上。

### 样式与布局适配

**1. Tailwind CSS 适配与单位转换**

在 `vite.config.js` 中同时配置 PostCSS 的 `tailwindcss()` 与 `@uni-helper/vite-plugin-uni-tailwind`：

```javascript
// vite.config.js
import alias from '@rollup/plugin-alias'
import uni from '@dcloudio/vite-plugin-uni'
import tailwindcss from 'tailwindcss'
import uniTailwind from '@uni-helper/vite-plugin-uni-tailwind' // 适配小程序和 App

export default defineConfig({
  css: {
    postcss: {
      plugins: [tailwindcss()],
    },
  },
  plugins: [alias(), uni(), uniTailwind()],
})
```

**2. 页面高度、滚动条与原生按钮样式冲突**

如果在 `App.vue` 里发现页面缺少高度或滚动条干扰，可以补充全局样式：

```css
/* App.vue 全局样式 */
uni-page-head {
  display: none;
}
uni-page,
uni-page-body {
  height: 100%;
}
::-webkit-scrollbar {
  width: 0;
  height: 0;
}
```

如果使用了原生 `<button>` 标签导致 `uni-button` 默认样式与 Tailwind CSS 冲突，可以在对应页面使用 `scoped` 样式重置：

```scss
/* 在需要重载 button 的页面样式中添加 scoped 作用域 */
button {
  padding: 0 !important;
  background-color: transparent !important;
  border: none !important;
}
```

遇到按钮里嵌套图标的情况，也不必强行在 `button` 中写插槽，直接将图标放进普通容器并设置 `margin: 10px` 往往更省事。此外，在 App 端若需要允许用户长按选中复制文本，记得加上 `user-select: auto`。

**3. 导航栏、键盘与页面滚动**

在 `pages.json` 中调整首屏页面（排在第一个的页面即为首屏）和 `app-plus` 配置，可以去掉默认原生导航栏、键盘上方工具条以及页面回弹效果：

```jsonc
{
  "path": "pages/index",
  "type": "home",
  "style": {
    "navigationBarBackgroundColor": "#F8F8F8",
    "navigationStyle": "custom", // 使用自定义导航栏，关闭原生导航栏
    "app-plus": {
      "bounce": "none",
      "softinputMode": "adjustResize", // 软键盘弹起时自适应页面高度
      "softinputNavBar": "none"
    }
  }
}
```

对于动态追加内容的 `scroll-view`（例如聊天消息列表），可以在 DOM 更新后通过节点查询获取内容区高度并滚到底部：

```vue
<script setup lang="ts">
import { ref } from 'vue'

const scrollTop = ref(0)

// 滚动到底部
const scrollBottom = () => {
  const contentContainer = uni.createSelectorQuery().select('.message-content')
  contentContainer
    .boundingClientRect((data: any | null) => {
      scrollTop.value = data.height
    })
    .exec()
}
</script>
```

### 组件通信、输入与 WebSocket 坑点

- **生命周期与接口顺序**：留意 `onLoad`、`onShow`、`onMounted` 的执行顺序，把获取用户信息、校验 Token 有效性等高优先级接口放在前面触发。
- **兄弟组件通信**：同级组件传参可以用 `uni.$on` 与 `uni.$emit`，但务必在 `onMounted` 中挂载、在 `onUnmounted` 中调用 `uni.$off` 卸载，否则反复进入页面会导致事件多次触发。
- **`textarea` 真机失焦**：在 iOS 真机上，绑定了 `value` 的内置 `textarea` 组件配合原生键盘快速输入时（尤其是同时按下输入法候选词和键盘按键），大概率会触发输入框失焦；同类场景下 `input` 组件没有这个问题。
- **App 冷关闭时的 `onHide`**：真机 App 完全退出（冷关闭）时，`App.vue` 的 `onHide` 里只会执行首行代码逻辑，而切到后台（热关闭）不会触发该现象。
- **WebSocket 发送与断线回调差异**：
  - 在 iOS 端，如果后端服务宕机，通过 `uni.connectSocket` 创建的实例调用 `send` 失败时无法拿到 `errCode`，并且 `fail` 和 `success` 回调都会执行（先 `fail` 后 `success`）。可以定义一个标识变量接住 `fail` 的状态，再统一回调给调用方：

```typescript
const sendMessage = (wsKey: string, data: string, onComplete: WebSocketMegFunc) => {
  const ws = wsMap.get(wsKey)
  let sendFlag = true

  if (ws) {
    ws.socket.send({
      data,
      fail() {
        console.error('消息发送失败')
        sendFlag = false
      },
    })
    if (onComplete) {
      onComplete({ success: sendFlag })
    }
  }
}
```

  - 另外，iOS App 在建连阶段遇到服务端关闭连接时，不会触发 `onClose`，而是触发 `onError`，因此断线重连逻辑需要放在 `onError` 中兜底。

### 原生能力与国际化

**1. 启动图延迟关闭**

先在 `manifest.json` 的 `app-plus.splashscreen` 里关闭自动隐藏：

```jsonc
/* 5+App 特有配置（manifest.json） */
"app-plus": {
  "usingComponents": true,
  "nvueStyleCompiler": "uni-app",
  "compilerVersion": 3,
  "splashscreen": {
    "alwaysShowBeforeRender": false,
    "waiting": true,
    "autoclose": false,
    "delay": 0
  }
}
```

再在 `App.vue` 的 `onLaunch` 中按需延迟关闭（最长可设 6 秒）：

```typescript
// #ifdef APP-PLUS
setTimeout(() => {
  plus.navigator.closeSplashscreen()
}, 2000)
// #endif
```

**2. 清除角标、监听网络与推送 ID**

- 在 `onShow` 中借助 HTML5+ API 清除应用角标：

```typescript
// #ifdef APP-PLUS
plus.runtime.setBadgeNumber(0)
// #endif
```

- 在 `onLaunch` 中监听网络切换：

```typescript
uni.onNetworkStatusChange((res) => {
  console.log(res.isConnected) // true 为已连接，false 为断开
  console.log(res.networkType) // wifi 或 3g/4g/5g 等
})
```

- 使用 `uniPush 2.0` 推送服务时，通过 `uni.getPushClientId()` 获取设备推送客户端 ID。

**3. 接入 `vue-i18n` 国际化**

在 `src/locale.ts` 中初始化 `vue-i18n`（同目录放置 `en.json`、`zh-Hans.json`、`zh-Hant.json` 等语言包）：

```typescript
// src/locale.ts
import { createI18n } from 'vue-i18n'
import en from './en.json'
import zhHans from './zh-Hans.json'
import zhHant from './zh-Hant.json'

if (!uni.getStorageSync('moy-locale') && uni.getLocale()) {
  uni.setStorageSync('moy-locale', uni.getLocale())
}

const i18n = createI18n({
  legacy: false, // Composition API 模式需设为 false
  globalInjection: true,
  locale: uni.getStorageSync('moy-locale'),
  messages: {
    en: { ...en },
    'zh-Hans': {
      ...zhHans,
      // 动态占位符通过函数式写法处理
      'contact.lastSeen': ({ list }: any) => `上次活跃 ${list(0)} `,
    },
    'zh-Hant': { ...zhHant },
  },
})

export default i18n
```

在 `main.ts` 中挂载到应用实例：

```typescript
import { createSSRApp } from 'vue'
import i18n from './locale'

// 在 createApp 中注册
app.use(i18n)
```

业务代码里分别在 `<script setup>` 和模板中使用：

```vue
<script setup lang="ts">
import { useI18n } from 'vue-i18n'
const { t } = useI18n()
</script>

<template>
  <div>{{ $t('global.message') }}</div>
</template>
```

## HBuilderX 打包与 App Store 上架

本地功能调通后，真机推送、启动页、图标以及证书都需要在 HBuilderX 打包环节对齐规范。

### 打包与推送配置

- **uniPush 2.0 推送**：先开通推送服务并申请导出 `.p12` 推送证书；在 HBuilderX 中创建云服务空间和云函数，在云函数的“管理扩展库”中勾选 `uni-cloud-push`，完成逻辑编写后上传部署。
- **启动页生效条件**：自定义启动页必须制作自定义基座并重新打包后才会生效。
- **应用图标规范**：
  - 图标必须为直角图片，不要自行切圆角，否则 App Store 审核会被拒。
  - 提交 App Store 打包时必须配置 `1024×1024` 分辨率图标，否则云端打包会回退为默认纯白图标。
- **基座与证书限制**：使用正式发布证书打出的自定义基座无法直接运行到模拟器和真机调试。

### 证书申请与审核记录

上架 App Store 需要先开通 Apple 个人开发者账号（年费 `688` 元），然后按以下链路准备签名材料（完整步骤可参考 [iOS 证书（.p12）和描述文件（.mobileprovision）申请](https://ask.dcloud.net.cn/article/152)）：

`申请证书请求文件 -> 创建开发者证书（iOS Development）-> 安装并导出 .p12 -> 添加测试设备 -> 生成描述文件（.mobileprovision）`

提审过程中遇到过一次 Apple 对开发者账号的常规延长调查，App Store Connect 上会暂时显示为 `Rejected`，但并不需要立即重传二进制包，等待审核团队调查完成即可。收到的通知原文如下：

```text
Hello,

Thank you for submitting your app for review.

We need additional time to evaluate your submission and Apple Developer Program account. Your submission status will appear as "Rejected" in App Store Connect while we investigate. However, we do not require a revised binary or additional information from you at this time.

While there may be a delay due to high submission volumes, we are working to complete our review as soon as possible. If we notice any issues that require your attention, we will let you know via App Store Connect. If we find no issues with your submission or account, the submission will be approved.

We will notify you as soon as there is new information to share. Other review inquiries may be filed via the Apple Developer Contact Us page.

Best regards,

App Review
```

除了这次账号调查外，整轮提审过程中还先后涉及过以下几条常见审核条款，后续版本提交前都值得提前自查：

- **Guideline 2.1 - Information Needed**
- **Guideline 2.1 - Performance**
- **Guideline 1.2 - Safety - User-Generated Content**
- **Guideline 1.5 - Safety**
- **Guideline 5.1.1(v) - Data Collection and Storage**

## 小结

从 Vue 3 Web 项目迁移到 uni-app iOS，真正耗时的往往不是业务代码本身，而是跨端编译差异（如 Pinia 版本、SVG、过渡动画）、iOS 真机交互与 WebSocket 回调行为，以及打包证书和 App Store 审核细节。把这些边界条件提前固化进脚手架配置与发版检查清单，后续迭代会顺畅很多。
