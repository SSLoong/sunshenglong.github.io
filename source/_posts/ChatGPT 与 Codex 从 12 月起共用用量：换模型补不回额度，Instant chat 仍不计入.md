---
title: ChatGPT 与 Codex 从 12 月起共用用量：换模型补不回额度，Instant chat 仍不计入
date: 2026-12-07 10:00:00
categories:
  - AI编程
tags:
  - ChatGPT
  - Codex
  - 计费
  - GPT-6.2
  - 用量限制
description: OpenAI 帮助中心写明，从 12 月起 Plus、Pro 和 Business 套餐的用量将在 ChatGPT 与 Codex 之间共用，并以 token 计量；Instant chat 不计入。这是计费池合并，不是模型变弱，也不是权限收紧。换模型补不回共用池里的额度，剩余用量以 Settings → Usage 为准。官方尚未公布精确生效日或各档 token 数量。
---

OpenAI 帮助中心文章 [Understanding ChatGPT and Codex usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits)（页面显示 Updated: 4 days ago，约 2026-12-03）写明：Starting in December, Plus, Pro, and Business plans’ usage allowance will be shared across ChatGPT and Codex as we bring the agentic capabilities of Work into the main ChatGPT experience.

这句话很容易被听成三件事里的一件：「模型变弱了，同样的活更快撞上限」「Codex 被单独砍了配额」，或者「得立刻换套餐或改权限」。官方文本并没有这样写。判断可以先写清楚：**12 月起的变化是 Plus、Pro、Business 套餐里 ChatGPT 与 Codex 的用量池合并；计量单位是 token，不是固定条数；Instant chat 不从这份用量里扣除。换模型补不回已经共用的额度。** 这和模型能力、Agent 能不能执行、默认审批策略，是不同的一层。

