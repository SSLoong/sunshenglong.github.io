---
title: Shared Kiro Crew：全队共用同一系统账户，这版还没有按人授权
date: 2026-12-02 10:00:00
categories:
  - AI编程
tags:
  - Kiro
  - Shared Crew
  - AWS
  - 团队协作
  - 技术负责人
description: 2026年11月30日 Kiro 发布 Shared Kiro Crew。它不是把个人 Agent 拼成多人协作，而是让全队在同一台机器、同一个系统账户里共用记忆、技能、排班和凭据；这版还没有按人授权，费用记在 Crew 自己的席位上。本文按官方文档把能力、权限、外部身份和计费拆开说明。
---

2026 年 11 月 30 日，AWS re:Invent 期间，Kiro 发布了 **Shared Kiro Crew**（[Kiro Crew 0.14.0](https://kiro.dev/changelog/crew/0-14/)）。官方博客的说法是：your team can now share one crew with the same memory, skills, and schedules。团队很容易把这句话听成两件事里的一件——「把我的个人 Agent 共享给同事」，或「像多人各开各的会话那样，费用记在自己名下」。**这两件事都不是这次发布的决策单元。**

真正要问的是：**共享 Crew 跑在哪台机器、哪一个系统账户上；这版加入的人有没有按人授权；工具登录和仓库凭据是不是全队共用；以及费用是记在某个人头上，还是记在 Crew 自己的席位和创建它的 AWS 账户上。** 把这些混在一起，就会把「全队共用一个持久工作区」听成「权限已经按人拆开了」，或者把「费用记在 Crew 名下」听成「每个人各付各的」。

本文依据截至 **2026-12-02** 的 [Kiro 官方博客](https://kiro.dev/blog/crew-for-teams/)、[Shared Kiro Crew 文档](https://kiro.dev/docs/crew/shared-crews/)、[changelog](https://kiro.dev/changelog/crew/0-14/) 与 [AWS 新闻博客](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/) 解读，**不是**本团队实测。我会在文末列出官方链接供核验。

![封面：全队共用同一系统账户，这版还没有按人授权](/images/shared-kiro-crew-hero.jpg)

*概念配图：Shared Kiro Crew 的会话跑在同一台机器、同一个系统账户下，全队共用文件、工具和凭据；不要把它理解成「把个人 Agent 分享出去」或「已经按人授权」。*

<!--more-->

## 先拆清四层：能力、权限、外部身份、计费不能混为一谈

技术负责人听到「团队共享一个 Crew」，最常见的错误是把下面四层当成一回事。

![分层：能力、权限、外部身份、计费不可混为一谈](/images/shared-kiro-crew-layers.jpg)

*分层示意：Shared Kiro Crew 要把产品能力、权限模型、外部系统身份和计费席位分开看；同一句「共享」在不同层的含义完全不一样。*

### 第一层：产品能力（官方设计目标，不是我们的实测结论）

从 [官方博客](https://kiro.dev/blog/crew-for-teams/) 和 [文档](https://kiro.dev/docs/crew/shared-crews/) 的定位看，Shared Kiro Crew 是在已有的个人 Kiro Crew 之上，加了一层「全队共用一个持久工作区」的能力：

- 全队使用同一份 **memory、skills、schedules、webhooks**，以及已连接工具和它们的权限。
- 一个人留下的纠正，可以变成全队都会用到的 skill。官方举例是：Omar 纠正了退款客户端的重试预算和幂等键写法，一周后 Ines 在做账本客户端时，Crew 在没有被提醒的情况下套用了同一条 skill。这是官方自我描述的场景，不是独立评测，也不是我们实测。
- 可以把一份持续职责交给 Crew，而不只是单次任务。官方举过的例子包括：按团队已沉淀的 skill 做代码审查、按日程更新依赖并带回待审 PR、接手告警并为值班准备上下文。
- **个人工作保持分离。** 官方明确写：developers keep their own agents for individual tasks, and their private conversations don't flow into the shared crew。记忆和 skill 可以导出，你可以把一条 skill 从个人 Crew 搬进共享 Crew，或在两个共享 Crew 之间搬。

文档把 Shared Kiro Crew 相对个人 Crew 多出来的部分，概括成四件事：Crew 自己的身份（Crew API key，工作以 Crew 身份运行和计费）、AWS 控制台里的连接与健康状态、由 Kiro 管理的远程访问（队友用桌面应用打开，不必自己配 SSH）、以及 Crew 内部的用户归属（谁发起了会话、发了消息、批准了决定）。

控制台这一侧还要单独记一笔：它只显示 **presence**（是否连接、上次心跳、当前有多少人在线），**never shows your sessions or their content**。不要把「控制台能看见 Crew」写成「管理员可以在控制台里翻每一段对话」。

### 第二层：权限与审批模式（这版还没有按人授权）

这是本文最想钉死的一层，也是最容易被产品宣传带偏的一层。

[文档](https://kiro.dev/docs/crew/shared-crews/) 写得很直接：

> In this release there are no per-person permissions: only the machine's owner keeps a few controls, such as the terminal, stored secrets, and who can reach the Crew.

更具体的事实是：

- 你需要一台跑 Crew 的机器（文档举例包括 Amazon EC2、服务器或云桌面），并且 **use a machine, or at least an OS account, that only the Crew uses**，因为会话就跑在这个账户下。
- **Everyone you add has the same access to the machine.** 会话作为同一个系统账户运行，所以无论谁发起会话，面对的都是同一套 files、repositories、tools、credentials 和 settings。
- 每个被加入的人都可以使用这个 Crew，并且 **see all of its sessions**。
- 有人从 Crew 里面登录的工具，会被所有人的会话使用。文档的建议是：用共享账号或服务账号，而不是个人账号。
- 机器所有者仍保留少数控制权，例如 terminal、stored secrets，以及谁能进入这个 Crew。[官方博客](https://kiro.dev/blog/crew-for-teams/) 同时写：**nobody gets terminal or root access to the machine the crew runs on。**
- 去掉一个人之后，对方不能再打开这个 Crew；如果当时还连着，访问会在 **五分钟内**结束。

官方博客还写：anyone can direct its work, approve its actions, and start or stop a session, whoever started the task。这句话不要读成「Agent 已经获得了自动批准权」，它说的是 **被加入的人彼此之间可以接管、纠正和批准 Crew 的动作**，并不等于产品已经按人拆出了不同权限档。归属信息（谁批准了、谁改了方向）解决的是审计，不是授权隔离。

**不要把「这版没有按人授权」写成「Agent 不能自主执行」，也不要写成「Agent 可以绕过仓库规则随便合并」。** 前者是权限配置现状，后者要看下一层的外部身份和仓库规则。

把官方表述再压缩成三种常见误读，后续选型时可以对着排查：

1. **把「共享 memory / skills」听成「我的个人 Agent 被分享出去了」。** 官方写的是另开一个团队工作区，个人 Crew 里的私有对话不会流入共享 Crew。
2. **把「anyone can approve its actions」听成「Crew 会自动合并」。** 这句话说的是被加入的人可以接管、纠正和批准 Crew 的动作；合并能不能发生，仍取决于 Crew 的外部账号权限和仓库自己的审批规则。
3. **把「billed as the Crew」听成「队友免费使用」或「仍从发起人的个人额度里扣」。** 官方写的是 Crew 有自己的席位，使用记在这个 Crew 和创建它的 AWS 账户上；Create crew 页会在确认前告诉你，这个席位是从 credit pool 分配，还是给 Crew 增加一个 Kiro Pro 订阅。

### 第三层：外部系统身份 ≠ Crew 内部权限

Crew 在 GitHub、Jira 这类系统里用什么身份行事，和「加入 Crew 的人彼此权限是否相同」，不是一回事。

官方博客的建议是：给 Crew 在这些系统里准备 **自己的账号**，权限只覆盖它的职责。它开 PR 或更新 issue 时，是以自己的身份行动，而不是以「当时发起任务的那个人」的身份行动。因此官方才有一句必须原样理解的话：

> Giving a teammate access to the crew doesn't escalate what the crew can do in those systems, and it doesn't override your repository's approval rules.

也就是说：你把同事加进共享 Crew，不会因此扩大 Crew 在 GitHub 上的权限，也不会覆盖仓库自己的审批规则。反过来，Crew 内部「全员权限相同」也不等于 GitHub 上已经放松了 required review 或 branch protection。

官方在「团队可以先交给 Crew 的职责」里，举过一个 **代码审查 Crew** 的例子：it can comment and request changes. It can't approve or merge。这是官方给出的一种职责划分示例，**不是**一条「所有 Shared Crew 都无法批准或合并」的产品硬限制。同一篇博客的总结是：the crew follows the team's development and testing standards and brings tested changes to reviewers. **People decide what gets approved and merged.** 落地时仍要把 GitHub 的审批规则单独配清楚，不要用这个示例去代替仓库策略。

如果两组人需要不同的知识或访问范围，官方建议是 **跑两个共享 Crew**，各自限定用户、数据和工具。每个共享 Crew 有自己的记忆，一个项目里沉淀的教训不会出现在另一个项目里。

另外有一条容易被忽略的前置条件：Shared Kiro Crew **requires IAM Identity Center**。MCP tools 必须在 AWS Console > Kiro > Controls 里保持 On——文档写，Kiro Crew 自己的 scheduled jobs、sub-agents 和 memory 是作为 MCP server 接到会话上的，MCP 关掉后会话仍会跑，但这些工具会 **missing, with no error**。这不是「Agent 能力不足」，是控制开关被关掉后的静默缺失。

### 第四层：计费记在 Crew 名下，不要拿个人套餐表去脑补

计费必须跟官方最新页走，而且要和「个人订阅」分开写。

[文档](https://kiro.dev/docs/crew/shared-crews/) 的口径是：

- **Each Crew holds its own seat, and everything your teammates do in the Crew is billed to the Crew.**
- 队友在共享 Crew 里的使用，**billed to the AWS account that set the Crew up**。
- 具体怎么买这个席位，取决于账户购买 Kiro 的方式：creating a Crew either **assigns a seat from your credit pool** or **adds a Kiro Pro subscription for the Crew, billed to the AWS account**。**The Create crew page tells you which one applies before you confirm.**

所以，不要写成「Shared Crew 固定每月 XX 美元」，也不要写成「费用记在发起会话的那个人头上」。官方把确认前的那一页当作对账依据。

如果账户走的是团队 / Enterprise 的 credit pooling，可以把 [定价页](https://kiro.dev/pricing/) 和 [席位管理文档](https://kiro.dev/docs/enterprise/credit-pooling/manage-seats/) 里的公开数字当作这一侧的上下文，而不是另编一套 Crew 单价：

- Credit pooling 是新 Kiro Enterprise 客户的默认且唯一计价模型；已有 Enterprise 客户可以在准备好时选择加入。
- 公开标价是 **$20 per seat / month**，每个席位每月向池中计入 **500 included credits**；未用完的 included credits **不跨月结转**。
- 管理员可以按 **$0.04 per credit** 为池购买 add-on credits；定价页写明 add-on credits 可结转，自购买日起 12 个月内可用。
- 价格不含税；日本账单地址还要另计日本消费税。GovCloud 定价页写大约比商业区高 20%，且没有 Free tier。

如果 Create crew 页走的是「为这个 Crew 增加一个 Kiro Pro 订阅」，则应对齐个人套餐里的 Pro 公开标价：**$20 / 月**。个人套餐的积分档位以 [Billing 文档](https://kiro.dev/docs/billing/)（页面更新于 2026-11-01）为准：Free 50、Pro 1,000、Pro+ 2,000、Pro Max 5,000、Power 10,000。**不要把个人套餐的积分表直接说成共享 Crew 的额度**，也不要发明每百万 token 单价或「每个会话固定扣多少分」。

[官方博客](https://kiro.dev/blog/crew-for-teams/) 还写了一句对排班任务很关键的话：each crew gets its own policies, usage limits, and an inference budget that's separate from individual users' budgets。A crew that runs nightly jobs for the team doesn't draw down one developer's quota。把夜间依赖更新或值班巡检放到共享 Crew 上，本意就是不要去消耗某个开发者的个人额度；但共享 Crew 官方博客同时写：**A shared crew will soon support the same governance controls available in Kiro。** 「will soon」说明这不是「今天已经完全等同于 Kiro 现有治理控件」。制定策略时，不要把尚未落地的治理能力写成已经可执行的控制项。

## 共享的是一个环境，不是把个人会话拼在一起

如果用一句话区分两种「团队协作」，我会这样写：

- 一种模型是：**每个人仍有自己的会话和自己的账单**，共享的是任务板和团队上下文。我们此前写 [Cursor Projects 的多人协作](https://devloong.com/2026/11/13/Cursor%20Projects%20%E7%8E%B0%E5%B7%B2%E6%94%AF%E6%8C%81%E5%A4%9A%E4%BA%BA%E5%8D%8F%E4%BD%9C%EF%BC%9A%E6%8A%80%E6%9C%AF%E8%B4%9F%E8%B4%A3%E4%BA%BA%E8%AF%A5%E6%80%8E%E4%B9%88%E5%AE%9A%E5%85%B1%E4%BA%AB%E8%BE%B9%E7%95%8C/) 时，钉死的就是这一层——对方的会话以其本人身份运行并计费，个人 store 不会暴露给队友。
- Shared Kiro Crew 是另一种模型：**一个 Agent 环境给全队用**，知识在大家的工作中累积，而不是在某一个人的会话里累积。会话跑在同一个系统账户下，费用记在 Crew 自己的席位上。

![对比：个人 Crew 与共享 Crew](/images/shared-kiro-crew-vs-personal.jpg)

*对比示意：左侧是个人 Crew，私有对话和记忆不流入共享侧；右侧是共享 Crew，全队面对同一台机器上的同一套环境，费用记在 Crew 席位，这版加入者权限相同。*

这也是为什么官方反复强调「个人工作保持分离」。共享 Crew 不是个人 Crew 的「分享按钮」，而是另开一条属于团队的工作区。值班交接、跨人复用审查规则、把「每次都要再讲一遍的重试约束」写成全队 skill，是它想解决的问题；把个人试验、个人令牌、只该自己看到的对话放进去，不是。

技能和记忆的生效节奏也不一样，值得单独写成一条决策：

- **Memory** 在 Crew 学到之后就会生效。官方写它存放在 Crew 磁盘上的 SQLite 数据库里，并带 embeddings，相关上下文会在每次会话开始时加载。你可以检查、备份和导出。
- **Skills** 是文件。团队里任何人都可以打开、阅读、修改，或在不再适用时退役。官方给了二选一：let the crew create and update skills on its own, or require approval first。
- 如果一条 skill 需要修改，任何人既可以改文件，也可以在会话里纠正 Crew。

对技术负责人来说，这意味着：**打开「允许 Crew 自行创建和更新 skill」之前，要先接受「全队立刻共享这条新规则」的后果；而记忆甚至更快，学到就会用。** 这不是「Skill 文件不能改」，恰好相反——官方把可编辑、可退役写成了团队保有最终决定权的方式。你要做的是决定哪一类内容可以自动写入，哪一类必须先审。

## 给 5 人前端团队的落地清单

下面这些不是产品说明书复述，而是我会在自己团队里先问的问题。依据仍是官方文档，不是实测结论。

1. **先确认你要的是「团队工作区」，不是「分享我的个人 Agent」。** 个人对话不会自动流入共享 Crew；该留在个人 Crew 的，就不要为了省事全部搬进去。
2. **先具备 IAM Identity Center，再谈共享。** 这是文档写明的前置条件，不是可选项。
3. **给 Crew 单独的机器或至少单独的系统账户。** 文档的 EC2 起步建议是 4 vCPU、16 GB 内存（针对 personal Crew），更多人同时开会话时再加大；磁盘大约预留 2 GB，其中 memory-search 模型约 610 MB。这些是官方起步建议，不是我们的容量评测。
4. **只连接全队都该拥有的仓库、工具和凭据。** 文档写得很重：they can see, use, change, or share anything you give the Crew access to。AWS 账户要对 Crew 做了什么、加入的人做了什么和贡献了什么、访问是否仍有效、以及由此产生的全部费用负责。
5. **GitHub / Jira 用 Crew 自己的服务账号，权限按职责收窄。** 不要在 Crew 里登录个人账号。仓库的 required review、branch protection、auto-merge 仍然单独生效，不会因为开了共享 Crew 就被覆盖。
6. **前端和后端、或两条产品线需要不同访问范围时，拆成两个共享 Crew。** 不要指望这版能在同一个 Crew 里按人授权。
7. **Skill 的自动更新默认要不要打开，先做一次选择。** 需要审批就打开审批；记忆会立即生效，所以还要有人定期检查、备份和导出。
8. **在 Create crew 页看清席位是走 credit pool，还是给 Crew 加一个 Kiro Pro 订阅，确认后再创建。** 排班和 webhook 任务会记在 Crew 的预算上，不要假设它们会消耗某个人的个人套餐额度，也不要假设个人额度能反过来挡住 Crew。
9. **确认 AWS Console > Kiro > Controls 里 MCP tools 为 On。** 否则排班、子 Agent 和记忆会静默缺失。
10. **把「谁批准了」当成审计信息，而不是授权模型。** 这版加入者权限相同，归属记录不能代替按人授权；移除成员后，还要考虑最多约五分钟的窗口。
11. **不要把同一次 re:Invent 上重推的 Amplify，和共享 Crew 捆成同一个决策。** Amplify 回答的是「Agent 如何把应用发到预览/生产并回滚」，共享 Crew 回答的是「团队如何共用一个 Agent 环境」。可以同时评估，但不能互相替代。

Kiro Crew 官方写明是开源的，包括团队功能；也可以在 Crew 下运行 Kiro、Claude Code、Codex 或其他受支持的 coding agent，共享的 memory、skills 和 schedules 保持不变。这些是官方能力陈述，是否在你的仓库和合规要求下采用，仍然要单独判断。

## 核验链接（截至 2026-12-02）

- [Shared Kiro Crew: one AI agent workspace for your whole team](https://kiro.dev/blog/crew-for-teams/)（2026-11-30，Kiro 官方博客）
- [Shared Kiro Crew 文档](https://kiro.dev/docs/crew/shared-crews/)
- [Kiro Crew 0.14.0 changelog](https://kiro.dev/changelog/crew/0-14/)（2026-11-30）
- [Crew 文档总览](https://kiro.dev/docs/crew/)
- [AWS builds new paths from idea to app for developers](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/)（2026-11-30，提到当天 keynote 发布 shared Kiro Crew for Teams）
- [Kiro launches a shared, self-learning AI workspace](https://www.aboutamazon.com/news/aws/kiro-crew-shared-ai-agent-enterprise)（2026-11-30）
- [Kiro 定价页](https://kiro.dev/pricing/)
- [Kiro Billing 文档](https://kiro.dev/docs/billing/)（页面更新于 2026-11-01）
- [Manage seats（credit pooling）](https://kiro.dev/docs/enterprise/credit-pooling/manage-seats/)（页面更新于 2026-11-20）
