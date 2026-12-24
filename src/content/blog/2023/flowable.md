---
title: Flowable 工作流核心表结构与任务节点整理
description: Flowable 工作流引擎核心数据库表分类及常见任务节点类型说明。
pubDate: '2023-07-11T16:00:31.050Z'
lastModDate: '2023-09-25T06:00:01.081Z'
category: tech
tags:
  - java
  - flowable
---

## 数据库表

### 表前缀分类

- `ACT_RE_*`：`RE` 表示 repository（存储），由 `RepositoryService` 操作，存放流程定义、图片、规则等静态资源信息。
- `ACT_RU_*`：`RU` 表示 runtime（运行时），存放流程实例运行期间的流程变量、用户任务、作业（job）等数据；流程实例结束后会删除对应记录，以保证运行时表小且快。
- `ACT_ID_*`：`ID` 表示 identity（组织机构），存放用户、用户组及权限等标识信息。
- `ACT_HI_*`：`HI` 表示 history（历史），存放已结束或运行中的历史流程实例、变量、任务等数据。
- `ACT_GE_*`：`GE` 表示 general（通用），存放跨模块使用的通用数据与系统属性。

### 数据库表结构（以 34 张表为例，不同版本数量可能略有差异）

#### 一般数据（2 张）

- `ACT_GE_BYTEARRAY`：通用的流程定义和流程资源
- `ACT_GE_PROPERTY`：系统相关属性

#### 流程历史记录（8 张）

- `ACT_HI_ACTINST`：历史节点实例
- `ACT_HI_ATTACHMENT`：历史流程附件
- `ACT_HI_COMMENT`：历史说明性信息
- `ACT_HI_DETAIL`：历史流程运行中的细节信息
- `ACT_HI_IDENTITYLINK`：历史流程运行过程中的用户关系
- `ACT_HI_PROCINST`：历史流程实例
- `ACT_HI_TASKINST`：历史任务实例
- `ACT_HI_VARINST`：历史流程运行中的变量信息

#### 用户与用户组表（9 张）

- `ACT_ID_BYTEARRAY`：二进制数据表
- `ACT_ID_GROUP`：用户组信息表
- `ACT_ID_INFO`：用户信息详情表
- `ACT_ID_MEMBERSHIP`：用户与用户组关系表
- `ACT_ID_PRIV`：权限表
- `ACT_ID_PRIV_MAPPING`：用户或组权限关系表
- `ACT_ID_PROPERTY`：属性表
- `ACT_ID_TOKEN`：系统登录日志表
- `ACT_ID_USER`：用户表

#### 流程定义表（3 张）

- `ACT_RE_DEPLOYMENT`：部署单元信息
- `ACT_RE_MODEL`：模型信息
- `ACT_RE_PROCDEF`：已部署的流程定义

#### 运行实例表（10 张）

- `ACT_RU_DEADLETTER_JOB`：作业失败表
- `ACT_RU_EVENT_SUBSCR`：运行时事件订阅
- `ACT_RU_EXECUTION`：运行时流程执行实例
- `ACT_RU_HISTORY_JOB`：历史作业表
- `ACT_RU_IDENTITYLINK`：运行时用户关系信息
- `ACT_RU_JOB`：运行时作业表
- `ACT_RU_SUSPENDED_JOB`：暂停作业表
- `ACT_RU_TASK`：运行时任务表
- `ACT_RU_TIMER_JOB`：定时作业表
- `ACT_RU_VARIABLE`：运行时变量表

#### 其他表（2 张）

- `ACT_EVT_LOG`：事件日志表
- `ACT_PROCDEF_INFO`：流程定义信息

## 系统原理与常见任务节点

- **人工任务（User Task）**：使用最多的一种任务类型，自带人工任务相关变量（如签收人 `Assignee`，代表任务交由谁处理，也可按签收人查询待办任务）。到达 User Task 节点时会设置或等待设置 `Assignee` 变量；任务完成后，通过 Trigger 通知流程引擎退出该节点并继续流转。
- **服务任务（Service Task）**：到达该节点时自动执行一段逻辑并继续流转，可用于执行计算、发送邮件、RPC 调用等。其中最常见的是 HTTP 调用，用于对接第三方服务，在实践中也常单独抽离为专门的 HTTP 服务任务节点。
- **接收任务（Receive Task）**：最简单的一种等待型任务，到达时不执行任何逻辑，而是被动等待外部 Trigger 触发。适用于需要人工判断或依赖复杂外部条件的阻塞场景，条件满足后再由外部触发流转。
- **调用活动（Call Activity）**：类似函数调用，用于引用另一条流程作为子流程运行，有助于流程模块化与复用。
