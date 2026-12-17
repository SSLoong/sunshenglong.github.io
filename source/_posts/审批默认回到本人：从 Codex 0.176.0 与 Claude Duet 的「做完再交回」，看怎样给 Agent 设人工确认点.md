---
title: 审批默认回到本人：从 Codex 0.176.0 与 Claude Duet 的「做完再交回」，看怎样给 Agent 设人工确认点
date: 2026-12-11 10:00:00
categories:
  - AI编程
cover: /images/agent-approval-checkpoints-hero.jpg
tags:
  - Codex
  - Claude Duet
  - Claude Code
  - 审批
  - 人工确认点
  - 大前端
  - 酒店详情
  - 行程编辑
description: Codex CLI 0.176.0 于 2026-12-10 19:52:23 UTC（北京时间 12 月 11 日 03:52:23）发布，发布说明写明审批请求现在默认直接发给用户，自动评审仍可通过 approvals_reviewer 开启；配置参考写明这一设置默认为 user，且不改变沙箱本身，也不改变沙箱内本就允许的操作。Claude Duet 于 12 月 10 日结束研究预览，官方称它会自己完成更多步骤，再把工作交回给用户评审；付款、删除等高风险操作仍会先请求批准，但官方也写明它并非每次都会先询问，例如运行用户安排的定时任务时。Claude Code 2.1.345 于 2026-12-10 22:04:55 UTC（北京时间 12 月 11 日 06:04:55）发布，auto mode 不再采纳 skill、命令和 Agent 自带 hooks 给出的批准，settings 和插件里的 hooks 仍可批准。对大前端团队，本文写一份实践笔记：哪些动作可以让 Agent 直接做，哪些必须停下来等人确认，批准权应该放在人、团队配置还是 skill 里，并给出一份可复用的确认点清单和评审分工。本文是建议稿，不是团队实测。
---