本文依据截至 **2026-12-07** 的上述帮助中心文章、[Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)、[Managing usage with GPT-6 Astra in Work and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex)、[ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)，以及 OpenAI 的 Tibo Sottiaux（[@thsottiaux](https://x.com/thsottiaux/status/2125784147889393806)）于 **2026-11-26 02:50:10 UTC**（**北京时间 2026 年 11 月 26 日 10:50:10，Asia/Shanghai**）发布的计费修正说明整理。结合海星出游（北京智旅星途科技有限公司）大约 5 人的大前端团队日常会同时用到 ChatGPT 与 Codex 的场景，给出读官方规则时的分层。**这不是团队实测，也不包含未公布的各档 token 数量或精确生效时刻。**

![封面：ChatGPT 与 Codex 流入共用用量池，Instant chat 不计入](/images/chatgpt-codex-shared-usage-hero.jpg)

*概念配图：左侧 ChatGPT 与 Codex 进入同一个用量池；右侧 Instant chat 不计入该池。图中界面和文案为示意，不是产品截图，也不表示官方已经公布各档 token 数量。*

<!--more-->

## 先分清四层：模型能力、Agent 能力、默认权限、计费不能混

把「ChatGPT 和 Codex 要共用额度了」听成「模型不行了」或「Agent 不能自己跑了」，是把四层边界搅在一起。官方文本把它们分开了。

![分层：12 月变化发生在计费与用量，而不是模型或权限](/images/chatgpt-codex-shared-usage-layers.jpg)

*分层示意：12 月这次宣布的是计费与用量池的合并，不是模型能力、Agent 工具箱或默认审批策略的变更。*

**第一层是模型能力。** 用量变了，不等于模型变弱。帮助中心把用量写成：How much of your allowance you use will depend on the model you choose and the task you ask it to do. More advanced models and complex tasks generally use more of your allowance。这是「同一份额度，不同模型、不同任务消耗不同」，不是「某个模型不能再写代码」。11 月 26 日那次 GPT-6.2 计费修正，官方也明确写了：You should still see these go further in usage compared to 6 Astra and 6.1 Sol。下文会单独写这次修正，不要把它和 12 月的池合并当成同一件事。

**第二层是 Agent 能力。** Codex 仍然是 OpenAI 的编码 Agent，可在桌面应用、CLI、IDE 扩展、Web 和符合条件的 Codex Cloud 上使用。帮助中心 [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) 写的是：Codex is included across ChatGPT plans, including Free and Go；Codex Cloud is available to eligible Plus, all Pro tiers, Business, Enterprise, Healthcare, and Education accounts, subject to rollout and workspace settings. It is not included with Free or Go。额度怎么算，没有改写「能不能跑云端任务」这条产品边界。不要把「额度共用」写成「一方不能自主执行」。

**第三层是默认权限与审批。** 同一篇文章写：When you’re signed in with a ChatGPT account, auto-review safety checks are free and don’t count toward your plan’s usage limits. They do not remove your workspace’s restrictions or replace every approval prompt。也就是说，自动审查的安全检查不计费，也不等于取消工作区限制，更不能代替所有审批提示。计费池合并不会自动放宽或收紧审批。

**第四层才是这次的计费与用量。** 从 12 月起，Plus、Pro、Business 套餐的用量 allowance 在 ChatGPT 与 Codex 之间共用；以 token 计量；可在 Settings → Usage 查看合并后的剩余用量和重置时间。用尽之后，官方写的选项是：wait for it to reset, upgrade your plan, or buy credits to continue using eligible features。这是账单和配额规则，不是能力评测。

另外要先划开产品账本：这是 **ChatGPT 与 Codex** 的用量规则，和 Grok Build（原 Cursor）的套餐不是同一笔账单。前面写过 Grok Build 的提及切换和遗留套餐，不要把两边的额度加在一起理解。

## 12 月到底合并了什么，什么本来就已经共用

读官方文档时，要分清两句已经存在的表述和一句新表述。

[Managing usage with GPT-6 Astra in Work and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex) 写的是：Work and Codex share the usage allowance included with your plan。也就是说，**Work 与 Codex 共用套餐内用量**，并不是 12 月才出现的规则。该文还写：Work and Codex usage is included with Plus and Pro plans and Business Standard and Premium seats。

12 月这篇文章要宣布的，是另一句话：Plus、Pro、Business 套餐的用量将 **shared across ChatGPT and Codex**，背景是把 Work 的 agentic capabilities 带进主 ChatGPT 体验。官方没有把「主 ChatGPT 里的全部对话」写成一视同仁地扣额度，而是单独写了：**Instant chat will not draw from your usage。**

因此，对大约 5 人的前端团队，更稳妥的读法是：

- Work 与 Codex 本来就共用一份套餐内用量。
- 从 12 月起，ChatGPT 与 Codex 也进入同一套用量口径；其中 Instant chat 明确不计入。
- 官方帮助中心没有写出 12 月里的哪一天生效，也没有公布各档套餐的 token 数量。任何「你还能跑多少次 Codex 任务」的具体数字，在官方补表之前都只是猜测。
- 官方预期 most users won't need to wait for their usage to reset more often than they do now；这是官方预期，不是我们的实测。同时写明：A small group of users may see the usage changes before December so we can learn from early feedback before expanding more broadly。

Enterprise、Education、Free、Go 有没有被写进「ChatGPT 与 Codex 共用用量」这句，12 月这篇帮助中心没有按同样口径展开。本文不把 Plus、Pro、Business 的规则外推到这些档位。Codex Cloud 是否可用，仍以各计划的资格和 workspace 设置为准。

API 用量是另一本账。[Managing usage with GPT-6 Astra in Work and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex) 写：API usage is billed separately at API rates。用自己的 API key 登录 Codex，走的是 API 定价，不是这份套餐用量池。

## 用量怎么耗：token、窗口，以及「换模型补不回」

官方把用量定义成 token，而不是「每天多少条消息」。同一篇 Astra 用量说明还写：Your allowance does not correspond to a fixed number of messages or tasks. The amount of work you can complete depends on the model, task, and settings.

在 Work 与 Codex 里，部分套餐会同时存在五小时窗口和周窗口。官方写：Where both apply, you need allowance remaining in both to continue。五小时窗口从你在上一窗口结束后发出的第一条 Work 或 Codex 消息开始计算；你可能在五小时尚未走完时就用尽该窗口，即使周额度还在。Pro 100、Pro 200 和 Pro 500 目前在 Work 和 Codex 没有五小时用量限制，但仍有 included usage allowance，仍以 Settings → Usage 为准。

官方给 Plus 和 Standard Business 列过一组「五小时窗口内本地消息」的估计区间，例如 GPT-6 Astra 为 5–45，GPT-6.1 Sol 为 15–160，GPT-6 Sol 为 15–150，GPT-6 Luna 为 350–3,000。官方同时写明：These ranges are estimates, not guaranteed message counts。而且这张表针对的是所列型号的本地消息估计，云端任务可能比本地消息消耗更多额度；它也不是 GPT-6.2 的保证次数，更不是 12 月 ChatGPT 与 Codex 共用池的 token 表。本文不把这些区间当成团队排期依据。

还有一条容易被忽略的官方句子：**Switching models does not restore allowance in a shared usage pool。** 额度已经在共用池里扣掉了，换一个更便宜的模型，补不回已经用掉的那部分。大任务开始前，先看 Settings → Usage 里还剩多少、哪个窗口先到重置点，比事中改模型更有用。

![Settings → Usage 示意：五小时窗口和周窗口都要有剩余，换模型补不回额度](/images/chatgpt-codex-shared-usage-windows.jpg)

*概念配图：官方要求在 Settings → Usage 查看合并后的剩余用量和重置时间；若五小时窗口与周窗口同时适用，两边都要有剩余。图中 5/10、3/7 等数字只是示意，不是官方公布的配额。换模型不能恢复共用池里已消耗的额度；已保存的重置（banked reset）需在设置里确认覆盖范围和到期时间后再用。*

用尽之后，先看你撞上的是哪一个窗口、何时重置。按账户情况，官方提到的选项包括等待重置、使用已保存的重置，或继续使用符合条件的 credits。帮助中心对 banked reset 的定义是：saved to your account until you use it or it expires；使用前要在 Settings → Usage 确认它重置哪些用量、何时到期。购买的 instant reset、自动/全局重置，规则不同，不要混用。

推理等级、速度档位也会影响消耗。官方把 reasoning level 写成与模型选择分开的设置：更高努力可能用掉更多用量，且并不总是带来更好结果；Lower effort does not mean lower capability across models，并举例 Astra at Low effort can outperform Sol at High effort——这是官方指导语，不是海星出游的评测。Fast mode 通常会消耗更多 included allowance；但通过 **2026 年 12 月 31 日**，ChatGPT Business Standard 和 Premium 席位在受支持模型的 Fast mode 上，按 Standard speed 的费率使用 included allowance 或 workspace credits，优惠结束后恢复通常费率。Ultrafast 只对部分套餐开放，倍率和促销截止日按型号、套餐不同，以 [ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) 为准，本文不把某一档的倍率写成通用规则。

在普通 Chat 里，GPT-6 Pro 由 Astra 驱动，面向符合条件的 Pro、Business 和 Enterprise 套餐，其消息限制与 Work、Codex 的共用用量是分开的。Plus 在 Work 和 Codex 中包含 Astra，但不包含 Chat 里的 GPT-6 Pro。不要把 Chat 里的条数限制，直接当成 Codex 任务次数。

## 不要把 11 月的计费修正，当成 12 月池合并的一部分

在 12 月这篇共用用量说明之前，OpenAI 还纠正过一次 GPT-6.2 的计量错误。这是另一件事：计费计算被修正，不是模型能力下降，也不是 12 月才宣布的池合并。

[@thsottiaux 原帖](https://x.com/thsottiaux/status/2125784147889393806) 发表于 **2026-11-26 02:50:10 UTC**（**北京时间 10:50:10，Asia/Shanghai**），全文要点是：

- GPT-6.2 发布时出现了 billing mistake，incorrectly discounted GPT-6.2 Astra and Sol usage for most users。
- We’ve fixed this now, so the same work will use more of your plan’s usage allowance。
- Comparing to last week, you will reach your limits 40% faster on GPT-6.2 Astra and 25% faster on Sol。这里的 Sol，按上下文是 GPT-6.2 Sol，不要套到 GPT-6 Sol 或其他型号。
- You should still see these go further in usage compared to 6 Astra and 6.1 Sol。
- Other models weren’t affected, and we won’t charge you for the difference on past usage。
- As a small token to apologize for the mistake, we’ll be adding one banked reset for everyone on Go, Plus, Pro, and Business。

原帖没有写这一个 banked reset 的到期日，也没有写它覆盖哪些窗口。帮助中心只一般性地说明：用之前要在 Settings → Usage 查看它重置什么、何时到期。本文不转述第三方报道里的到期时间。另外，帮助中心记载的 2026 年 9 月 Astra 上市相关重置，是另一次活动，不要和这次致歉重置混在一起。

对团队排期，这条修正的含义很具体：如果有人拿 11 月中下旬 GPT-6.2 刚上线那几天的「还能跑多久」来估计 12 月的配额，那个基数本身就被官方判定为偏低计价。正确对比口径是修正之后的用量，并且官方仍认为 GPT-6.2 比 GPT-6 Astra、GPT-6.1 Sol 更耐用。40% 和 25% 是「相对上一周、同样工作更快碰到上限」的官方比较，不是「模型质量下降了四成」。

## 5 人前端团队可以先做的几件事

不需要因为这次宣布就改技术栈，也不需要把登录、支付和正式下单搬进对话或 Agent 里。额度规则变的是「同一份套餐能支撑多少 ChatGPT 与 Codex 工作」，不是产品确认边界。

1. **先看 Settings → Usage，再开大任务。** 官方建议在大型任务开始前查看剩余用量、窗口和重置时间。对会同时开 Codex Cloud、本地 Codex 和 ChatGPT Work 的人，尤其要记住：云端任务可能比本地消息消耗更多额度；五小时窗口和周窗口若同时适用，一边见底就会停。
2. **日常问句尽量留在 Instant chat。** 官方明确 Instant chat 不计入这份用量。短问题、查文档、对一下报错信息，不必默认开进 Work 或 Codex 长任务。这不是「Instant chat 更强」，只是它不走同一口井。
3. **不要用换模型当续杯。** 共用池里已经扣掉的额度，换模型补不回来。模型选择仍应按任务需要，并单独评估，而不是当成恢复配额的开关。
4. **把计费修正和池合并分成两笔账来看。** 11 月 26 日是 GPT-6.2 Astra / GPT-6.2 Sol 的计量修正；12 月是 ChatGPT 与 Codex 的用量池合并。不要用修正前的手感去规划修正后、再合并后的一周工作量。如果账户上有已保存的重置，先读它覆盖的范围和到期时间，再决定要不要用。
5. **审批、安全和账单继续分开处理。** auto-review 的安全检查在使用 ChatGPT 账户登录时免费且不计用量，但官方写明它不会取消工作区限制，也不能代替所有审批。仓库权限、密钥和正式发布流程，不因为额度合并而自动变化。
6. **登录、支付、正式下单仍须回到正式页面或正式 App，由人确认。** 这和此前写过的履约层、云端浏览器验收是同一条产品边界。用量再紧张，也不能把确认步骤省进对话气泡里。

本文没有团队侧的用量实测，也不宜根据估计区间给每人「每天几次 Codex」的配额表。等官方若补上各档 token 数量或更精确的生效日，再更新判断。在此之前，以 Settings → Usage 的实时数字和上述官方条文为准。

## 核验链接

- [Understanding ChatGPT and Codex usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits)（核对时显示 Updated: 4 days ago）
- [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)（核对时显示 Updated: 20 hours ago）
- [Managing usage with GPT-6 Astra in Work and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex)（核对时显示 Updated: yesterday）
- [ChatGPT Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)（核对时显示 Updated: 3 days ago）
- [Tibo Sottiaux 关于 GPT-6.2 计费修正的原帖](https://x.com/thsottiaux/status/2125784147889393806)（2026-11-26 02:50:10 UTC）
