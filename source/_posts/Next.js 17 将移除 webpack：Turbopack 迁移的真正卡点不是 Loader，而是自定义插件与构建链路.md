---
title: Next.js 17 将移除 webpack：Turbopack 迁移的真正卡点不是 Loader，而是自定义插件与构建链路
date: 2026-12-18 10:30:00
categories:
  - 大前端
cover: /images/nextjs-turbopack-migration-hero.jpg
tags:
  - Next.js
  - Turbopack
  - webpack
  - 前端工程化
  - 构建工具
  - 大前端
  - 编码 Agent
description: 2026 年 12 月 16 日，Next.js 官方宣布将于 2027 年初发布的 Next.js 17 中把 Turbopack 设为唯一打包器并彻底移除 webpack 支持，同时将 Next.js 16 LTS 的安全与关键缺陷维护延长至 2028 年底，并在 16.5 新增 --custom-webpack 支持。本文依据官方公告与面向开发者及编码 Agent 的 Turbopack 迁移指南，拆解为什么真正卡住老项目迁移的不是 webpack loader 而是 Plugin API 与自定义构建链路，给出三条项目分流路径、高频迁移踩坑点，以及把配置迁移交给编码 Agent 时的基线与验收边界。
---

**2026 年 12 月 16 日**，Next.js Turbopack 团队在官方博客发布 [Deprecating webpack support as Next.js moves to Turbopack](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack)，正式给出了 webpack 退场时间表：**2027 年初发布的 Next.js 17 将把 Turbopack 作为唯一打包器，并彻底移除 webpack 支持**。为了给重度定制构建链路的企业留出缓冲期，Next.js 同步修订了支持策略：**Next.js 16 LTS 将在 Next.js 17 发布后至少再提供 18 个月的关键 bug 修复与安全更新（延续至 2028 年底）**；而在 Next.js 16.5 中，官方还补上了 `--custom-webpack` 能力，允许停留在 16 LTS 的项目自行升级应用内的 webpack 版本。

