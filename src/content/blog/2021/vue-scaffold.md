---
title: Vue 2 权限管理系统前端脚手架搭建笔记
description: 记录早期基于 Vue 2、Vue Router、Vuex 与 Element UI / iView 搭建权限管理系统前端脚手架的目录结构、核心封装与使用说明。
pubDate: '2018-04-24T16:00:31.050Z'
lastModDate: '2023-09-25T06:00:01.081Z'
category: tech
tags:
  - vuejs
  - javascript
  - frontend
---

这是早期学习 Vue 2 时，围绕权限管理系统（Authority Management System）从零整理的一套 SPA 前端脚手架使用文档，记录了目录规范、路由权限、状态管理、请求封装及常用业务组件的用法。

## SPA 应用简介

- **SPA 应用的概念**：SPA（Single Page Application）整个 Web App 只有一个 HTML 文件，各个功能页面由 JavaScript 通过 `hash` 或 History API 进行路由切换，并通过 AJAX 拉取数据实现交互。
- **优势**：
  - 前后端职责分离，架构清晰：前端负责交互逻辑，后端负责数据处理。
  - 前后端可以单独开发、单独测试。
  - 良好的交互体验，前端进行局部渲染，避免了不必要的整页跳转和重复渲染。

## 项目简介

Authority Management System（权限管理系统）

