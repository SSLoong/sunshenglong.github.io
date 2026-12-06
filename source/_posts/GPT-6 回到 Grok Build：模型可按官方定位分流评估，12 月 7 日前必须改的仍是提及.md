---
title: GPT-6 回到 Grok Build：模型可按官方定位分流评估，12 月 7 日前必须改的仍是提及
date: 2026-12-03 10:00:00
categories:
  - AI编程
tags:
  - Grok Build
  - GPT-6.2
  - Astra
  - OpenAI
  - 提及
  - 大前端
description: Grok Build 官方账号于 2026-12-02 23:46:02 UTC（北京时间 12 月 3 日 07:46:02）宣布，OpenAI 模型现可用于 Grok Build，并写明覆盖整个 GPT 6 家族（Astra、Sol 6.2）。官方文档将 GPT-6.2 Astra 与 GPT-6.2 Sol 定位为第三方模型，可按官方口径做分流评估；12 月 7 日前必须改的仍是协作应用里的 @Cursor 提及。登录、支付和正式下单仍须在正式 App 由人确认。本文是建议稿，不是团队实测。
---

2026 年 12 月 2 日，Grok Build 官方账号 [@build](https://x.com/build/status/2128274521883054094) 于 **23:46:02 UTC**（**北京时间 2026 年 12 月 3 日 07:46:02，Asia/Shanghai**）发帖：「OpenAI models will now be available in Grok Build, including the entire GPT 6 family of models (Astra, Sol 6.2). We are committed to supporting a variety of third-party models so you can choose what to use.」约三分钟后，[@OpenAI](https://x.com/OpenAI/status/2128275305320399293) 于 **23:49:08 UTC**（**北京时间 07:49:08，Asia/Shanghai**）发长帖证实：「the teams at OpenAI and SpaceX have worked hard to reach a new agreement that brings OpenAI models, including Astra, to @Build (formerly Cursor). Together, we've made important technical progress that will allow us to keep our models available in a tool developers use everyday.」

先把产品分开。按 11 月 30 日官方新闻稿 [Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build)，SpaceX 已于 2026 年 8 月完成对 Cursor 的收购，并把编程产品统一到 Grok Build 品牌下：Cursor 桌面端现已更名为 Grok Build。同一份名单里，Grok Bot 被单独写成面向通用知识工作的 AI 队友，和 Grok Build 不是同一个产品。不要把「OpenAI 模型回到 Grok Build」听成 Grok Bot 这个助手平台换了模型；这次宣布的是编码应用 Grok Build（原 Cursor 桌面端）里的第三方模型选择。

对大约 5 人的大前端团队，这两条帖很容易被听成必须同一周做完三件事：选定 Astra 或 Sol，改完所有机器人提及，再把登录和支付也交给新模型。官方文本并没有这样写。判断可以先写清楚：**回到 Grok Build 的是 OpenAI 模型的选择权；模型怎么分流，只适合按官方定位做评估，不能写成已经测完的结论；12 月 7 日前必须改的，仍是 Slack、GitHub、Linear、Jira 等处的 `@Cursor` 提及。** 登录、支付和正式下单，也并不因为换了模型就改到 Agent 里完成。

本文依据截至 **2026-12-03** 的 [@build 原帖](https://x.com/build/status/2128274521883054094)、[@OpenAI 原帖](https://x.com/OpenAI/status/2128275305320399293)、[GPT-6.2 Astra 模型页](https://docs.grok.com/build/agents-window/models/gpt-6-2-astra)、[GPT-6.2 Sol 模型页](https://docs.grok.com/build/agents-window/models/gpt-6-2-sol)、[Models & pricing](https://docs.grok.com/build/agents-window/models-and-pricing)、[Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/)，以及 11 月 30 日品牌新闻稿和集成文档整理。结合海星出游（北京智旅星途科技有限公司）大前端负责的核心场景——AI 对话、行程编辑、酒店与景区详情，以及 H5、Flutter 与 Native 混合的客户端——给出分流评估建议和截止日期约束。**这不是已经落地的内部方案，也不包含未公开的接口、权限策略或团队实测数据。**

![封面:Grok Build 恢复 OpenAI 模型选择，12 月 7 日前仍只改提及](/images/gpt6-grok-build-hero.jpg)

*概念配图：左侧是 Grok Build 里对 GPT-6.2 Astra、GPT-6.2 Sol 及其他第三方模型的选择示意；右侧是 12 月 7 日起把 `@Cursor` 提及改为 `@Build`。图中界面和文案为示意，不是产品截图，也不表示要在同一天完成工作流切换。*

<!--more-->

## 先分清四层：模型能力、Agent 能力、默认权限、计费不能混

把「OpenAI 模型又可用了」听成「默认模型、云端 Agent、审批和账单都会一起变」，是把四层边界搅在一起。官方文本其实把它们分开了。

**第一层是模型能力。** 用词要按原文对齐，不要把括号里的两个名字理解成完整清单，也不要在没有官方定位的型号上编造适用场景。[@build 原帖](https://x.com/build/status/2128274521883054094) 写的是 “the entire GPT 6 family of models (Astra, Sol 6.2)”；Grok Build 模型页和 OpenAI 介绍使用的正式名称是 **GPT-6.2 Astra** 与 **GPT-6.2 Sol**。截至本文核对时，[Models & pricing](https://docs.grok.com/build/agents-window/models-and-pricing) 的第三方模型表里，还能看到 GPT-6 Astra、GPT-6 Luna、GPT-6 Sol、GPT-6.1 Sol、GPT-6.1 Terra，以及 GPT-6.2 Astra、GPT-6.2 Sol。没有单独模型页和官方任务定位的型号，本文不做分流建议。

Grok Build 对 [GPT-6.2 Astra](https://docs.grok.com/build/agents-window/models/gpt-6-2-astra) 的定位是：OpenAI’s most capable model in the GPT-6 family，built for the hardest end-to-end engineering work；文档标记为 Intelligence: frontier、Cost: high。对 [GPT-6.2 Sol](https://docs.grok.com/build/agents-window/models/gpt-6-2-sol) 的定位是：an OpenAI model in the GPT-6 family，built for complex coding, computer use, and professional work；标记为 Intelligence: frontier、Cost: medium。OpenAI 自己的[介绍页](https://openai.com/index/introducing-gpt-6-2-astra-sol/)则把 Astra 写成 hardest projects 的 frontier 模型，并称它 “writes cleaner code and builds frontends that look and work better, particularly for websites, gaming, and 3D design”；把 Sol 写成 everyday work 的高效通用模型，并称它 “powers through multistep agentic workflows”。**这些都是厂商口径，不是海星出游的评测结论。**

**第二层是 Agent 能力。** 两份模型页都写了：GPT-6.2 Astra 和 GPT-6.2 Sol 可以使用 Agents Window 里的全部 agent tools，包括搜索与读写文件、终端、Web、Browser、提问等。换模型不等于换工具箱，更不能把定位差异写成「一方不能自主执行」。另外，[Cloud Agents 文档](https://docs.grok.com/build/agents-window/cloud-agent) 写的是 “Cloud Agents use a curated selection of models”——定价表上出现的型号，不等于已经出现在云端 Agent 的可选列表里。评估前要在本机选择器和 Cloud Agents 里分别确认，不要默认桌面端能选的，协作机器人或云端任务也能选。

**第三层是默认权限与审批。** 模型回到 Grok Build，官方没有把它写成权限模型升级，也没有改掉审批默认值。在 Grok Build 里改选 Astra 或 Sol，或继续在 Claude Code、Codex 里工作，都不等于默认放开审批。导入设置、打开 Cloud Agents、在 Slack 里提及机器人，仍然要单独核对允许规则。

**第四层是计费。** 不要用过时的 Cursor fast / slow request 来理解这次变化。按现行 [Models & pricing](https://docs.grok.com/build/agents-window/models-and-pricing)：Grok Build 作为 The X Subscription 的一部分售卖；付费计划有一份按周刷新的 included models 用量池，覆盖 Grok 4.7、Grok 4.6、Grok 4.5 和 Composer 2.5，并在 Grok 与 Grok Build 之间共享。第三方模型不在池内。Free 和 Plus 不能使用第三方模型；Premium 及以上按 API list price，从 prepaid credit 扣；Teams 和 Enterprise 在符合条件的第三方模型上，还要另计 Grok Build Token Rate（每百万 tokens 0.25 美元；cache-read 在每一档都严格低于 0.10 美元的型号可豁免）。GPT-6.2 Astra 与 GPT-6.2 Sol 的模型页写明：它们是第三方模型，不包含在计划自带用量里；在 The X Subscription 上按页内费率从 prepaid credit 计费，在 legacy plans 上则从 Other Models pool 扣除。文档里的 Fast mode 是优先处理档，标准价的 2 倍，和旧的 request 次数不是一回事；输入超过 272k 时还会走长上下文倍率。本文只转述官方计费结构，不讨论团队套餐该怎么买。

## 模型怎么分流：只按官方定位给出评估建议

下面的分工是建议，用来决定「先拿哪些真实页面做对照」，不是已经跑完的测评，也不是要求全员切换默认模型。官方并没有按 H5、Flutter 或出行业务给出任务对照表；没有官方依据的差异，本文不会编造。

**GPT-6.2 Sol，建议优先拿来评估日常改动和多步小闭环。** 依据是 Grok Build 写它面向 complex coding、computer use 和 professional work，以及 OpenAI 把它当作 everyday work 的 go-to，并强调多步 agent 工作流。对五人前端团队，更适合先看：酒店或景区详情的样式与文案调整、行程编辑里单点交互修复、AI 对话气泡、空态或输入区的常规改动。这类任务本来就会反复开、反复核对，先用官方定位更偏日常的型号做小样本，比一上来把所有页面都丢给高价档更合适。这仍然只是评估顺序，不是「Sol 已经证明更适合详情页」。

**GPT-6.2 Astra，建议留给更重的端到端和跨页面改造去评估。** 依据是 Grok Build 写它是 GPT-6 家族里 most capable、面向 hardest end-to-end engineering work，以及 OpenAI 点名 cleaner code 和更好的 frontend，尤其是 websites。可以用现有业务来对照：酒店详情与景区详情共用组件的一次数据结构或样式改造；行程编辑与 AI 对话入口之间的联调；同一条链路需要同时改 H5 与 Flutter 的界面。观察的是：跨文件改动是否完整、视觉和状态是否对得上、返工是否明显变少——记下事实，不要发明分数，也不要把 OpenAI 公布的 Agents’ Last Exam 或 FrontierCode 数字写进团队基线。OpenAI 还写过，在 Cognition 的 FrontierCode 2.0 上，GPT-6.2 Sol 在 max 档与 GPT-6.2 Astra 相差约 0.5 分，成本约为一比五。这是厂商公布的基准，只能当作「不必默认最贵档一定明显更好」的提醒，不能代替用自己的页面做对照。

**Claude Code 与 Codex 的已有工作流，不必因为模型回来了就拆掉。** 11 月 30 日新闻稿已经写明：Grok Build TUI 可运行 `/import-claude`，导入 Claude Code 的 permissions、环境变量、MCP 和 hooks；需要接续旧工作时，再运行 `/resume-claude` 或 `/resume-codex`。如果一条改动已经在 Claude Code 或 Codex 里走到一半，或团队已经为它们配好 hooks 和审批，建议继续在原工作流里收尾，需要时再用官方命令衔接，而不是因为 Grok Build 又能选 OpenAI 模型，就把进行中的会话全部迁走。是否把新任务改放到 Astra 或 Sol 上，仍然要按任务类型和已有工作流评估。官方并没有给出「这类前端任务必须离开 Claude Code / Codex」的口径，本文也不编造这样的对比结论。导入设置成功，也不等于审批策略已经变得更宽或更窄，要再看一遍允许和拒绝规则。

**先确认选择器里实际出现了什么。** @build 写的是整个 GPT 6 家族；定价表目前列出了多个 GPT-6 / GPT-6.1 / GPT-6.2 型号。但 [Available models](https://docs.grok.com/build/agents-window/help/models-and-usage/available-models) 说明页在本文核对时，仍把第三方模型概述写成 Anthropic 和 Google，Grok Build Router 的示例池里也还没有写进 GPT-6.2。文档之间存在时差。评估前以本机模型选择器和 Cloud Agents 里实际可选项为准，不要把定价表上的每一行都当成已经在所有面上线。自带 API key 的说明里，还把 OpenAI 写成 “Standard, non-reasoning chat models”；GPT-6.2 Astra 与 Sol 的模型页则写了 thinking 和可配置的 reasoning effort。是否能靠自带 key 用上这两个型号，发布前应再核一次，本文不把它写成已可用的替代路径。

计费上的建议同样只是控制评估范围，不是采购结论。Astra 标准档文档价是每百万 tokens 输入 8 美元、缓存读取 0.4 美元、输出 40 美元；Sol 是输入 2 美元、缓存读取 0.1 美元、输出 10 美元。五人团队如果只是做日常详情页改动，建议先控制在官方定位更偏日常、标价也更低的型号上做小范围对照，再决定要不要把更重的页面交给 Astra。不要把「能选」理解成「默认全面切过去」。

![概念图:按官方定位分流评估 Astra、Sol 与已有 Claude Code / Codex 工作流](/images/gpt6-model-routing-suggestion.jpg)

*概念配图：按官方定位，建议用 GPT-6.2 Sol 评估日常改动，用 GPT-6.2 Astra 评估更重的跨页面改造，并把已有的 Claude Code / Codex 工作流留下来。底部的对话、行程、酒店和景区卡片只是评估场景示意，不是产品截图，也不是测评结果。*

## 12 月 7 日前必须改的，仍是提及

模型回来，并不移动 11 月 30 日已经写下的截止日期。官方新闻稿的完整表述仍是：

> If you currently tag `@Cursor` in Slack, GitHub, Linear, Jira, or other apps, switch to `@Build` starting December 7. Command-line and API automations calling `agent` will keep working as written.

按截至 **2026-12-03** 的集成文档，口径与此前整理的截止日期清单一致。这里只把必须改的项再收一层，不当成一篇新的更名综述，也不把新 Agents Window 的性能声明绑进来——新闻稿里的 「3x more responsive」和推文里的 「3-10x faster」仍是两处不同的官方表述，和这次模型回归不是同一件事。

**必须在 12 月 7 日前改完的，是团队自己写下的机器人提及。**

- **Slack：** 应用显示名在 12 月 7 日改为 Build (fka Cursor)，handle 变为 `@Build`，无需重装或重新授权。见 [Slack 集成文档](https://docs.grok.com/build/agents-window/integrations/slack)。仍要清点频道说明、Workflow、快捷指令和手册里写死的 `@Cursor`。
- **GitHub：** Cloud Agents 文档写的是评论 `@cursor`（小写）在 12 月 7 日变为 `@build`，无需重装或重新授权。见 [Cloud Agents 文档](https://docs.grok.com/build/agents-window/cloud-agent)。要改的是 PR / Issue 评论模板，以及自动化留下的 `@cursor` 评论。
- **Linear：** handle 在 12 月 7 日变为 `@Build`，无需重装或重新授权。见 [Linear 集成文档](https://docs.grok.com/build/agents-window/integrations/linear)。文档写明：应用在 Linear 里目前仍显示为 Cursor，「that is the name you assign issues to」。
- **Jira：** 同样是 handle 在 12 月 7 日变为 `@Build`，无需重装或重新授权；指派时选择的显示名目前仍是 Cursor。见 [Jira 集成文档](https://docs.grok.com/build/agents-window/integrations/jira)。

Linear 和 Jira 都要把「评论里的 @ 提及」和「把工单指派给名为 Cursor 的应用」分开核对。官方只明确了评论 handle 的变更，**没有写明 12 月 7 日指派显示名是否同步改掉**。新闻稿里的 “or other apps” 没有展开名单。[Microsoft Teams 集成文档](https://docs.grok.com/build/agents-window/integrations/microsoft-teams) 当前已使用 `@Build`，未另写 12 月 7 日切换，应用在 Teams 里目前仍显示为 Cursor。Bitbucket 文档则已使用 `@build`。若团队用到这些面，按各平台当前文档核对即可。

写法上，新闻稿统一写成 `@Cursor` / `@Build`；GitHub 文档写成 `@cursor` / `@build`。GitHub 用户名通常不区分大小写，但脚本和模板仍应按各平台文档的写法核对一遍。

**官方没有给出 12 月 7 日的时区和具体时刻**，只写了 starting December 7 / on Dec 7。不能把某个时区的 23:59 写成官方截止时间。建议仍是：在 **北京时间 2026 年 12 月 6 日 24:00（Asia/Shanghai）前** 改完团队自己维护的提及，这样可以覆盖 UTC 12 月 7 日 00:00（北京时间 08:00）以及更早进入 12 月 7 日的时区。五人团队用半天做一次全文搜索就够：Slack、GitHub、Linear、Jira，再加上内部手册和 CI 里写死的字符串。

**可以先不动的，按官方原文收窄范围。** 「Command-line and API automations calling `agent` will keep working as written」只担保了调用 `agent` 的命令行和 API 自动化可按原文继续，不要自行扩大成所有旧 CLI、所有旧 SDK 名称都不变。调用 `agent` 的自动化可以先按原文保留，再单独核对里面是否还写死了 `@Cursor` 或 `@cursor` 字符串。

## 登录、支付和正式下单，仍须在正式 App 由人确认

换模型不会改这条边界。Astra 或 Sol 能写页面，也能在 Agents Window 里使用 Browser 去看视觉变化，并不等于可以把生产登录、支付凭证或正式下单提交交给 Agent。本机或云端 Agent 环境里的浏览器，也不会自动带上正式 App 的登录态、系统支付 SDK，或真实的库存与扣款。

建议把下面三类步骤明确排除在 Agent 自动完成的范围之外，回到真机或正式 App，由人确认：

- **登录与身份验证：** 生产账号、短信或 App 验证码、第三方登录、生物识别，以及只在真机 WebView 里才会出现的登录夹层。
- **支付：** 调起系统支付、填写或选择支付方式、确认扣款。
- **正式下单：** 会占库存、生成正式订单号或触发供应商确认的提交步骤，包括酒店和景区相关的下单确认。

H5 上可本地启动的详情交互、行程编辑和 AI 对话布局，仍然可以按任务交给模型去改、去回归；但页面改对了，不等于可以代替真机确认。Flutter 与 Native 上那些只在刘海、安全区、系统支付或登录 SDK 上才会出现的问题，更不要因为「又能选 OpenAI 模型了」就改口。模型能力、Agent 能力和默认权限不是同一层。

![概念图:12 月 7 日前改提及，登录支付下单仍须在正式 App 由人确认](/images/gpt6-mention-and-human-confirm.jpg)

*概念配图：左侧是 12 月 7 日前要改的协作提及，以及官方写明可按原文继续的 `agent` 调用；右侧是必须在正式 App 上由人确认的登录、支付和正式下单。图中订单与日期是示意，不是产品截图，也不是官方截止时刻。*

## 先把提及改完，模型分流按任务做小范围对照

两件事叠在同一周，并不需要做成同一次切换。12 月 7 日前真正有官方截止日期的，仍是协作应用里的 `@Cursor` 提及；调用 `agent` 的命令行和 API 自动化可按原文继续。GPT-6.2 Astra 与 GPT-6.2 Sol 回到 Grok Build 之后，适合按官方定位、用酒店详情、景区详情、行程编辑和 AI 对话这些真实页面做分流评估，并把已有的 Claude Code、Codex 工作流留在官方已经写出的衔接方式里。登录、支付和正式下单，继续留在正式 App 由人确认。

对海星出游的大前端来说，这几天先交一份提及清单，模型怎么用则按任务做小范围对照，而不是把「模型又回来了」写成一次工具栈翻新。

## 核验链接（发布前请再次确认）

以下链接核对日期：**2026-12-03**

1. [@build 原帖（2026-12-02 23:46:02 UTC，北京时间 12 月 3 日 07:46:02）](https://x.com/build/status/2128274521883054094)
2. [@OpenAI 原帖（2026-12-02 23:49:08 UTC，北京时间 12 月 3 日 07:49:08；完整文本见 note_tweet）](https://x.com/OpenAI/status/2128275305320399293)
3. [Cursor is now Grok Build（Grok Build 官方新闻稿，标注 30 Nov 2026）](https://grok.com/news/cursor-is-now-grok-build)
4. [GPT-6.2 Astra 模型页](https://docs.grok.com/build/agents-window/models/gpt-6-2-astra)
5. [GPT-6.2 Sol 模型页](https://docs.grok.com/build/agents-window/models/gpt-6-2-sol)
6. [Models & pricing](https://docs.grok.com/build/agents-window/models-and-pricing)
7. [Available models](https://docs.grok.com/build/agents-window/help/models-and-usage/available-models)
8. [Bring your own API key](https://docs.grok.com/build/agents-window/help/models-and-usage/api-keys)
9. [Introducing GPT-6.2 Astra and Sol（OpenAI）](https://openai.com/index/introducing-gpt-6-2-astra-sol/)
10. [Slack 集成文档（12 月 7 日 handle 改为 @Build，无需重装）](https://docs.grok.com/build/agents-window/integrations/slack)
11. [Cloud Agents 文档（GitHub 上 @cursor 在 12 月 7 日变为 @build）](https://docs.grok.com/build/agents-window/cloud-agent)
12. [Linear 集成文档](https://docs.grok.com/build/agents-window/integrations/linear)
13. [Jira 集成文档](https://docs.grok.com/build/agents-window/integrations/jira)
14. [Microsoft Teams 集成文档（当前已使用 @Build）](https://docs.grok.com/build/agents-window/integrations/microsoft-teams)

---

**孙升隆（SSLoong）**，devloong.com，技术负责人。本文依据截至 2026-12-03 的 @build、@OpenAI 原帖、Grok Build 模型与定价文档、OpenAI 介绍页和集成文档整理，是面向出行客户端大前端的工作流建议，不是海星出游已完成的切换记录，也不是对 GPT-6.2 Astra、GPT-6.2 Sol、Claude Code 或 Codex 的团队实测。如官方原文与本文有出入，以官方文本为准。