紧接着在北京时间 **2026 年 12 月 17 日 18:29**（10:29 UTC），[@nextjs 在 X 上发帖](https://x.com/nextjs/status/2133509978787107038)把三条落地入口一次贴齐：面向**开发者与编码 Agent** 的 [Turbopack 迁移指南](https://nextjs.org/docs/app/guides/migrating/turbopack)、Next.js 16.5 的 [自定义 webpack 文档](https://nextjs.org/docs/app/guides/custom-webpack)，以及用于收集迁移阻塞项的 [GitHub Discussion #103420](https://github.com/vercel/next.js/discussions/103420)。

![Next.js 17 将移除 webpack：时间线与核心数据](/images/nextjs-turbopack-migration-hero.jpg)

对大前端团队来说，这条公告真正需要马上消化的不是「要不要切 Turbopack」——大方向已经被框架锁死——而是先纠正一个常见误判：

> **老项目迁不动 Turbopack，通常不是因为几个 webpack loader 跑不起来，而是因为历史积累的自定义 webpack plugin、第三方配置 wrapper，以及耦合在编译生命周期里的构建链路。**

本文依据截至 **2026-12-18** 的 Next.js 官方公告与文档，结合业务 Web / H5 工程实践，梳理一份打包器迁移的判断框架与核查清单。**文中关于团队分流、验收步骤与配置片段均为基于官方文档整理的工程建议方案，不是已完成全量迁移的团队实测数据。**

<!--more-->

## 一、先看官方公布的三组硬数据，再决定慌不慌

官方在 12 月 16 日公告里公开了过去一个月 Next.js 16 工作负载的统计结果，有三组数字直接影响管理层和架构师的排期判断：

1. **Turbopack 已经是绝对主流**：在 Next.js 16 工作负载中，**90.4%** 的生产构建和 **91.0%** 的开发会话已经跑在 Turbopack 上（webpack 分别占 9.6% 和 9.0%）。
2. **还在用 webpack 的项目里，超过一半其实没有硬依赖**：在仍使用 webpack 的 9.0% 开发会话里，有 **4.6%（占全部会话）根本没有任何自定义 webpack 配置**。很多项目只是历史脚本里留着 `--webpack`，或者升级后一直没删旧参数。
3. **多核构建收益明确，不是微调**：在过去一个月同时用两个打包器跑过构建、且 CPU 核数相同的 Next.js 16 项目里，Turbopack 将 `next build` 的中位总耗时在 **4 核机器上降低了 70%**，**8 核降低了 75%**，**30 核降低了 85%**。原因很直接：webpack 单线程处理模块图，堆高配 CI 机器收益有限；Turbopack 并行编译模块图，配合持久化文件系统缓存，未改动模块无需每次部署重编。

为什么 Next.js 不愿意像过去那样「两个打包器一起维护」？官方给出了很坦白的三笔账：

- **架构协调成本**：webpack 模式下，Next.js 需要为 server、browser、edge 分别拉起并协调多个 compiler 实例；Turbopack 从底层就是单一多运行时模块图，Server Components、Server Actions 与 dev/prod 一致性都更直接。
- **双路径隐藏缺陷**：保留两套打包器会拉大 `next` 安装包体积；两套不同的 Fast Refresh 协议经常把 stale-state bug 藏在分支代码里；webpack 侧的 Babel 集成与 Turbopack 侧的 SWC 转换重复维护，容易出现细微行为偏差。
- **后续新特性全部绑定 Turbopack**：官方明确点名，跨部署的 `"use cache: remote"` 缓存、不可变静态资源（immutable static assets）、实验性 Go 支持（`route.go` 与 `proxy.go`），以及实验性 Rust React Compiler，都深度依赖框架与 Turbopack 的直接集成。

换句话说，**停在 webpack 不只是「构建慢一点」，而是从 Next.js 17 开始会与框架新能力彻底脱钩。**

---

## 二、为什么迁移卡点在 Plugin，而不是 Loader？

很多团队一提迁 Turbopack，第一反应是去查项目里用了哪些 loader（比如 `@svgr/webpack`、`sass-loader`、`raw-loader`）。但细读官方迁移指南会发现：**Loader 和 Plugin 在 Turbopack 里的待遇完全不同。**

![为什么迁移卡点在 Plugin，而不是 Loader](/images/nextjs-turbopack-plugin-vs-loader.jpg)

### 1. Webpack Loader：多数能复用，但必须收窄作用域

Turbopack 通过 `turbopack.rules` 支持绝大多数 webpack loader，且在 Next.js 16.5 补齐了 `this.fs.stat` 和 loader `utils` 支持。更关键的是，很多当年非写 loader 不可的需求，在 Next.js 16 里已经有了内置替代：

| 原 webpack 配置 | Turbopack 替代方式 | 容易漏掉的核验点 |
| --- | --- | --- |
| `raw-loader` / `asset/source` | `turbopack.rules` 配 `type: 'text'`（16.4+）或 `import ... with { type: 'text' }`（16.3+） | 16.4 之前 `type: 'text'` 会被 schema 拒绝；且 CommonJS `require()` 拿到的是 `{ default: string }` 而非纯字符串 |
| `file-loader` / `asset/resource` | `turbopack.rules` 配 `type: 'asset'`（16.2+） | 若调用方原本依赖 Next.js 静态图片对象，应保留内置图片导入 |
| `@svgr/webpack` | 在 `turbopack.rules` 中复用并设 `as: '*.js'` | 自定义 `template` 函数不可序列化，需移到本地 loader wrapper 或 SVGR 配置文件 |
| `sass-loader` / `postcss-loader` / `babel-loader` | 优先用 Next.js 内置能力（`sassOptions` / `postcss.config.*` / 自动 Babel 检测） | Sass 不再支持 `sassOptions.functions` 里的自定义 JS 函数；旧 `~` 导入前缀需移除或用 `resolveAlias` 兼容 |
| 少量特殊文件导入 | 内联 import attributes（如 `with { turbopackLoader: '...', turbopackAs: '*.js' }`，16.2+） | 适合只有零星几处导入需要特殊处理的场景，避免挂全局规则 |

**这里有一个官方重点警告的性能坑**：webpack loader 在 Turbopack 里按文件执行的成本**远高于**在 webpack 里，哪怕 loader 只是看一眼文件就原样返回，宽泛的 glob 也会明显拖慢构建。因此每条自定义 loader 规则都必须收窄 glob，并显式加上 `condition: { not: 'foreign' }` 跳过 `node_modules`：

```js
// next.config.js（示意）
module.exports = {
  turbopack: {
    rules: {
      '*.md': {
        condition: { not: 'foreign' },
        loaders: [require.resolve('./loaders/markdown-loader.cjs')],
        as: '*.js',
      },
    },
  },
}
```

另一个常见细节是 ESM 与 CommonJS 混用：如果 `package.json` 声明了 `"type": "module"`，而你的自定义 loader 输出的是 `module.exports`（CommonJS），rule 里必须写 `as: '*.cjs'` 而不是 `as: '*.js'`，否则 Turbopack 会按 ESM 解析并报缺少 default export。

### 2. Webpack Plugin API：不支持，必须拆解构建链路

官方文档写得很明确：**Turbopack 不支持 webpack Plugin API。** 只要项目依赖了 `apply(compiler)` 钩子，就不能指望改两行配置平移，而必须先按「这个插件到底干了什么」分类处理：

- **常见生态插件直接切内置能力**：
  - `DefinePlugin` → `compiler.define`（全端常量）或 `compiler.defineServer`（仅服务端常量）。**高频踩坑点**：必须去掉原本 `DefinePlugin` 习惯套的 `JSON.stringify(...)`，因为 `compiler.define` 接收字面量，再包一层 `JSON.stringify` 会导致运行时多出一对双引号。
  - `webpack-bundle-analyzer` / `@next/bundle-analyzer` → 使用内置 Turbopack Bundle Analyzer（Next.js 16.4+ 直接跑 `next build --analyze` 或 `next analyze`），并可配合官方提供的 `next-bundle-optimizer` agent skill 按路由分析浏览器与服务端产物。
  - `resolve.fallback: { fs: false }` → 优先把 Node.js 依赖移到 server-only 代码；若依赖在浏览器端存在未执行分支，16.4+ 用 `turbopack.resolveAlias: { fs: { browser: false } }`。
  - `@sentry/webpack-plugin` → 切到 `@sentry/nextjs` 与 `withSentryConfig`，它在 Turbopack 下默认走 Next.js 的 post-compilation hook 上传 sourcemap。
  - `ESLintWebpackPlugin` / `ForkTsCheckerWebpackPlugin` → 回归独立 CI / package 脚本与 Next.js 生产类型检查，不再绑死在打包阶段。
- **自研 `apply(compiler)` 插件，按官方 5 类拆解**：
  1. **单文件独立转换** → 改写成窄作用域的 loader。
  2. **静态文件 / 声明预生成** → 挪到 `next dev` / `next build` 之前的 pre-build 脚本（开发态需要联动就加 watcher）。
  3. **独立产物（独立 browser script、Module Federation remote 等）** → 只要不修改 Next.js 自身的模块图，就拆成独立的构建与 watch 进程接入 `dev` / `build` / CI。官方特别提醒：如果这个辅助步骤仍保留 webpack，要明确这是**混合工具链（hybrid toolchain）**，不要误以为 Turbopack 原生支持该插件。
  4. **编译产物上报与后处理** → 只需要编译产物的，评估 `compiler.runAfterProductionCompile`（注意它在类型检查和静态页面生成完成之前触发）；需要等完整构建成功的，放到 `next build` 之后的 post-build 脚本。
  5. **深度改写模块图或 chunk 划分** → 核查是否有官方内置特性替代；若确实无解，需要从架构上评估替代方案，而不是硬扛。

---

## 三、给现有项目分流的三条路径与编码 Agent 边界

在动手改任何一行 `next.config.*` 之前，先做一次全仓库盘点。官方文档列出了最容易漏查的四处入口：

1. `package.json`、CI 流水线、部署脚本里的 `--webpack` 参数，以及 bundle 分析、资源生成等辅助脚本；
2. 自定义 Node.js / Express Server 中的编程调用，例如 `next({ dev, webpack })`（它会独立于 CLI 参数强制选中 webpack）；
3. `next.config.js / .mjs / .ts` 里的 `webpack()` 回调；
4. **各种 config wrapper**：哪怕你自己的配置对象里没写 `webpack()`，外层包了一层第三方 `withXxx(...)` 也可能悄悄注入了 `webpack()` 回调或修改了规则链。

盘点完，就可以把团队手头的 Next.js 仓库按真实复杂度分到三条路径，避免全员一刀切：

![现有 Next.js 项目三条迁移路径与验收分工](/images/nextjs-turbopack-decision-paths.jpg)

### 路径 A：零自定义 webpack 配置（尽快切掉）

这类项目占了目前 webpack 开发会话的一半以上。做法最简单：升级到 **Next.js 16.5**，清理脚本和 CI 里的 `--webpack`，确认自定义 server 没有传 `webpack: true`，对比一次本地 `dev` 与生产 `build` 产物及核心路由后，直接切默认 Turbopack。收益立竿见影，风险最小。

### 路径 B：有 Loader、别名与常见插件（用编码 Agent 辅助迁，人守验收红线）

这次 Next.js 官方在博客和 X 帖里反复强调了一句话：迁移指南是写给 **developers and coding agents** 的。确实，对照官方映射表改 `resolveAlias`、`turbopack.rules`、`compiler.define` 这类机械性工作，交给编码 Agent 效率很高，但前提是**先定好基线与人工复核红线**：

1. **先录基线再改配置**：在让 Agent 动 `next.config.*` 之前，先用 `next dev --webpack` 和 `next build --webpack` 跑通并记录基线（路由渲染、关键接口、静态资源 URL、sourcemap 是否正常、包体积参考），防止把原有问题当成迁移回归。
2. **禁止 Agent 一把删掉 `webpack()` 回调**：要求 Agent 先列出原配置及所有 wrapper 影响的 import、`dev` / `isServer` / `nextRuntime` 条件分支，逐项映射，再删回调。
3. **人工必查四个高频隐蔽坑**：
   - `DefinePlugin` → `compiler.define` 是否去掉了 `JSON.stringify(...)`；
   - `turbopack.resolveAlias` 的裸键只做**精确匹配**（例如 `'@content'` 不会匹配 `'@content/foo'`，需要补 `'@content/*': './content/*'`）；
   - 自定义 loader 在 `"type": "module"` 仓库下输出 CJS 时是否标了 `as: '*.cjs'`，且是否加了 `condition: { not: 'foreign' }`；
   - `next build --analyze` 跑出的浏览器与服务端 bundle 是否出现意外打进客户端的 Node.js 依赖或体积异常膨胀。

### 路径 C：重度自研 Plugin / 复杂定制链路（用 16 LTS + `--custom-webpack` 买时间，按季度拆解）

如果核心线上应用强依赖自定义 webpack 插件、复杂 Service Worker / Workbox 注入、或者尚未解耦的 Module Federation 架构，没必要为了追新在年底冒险硬切。

官方这次给出的缓冲策略很务实：

- 停留在 **Next.js 16 LTS**（安全更新与关键缺陷修复延续至 **2028 年底**）；
- 升级到 **Next.js 16.5**，如有安全补丁或新特性需要升级 webpack 本身，可通过应用内安装 webpack 并执行 `next dev --custom-webpack` / `next build --custom-webpack`（官方文档注明已测试 webpack `5.98.0` 与 `5.111.0`，并提示使用 pnpm 限制提升时需在 `pnpm-workspace.yaml` 的 `hoistPattern` 中加入 `webpack`）；
- 如果遇到了真正的缺失 loader API 或兼容阻塞，直接把最小复现提交到官方 [GitHub Discussion #103420](https://github.com/vercel/next.js/discussions/103420)，官方明确表示会在 Next.js 17 发布前依据这些反馈排优先级修补。

但团队内部要达成共识：**16 LTS 延到 2028 年底只是止痛窗，不是长期停留区。** 趁 2027 年初 Next.js 17 发布前的这几个月，把耦合在 webpack 插件里的辅助产物、预生成逻辑和后处理脚本逐一剥离出来，变成独立于打包器的标准工程步骤——哪怕未来换别的工具链，这笔债迟早也是要还的。

---

## 四、一份立即可用的仓库摸底与迁移核查清单

如果你准备在下周迭代里启动一次摸底，可以直接拿下面这张清单过一遍现有的 Next.js 仓库（建议方案，按项目实际版本调整）：

- [ ] **盘点入口**：全局搜索 `--webpack`、`webpack:`、`next({`，以及 `next.config.*` 中所有 `with*` wrapper。
- [ ] **区分配置类型**：把依赖拆成「零自定义 / 仅 Loader 与常见插件 / 自研 `apply(compiler)` 插件」三类，对应路径 A / B / C。
- [ ] **留存基线**：在任何修改前记录 `next build --webpack` 的构建耗时、路由产物、sourcemap 上传日志与核心页面渲染基线。
- [ ] **收窄 Loader 范围**：所有保留在 `turbopack.rules` 里的自定义 loader 均加上窄 glob 与 `condition: { not: 'foreign' }`。
- [ ] **核对四处高频坑**：`compiler.define` 去 `JSON.stringify`、`resolveAlias` 补通配符、ESM 项目下 CJS loader 标 `as: '*.cjs'`、`resolve.fallback` 不误伤服务端。
- [ ] **产物回归**：执行 `next build --analyze` 核对客户端/服务端包体积，抽查线上等价环境下的静态资源、埋点/Sentry sourcemap 与 Service Worker 行为。
- [ ] **阻塞登记**：仍需停留在 16 LTS 的仓库，明确 owner、拆解计划与需要升级 `--custom-webpack` 的版本基线，并将框架级阻塞反馈至 `vercel/next.js#103420`。

---

## 参考来源

1. Next.js Official Blog (2026-12-16): [Deprecating webpack support as Next.js moves to Turbopack](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack)
2. Next.js Official Docs: [Migrating from webpack to Turbopack](https://nextjs.org/docs/app/guides/migrating/turbopack)
3. Next.js Official Docs: [How to use a custom webpack version in Next.js](https://nextjs.org/docs/app/guides/custom-webpack)
4. @nextjs on X (2026-12-17 10:29 UTC): [https://x.com/nextjs/status/2133509978787107038](https://x.com/nextjs/status/2133509978787107038)
