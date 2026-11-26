---
title: "简历 - 何林明"
description: "何林明 — 全栈开发工程师，精通 React、TypeScript、Node.js 及云原生架构。了解我的职业经历、开源项目与联系方式。"
---

## 📧 联系方式

- 手机：[+86 176 2303 0229](tel:+8617623030229)
- 邮箱：[hlm52pk@163.com](mailto:hlm52pk@163.com)
- 微信：Mr\_\_Heer
- GitHub：[MrHeer](https://github.com/MrHeer)

---

## 🧑‍💻 个人信息

- 何林明
- 本科
- 长沙理工大学
- 电子信息科学与技术

---

## ✨ 在线课程

- **算法与数据结构**：[Coursera - Algorithms Part I & II](https://www.coursera.org/learn/algorithms-part1)（完成 15+ 编程实践，深入学习图论与字符串算法）
- **前端认证**：[freeCodeCamp](https://www.freecodecamp.org/certification/mrheer/)（响应式设计、JS 算法、React 库、数据可视化，累计完成 50+ 挑战）
- **线性代数**：[Udacity - Linear Algebra Refresher](https://learn.udacity.com/courses/ud953)

---

## 🛠 技术栈

### 前端开发

- **框架**：React 19 / Next.js 16 / TanStack Start / Vue 3 / Angular / Flutter
- **数据层**：TanStack Query / TanStack Table
- **状态管理**：Recoil / Jotai / Redux / MobX
- **UI 组件**：shadcn/ui（React + Vue）、Ant Design、Forui、fumadocs
- **可视化**：D3.js、ECharts
- **动效**：motion / react-spring / FLIP

### 工程能力

- **语言**：TypeScript / Dart / Rust / ReScript / Java / Go / C
- **服务端**：NestJS / gRPC / RocketMQ / Redis（缓存与配置热加载）
- **工具库**：Ramda / Lodash / fp-ts
- **测试**：Vitest / Jest / Testing Library
- **构建与交付**：pnpm / Turborepo / Docker / nginx / 静态导出

### 基础设施

- **版本控制**：Git（分支管理、Rebase、Cherry-pick）
- **运行时**：Tokio（异步）、Electron
- **数据库**：RxDB（Local First）/ Redis

### 工程规范与 AI 协作

- **规范先行**：为 5 个项目编写 `AGENTS.md`（共 **1,797** 行），把命令清单、目录约定、提交前检查、路由 / 样式 / 接口规范写成人和 AI 协作者共用的同一份文本
- **让生成代码可验证**：契约驱动（OpenAPI / proto 生成客户端）+ 严格 typecheck + lint / prettier 门禁，AI 产出必须通过编译与类型检查才能提交
- **并行且可审查**：一条需求一个隔离工作树并行推进；约定式提交（feat 占 50%+、refactor 约 10%）配合按变更范围执行的检查，每个提交都能独立回滚与 review"

---

## 🌈 工作经历

### 水华集团 ( 2025 年 ~ 至今 ) **高级前端工程师**

14 个月内独立承担 7 个项目的完整链路——需求 → 交互与视觉设计 → 架构 → 实现 → 交付，累计 **1,800** 次提交、约 **14.2 万行**手写代码，覆盖前端架构、NestJS 微服务与 Rust 行情管道。

#### [水华平台](https://do.top)（horizon，2026.05 ~ 至今）

AI 平台对外售卖的三条产品线（LLM Token Factory / GPU 租赁 / Cloud Engine），每条线一套控制台 + 一套文档站，6 个站点同仓同发、可独立部署

- 设计单仓多产品架构：pnpm + Turbo 管理 6 个应用与 5 个共享包；产品线之间**刻意不互相 import**，以可控的重复换取真正解耦，边界规则写入仓库规范
- 为每条产品线（luma / sera）建立独立 UI 预设与主题 token，产品身份在构建期固定，省掉运行时切换的**一类线上问题**
- 基于 **TanStack Start**（Nitro）SSR + server functions：登录态与后端 token 全部在服务端处理，**敏感凭证不下发浏览器**
- 契约驱动前端：OpenAPI → hey-api 生成 manager / chat / cms 多个后端客户端，前端不手写类型，接口变更在**编译期暴露**
- 控制台与文档站同仓同发（fumadocs + 32 篇 MDX），改接口不会出现文档滞后
- 产出 101 个 UI 组件；个人 **564** 次提交（占仓库 **94%**）、**44,722** 行

#### AI 云平台（matrix，2025.12 ~ 2026.03）

NestJS 微服务 + 网关 + 控制台的 AI 云平台，从 0 参与服务端架构并落地管理控制台

- 设计网关统一入口：JWT 守卫、API Key 鉴权、配额检查与用量上报、权限同步与 Redis 缓存，约 **110** 条路由转发
- 定义并实现 4 个微服务（account / billing / resource / chat）的接口契约：7 个 proto、**64** 个 rpc
- 设计计费与 API Key 管理机制：按 Token / 请求计量、密钥生成、权限控制、用量统计与配额管理
- 实现 GPU / 模型 / 用户 / 角色 / API Key 管理控制台，共 18 个路由
- 5 个微服务、**44,033** 行；个人 **121** 次提交（团队共 221）

#### 行情数据（quotation，2026.04 ~ 2026.05）

实时行情数据处理系统，通过 trans_sdk 接收第三方行情数据，转换为 protobuf 格式，分发到多个下游消息队列

- 设计单生产者多消费者 + 反压架构：broadcast（容量 5000）→ 每个下游独立 task + 有界 channel，**下游消费慢不会拖垮采集**；为每个交易品种分配独立发送任务，保证同品种消息顺序
- 设计 Fallback 机制：断连时缓存消息到本地，恢复后按序发送，确保数据零丢失
- 通过 FFI 调用乾隆行情数据 SDK（C++），用 `patchelf` 修复 `.so` 动态库 RPATH 兼容性问题，否则换机器无法启动
- 支持多种下游发布：Kafka（lz4 压缩、幂等发送）、ZMQ（多部分消息）、文件（CSV 格式自动滚动）、标准输出
- 实现 Lifecycle 优雅关闭：广播关闭后等待 worker 5s 内退出，**不丢在途数据**；配置经 Redis 热加载，改采集间隔无需重启
- 基于 [Tokio](https://tokio.rs) 异步运行时，使用 `Decimal` 类型替代 `f64` 进行精确金融计算；38 个 Rust 文件、**4,505** 行

#### 统一组件库（uni，2025.10 ~ 2026.04）

基于 [shadcn/ui](https://ui.shadcn.com) 的公司设计体系，拆分为 `@uni/ui`、`@uni/hooks`、`@uni/lib`、`@uni/base-ui` 四个包，以 workspace 包被集团内多个项目复用

- 统一色板、间距、圆角与暗色主题；组件不止原子件，还包含 data-grid（排序 / 行拖拽 / 列筛选 / 列显隐 / 分页）、图表封装、日期区间、`json-diff-viewer`、空态 / 加载 / 骨架屏 / 错误边界
- 设计并实现通用业务组件库：Combobox、DataTable、Tabs、Button 等
- 构建 Tree 工具库：提供树形数据结构操作方法，通过 `compose` 模式支持功能扩展，**提升开发效率**
- 实现表格列固定、排序、筛选等高级功能；封装 FilterTree 函数支持递归树形数据过滤
- 组件遵循无障碍访问规范，支持键盘导航和焦点管理
- 48 个 UI 组件与业务区块、**18,421** 行，改一次全链路生效；后续演进为 horizon 的 luma / sera 双预设

#### 数据中心（datacenter，2025.09 ~ 2026.06）

期权交易与行情中后台，覆盖行情 → 策略 → 持仓 → 交易 → 净值 → 风控盯盘全流程

- 基于 `Next.js 16` + `React 19` + `TypeScript` 构建高性能 Web 应用，以 `output: "export"` 静态导出交付（带时间戳的 tar.gz），客户现场 / 内网**无需 Node 运行时**
- 接口契约驱动：全部接口由后端 OpenAPI 生成客户端（**6,644** 行类型），前端不手写请求层，后端改接口在编译期就报错
- 实时性：行情快照 3s、列表 5s 轮询，配合大表虚拟化、列拖拽排序与 URL 保存视图，刷新不打断操作又能分享视图
- 设计可折叠树形视图展示订单层级结构，支持嵌套子订单的展开/收起，**提升订单定位效率**
- 实现 K 线图组件：支持多时间周期切换、缩放控制、工具提示定位；一键平仓支持策略选择和价格区间限制
- 开发价格输入脏值追踪机制：防止用户手动修改被自动更新覆盖，**提升用户体验**；可排序列与颜色编码区分订单类型（正常/撤销/成交）
- 24 个页面、**18,112** 行；**562** 次提交（占仓库 **100%**）

#### 渠道通（hy-channel，2025.10 ~ 2026.04）

渠道 / 合约 / 产品管理系统，用于管理渠道参数配置和日志监控

- 沿用数据中心验证过的架构模板，交付速度明显快于第一套
- 设计复杂的参数配置管理架构：基于动态表单引擎实现灵活字段配置，**大幅提升开发效率**
- 设计并实现渠道配置页面：支持批量配置、参数校验和实时预览功能；开发渠道日志页面，实时展示操作日志并支持时间范围筛选
- 把「构建 → 配置 → 交付」固化成一条命令（nginx 配置 + 产物 + 依赖打包），交付从手工操作变成可重复流程
- 实现响应式布局：适配桌面端和移动端；19 个页面、**7,772** 行、**217** 次提交（占仓库 **100%**）

#### [可编辑看板](https://dash.do.top)（dashboard-master，2026.07）

拖拽式看板搭建工具，支持文本 / 嵌入 / 图片 / 视频 / 地图块，编辑 - 查看双模式与导入导出

- 基于 TanStack Start SPA + `react-grid-layout` 实现拖拽布局，单向数据流 + 防抖持久化
- 实现命令面板与快捷键、空闲隐藏光标、全屏、右键菜单等交互细节
- 配套 Docker 与 CI：87 次提交、**4,593** 行

### 独立开发者 ( 2023 年 ~ 2025 年 )

#### Quirk Lab

- [官方网站](https://quirk-lab.com)

  基于 `Next.js` 搭建响应式官网，运用 `Ansible` 实现服务器自动化部署，减少运维成本，提升网站迭代效率。集成 [`motion`](https://motion.dev/docs/react) 动画库实现交互反馈，提升用户体验

- 打牌计分器

  采用 [`Weapp-vite`](https://vite.icebreaker.top) 构建微信小程序，设计智能计分算法，支持多牌型规则自定义。完全独立设计并开发微信原生组件库

- XShot

  使用 `Flutter` 跨平台框架开发桌面截图工具，实现边距、圆角、阴影等个性化编辑功能，集成颜色提取算法，自动生成渐变背景

- [zed-moonbit](https://github.com/quirk-lab/zed-moonbit)

  基于 `Rust` 语言开发 `Zed` 编辑器插件，实现 [`MoonBit`](https://www.moonbitlang.cn) 语言的语法高亮、智能补全功能

#### 开源项目

- [Image Locker](https://github.com/MrHeer/image-locker)

  使用 `React` 构建的一个图片加密工具，利用 `AES-256-GCM` 加密算法来加密图片。实现多个滤镜算法，并且能方便增加新的滤镜。集成 [`motion`](https://motion.dev/docs/react) 动画库实现丰富流畅的交互反馈

- [undo](https://github.com/XFreeCoder/undo)

  框架无关的 undo/redo 工具，提供了简单的集成 `undo` 和 `redo` 功能的方案

- [matrix](https://github.com/MrHeer/matrix)

  `Rust` 实现的向量与矩阵计算库，支持矩阵乘法、转置等 **20+** 运算，单元测试覆盖率 **100%**

#### 挑战项目

- [Advent of Code 2023](https://github.com/MrHeer/advent-of-code)

  一个小型编程谜题的 Advent 日历，适用于各种技能和技能水平，可以用您喜欢的任何编程语言解决。使用 `Rust` 完成全部 25 天编程谜题

- [Advent of TypeScript 2023 | TypeHero](https://typehero.dev/aot-2023)

  一个关于 `TypeScript` 类型系统的挑战，你需要使用 `TypeScript` 的类型系统完成每天的题目。完成 25 天 `TypeScript` 类型系统挑战，实现高级类型工具（如递归类型、条件类型）

#### 兼职项目

- [匠紫](https://jiangziai.com)

  基于 `React` + `Redux` + `Konva` 的智能化在线设计平台，支持关键字/图片生成设计图及多维度编辑

  - 主导 `TypeScript` 重构，消除 **70%** 潜在类型错误，项目稳定性提升 **40%**
  - 重构状态结构（扁平数据 + 精细 `Selector`），页面渲染时间减少 **60%**，操作响应速度提升 **50%**
  - 设计拖动创建功能，统一使用 `path` 字符串存储形状数据，新增形状类型开发成本降低 **80%**
  - 实现 PSD 导入功能：通过**管道模式**转换数据结构，结合 `Web Worker` 后台处理，导入大文件（100MB+）耗时减少 **75%**
  - 开发钢笔工具：基于 `bezierCurveTo` 实现曲线绘制，用户自定义形状创建效率提升 **40%**

- [AI Buddhism](https://main.d3l91sjomlbpp7.amplifyapp.com)

  全栈 AI 聊天及佛经阅读应用。Vue3 版本集成 AppKit 钱包组件；Flutter 版本运用 Forui 构建 UI，通过 GraphQL 与后端交互

- [ACS Dashboard](https://acs-dashboard.pages.dev)

  基于 `Vue3` + `shadcn/vue` + `tanstack/vue-query` 的数据看板系统，实时监控项目及服务器数据。运用 View Transition API 优化页面切换体验

### [杭州数建科技有限公司](https://sbuild.cn) ( 2020 年 ~ 2023 年 ) **高级前端工程师**

#### 元筑工具

该工具实现离线化项目进度计划管理。其中分为 _计划编制_、_物资管理_ 和 _清单管理_ 三大模块，实现可量化的项目进度管理，帮助建筑行业智能建造。软件基于 **Local First** 的思想，支持本地化编辑。同时通过 `RxDB` 实现了协同编辑功能

- 设计类似于 **Notion** 的高级筛选功能（高级动态表单和复杂数据结构 [ReScript Variant](https://rescript-lang.org/docs/manual/latest/variant)），支持 **80%+** 自定义筛选需求，减少 **90%** 定制开发工作量，团队开发效率提升 **50%**
- 设计 `UndoManager` 用来管理状态历史，从而实现 `undo` / `redo` 功能，与状态管理无缝集成（API 与 `useAtomCallback` **100%一致**），这使得使用者没有学习成本，能够快速应用到项目中
- 封装 `Tree` 来处理树形结构，提供了大量的常用的方法来处理树形结构的数据。通过函数式编程的思想，抽象出 `Operation`，并利用 `compose` 模式来快速简单的扩展功能，使团队开发速度提升 **40%**
- 封装 [`contextFactory`](https://gist.github.com/MrHeer/f009afee88d84dbd02a2476d20b4a3a9) 来快速创建 `React.Context`，减少了 **90%** 的重复代码

  ```ts
  const [Provider, useValue, useValueUpdater] = contextFactory(initialValue);
  ```

- 封装了常用的 Hook 和 Component
  - `useResize` - 处理拖动事件，通过它实现了 `ResizableLayout`，让通过拖动变化尺寸的布局可以方便实现
  - `useSyncScroll` - 同步滚动多个容器，API 十分简洁，使用简单，能够轻松实现多个容器的同步滚动功能
  - `useObserver` - 通过观察者模式实现了一个跨组件通信的功能，可以方便的实现跨组件的状态管理
  - `MotionList` - 带有动效的列表，具有删除、增加、移动等多种动效，使每一个交互看上去都十分灵动
- 使用 [`motion`](https://motion.dev/docs/react) / [`react-spring`](https://react-spring.dev) / [`FLIP`](https://aerotwist.com/blog/flip-your-animations) 等动效技术来提升用户体验
- 使用 `Recoil` `Jotai` 来管理全局状态，原子化更新 UI，减少组件不必要的 **rerender**，提升 App 性能
- 使用 `RxDB` `Electron` 来提升 **Local First** 的体验
- 使用 `D3.js` 来绘制 Gantt 图
- 使用 [`Virtual`](https://tanstack.com/virtual/v3) 虚拟滚动技术来提高滚动性能，支持了大量数据的流畅展示

#### 北京城建工程管理平台

服务于北京城建机关及其下属项目的工程管理平台。主要功能涵盖：项目进度、人员、物料、日志、文件和报表管理。通过可视化技术展示各个模块总览概况

### [拓维信息系统股份有限公司](https://www.talkweb.com.cn) ( 2018 年 ~ 2020 年 ) **软件工程师**

#### 安微联通大数据项目

- 负责大数据平台维护，开发平台监控工具：对接华为数据接口，用 `Python` 分析数据并生成可视化网页，运维效率提升 **80%**，故障响应时间从 2 小时缩短至 10 分钟
- 独立开发安徽移动数据可视化页面：自学 `React` + `Ant Design` ，7 天内交付 3 个核心页面，用 `ECharts` 实现 **10+** 图表展示，满足领导决策需求，获客户书面表扬

#### 湖南移动爬虫项目

独立负责前端开发，采用 `RESTful` 接口实现前后端分离，基于 `Ant Design` 快速搭建界面，3 周内完成核心功能开发

---

## ❤️ 开源贡献

- [Ant Design](https://github.com/ant-design/ant-design)：贡献排名 **Top 50**，曾任 Collaborator
- [Mark Text](https://github.com/marktext/marktext)：贡献排名 **Top 5**

---

## 🧗🏼 编程挑战

- [Advent of Code 2023](https://adventofcode.com/2023) - 使用 Rust 完成全部 25 天编程谜题
- [Advent of TypeScript 2023 | TypeHero](https://typehero.dev/aot-2023) - 完成 25 天 TypeScript 类型系统挑战

---

## 📖 阅读清单

《Algorithms》 · 《Code Complete》 · 《Clean Code》 · 《Designing Data-Intensive Applications》 · 《Dive Into Design Patterns》 · 《Dive Into Refactoring》 · 《Mostly Adequate Guide to FP》