[![node](https://img.shields.io/node/v/webpack.svg)](https://github.com/nodejs/node)
[![npm](https://img.shields.io/badge/npm-3.8.9-blue.svg)](https://github.com/npm/npm)
[![webpack](https://img.shields.io/badge/webpack-2.6.1-blue.svg)](https://github.com/webpack/webpack)
[![vue](https://img.shields.io/badge/vue-2.4.2-brightgreen.svg)](https://github.com/vuejs/vue)
[![vuex](https://img.shields.io/badge/vuex-2.3.1-brightgreen.svg)](https://github.com/vuejs/vuex)
[![vue-router](https://img.shields.io/badge/vue--router-2.5.3-brightgreen.svg)](https://github.com/vuejs/vue-router)
[![Travis](https://img.shields.io/travis/rust-lang/rust.svg)](./)

- 本项目使用 [vue-cli 脚手架](https://cn.vuejs.org/v2/guide/installation.html) 生成，基于 webpack 构建单页应用。
- **开发工具**：`WebStorm 2017.2 + ESLint + Babel`
- **简要规范**：
  - 使用 ES6（ES2015）编写代码。
  - `npm install` 成功后，在 WebStorm 中配置 ESLint 环境，遵守当前项目的 ESLint 规范。
  - 按钮统一使用 iView 的 `<Button>` 组件。
  - 表单统一使用 iView 的表单组件。
  - 表格统一使用 Element UI 的 `<el-table>`。
  - 开发界面独立样式在组件的 `<style>` 标签下新增。
  - 菜单 `.vue` 组件必须放在 `views` 目录下，否则会导致动态路由加载不到页面。
  - 业务异常的提示弹窗不需要自行编写，只需处理异常后的业务逻辑。
  - 操作成功的提示弹窗统一使用 Element UI 的 `message` 组件。

> 如组件页面有其他 UI 组件的需求，则需要和前端 UI 进行沟通。

## 兼容性

基于 Chrome 内核的现代浏览器和 Internet Explorer 10+。

## 功能清单

- [ ] 布局（菜单、头部、导航、内容）
- [ ] 路由导航、动态侧边栏（支持多级路由）
- [ ] 查询表单的自适应、分页表格功能
- [ ] 表单（选择组件、可搜索选择组件）
- [ ] HTTP 请求封装（GET / POST / PUT / DELETE）
- [ ] Store 状态数据存储
- [ ] Mock 数据
- [ ] HTTP 请求的国际化
- [ ] 与后台交互增删改查的例子
- [ ] 多环境发布
- [ ] 按钮权限设计
- [ ] 多语言、换肤切换

## 目录结构介绍

```text
|-- build                            // webpack 配置文件
|-- config                           // 项目打包运行环境配置
|-- src                              // 源码目录
|   |-- assets                       // 内部使用资源目录
|   |-- common                       // 所有系统可以公用的功能模块
|       |-- api                      // http 请求方法
|       |-- components               // 公共通用组件
|       |-- main                     // 首页布局模板
|       |-- mock                     // mockjs 模拟请求
|       |-- plugins                  // 插件目录
|       |-- router                   // 路由配置
|       |-- styles                   // 通用 css 样式
|       |-- stores                   // 状态管理数据存储
|       |-- utils                    // 工具函数
|   |-- components                   // 当前项目单独通用组件
|   |-- views                        // 当前项目页面模块
|   |-- App.vue                      // 页面入口文件
|   |-- main.js                      // 程序入口文件，加载各种公共组件
|-- static                           // 外部引入静态文件目录
|-- test                             // 单元测试目录
|-- .babelrc                         // babel-loader 语法编译配置
|-- .editorconfig                    // 代码编写规范
|-- .eslintignore                    // 需要忽略 js 语法及代码风格的配置
|-- .eslintrc.js                     // 检查 js 语法错误及代码风格
|-- .gitignore                       // git 提交忽略的文件
|-- leo-face.ico                     // favicon 图标
|-- .npmrc                           // npm install 工具包配置
|-- index.html                       // 入口 html 文件
|-- package.json                     // 项目及工具的依赖配置文件
|-- README.md                        // 说明
```

> **注意**：开发时请按照上面的目录结构约定进行模块划分。

## 安装及启动

### 安装

```bash
# 下载到本地（请替换为实际仓库地址）
git clone <your-git-repo-url> && cd leo-face

# 设置 npm 镜像地址
npm config set registry https://registry.npm.taobao.org

# 安装项目依赖
npm i
```

如果遇到 `node-sass` 安装失败的问题，可以使用 `cnpm` 单独安装：

```bash
npm i cnpm -g
cnpm i node-sass
```

### 本地开发

```bash
# 开启本地开发服务器，浏览器访问 http://localhost:8089
npm run dev
```

### 测试环境

```bash
# 执行测试环境构建，生成的 dist 文件夹部署到服务器即可访问
# 同时会生成 webpack-bundle-analyzer 的 code split 分析图
npm run build:test
```

### 生产环境

```bash
# 执行生产环境构建，生成的 dist 文件夹部署到服务器即可访问
npm run build:prod
```

## 相关组件说明与示例演示

### Element UI & iView

基于 Vue 2.x 封装的中后台快速成型 UI 工具包。

> 项目已经在 `main.js` 中引入了相关依赖，在组件中直接按照官方示例使用即可；如需在 JS 文件中单独使用，请使用 `import` 按需引入。

**相关地址**：

- [Element](https://github.com/ElemeFE/element) | [官方教程](http://element.eleme.io/#/zh-CN)

  [![version](https://img.shields.io/badge/element--ui-1.4.3-brightgreen.svg)](https://github.com/ElemeFE/element)
  [![downloads](http://img.shields.io/npm/dm/element-ui.svg)](https://github.com/ElemeFE/element)

- [iView](https://github.com/iview/iview/) | [官方教程](https://www.iviewui.com)

  [![version](https://img.shields.io/badge/iview-2.3-brightgreen.svg)](https://github.com/iview/iview/)
  [![downloads](http://img.shields.io/npm/dm/iview.svg)](https://github.com/iview/iview/)

> **注意**：`leo-face` 脚手架同时引入了两个 UI 组件库，组件内部使用互不影响，但某些场景下可能出现 CSS 样式冲突。

### Mock.js 框架的使用

用于拦截并模拟 AJAX 请求。在没有后端环境时可以正常展示界面；需要联调真实后端 API 时，在 `main.js` 中注释掉引入即可：

```javascript
import 'common/mock/index.js'; // 模拟 http 数据请求（注释后即可调用本地配置的开发环境）
```

**相关地址**：

- [官方 Wiki](https://github.com/nuysoft/Mock/wiki/Getting-Started)
- [简易教程](http://cnodejs.org/topic/53f718218f44dfa3511af923)

**使用方式**（文件位置：`common/mock/index.js`）：

```javascript
/**
 * 测试接口覆盖
 */
import Mock from 'mockjs';
import mockAPI from './response';

// 声明需要拦截的请求：
// 参数依次为：RESTful 接口正则、HTTP method、执行请求方法
// 前两个参数需与实际拦截的请求一致方可拦截成功
Mock.mock(/\/users\/v1\/actions\/login/, 'post', mockAPI.login);
```

### HTTP 请求与 axios 封装

基于 Promise 的 HTTP 客户端，同时面向浏览器和 Node.js。

[![axios](https://img.shields.io/badge/axios-0.16.2-brightgreen.svg)](https://github.com/mzabriskie/axios)

- Vue 更新到 2.0 之后不再维护 `vue-resource`，官方推荐改用 `axios`。
- 脚手架已将封装好的 HTTP 请求方法挂载到 `vm` 实例上，可直接通过 `vm.$get()` 等方式调用。

**相关地址**：

- [源码地址](https://github.com/mzabriskie/axios)
- [中文翻译文档](https://segmentfault.com/a/1190000008470355)

**基本用法**（文件位置：`common/api/http.js`）：

```javascript
// GET 请求
http.get(getUrl, params).then(data => {

}).catch(error => {

});

// POST 或 PUT 请求：请求 URL、请求 JSON 对象、请求方法
http.mergePostAndPut(reqUrl, params, reqMethod).then(data => {

}).catch(error => {

});

// DELETE 请求
http.delete(delUrl).then(data => {

}).catch(error => {

});
```

**业务调用示例**：

```javascript
// 获取用户信息
http.get('/users/v1/current').then(data => {
  if (data) {
    const user = data.result;
    if (user) {
      commit('SET_NAME', user.userChineseName);
      commit('SET_CODE', user.userCode);
    } else {
      return Message({
        message: '获取用户信息失败',
        type: 'error',
        showClose: true,
        duration: 2 * 1000
      });
    }
  }
}).catch(error => {
  // 异常需要处理的流程
});
```

> 提示：在 `common/utils/fetch.js` 中封装了 axios 的 `httpRequest` 和 `httpResponse` 拦截器与 Promise 钩子。

### Vuex 状态管理

用于应用的数据与全局状态存储。`main.js` 已经全局导入声明了 Vuex，项目中只有 `user` 和 `app` 配置相关状态放入 Vuex 全局维护，其他业务数据均由各业务页面自行管理。

**相关地址**：

- [Vuex 文档](https://vuex.vuejs.org/zh-cn/)
- [Actions 说明](https://vuex.vuejs.org/zh-cn/actions.html)

**目录结构**（`src/common/stores`）：

```text
|-- stores                               // stores 目录
|   |-- module                           // 模块
|       |-- app.js                       // 当前应用使用的数据存储对象及操作
|       |-- permission.js                // 整个系统路由的数据存储对象及操作
|       |-- user.js                      // 用户信息与权限状态
|   |-- getters.js                       // vuex 对象属性全局获取入口
|   |-- index.js                         // vuex 实例声明创建
```

**组件中使用**：

```javascript
// 在 Vue 的 computed 属性中使用 ES6 扩展运算符加载 getters
computed: {
  ...mapGetters([
    'permission_routers',
    'sidebar'
  ])
}

// 组件中使用
this.$store.dispatch('toggleSideBar');  // 调用 actions
this.$store.commit('SET_LANG', e);      // 提交 mutations

// 普通 JS 模块中使用（import store 后调用）
store.dispatch('login');
```

### vue-router 动态路由

项目中根据用户权限数据动态生成 `vue-router` 路由表，从而按权限渲染左侧菜单与页面。

**相关地址**：

- [导航守卫](https://router.vuejs.org/zh-cn/advanced/navigation-guards.html)
- [路由对象信息配置](https://router.vuejs.org/zh-cn/api/route-object.html)

**目录结构**（`src/common/router`）：

```text
|-- router
|   |-- _import_components.js             // 组件懒加载配置
|   |-- dynamicRouter.js                  // 动态导航钩子
|   |-- index.js                          // router 实例
```

**核心配置示例**：

```javascript
// main.js
import router from 'common/router';
import 'common/router/dynamicRouter';

// router/index.js
export default new Router({
  mode: 'history',
  base: '/leo-face/'
});

// router/dynamicRouter.js
// 设置当前系统的默认路由导航
const constantRouterMap = [{
  path: '/',
  name: '',
  component: LeoLayout,
  redirect: '/main',
  hidden: true,
  children: [
    {
      path: '/main',
      component: homepage,
      name: '首页',
      beforeEnter: (to, from, next) => {
        store.dispatch('addVisitedViews', to); // 首页标签页的初始化
        next();
      }
    }
  ]
}];

// 导航拦截，用来完成权限校验与跳转
router.beforeEach((to, from, next) => {});
// 完成导航
router.afterEach(() => {});
```

### 布局

项目主体框架布局位于 `src/common/main`：

```text
|-- main                              // 首页布局目录
|   |-- Layout.vue                    // 主布局容器组件
|   |-- Siderbar.vue                  // 左侧菜单面板组件
|   |-- SiderbarItem.vue              // 左侧菜单路由渲染组件
|   |-- Navbar.vue                    // 头部导航组件
|   |-- TabsView.vue                  // 基于 tags 的标签页组件（后续修改为 tabs）
|   |-- AppMain.vue                   // 右侧内容布局组件
```

各组件职责如下：

- `Layout`：布局容器，其下可嵌套 `Navbar`、`Siderbar`、`AppMain` 或 `Layout` 本身，可以放在任何父容器中。
- `Navbar`：顶部导航栏，自带默认样式，只能放在 `Layout` 中。
- `Siderbar`：左侧菜单面板组件，只能放在 `Layout` 中。
- `SiderbarItem`：左侧菜单路由渲染组件，只能放在 `Siderbar` 中。
- `AppMain`：右侧内容区域，自带默认样式，只能放在 `Layout` 中。

### 内容页

统一表单与表格页面的结构风格，配合 Bootstrap 自适应栅格布局（如 `col-sm-6 col-md-6 col-lg-3`）：

```html
<template>
  <div class="app-container">
    <div class="filter-container">
      <Form :label-width="80">
        <div class="row">
          <div class="col-sm-6 col-md-6 col-lg-3">
            <Form-item label="系统编码">
              <static-selector :params="codeSelector" ref="staticSelector"></static-selector>
            </Form-item>
          </div>
        </div>
      </Form>
    </div>
    <div class="panel-container">

    </div>
  </div>
</template>
```

### Selector 下拉组件

以 `ChildSystemSetting.vue` 组件为例，封装了静态下拉选择和远程动态搜索两种组件。

**1. 静态下拉选择 `StaticSelector.vue`**

`template` 部分：

```html
<el-col :span="4">
  <Form-item label="系统编码">
    <static-selector :params="codeSelector" ref="staticSelector"></static-selector>
  </Form-item>
</el-col>
```

`script` 部分：

```javascript
data() {
  return {
    nameSelector: {
      selectAt: 'all',                        // 设置默认值
      emptyText: '选择系统编码',               // 设置默认文本提示，默认值是 '请选择'
      remoteUrl: '/sub-systems/v1/display'    // 获取数据的 URL
    }
  };
}
```

**2. 动态搜索下拉 `DynamicSelector.vue`**

`template` 部分：

```html
<el-col :span="4">
  <Form-item label="系统名称">
    <dynamic-selector :params="nameSelector" ref="dynamicSelector"></dynamic-selector>
  </Form-item>
</el-col>
```

`script` 部分：

```javascript
data() {
  return {
    nameSelector: {
      emptyText: '搜索系统名称',                 // 设置默认文本提示，默认值是 '请选择'
      remoteUrl: '/sub-systems/v1/systemName'   // 获取数据的 URL
    }
  };
}
```

属性与方法说明：

- `:params`：自定义属性，封装父组件传递给子组件的配置信息。
- `ref`：用于在父组件中通过 `this.$refs.xxx` 获取子组件实例进行通信。
- `@selectChange`：自定义事件，选中 option 后触发。
- `StaticSelector.vue` 内置方法：`resetValue`（重置下拉选择）、`loadData`（请求服务端加载数据）。
- `DynamicSelector.vue` 内置方法：`setSelectorValue`（重置或设置默认值）、`remoteMethod`（根据输入关键字远程搜索并渲染）。

### 简单的分页表格

`template` 部分：

```html
<div class="row filter-btn" align="right" :test="test">
  <basic-button btnType="Search" @click="clickSearch"></basic-button>
</div>
<general-table
  :gridInstance="gridData"
  ref="demoGrid"
  :showPagingTool="false"
  @selectChange="handleSelectionChange"
  :isShowCheckBox="false"
></general-table>
```

`script` 部分：

```javascript
// data 中的表格列配置
gridData: {
  columns: [
    {
      key: 'id'
    },
    {
      title: this.$t('childSystem.commonLang.systemCode'),
      key: 'systemCode'
    },
    {
      title: this.$t('childSystem.commonLang.systemName'),
      key: 'systemName'
    },
    {
      title: this.$t('childSystem.tableLang.createTime'),
      key: 'createTime',
      render: (row, columns) => {
        return this.dateFormatter(row, column);
      }
    }
  ]
}

// computed
computed: {
  ...mapGetters([
    'tablePaginationSize'
  ])
},

// methods
clickSearch() {
  // fetch data
  this.$refs.demoGrid.gridDataInit(url, queryParams);
},
handleSelectionChange(rows) { // 表格选择处理
  this.multipleSelection = rows;
},
dateFormatter(row, column) {
  let date = row[column.property];
  if (date) {
    return utils.parseTime(date, '{y}-{m}-{d} {h}:{i}:{s}');
  }
  return '';
}
```

组件说明：

- `basic-button`：封装了基础按钮与国际化文案。
- `general-table`：基于 iView 的 Table 和 Page 分页组件封装：
  - `checkBox` / `isShowCheckBox`：控制表格是否支持多选。
  - `columns`：表格列定义，其中 `render` 支持自定义列渲染逻辑。
  - `selectChange`：绑定表格 checkbox 选中变更事件。

### 前端国际化

实现页面组件与提示文案的多语言切换。

[![vue-i18n](https://img.shields.io/badge/vue--i18n-5.0x-brightgreen.svg)](http://kazupon.github.io/vue-i18n/old/)

- `assets/i18n/locale.js` 存放本地语言国际化信息，其中 `localeNames` 数组列出所有语言包文件名。
- 在入口文件 `main.js` 中合并了本地语言包与 iView 内置国际化配置。

在 `template` 中使用：

```html
<Form-item :label="$t('childSystem.searchForm.testLayout')">
  <Input :placeholder="$t('childSystem.searchForm.testPlaceholder')" />
</Form-item>
```

在 `script` 中使用：

```javascript
this.$Message.warning({
  content: this.$t('global.chooseRow'),
  showClose: true
});
```

> **注意**：编写语言包时需遵守 `locale.js` 中语言对象的声明规则。

### 图标与调试工具

项目中包含 4 类图标来源：Element UI 自带图标、iView 自带图标，以及以下两种自定义图标方案。

**1. [vue-awesome](https://github.com/justineo/vue-awesome)**

组件中使用：

```html
<template>
  <icon-vueSvg name="your-icon-name"></icon-vueSvg>
</template>
```

在 JS 中注册自定义图标：

```javascript
// index.js - 引入自定义图标注册文件
import './font-basic';

// font-basic.js - 引入图标组件进行注册
import Icon from './Icon';

Icon.register({
  'information': {
    'width': 1024,
    'height': 1024,
    'paths': [
      {
        // svg path 数据
      }
    ]
  }
});
```

> 图标大小可以通过 `transform: scale()` 调整；图标数量较多时，建议新建统一的图标出口文件集中管理。

**2. [iconfont](http://iconfont.cn/)**

使用步骤：

1. 在项目统一的图标库中生成 `symbol` 引用地址（团队共用同一个图标库地址，无需开发者单独生成）。
2. 定义自定义的 `icon.vue` 组件。
3. 在业务组件中使用：

```html
<template>
  <icon-fontSvg icon-class="your-icon-name"></icon-fontSvg>
</template>
```

**3. vue-devtools**

- 基于 Chrome 的 Vue.js 开发调试工具：[下载及使用说明](http://www.cnplugins.com/devtool/vuejs-devtools/)。