北京时间 **2026 年 12 月 11 日 03:52:23**（Asia/Shanghai；GitHub Release 的 published_at 为 2026-12-10 19:52:23 UTC），OpenAI 发布了 [Codex CLI 0.176.0](https://github.com/openai/codex/releases/tag/rust-v0.176.0)。新功能第一条写的是：「Approval requests now go directly to you by default. Automatic review remains available through `approvals_reviewer`.」（审批请求现在默认直接发给你。自动评审仍可通过 `approvals_reviewer` 开启。）

同一天，Anthropic 在 [changelog](https://claude.com/changelog/claude-duet-out-of-research-preview) 标注 12 月 10 日的一条里写明，Claude Duet 结束研究预览。官方对它的描述是：「our proactive agent that checks connected tools like your email and calendar and picks up tasks without waiting to be asked」（我们的主动式 Agent，会查看已连接的邮件、日历等工具，不等你开口就接手任务）；[官方介绍文章](https://claude.com/resources/articles/claude-duet-waitlist-lifted)称它是「a proactive agent for work, available as a standalone app」（面向工作的主动式 Agent，以独立应用提供），可以下载 iOS、Android、Mac 应用，或在网页端打开 claude.ai/duet 使用。所以 Duet 不是编码工具，而是一个独立的工作 Agent；它和前端团队的关系，主要在于官方这次讲清楚了它什么时候先问、什么时候做完再交回。

北京时间 **2026 年 12 月 11 日 06:04:55**（published_at 为 2026-12-10 22:04:55 UTC），[Claude Code 2.1.345](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) 发布，其中一条是：「Changed auto mode to ignore approvals from hooks of skills, commands and agents; hooks in your settings and plugins can still approve」（auto mode 改为忽略来自 skill、命令和 Agent 的 hooks 的批准；settings 和插件里的 hooks 仍可批准）。

这三件事放在一起，指向同一个问题：**Agent 能自己做的步骤越来越多，那么「谁来批准」这件事，应该落在哪里？** 判断可以先写清楚：Codex 这次改的是审批请求**默认交给谁**，不是 Agent 能不能自主执行；Duet 讲的是**事前少问、事后交回评审**，高风险操作仍然先请求批准；Claude Code 讲的是**批准可以来自哪里**，skill 自带的 hooks 不再能在 auto mode 里替人批准。对大前端团队来说，工具默认值会变，团队自己定的确认点不应该跟着工具默认值漂移。

本文依据截至 **2026-12-11** 的上述三个来源、[Codex 配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)和 [Claude Code 权限模式文档](https://code.claude.com/docs/en/permission-modes)整理，并结合海星出游（北京智旅星途科技有限公司）大前端负责的核心场景——AI 对话、行程编辑、酒店与景区详情，以及 H5、Flutter 与 Native 混合的客户端——写一份人工确认点的实践笔记。**这是建议稿，不是已经落地的内部方案，也不是团队实测。作者没有实测 Codex 0.176.0 的审批行为、Claude Duet 和 Claude Code 2.1.345 的 auto mode，文中涉及团队做法的部分都是建议。**

![封面:Agent 在自己的工作区里完成多个步骤，到人工确认点停下，交回本人评审](/images/agent-approval-checkpoints-hero.jpg)

*概念配图：左侧大面板里一条发光流程依次经过多个步骤节点，表示 Agent 自行完成更多步骤；流程在右侧一道带暂停符号的闸门处停下，闸门即「人工确认点」，之后交给盾牌里的人形和勾选，表示交回本人评审。图为抽象示意，不是 Codex、Claude Duet、Claude Code 或任何真实产品的截图。*

<!--more-->

## 接着上一篇：并行会话合回人工评审之后，人在哪里确认

12 月 10 日的交审稿《Grok Build 习惯报告里的「多 Agent 编排」：怎样把 H5、Flutter 与走查拆成并行会话》（尚未发布）讨论的是：一个需求拆成 H5 交互、Flutter 对齐、视觉走查、回归清单四条并行会话后，什么时候该合并回人工评审。那一篇回答的是「什么时候合起来看」。这一篇往前挪一步，讨论**合起来看的过程中，哪些动作必须等人点头才能继续**：合并代码、发布、改线上配置、对外发送，以及登录、支付、正式下单。

## 四层边界里，本篇落在默认权限与审批

沿用前几篇的拆法，把这三件事放进四层来看。

**第一层是模型能力。** Duet 官方介绍写它默认运行 Claude Opus 5.5。这是 Duet 的模型选择，Codex 0.176.0 和 Claude Code 2.1.345 的发布说明都没有把审批变化和某个模型绑定。本文不讨论模型能力。

**第二层是 Agent 能力。** Duet 官方介绍写：「instead of sending you a list of steps, it will complete more of them itself and hand the work back to you for review」（它不再只发给你一份步骤清单，而是自己完成其中更多步骤，再把工作交回给你评审）。这是 Agent 把工作推进得更远的能力变化，也是标题里「做完再交回」的出处。注意官方用的是「complete more of them」（完成更多步骤），不是「全部做完」；标题引号里的说法是对这句话的概括，不是官方原话。

**第三层是默认权限与审批。** 这一层是本篇重点。Codex 改的是审批请求默认由谁评审；Duet 调整了事前询问的频率，并保留高风险操作的事先批准；Claude Code 调整了 auto mode 下哪些 hooks 的批准会被采纳。三者都是默认行为或审批来源的变化，都不是「Agent 不能自主执行」。

**第四层是计费。** Duet 官方介绍写：「In your plan, the work you do with Claude Duet uses the same limits as Claude and Claude Code.」（在你的套餐里，用 Claude Duet 做的工作与 Claude 和 Claude Code 共用同一套额度。）这只说明额度归属，没有给出具体数字。Codex 和 Claude Code 的这两份发布说明没有写计费。本文不讨论价格或额度数字。

## 三处原文，逐条看清楚

### Codex 0.176.0：默认交给本人评审，自动评审是一个配置选择

发布说明只写了两句话，但配合[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)，可以把边界看得更清楚：

- 配置参考对 `approvals_reviewer` 的说明是：「Who reviews eligible approval prompts under on-request or granular approval policies. Defaults to user; auto_review uses the reviewer subagent.」（在 on-request 或 granular 审批策略下，由谁评审符合条件的审批提示。默认为 user；auto_review 使用评审子 Agent。）也就是说，变化针对的是**需要审批的那些提示由谁来看**。
- 同一条还写：「This setting doesn't change sandboxing or review actions already allowed inside the sandbox.」（这个设置不改变沙箱本身，也不改变沙箱内本就允许的操作。）所以「审批默认回到本人」不等于「Agent 每一步都要等人」：在沙箱内本来就允许的操作，不会因为这个默认值而多出审批。
- 自动评审没有被移除。把它设为 `auto_review`，就是选择让评审子 Agent 来看这些审批提示。这是一个配置选择，团队如果要用，应当明确知道自己开了它。

changelog 里对应的提交标题是「Default to manual approval review」（默认改为人工审批评审），与发布说明一致。

### Claude Duet：事前少问，做完更多再交回，但有几处限定

官方介绍里和确认点相关的说法有这几处：

- **事前询问减少。** 「It now asks about a third less often before starting email, calendar, and document-related work, and when it does need a decision, it includes a recommendation so you can decide quickly.」（在开始邮件、日历和文档相关的工作之前，它现在询问的频率减少了约三分之一；需要你做决定时，它会附上建议，方便你快速决定。）
- **高风险操作仍先批准。** 「It's still designed to ask for your approval before higher-risk actions like payments and deletions.」（它仍然设计为在付款、删除等高风险操作前请求你的批准。）
- **可以随时接管浏览器。** 「Now you can watch its browser, take over at any time, and hand it back to Claude after a step like signing or paying for something.」（现在你可以看着它的浏览器，随时接管，并在签名或付款之类的步骤之后交还给 Claude。）
- **并非每次都先问。** changelog 写：「It's built to check with you before taking important actions, like sending an email or making a purchase, but it won't always ask first, for example when it runs a task you've scheduled.」（它被设计为在发送邮件、购买等重要操作前与你确认，但它并非总是先询问，例如在运行你安排的定时任务时。）
- **长期规则。** 官方介绍写，你可以给它一条长期规则，例如允许它在某个 Slack 频道发布更新而不先询问。

所以，Duet 的做法可以概括为：常规工作事前少打断，自己多做几步，再交回评审；付款、删除这类高风险操作仍然先请求批准。但「高风险仍先批准」有官方自己写出的例外和可配置的长期规则，不能理解成「所有对外动作都一定先问」。另外，官方介绍写明 Duet 面向 150 多个国家的 Pro、Max、Ultra 和 Team 订阅用户，EEA、英国、瑞士暂不支持；Team 计划在 2026 年 12 月 17 日开启，所有者可以提前打开或保持关闭。

还有一处和编码团队有关：官方介绍写，Duet 可以给 Claude Code 会话和项目发消息，每次不弹权限卡片，由 Auto mode 逐条检查，并且「Claude is designed to still ask you about significant requests」（Claude 被设计为在遇到重要请求时仍然询问你）。这是 Duet 与 Claude Code 之间的衔接，本文不展开。

### Claude Code 2.1.345：auto mode 不再采纳 skill、命令和 Agent 自带 hooks 的批准

发布说明原文已在开头引用。这里要分清两件事：

- 被忽略的是 **skill、命令和 Agent 的 hooks** 给出的批准。
- **settings 和插件里的 hooks 仍可批准。**

换句话说，这次变化不是「hooks 不能再批准」，而是按 hooks 来自哪里区分：跟着 skill、命令或 Agent 走的 hooks，不再能在 auto mode 里替人放行；放在 settings 和插件里的 hooks 仍然可以。对团队来说，这给了一个参考：批准规则放在哪里，会影响它是否被当作可信的批准来源。

同一版本还有一条：「Changed auto mode to check sandboxed Bash commands like any other」（auto mode 改为像检查其他命令一样检查沙箱内的 Bash 命令）。另外，[权限模式文档](https://code.claude.com/docs/en/permission-modes)在 auto mode 一节写到，推送到你正在工作的仓库的任意分支、创建与你的请求相符的 PR，默认不弹提示，除非落入阻止列表。文档没有标明这条对应哪个版本，本文只把它当作一个提醒：**工具在某种模式下不弹提示，不等于团队流程上这一步不需要人确认。**

## 哪些动作可以让 Agent 直接做，哪些必须停下来等人确认

结合海星出游大前端的日常，建议把动作分成两类。这里的「直接做」指在本地工作区、开发或测试环境里进行、出了问题可以撤回的动作；「停下来」指一旦执行就会影响共享分支、线上环境或外部人员的动作。

**可以让 Agent 直接做：**

- **本地改代码。** 在本地分支或 worktree 里修改 H5 酒店详情、Flutter 行程编辑、景区详情相关代码。
- **跑测试和检查。** 单元测试、lint、类型检查、本地构建，以及本地起服务后的页面自查。
- **生成走查截图和材料。** 对本地或预发页面截图、整理走查问题清单、按验收标准逐项回报。截图里如果可能有订单号、入住人信息，发送或附到 PR 前先看一眼。
- **整理说明。** 写改动说明、回归清单草稿、PR 描述草稿。

**必须停下来等人确认：**

- **合并。** 合并到共享分支，尤其是几条并行会话的改动合进同一个 PR 时。
- **发布。** 发布 H5、提交 App 审核或发版、触发正式环境的部署流水线。
- **改线上配置。** 线上开关、灰度比例、接口地址、埋点配置、CI/CD 配置和密钥相关配置。
- **对外发送。** 以团队或个人名义发消息、邮件、评论，在 PR 或工单里对外回复，向群里推送通知。
- **登录、支付、正式下单。** 这三类仍然须回到正式 App 由人确认，见后文。

边界不是按工具划分的，而是按**动作的后果能不能撤回、会不会影响别人**划分的。同一个工具，在本地跑测试可以直接做，推送到共享分支就要停。

![两类动作：Agent 可以直接做的本地改代码、跑测试、生成走查截图，和必须停下来等人确认的合并、发布、改线上配置、对外发送](/images/agent-approval-checkpoints-scope.jpg)

*概念配图：左侧青色区域是「Agent 可以直接做」：本地改代码、跑测试、生成走查截图；中间虚线是人工确认点；右侧琥珀色区域是「停下来，等人确认」：合并、发布、改线上配置、对外发送，每项带锁形图标；底部注明登录、支付、正式下单回到正式 App 由人确认。分类为团队建议，不是产品截图。*

## 批准权应该放在人、团队配置，还是 skill 里

**放在人。** 合并、发布、改线上配置、对外发送这类动作，批准权应当留在人手里：由改动负责人之外的同事，或负责人本人在看过结果后确认。工具默认把审批交给本人，正好和这一点一致；如果团队选择开启自动评审，也应当写清楚哪些动作即使自动评审通过，仍然要人看。

**放在团队配置。** settings、插件或仓库里的统一配置，适合放**检查和拦截**：例如在提交前跑测试、阻止把密钥写进代码、提醒改动触及了线上配置文件。它们的作用是让不该发生的事更难发生，而不是替人批准那些必须由人确认的动作。Claude Code 2.1.345 里 settings 和插件的 hooks 仍可批准，说明这类位置在工具层面仍被当作可以批准的来源；但团队在流程上是否让它们批准合并、发布这类动作，是团队自己的决定。建议团队配置只做拦截和提醒，不替人放行确认点。

**放在 skill 里。** skill 适合写**做法**：怎样跑走查、怎样按验收标准回报、哪些动作要停下来问人。它不适合写**批准**：skill 是会被调用、会被修改、也可能来自外部的内容，如果 skill 自带的规则能替人批准，批准权就跟着 skill 走了。Claude Code 2.1.345 在 auto mode 下不再采纳 skill、命令和 Agent 自带 hooks 的批准，和这个思路一致：把做法写进 skill，把批准留给人和受控的配置。

![批准权的位置：本人或团队持有批准权，团队配置只做检查与拦截，skill 不放批准权，确认点之后是须人确认的登录、支付、下单](/images/agent-approval-checkpoints-owners.jpg)

*概念配图：左侧三个面板分别是 skill（不放批准权）、团队配置（只放检查与拦截）、本人或团队（批准权）；三条线汇到中间的确认点，右侧盾牌里的人形与钥匙、银行卡、购物袋表示登录、支付、下单须人确认。分工为建议，不是产品截图。*

## 一份团队可复用的确认点清单

建议每个需求在开工前，由负责人在下面这张清单上勾选本次会经过哪些确认点，并写明确认人。

| 确认点 | Agent 可以先做的部分 | 停下来等人确认的部分 | 建议确认人 |
| --- | --- | --- | --- |
| 本地改代码 | 在本地分支修改、自查 | 无 | 不需要单独确认 |
| 测试与检查 | 跑测试、lint、构建 | 测试失败后要跳过或删除测试 | 改动负责人 |
| 走查截图 | 截图、整理问题清单 | 截图附到 PR 或发给他人之前，检查敏感信息 | 改动负责人 |
| 提交 PR | 准备 PR 描述草稿 | 推送到共享分支、创建或更新 PR | 改动负责人 |
| 合并 | 汇总各会话回报、列出冲突 | 合并到共享分支 | 另一位同事评审后确认 |
| 发布 | 整理发布说明、回归结果 | 发布 H5、提交审核、触发正式部署 | 负责人或值班同事 |
| 改线上配置 | 列出要改的配置和影响范围 | 修改线上开关、灰度、接口地址、CI/CD 配置 | 负责人，必要时加一位同事 |
| 对外发送 | 起草消息、评论、通知 | 以团队或个人名义发出 | 发送人本人 |
| 登录、支付、正式下单 | 检查相关页面的展示 | 在正式 App 上完成这些步骤 | 验收人本人 |

清单的用法：Agent 做到「停下来」那一列时，应当停下并说明它准备做什么、影响哪里、依据是什么，而不是自己判断可以继续。

## 团队的评审分工

大前端团队，建议按角色而不是按工具分工：

- **改动负责人：** 每个需求一位，负责确认本地改动、测试结果和走查截图，提交 PR 前检查敏感信息。
- **评审同事：** 由不是改动负责人的同事担任，负责合并前的评审，重点看几条并行会话的改动有没有互相覆盖、确认点有没有被跳过。
- **发布确认人：** 负责发布和改线上配置的确认，可以是负责人或当天值班的同事，事先写在清单上。
- **验收人：** 负责在正式 App 上确认登录、支付、正式下单，以及 Native 端的关键路径。

一个人可以兼任多个角色，但合并这一步，建议不要由改动负责人自己确认。工具层面的自动评审或 auto mode，可以作为辅助检查，不替代这里的人工确认。

## 登录、支付和正式下单，仍须回到正式 App 由人确认

这一点延续前几篇的结论。Agent 能自己完成更多步骤，不改变验收边界。

- **登录：** 短信、微信、SSO 或正式账号登录，以及登录态过期、切换账号后的边界情况，须在真机或正式 App 上由人确认。
- **支付：** 微信支付、支付宝、Apple Pay 以及 Native 支付 SDK 的支付结果，须走正式 App 的支付链路，由人确认。
- **正式下单：** 会占库存、生成订单、触发供应商确认的步骤，须在正式 App 或指定的人工验收环境里由人确认。

Duet 官方提到，用户可以接管它的浏览器，在签名或付款之类的步骤之后再交还。这是 Duet 在它自己的云端浏览器里处理网页操作的方式，不能类推为出行客户端里的登录、支付和正式下单可以由 Agent 代为完成。

## 核验链接（发布前请再次确认）

以下链接核对日期：**2026-12-11**

1. [Codex CLI 0.176.0 GitHub Release（published_at 2026-12-10 19:52:23 UTC，北京时间 2026-12-11 03:52:23）：审批请求默认直接发给用户，自动评审仍可通过 approvals_reviewer 开启](https://github.com/openai/codex/releases/tag/rust-v0.176.0)
2. [Codex 配置参考：approvals_reviewer 默认为 user，auto_review 使用评审子 Agent，不改变沙箱及沙箱内本就允许的操作](https://learn.chatgpt.com/docs/config-file/config-reference)
3. [Claude changelog：Claude Duet is out of research preview（2026-12-10；重要操作前确认，但并非总是先询问）](https://claude.com/changelog/claude-duet-out-of-research-preview)
4. [Claude 官方介绍：Work has a new rhythm with Claude Duet（独立应用、完成更多步骤再交回评审、事前询问减少约三分之一、随时接管浏览器、付款和删除仍先请求批准、额度与 Claude 和 Claude Code 共用）](https://claude.com/resources/articles/claude-duet-waitlist-lifted)
5. [Claude Code v2.1.345 GitHub Release（published_at 2026-12-10 22:04:55 UTC，北京时间 2026-12-11 06:04:55）：auto mode 忽略 skill、命令和 Agent 的 hooks 的批准，settings 和插件里的 hooks 仍可批准](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
6. [Claude Code 文档：Choose a permission mode（auto mode 下推送分支和创建 PR 的提示规则）](https://code.claude.com/docs/en/permission-modes)
7. [前一篇：Kimi Code 能在页面上圈出要改的地方：怎样把「看着 Agent 操作网页」变成酒店与景区详情的可视化走查（2026-12-09）](https://devloong.com/2026/12/09/Kimi%20Code%20能在页面上圈出要改的地方：怎样把「看着%20Agent%20操作网页」变成酒店与景区详情的可视化走查/)

---

**孙升隆（SSLoong）**，devloong.com，技术负责人。本文依据截至 2026-12-11 的 Codex 0.176.0、Claude Code 2.1.345 发布说明，Claude Duet 的 changelog 与官方介绍，以及 Codex 配置参考和 Claude Code 权限模式文档整理。标题引号里的「做完再交回」是对官方「自己完成更多步骤，再交回给用户评审」的概括，不是官方原话。这是面向出行客户端大前端的人工确认点建议稿，不是海星出游已落地的内部方案，作者也未实测上述版本和产品。如官方原文与本文有出入，以官方文本为准。
