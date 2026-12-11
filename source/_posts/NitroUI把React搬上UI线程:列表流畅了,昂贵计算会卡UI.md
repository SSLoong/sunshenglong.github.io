---
title: NitroUI把React搬上UI线程:列表流畅了,昂贵计算会卡UI
date: 2026-12-11 10:00:00
categories:
  - 大前端
tags:
  - NitroUI
  - React Native
  - 跨端开发
  - 移动端性能
  - UI线程
  - 同步渲染
description: Callstack 与 Margelo 于 2026 年 12 月 1 日发布 NitroUI,一个用 React 和 TypeScript 构建原生 iOS/Android 应用的新框架。它不是 React Native,而是把 React 渲染器搬到了 UI 线程,同步更新 UIKit 和 Android 视图。这意味着列表回收单元格能在同一帧填充并绘制,长列表滚动不会出现空白行,受控文本输入始终同步;但代价是昂贵的 JavaScript 计算会阻塞主线程,必须移入 Nitro Module 后台线程。对 5 人左右的大前端团队,当性能是硬约束且原生重写已经摆上桌面时,NitroUI 是值得评估的选项;但它要求团队接受新框架、改写导航和布局代码,并且要清楚地知道哪些计算必须放到后台。本文依据 Callstack 官方博文、NitroUI 官方文档和第三方实测数据整理,建议先用一个真实流程验证再决定是否全面替换。
---

