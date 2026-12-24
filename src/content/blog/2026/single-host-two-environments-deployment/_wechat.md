---
title: 一台 2 核 4G 跑两套环境：构建 OOM 之后，我把编译挪出了服务器
digest: 没有 CI、没有镜像仓库，只有一台 2 核 4G 服务器。记录怎么隔离 staging 和 production、做到所测即所发，以及构建 OOM 后把编译和装依赖拆开的过程。
theme: ink
sourceUrl: https://olsond.me/post/2026/single-host-two-environments-deployment
---

做独立项目上线时，资源往往比想象中寒酸。

我手头只有一台中国大陆的 2 核 4G 轻量服务器（最初我甚至记错成了 4 核，核对主机时才发现是 2 核），没有独立的 CI，没有私有镜像仓库，大陆服务器直连 GitHub 也不稳定。

但你又不能把测试和生产混在一起：每次改完代码直接往线上推，早晚把用户数据搞坏。

**一台小机器，也能做出可隔离、能回滚的双环境部署，关键是把最吃内存的那一步挪离生产主机。**

这篇记录我怎么一步步推演出这套方案，以及真机构建 OOM 之后被迫改道的完整过程。

## 先把三件事拆开，再划清隔离边界

早期部署文档最容易乱的地方，是把三件不同的事混成一锅粥：

- **Release**：一个确定的代码版本。
- **Deployment**：把这个版本安装到某个环境（staging 或 production）。
- **Go-live**：把 production 正式开放给外部用户。

拆开之后，单机跑双环境的边界就很清晰了：只让一台 Ubuntu 24.04 主机同时承担 `staging` 和 `production`，共用一个 PostgreSQL 17 进程和一个对象存储（Garage）进程。

但两套环境的**业务数据库、数据库角色、运行密钥、对象存储访问凭证**完全独立，数据绝不跨环境复制。

为了避免日常发布时误碰数据库，我把容器拆成三个独立的 Compose 项目，由专用普通用户通过 rootless Podman 运行：

```text
host (Nginx 80/443 + TLS)
├── compose: infra        # PostgreSQL 17、对象存储与管理界面（仅监听回环地址）
├── compose: production   # Web + Worker（常驻）
└── compose: staging      # Web（常驻）+ Worker（默认停止，按需启动）
```

一共定义了 7 个容器，常态只跑 6 个。

数据库池也按小内存精打细算：production Web 5、production Worker 2、staging Web 3、staging Worker 2，两个 Worker 并发都压到 1。

数据库和对象存储管理端口一律不暴露公网，管理员需要排查时走 SSH 隧道。

## 没有镜像仓库，怎么保证"测的"和"发的"一致

环境拆好了，下一个问题是代码怎么送上去。最直觉的两种做法我都先排除了：

| 直觉方案 | 为什么放弃 |
| --- | --- |
| 服务器直接 `git pull` 再构建 | 大陆主机访问 GitHub 不稳定，不能把代码托管的可用性变成发布前置条件。 |
| staging 和 production 各自构建镜像 | 两次构建无法证明生产跑的是 staging 验收过的同一份产物。 |

我最后定的原则是**"一个版本只构建一次，晋级只复用同一个镜像 digest"**。

具体做法是：从干净的 Git tag 生成带版本号的源码包和 SHA-256 校验文件，开发机拿到并验证后，直接通过 SCP 传到服务器。

Web、Worker 和数据库迁移共用同一个镜像，只靠启动命令区分。

staging 验收通过后，production 禁止重新构建，直接指定同一个 OCI digest 上线，并保留当前和前两个版本的镜像 digest 用于回滚。

## 真机压测直接 OOM，被迫推翻"服务器编译"

第一版方案看起来很工整：服务器拿源码包，用多阶段 Containerfile 跑一次构建，宿主机不用装 Node.js 和 pnpm。

听起来很干净，直到 10 月 18 日真正上 4G 主机压测，现实立刻泼了一盆冷水。

在受限的 Podman builder 里（上限 1408 MB、Node heap 1152 MB），`next build` 先在内置 TypeScript 类型检查阶段直接 OOM；即使跳过类型检查，Webpack 编译本身还是 OOM。

回开发机一测才看清量级：完整编译的峰值内存（RSS）要 **3.18 GB**，而目标主机总共只有 3.8 GB 可用内存，上面还同时跑着 production、PostgreSQL 和对象存储。

这时摆在面前有两条路，都不太理想：

- **升配到 8G 服务器**：增加持续月租，而且每次构建还是在和线上业务抢 CPU 和内存。
- **构建时先停掉 production**：每次发版都要停机，万一构建 OOM 还可能连带把 PostgreSQL 拖死。

那能不能改到开发机直接打包？当时我的主力机是旧版 Intel macOS 12，连 Docker Desktop 和新版 Podman 都装不上。