[Callstack](https://www.callstack.com/blog/nitroui-puts-react-on-the-ui-thread) 于 2026 年 12 月 2 日发布的官方博文宣布,他们与 Margelo 在 12 月 1 日共同发布了 NitroUI,一个用 React 和 TypeScript 构建原生 iOS 和 Android 应用的开源框架。**这不是 React Native 的升级版,而是一个全新的框架:你的 JavaScript 运行在 UI 线程上,React 同步渲染 UIKit 和 Android 视图。**

Callstack CEO Mike Grabowski 和 Margelo CEO Marc Rousavy 在博文中写道:「我们相信 React。它用组件这种简单语言解决了 UI 的基本挑战。作为 Callstack 和 Margelo,我们从早期就为 React Native 做贡献,我们也是 React 基金会成员。……我们希望 React 能直接参与那些关键时刻:原生列表需要下一个单元格、输入框需要格式化刚输入的内容、手势需要跟随手指。这就是为什么我们从白纸开始,而不是在 React Native 上迭代。NitroUI 把 React 放在 UI 线程上,那是 React DOM 和原生代码一直运行的地方。点击到达,React 渲染并提交,视图在同一帧更新。」

判断可以先写清楚:**当性能是硬约束、原生重写已经摆上桌面、团队愿意接受新框架时,NitroUI 值得优先评估。它保留 React/TypeScript,但将渲染放在 UI 线程同步更新 UIKit/Android 视图,适合高帧率列表和受控输入;代价是昂贵 JS 计算会阻塞 UI,必须移入 Nitro Module 后台线程。**

本文依据截至 **2026-12-11** 的 [Callstack 官方博文](https://www.callstack.com/blog/nitroui-puts-react-on-the-ui-thread)、[NitroUI 官方文档](https://nitro-ui.com/docs/)、[GitHub 仓库](https://github.com/margelo/nitro-ui)和[第三方实测数据](https://github.com/betomoedano/rn-vs-exact-chat)整理,并结合海星出游(北京智旅星途科技有限公司)大前端团队可能面临的场景——酒店与景区详情、行程编辑、H5 与 Native 混合的客户端——给出架构决策建议。**这是评估建议稿,不是已经落地的内部方案,也不包含未公开的接口或团队实测。作者未实测 NitroUI,文中事实来自官方文档和第三方开发者公开分享。**

![封面:左侧 React Native 异步桥接,右侧 NitroUI 同步渲染](/images/nitroui-architecture-comparison.jpg)

*概念配图:左侧是 React Native 的 JavaScript 线程与 UI 线程通过异步桥接通信,右侧是 NitroUI 把 React 直接运行在 UI 线程上同步更新原生视图。图中界面为示意,不是任何真实产品的截图。*

<!--more-->

## 先把架构差异说清楚:同步渲染在 UI 线程,不是异步桥接

这是本篇最想讲清楚的一点。React Native 和 NitroUI 都是用 React 写原生应用,但渲染架构完全不同。

**React Native:JavaScript 线程与 UI 线程分离。** 你的应用 JavaScript 代码运行在单独的线程上,通过异步桥接与原生 UI 线程通信。当原生列表组件需要下一个单元格的内容时,它要等 JavaScript 线程处理完、把结果通过桥接传回来。这种异步协调意味着原生组件可能要等一会儿才能拿到 JavaScript 生成的内容。

**NitroUI:JavaScript 与原生视图更新都运行在 UI 线程上。** 官方博文写:「你的组件、React 和原生视图更新全都运行在 UI 线程上。没有异步渲染过程要等,所以原生代码可以调用你的 JavaScript 并在同一帧使用结果。」渲染是同步的,所以回收的单元格在同一帧被填充并绘制。长列表滚动不会出现空白行。受控文本输入始终同步。

**这不是 React Native 的升级,而是另一个框架。** Callstack 在博文中明确写:「NitroUI 是它自己的框架,因为它的架构与 React Native 根本不同。在 UI 线程上运行 React 改变了渲染器和底层的原生层,所以这是一个新基础,不是我们可以作为对现有框架的改动贡献的东西。」他们接着写:「我们自己构建它也给了我们空间去实验和快速发布新想法。我们希望那些证明自己的想法会被 React Native 团队采纳。」

Callstack 和 Margelo 都是 React Native 的核心贡献者,也是 React 基金会成员。他们在博文末尾写:「React Native 不会消失,我们对它的工作也不会。NitroUI 是我们在性能是约束、原生重写摆上桌面时推荐的选项。」

![性能权衡:列表流畅 vs 计算阻塞](/images/nitroui-performance-tradeoffs.jpg)

*概念配图:NitroUI 同步渲染带来的双面效果——列表滚动流畅,单元格填充无延迟(上半部分,绿色);昂贵 JS 计算会阻塞主线程,让界面无响应(下半部分,红色)。图中界面为示意。*

## 性能收益与阻塞代价:60 毫秒的行渲染会超出帧预算

Callstack 在 [12 月 3 日的直播](https://www.callstack.com/events/to-react-or-not-to-react-expo-exact-vs-nitroui)中用一个 2,000 项的列表推到 NitroUI 渲染模型的极限。每项包含图片、标题、描述和操作按钮。他们为每第 20 项人为添加了 60 毫秒的渲染延迟。当延迟增加到 1 秒时,滚动在每个慢行渲染期间暂停。行保持填充,但在 JavaScript 占用 UI 线程时,点击另一个标签不会切换屏幕。

直播总结写:「同步渲染让 React 直接参与原生 UI 工作,这伴随着原生 UI 的时间约束。在 60 Hz 下,整个帧大约有 16.7 毫秒可用。在 120 Hz 下,降到约 8.3 毫秒。做数十毫秒工作的行渲染器已经超出了任一预算。在应用中,这种压力可能来自每次按键过滤大数据集,或在每行内部重复计算值。把计算包进 promise 不会把它移到另一个线程,`setTimeout` 只是推迟同样的阻塞工作什么时候运行。有些计算可以拆成更小的块,在块之间让出;其他的属于原生代码,显式地在后台线程执行工作,通过 Nitro Module 暴露。在主线程上同步调用昂贵的原生函数仍然会阻塞界面。因为 JavaScript 和原生 UI 更新共享主线程,昂贵计算会中断滚动并延迟点击。保持行渲染廉价、把大量计算移到后台线程有助于保持界面响应。」

**这是设计取舍,不是实现缺陷。** React Native 把应用 JavaScript 放在单独线程,为的是不让它阻塞 UI。NitroUI 把它们放在一起,为的是让原生视图能立即拿到 JavaScript 的结果,而不必等异步往返。权衡是:昂贵计算现在能阻塞界面,必须由开发者显式移入后台线程。

## 第三方实测:10,000 消息聊天应用的冷启动与滚动

[betomoedano 的 GitHub 仓库](https://github.com/betomoedano/rn-vs-exact-chat)对比了同一个 WhatsApp 风格聊天应用的三个实现:React Native(Expo)、Exact 和 NitroUI。每个版本由 AI Agent 从同样的规格构建,然后得到同样的优化提示。所有三个都在同一台 iPhone 17 Pro 上测量,Release 构建。

**应用规格:**
- 10,000 条消息(79% 文本、12% 照片、9% 语音留言)、30 张照片,每秒一条新消息
- 生成的、确定性的法语对话
- 约束:最新气泡在第一帧可见;所有 10,000 条消息可滚动到达;新消息不复制或重新处理整个历史;阅读位置保持不变

**关键测量结果(优化后):**

| 测量项 | React Native | NitroUI | 样本 |
|---|---|---|---|
| 冷启动到第一帧(毫秒) | 250 | 110 | 一次录屏,重启后 |
| 暖启动到第一帧(毫秒) | 215 | 158 | 一次录屏,应用关闭但未重启 |
| 暖启动到屏幕完整(毫秒) | 321 | 338 | 同上 |
| 手滚到第 1 条消息(秒) | 44.0 | 7.9 | 录屏,实时,末尾 ×4 加速 |
| 机器人滚到第 1 条(秒) | 7.3 | 11.7 | 三遍平均 |
| 闲置 CPU(%) | 2.8–3.0 | 1.4–1.5 | 屏幕静止 15 秒 |
| .app 包大小(MB) | 54 | 25 | Xcode 生成的 |

**作者注释:** NitroUI 在优化前加载所有 10,000 行并在启动时测量每条文本:冷启动到完整屏幕 817 毫秒,闲置 7% CPU。优化后移到按需测量。手滚中 NitroUI 的第二次录屏(7.9 秒)被使用是因为第一次滚得笨拙;两次运行都在 `bench/results/` 里。

Callstack 官方博文写:「包大小和内存的对比怎样?数字正在来。你今天可以测量你自己的应用。」所以官方尚未发布通用的基准数据,只有第三方开发者的个案实测。

## 技术栈与迁移路径:不是换一个包名这么简单

NitroUI 官方文档的[迁移指南](https://nitro-ui.com/docs/migration)写:「React 团队可以在使用 NitroUI 时建立在他们对组件、hooks 和状态的知识之上。现有的 TypeScript 应用逻辑通常也能转移,只要它不依赖 React Native 或 Expo API。宿主特定的部分需要更仔细的关注。导航、布局属性、组件 props 和原生集成可能需要改动,所以迁移可以延伸到切换导入之外。NitroUI 迁移指南建议从一个屏幕开始,在两个应用中对比同一流程。」

**底层技术栈:**
- **渲染器:** 自己的渲染器,不是 React Native 的 Fabric
- **原生模块系统:** Nitro Modules v1,通过 `.nitro.ts` 规格文件生成 TypeScript 到 Swift/Kotlin 的类型绑定
- **布局引擎:** 默认 Lynx Starlight,也支持 Yoga
- **JavaScript 引擎:** Hermes;Release 构建用 Static Hermes 把 React、协调器和 NitroUI 渲染器编译为原生代码,应用代码加载为 Hermes 字节码,保留 fast-refresh 和 OTA 更新
- **原生工程:** 保留 Xcode 和 Gradle;签名、能力和发布管线留在原生项目;CLI 追踪原生修订,升级时指向迁移指南

**Nitro Modules 的兼容性:** 官方文档写,NitroUI 在其 `bare` 环境中使用 Nitro v1。现有的 Nitro Modules 只需少量改动就能工作。许多流行的 React Native 库已经使用 Nitro Modules 访问原生代码,所以你依赖的 Nitro 库可以带过来。

**不能带过来的:** React Native 或 Expo 特定的 API、导航库(需要换成 NitroUI 的导航方案)、布局属性的写法(NitroUI 的 `layout` prop 与 React Native 的 `style` 不同)。

官方博文写:「你可以从一个屏幕开始。NitroUI 运行在现有的原生应用内,完整的 brownfield 支持正在进行中。」这意味着可以渐进迁移,不必一次性重写整个应用。

![决策流程图](/images/nitroui-decision-flowchart.jpg)

*概念配图:技术负责人的决策流程——性能是否是硬约束?是,则评估 NitroUI;否,则继续用 React Native。图中为示意流程。*

## 对 5 人大前端团队的决策建议

结合海星出游的场景,把决策拆成四个层面。

**第一层:性能是否是硬约束。** 如果当前的 React Native 应用在列表滚动、受控输入或高频手势交互上达不到产品要求,并且这些性能问题已经到了「不解决就要考虑原生重写」的程度,NitroUI 才进入候选。如果现有方案能满足性能要求,就不要为了尝鲜而换框架。

**第二层:团队是否愿意接受新框架的学习成本和迁移风险。** NitroUI 不是换个包名,而是换渲染架构、导航、布局写法和原生模块系统。团队需要学习 Nitro Modules、理解哪些计算必须移入后台线程,并且要接受官方文档和社区资源还在早期阶段。如果团队已经在 React Native 上积累了大量经验和工具链,迁移成本不能被忽略。

**第三层:应用的计算复杂度是否可控。** 如果应用有大量 CPU 密集型计算(例如本地加密、大数据集过滤、复杂布局计算),这些计算必须移到 Nitro Module 的后台线程,否则会阻塞 UI。如果团队不清楚哪些计算会超出帧预算,或者不愿意把它们改写成原生模块,NitroUI 的同步渲染反而会变成负担。

**第四层:原生工程和发布管线是否已经建立。** NitroUI 保留 Xcode 和 Gradle,不是 Expo 托管的构建。如果团队还没有原生开发环境和发布管线,需要先把这些建起来。

**具体建议:**
1. **先用一个真实流程验证。** 官方建议从一个屏幕开始,对比同一流程在 React Native 和 NitroUI 中的表现。对海星出游,建议用酒店详情或景区详情这种有长列表、多图片、高频滚动的真实场景做验证,而不是 Hello World。
2. **测量帧时间和主线程占用。** 在验证中加入 Instruments 或 Android Profiler,测量每行渲染的时间是否在 8-16 毫秒预算内,以及主线程 CPU 占用是否可控。如果发现某些计算超预算,评估把它们移入 Nitro Module 的成本。
3. **评估迁移范围。** 列出当前依赖的 React Native 库、导航方案、原生模块,评估哪些需要重写、哪些能直接转为 Nitro Modules。如果超过一半的代码需要重写,就要重新权衡是否值得。
4. **不要孤注一掷。** NitroUI 是 2026 年 12 月 1 日才发布的新框架,官方文档、社区资源、第三方库生态都还在早期。如果团队已经在 React Native 上有成熟工具链和经验,不要为了追新而全面切换。只在性能真的是硬约束、验证证明收益明确时,才开始渐进迁移。

## 核心结论:性能是约束时的选项,不是通用升级

Callstack 和 Margelo 在博文结尾写:「React Native 不会消失,我们对它的工作也不会。NitroUI 是我们在性能是约束、原生重写摆上桌面时推荐的选项。」这句话已经把适用场景说得很清楚。

NitroUI 不是 React Native 的升级,也不是所有移动应用都应该切换的方向。它是在性能受限、团队已经考虑原生重写、但希望保留 React/TypeScript 技能栈时,一个值得评估的选项。它通过把 React 放在 UI 线程上同步渲染原生视图,解决了列表回收、受控输入和高频手势交互的延迟问题;代价是昂贵 JS 计算会阻塞主线程,必须由开发者显式移入后台线程。

对技术负责人来说,决策的关键是:性能问题是否已经严重到要考虑重写?团队是否愿意接受新框架的学习和迁移成本?应用的计算复杂度是否可以通过 Nitro Modules 控制在帧预算内?如果这三个问题的答案都是肯定的,NitroUI 值得用一个真实流程验证;如果其中任何一个是否定的,继续用 React Native 是更稳妥的选择。

---

**主要事实来源:**
- [Callstack 官方博文:NitroUI Puts React on the UI Thread](https://www.callstack.com/blog/nitroui-puts-react-on-the-ui-thread) (2026-12-02)
- [NitroUI 官方文档](https://nitro-ui.com/docs/)
- [NitroUI GitHub 仓库](https://github.com/margelo/nitro-ui)
- [Callstack 直播:To React or Not to React? NitroUI vs. Expo Exact](https://www.callstack.com/events/to-react-or-not-to-react-expo-exact-vs-nitroui) (2026-12-03)
- [betomoedano 第三方实测:React Native vs Exact vs NitroUI 聊天应用对比](https://github.com/betomoedano/rn-vs-exact-chat)