第一版否决"开发机构建"，是因为 macOS 上装出来的原生依赖（Native Addons）放到 Linux 上根本跑不起来。

**真正的转机在于把"编译"和"装依赖"拆开。**

`next build` 产出的 `.next/standalone` 和 `dist` 只是平台无关的 JavaScript 产物，真正绑定操作系统的只有 `node_modules` 里的原生依赖。把这两步一分为二，两难就解开了：

<!-- figure: 拆分前后对比：拆分前，服务器拿源码包在容器里完整构建，编译峰值 3.18 GB 导致 OOM；拆分后，开发机只做 JS 编译产出约 39 MB 的 build.tar.gz，服务器只在 Linux 容器里装 production 依赖并组装镜像 -->

1. **开发机只做编译**：从干净的源码包解出代码，用固定版本 Node.js 22 执行 `pnpm install --frozen-lockfile` 和 `pnpm build`（完整跑完类型检查），只把编译产物打成一个 `build.tar.gz`（约 39 MB），和源码包一起写入同一个 SHA-256 清单传给服务器。
2. **服务器只做组装**：校验完两个包的哈希和文件白名单后，Containerfile 不再执行 `next build`，只在 Linux 容器里按锁文件安装 production 依赖，再把 `.prebuilt/` 里的编译产物复制进去。

同日实测的结果落差非常明显：

| 环节（执行位置） | 实测耗时 | 关键资源占用 |
| --- | --- | --- |
| JS 编译与类型检查（开发机 i7-6820HQ） | 约 170 秒 | 产物约 39 MB，不读取工作区 `.env` |
| 装依赖与组装镜像（2 核 4G 服务器） | 约 130 秒 | 主机内存峰值 1.27 GB，未使用 swap |

组装出来的镜像约 883 MB，Web 容器启动后只占约 92 MB 内存，终于能在 4G 机器上稳稳跑完。

### 顺手补齐最后一公里：WSL2 直接出镜像

后来环境里配齐了 WSL2 Ubuntu 24.04、Node.js 22 和 rootless Podman，我又往前走了一步：默认直接在 WSL2 里组装完整的 `linux/amd64` 镜像，导出压缩包上传，服务器连装依赖和组装都省了。

原来"开发机编译 + 服务器组装"的路径则保留为备用入口。

这里踩过一个 Podman 的具体小坑：Podman 默认按 OCI 格式构建镜像，会悄悄忽略 `HEALTHCHECK` 指令。如果你像我一样靠容器健康检查做发布门禁，构建和导出时必须显式指定 Docker 格式：

```bash
podman build --format=docker -t app:vX.Y.Z .
podman save --format docker-archive -o app-vX.Y.Z-image.tar app:vX.Y.Z
```

这样导入服务器后，健康检查才会原样保留。

## 迁移、回滚，以及我愿意接受的代价

小机器上没必要硬上蓝绿部署。我的生产发布接受约 30–90 秒的维护窗口，顺序固定为：

1. Nginx 切到维护响应，停止旧 Worker。
2. 用**独立的 migrator 角色**启动同一个镜像的一次性容器跑数据库迁移（Web 和 Worker 进程本身不持有迁移凭据，应用启动时也绝不自动迁移）。
3. 替换 Web 和 Worker 容器，等 healthcheck 通过后恢复 Nginx 流量。

为了让应用回滚尽量简单，数据库迁移遵循 **expand/contract** 原则：新字段先兼容加上，破坏性的删列或改名延后到下一个独立版本。

这样发版出问题时，只需把容器切回上一个镜像 digest 即可，不需要去碰风险极高的数据库 down migration。

当然，这套方案并不是银弹，单机双环境有几个必须提前认账的代价：

- **共享故障域和出口带宽**：staging 的压测或大文件操作必须让位于 production。
- **镜像回滚救不了破坏性数据变更**：一旦执行了不可逆的清洗或删数据，切回旧镜像也没用。
- **这只是单机部署，不是高可用**：异机备份、监控告警和恢复演练必须另行补齐，不能把"能顺利部署"当成"已经具备灾备能力"。

## 小结

- 2 核 4G 跑双环境的关键不是硬扛全流程，而是把"JS 编译""Linux 依赖组装""运行时容器"拆开，把最吃内存的那一步挪离生产主机。
- 没有镜像仓库也能做到"所测即所发"，核心是固定同一个镜像 digest 走完 staging 到 production 的晋级，并让迁移与回滚边界保持清晰。
- 小团队做架构取舍时，把不做的事（蓝绿、自动 CI、多机高可用）和接受的代价写清楚，比强行堆一套维护不动的豪华流程更稳妥。

这篇的博客版本在「阅读原文」。
