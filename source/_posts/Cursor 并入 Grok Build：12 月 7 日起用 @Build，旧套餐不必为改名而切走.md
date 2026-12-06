---
title: Cursor 并入 Grok Build：12 月 7 日起用 @Build，旧套餐不必为改名而切走
date: 2026-12-04 10:00:00
categories:
  - AI编程
tags:
  - Grok Build
  - Cursor
  - Agents Window
  - 计费
  - 技术负责人
description: 2026年11月30日，Cursor 与原 Grok Build 编码产品统一到 Grok Build 品牌下。桌面 IDE 和已有 Agent 会话还在；真正的硬期限是 12 月 7 日起把 Slack、GitHub、Linear、Jira 里的 @Cursor 改成 @Build。命令行和 API 里调用 agent 的自动化不用改。切换到 The X Subscription 是可选且永久的，第三方模型计费方式会变，不要只因为改名就切套餐。
---

2026 年 11 月 30 日，官方宣布 [Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build)。这句话很容易被听成两件事里的一件：「Cursor 没了，得重新选型」，或者「既然品牌并进 Grok，套餐也必须立刻切到 The X Subscription」。**这两件事都不是这次发布的决策单元。**

官方写得很清楚：Cursor 成为 Grok Build 桌面应用，**核心体验没有变**——IDE、已有的 Agent 会话、第三方模型都还按原来的方式工作。真正带截止日期的，是协作机器人的提及名：从 **12 月 7 日**起，在 Slack、GitHub、Linear、Jira 或其他应用里把 `@Cursor` 改成 `@Build`。命令行和 API 里调用 `agent` 的自动化，官方明确说 **will keep working as written**。套餐这一侧，官方文档写的是：切换到 The X Subscription **是可选的，而且是永久的**；遗留套餐会继续按原样工作，直到你自己改或取消。

本文依据截至 **2026-12-04** 的 [官方公告](https://grok.com/news/cursor-is-now-grok-build)、[社区论坛同步说明](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)、[定价与套餐帮助中心](https://grok.com/help/account-and-billing/pricing)、[遗留套餐文档](https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans)、[The X Subscription 定价](https://docs.grok.com/x-subscription/pricing)、[统一 CLI 说明](https://docs.grok.com/build/whats-new) 与 [Grok Build changelog](https://grok.com/product/build/changelog) 解读，**不是**本团队实测。文末列出核验链接。

![封面：12 月 7 日起用 @Build，旧套餐不必为改名而切走](/images/cursor-grok-build-hero.jpg)

*概念配图：改名并没有把编辑器换成另一个产品；硬期限是协作提及从 @Cursor 改成 @Build，套餐切换仍是可选且永久的。*

<!--more-->

## 先拆清四层：品牌、集成句柄、权限、计费不能混为一谈

技术负责人听到「Cursor 现已并入 Grok Build」，最常见的错误是把下面四层当成一回事。

![分层：品牌、集成句柄、权限与计费不可混为一谈](/images/cursor-grok-build-layers.jpg)

*分层示意：桌面应用改名、Agents Window 重写、@Cursor 改 @Build、权限模式、套餐计费，每一层的决策完全不一样。*

### 第一层：产品品牌与界面（官方设计目标，不是我们的实测结论）

按 [官方公告](https://grok.com/news/cursor-is-now-grok-build) 的定位：

- Cursor 成为 **Grok Build 桌面应用**；原来的 Grok Build TUI 成为配套终端产品，并换上 Cursor 的 agent harness，同时支持第三方模型。
- **核心应用体验没有变**：IDE、你的 Agent 会话、第三方模型都还按原来的方式工作。
- 品牌被收进同一组 Grok 名称：Grok（通用聊天助手）、Grok Build（面向开发者与企业团队的编码应用）、Grok Bot（通用知识工作的 AI 同事）、Grok API、Grok Origin（agent-first 代码仓库）。
- 官方写明：今年 8 月，SpaceX 完成了对 Cursor 的收购，产品与机器学习团队已经并到一起。这是官方对组织关系的陈述，不是对编辑器能力的评测。

同一篇公告还回顾了最近几周已经陆续加上的能力：多人 Projects、可分享链接的 Apps、Agents SDK、本地与云端的 Computer use、合上笔记本后仍可继续的 SSH Agent。这些不是 11 月 30 日才出现的新事物，其中若干边界我在前几篇里已经单独写过，本文不再展开。这次真正要盯住的，是品牌统一、Agents Window 重写，以及 12 月 7 日的提及名切换。

### 第二层：集成句柄（12 月 7 日的硬期限）

官方原文是：If you currently tag `@Cursor` in Slack, GitHub, Linear, Jira, or other apps, switch to `@Build` starting December 7. Command-line and API automations calling `agent` will keep working as written.

也就是说：

- 要改的是 **Slack / GitHub / Linear / Jira 等处的机器人提及**，不是 GitHub 仓库的保护规则，也不是本地权限模式。
- **不必改**的是命令行和 API 里对 `agent` 的调用。官方把它和提及名分成了两句，不要自行脑补成「所有 Cursor 命令下个月都会失效」。

### 第三层：能力与权限（不要把新能力写成默认放开执行）

TUI 侧，[统一 CLI 文档](https://docs.grok.com/build/whats-new) 和 11 月 30 日的 [changelog（Grok Build 2.0.5）](https://grok.com/product/build/changelog) 列出了第三方模型、JavaScript workflows、agent-to-agent messaging、Remote Control、cloud send。这些是编排与接入能力。

[权限文档](https://docs.grok.com/build/features/permissions) 把权限和沙箱分开写：权限决定哪些工具调用可以跑，沙箱限制一次**已被批准**的调用在文件系统和网络上能做什么。Terminal UI 里 Auto 是默认权限模式，classifier 会自动批准被判定为安全的工具，危险操作仍可能弹出确认，`deny` 规则和 hooks 仍然生效。Always-approve 会自动批准工具调用，但 `deny` 规则和 PreToolUse hooks 仍然生效。不要把「默认 Auto」写成「已经没有审批」，也不要把 Ask 模式写成「Agent 不能自主执行」——差别在审批粒度，不在能力有无。

### 第四层：计费（改名不是换套餐的理由）

[帮助中心](https://grok.com/help/account-and-billing/pricing) 和 [遗留套餐文档](https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans) 写得很硬：Grok Build 现在作为 The X Subscription 的一部分出售，新客户走这套计划；如果在此之前就已经订阅，你在遗留套餐上，**它会继续按原样工作**。切换是可选的；一旦切换，就是永久的。你仍可以在遗留套餐之间调整，例如从 Pro 升到 Pro+，而不必并进 The X Subscription。

后面单独展开这一层。先记住一句就够：**品牌统一不等于计费统一，更不等于必须立刻切换。**

## 12 月 7 日前要改的，是模板里的 @Cursor

今天是 12 月 4 日，距离官方给出的日期只剩一个周末。技术负责人可以按这个范围去搜，而不是让所有人重装编辑器：

- Slack 工作流、频道主题、保存的消息模板、把任务派给机器人的 slash command 或mention。
- GitHub 的 issue / PR 模板、Actions 注释、CODEOWNERS 之外那些「喊 @Cursor 来修」的说明。
- Linear、Jira 的自动化规则、保存的过滤器和项目说明。
- 团队内部的 runbook、周会纪要、新人手册。

改完之后用一条测试提及确认 `@Build` 能打到原来的机器人。如果某条自动化其实走的是命令行或 API 的 `agent` 调用，按官方说明可以先不动。

这一层与权限无关。把 `@Cursor` 改成 `@Build`，不会让 Agent 突然获得合并权限，也不会收回它现有的工具授权。

## Agents Window 重写了，但「快 3 倍」仍是官方自称

公告的另一半是桌面界面。官方说他们彻底重写了 Agents Window——这是在 Grok Build 里和编码 Agent 协作的主界面——并给出三句话：加载更快、占用内存更少、响应速度约为原来的 3 倍；以前切换较长的 Agent 会话可能要几秒，现在「feels instant」。实现上，他们把重活挪到独立的 worker 线程，并写明新窗口 **不再建立在 IDE 的 VS Code 内部实现之上**，目标是并行管理数十乃至上百个 Agent。Grok Build 的 Web 端现在与这个新窗口共用同一套基础，官方的说法是：cloud agents 和 Projects 在浏览器里可以达到和桌面相当的效果。

这些都要按「官方自我描述」来读，而不是按我们测过的结论来写。官方没有在公告里给出可复现的测试环境、内存绝对值或加载耗时。新窗口目前是 **open beta**，并计划在接下来几周更广泛推开。全员默认打开之前，用自己仓库里的长会话、多 Agent 并行场景走一遍，比把「3 倍」写进月报更有用。

官方还提到，这次重写本身是在 Grok Build Projects 里、由一个小的工程 / 产品 / 设计团队做完的，周期「从原计划的几个月变成了几周」。这是厂商讲述自己的研发过程，同样不是独立评测。

## TUI 统一了 harness：先确认谁有权升级，再决定要不要切

终端这一侧，变化比改名更大，但也不是「明天所有 `agent` 命令失效」。

[The new Grok Build CLI](https://docs.grok.com/build/whats-new) 写明：新 CLI 保留原来的 Grok 终端界面，底层换成改进后的 Cursor agent harness。已经在用旧 CLI 的人，按自己现在的入口升级：

| 你现在用的 | 官方给出的升级命令 |
| --- | --- |
| 旧版 Grok CLI | `grok update --channel unified` |
| 旧版 Cursor CLI（`agent`） | `cursor-agent update --channel grok` |

全新安装在 macOS / Linux 上走 `curl -fsSL https://x.ai/cli/unified/install.sh | bash`。用 `grok --version` 检查，版本号以 `2.` 开头表示已经在统一 CLI 上。文档同时写了回退路径，例如从旧 Grok CLI 升上来的可用 `grok update --legacy-stable`，从旧 Cursor CLI 升上来的可用 `cursor-agent update --channel cursor`。

有一条必须单独标出来：**组织统一管理的团队，需要管理员先 unify plans，然后个人才能升级。** 不要让业务组自己先跑更新脚本，再在计费或登录上卡住。

统一之后多出来的能力，建议按「能力 / 权限 / 数据边界」分开看：

- **第三方模型和开放模型**：`/model` 里可以按套餐列出，并切到当前会话。这是模型选择，不是权限开关。第三方模型怎么计费，看你还在遗留套餐还是已经切到 The X Subscription，下一节再说。
- **JavaScript workflows**：以 JS 模块写在 `.grok/workflows/` 或 `~/.grok/workflows/`，在后台编排一组子 Agent，再汇总成一份结果。公告里的 “Code mode and workflows” 指的是 Grok Build TUI 这一侧的任务拆分与并行编排，**不是** Anthropic Claude Code 的 Code Mode。后者讲的是审批粒度从「逐个工具调用」变成「整段脚本」，我在本周另一篇里单独写过，不要混用这个名字。
- **Agent-to-agent messaging**：同一会话里的子 Agent 可以直接通信；你也可以点进某个正在运行的子 Agent 去steer。文档说明了可以关闭。
- **Remote Control**：`/remote` 打开后，从 Grok Build iOS 或其他设备跟随、steer 这台电脑上的会话。官方写明：命令、文件编辑和测试仍在这台电脑上执行；你要为每台配对的设备做批准。changelog 还写了：配对码、暂停开关，以及本地权限与沙箱仍然生效，工具调用仍需按本地规则审批。这是「换一台设备继续盯会话」，不是「手机端获得一套新的默认自主执行权限」。
- **Cloud send**：把当前会话交给云端 Agent，关掉终端后工作还可以继续。空提示符下输入 `&`，或在 shell 里运行 `grok cloud send`。官方限制是：需要带 `origin` 远程的 git 仓库；它会把本地变更推到一条新分支上，**包括未推送的 commit 和未提交的文件**。用之前先检查这些变更里有没有密钥、token 或本地配置。
- **`/import-claude`**：打开 Claude 设置导入对话框。官方公告写的是可以一次带过 permissions、环境变量、MCP servers 和 hooks；也可以用 `/resume-claude` 或 `/resume-codex` 接续原先的会话。导入的是配置，不是一套新的审批策略。导完后应复查 allow / deny 规则和 hooks，确认它们在 Grok Build 里的含义与原来一致，而不是默认「导入即等同于放行」。

changelog 在 12 月 3 日的 2.0.9 里还提到：Grok Build 2.0 安装器在 `cursor-agent` 这个名字尚未被占用时，会创建一个同名命令。这与「调用 `agent` 的自动化继续有效」是同一方向的兼容，但不要把它理解成所有历史包名、所有环境都会自动建好别名——以你机器上实际装到的命令为准。

## 旧套餐可以继续用；切到 The X Subscription 是一次性决定

计费是这次最容易被改名带跑的一层。只看官方文档，不要看二手解读里的「建议马上切换」。

![计费对照：遗留套餐的双月度额度，与 The X Subscription 的周额度](/images/cursor-grok-build-billing.jpg)

*计费对照：遗留套餐是两个按月重置的额度池，第三方模型走 Other Models；The X Subscription 是与 Grok 共享的第一方模型周额度，第三方模型在 Premium 及以上按 API 标价从预付费额度扣。切换可选且永久。价格为官方标价，不含税，不是我们的报价。*

### 新客户与遗留客户走的不是同一张菜单

[帮助中心](https://grok.com/help/account-and-billing/pricing) 的原话是：Grok Build is part of The X Subscription, one subscription for Grok, Grok Build, and X. New customers choose a plan on The X Subscription. If you subscribed to Grok Build before it launched, you're on a legacy Grok Build plan, and it keeps working as it is.

The X Subscription 个人档官方标价如下（[定价文档](https://docs.grok.com/x-subscription/pricing) 与帮助中心一致，**价格不含税**）：

| 计划 | 月付 | 年付 | 所含用量（相对 Plus） |
| --- | --- | --- | --- |
| Free | $0 | $0 | 有限 |
| Plus | $8/月 | $80/年 | Base |
| Premium | $30/月 | $300/年 | 4x |
| Super | $100/月 | $1,000/年 | 15x |
| Ultra | $200/月 | $2,000/年 | 50x |

团队档是按席位匹配上述档位：Premium $30 / Super $100 / Ultra $200 每席位每月；同一团队可以混用不同席位档。Plus 不开放给团队。Enterprise 需联系销售。

遗留套餐官方对照如下（「Comparable」在文档里写明是最接近的档位，**不是等同**）：

| 遗留套餐 | 价格 | The X Subscription 上最接近的档 |
| --- | --- | --- |
| Hobby | 免费 | Free |
| Start（仅印度） | ₹649/月，含税 | Plus（$8/月） |
| Pro | $20/月 | Premium（$30/月） |
| Pro+ | $60/月 | Super（$100/月） |
| Ultra | $200/月 | Ultra（$200/月） |
| Teams Standard | $40/用户/月 | Teams，Premium 席位（$30/用户/月） |
| Teams Premium | $120/用户/月 | Teams，Super 席位（$100/用户/月） |

文档还写了一句关键限制：Start 到 Plus 只是类比；付费 Grok Build 账号走统一流程时，提供的是 Premium 及以上，Pro、Pro+、Teams Standard、Teams Premium 默认对到上表那些档位。

### 真正要算的，是额度形态和第三方模型怎么付钱

[遗留套餐文档](https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans) 把两边的差异列成了一张表，技术负责人只要盯四行：

- **所含用量**：遗留套餐是两个按月重置的池——第一方模型（Grok 4.7 / 4.6 / 4.5 和 Composer 2.5）和 Other Models（第三方模型，按各模型 API 标价扣减）。The X Subscription 是一个按周重置的第一方模型池，且与 Grok 共享。
- **第三方模型**：遗留的 Pro、Pro+、Ultra 和 Teams 把第三方模型包含在 Other Models 池里；The X Subscription **不再包含**，Premium 及以上按 API 标价从预付费额度扣。Plus 和 Free 没有第三方模型。
- **超额**：遗留是按月后付的 on-demand，并可设花费上限（个人默认关，Teams 默认开）；The X Subscription 改成预付费 top-up，外加每月额外用量上限。
- **附加产品**：遗留套餐不含 Grok 应用和 X Premium 权益；The X Subscription 包含。

官方还说：The X Subscription 上每个付费档，对它所替换的遗留套餐，第一方模型的编码用量至少是原来的两倍，并加上 Grok 和 X 的权益，但拿掉了「包含第三方模型」这一项。具体池子有多大，以账号里的用量面板为准，本文不编造 token 数字。

对新购或对新席位，还要看清 Plus 的能力边界。[帮助中心](https://grok.com/help/account-and-billing/pricing) 和 [Models & pricing](https://docs.grok.com/build/agents-window/models-and-pricing) 都写了：Plus 只能用 Grok Build 自有模型，而且是固定设置（Fast 关闭、medium effort）；**没有** Auto、Cloud Agents、Automations、Bugbot、Origin、第三方模型，也不能用自己的 API key。Premium 才补齐这些，并把 Grok Bot 算进同一个每周共享额度。不要把「$8 的 Plus」理解成「便宜版的完整 Cursor」。

### 切换是永久的，账单入口也不止一个说法

官方把切换后果写得很完整，这里只摘对决策有用的几条：

- 切换时，符合条件的 Grok Build 和 Grok 订阅会被取消，并按剩余时间按比例退款；新计划立刻开始，且按全价扣款，退款走原来的支付方式、可能要几天才能到账。
- 尚未出账的 on-demand 用量会在切换时打成一张最终发票，**付清之前切换不会完成**。
- 通过 Apple App Store 支付的 Grok Build 订阅，切换**不会**自动取消，官方也无法代为退款，需要你在 iPhone 或 iPad 的设置里自行取消，并向 Apple 申请退款。
- 用量从「两个按月的池」变成「一个与 Grok 共享的第一方周池」；第三方模型改为预付费。

关于在哪里管理账单，官方页面目前有两处表述，不宜各取所需。帮助中心把入口分开写：The X Subscription 在 `grok.com/dashboard/billing`，遗留套餐在 `cursor.com/dashboard/billing`。遗留套餐文档在「切换后会发生什么」里写：Billing moves from cursor.com to grok.com/dashboard/billing；但同一页的对照表把两列都写成了 `grok.com/dashboard/billing`。**以帮助中心的分入口说明，以及「切换时计费入口从 cursor.com 迁到 grok.com」为准，并在自己的账号里点开实际控制台核对。**

一句话决策是：如果团队主要跑第三方模型，而且还在吃遗留套餐的 Other Models 池，不要只因为产品改名就点 Unify。先把近一个月的第三方用量和 on-demand 账单摊开，再和 The X Subscription 的预付费、周额度、以及 Plus / Premium 的能力差做对照。反过来，如果本来就要统一 Grok、Grok Build 和 X 的账单，并且第一方模型用量是大头，再按官方的 `cursor.com/unify` 或 `cursor.com/unify/team` 走，而不是让每个人自己在客户端里点升级。

## 可以马上执行的七件事

1. **在 12 月 7 日前**，把 Slack、GitHub、Linear、Jira 和内部文档里的 `@Cursor` 改成 `@Build`，并做一次提及测试。
2. 命令行和 API 里调用 `agent` 的自动化先保持原样。若要切到统一 CLI，按现在用的是 `grok` 还是 `cursor-agent` 走官方通道；组织统一管理的账号，先等管理员 unify plans。
3. 用 `grok --version` 确认是否已经在 2.x。需要回退时走官方文档里的对应命令，不要自行卸载重装了事。
4. Agents Window 目前是开放测试。用自己的长会话和多 Agent 场景验证官方的性能声称，再决定是否全员打开，不要把「快 3 倍」直接写进团队规范。
5. **不要只因改名就切换 The X Subscription。** 先算第三方模型用量、on-demand 花费，以及 Plus 并不包含 Auto / Cloud Agents / 第三方模型这一事实。切换是永久的。
6. 用了 `/import-claude` 之后，复查导入的 permissions、hooks 和 MCP；导入不等于放行。
7. 打开 Remote Control 时逐台批准配对设备；使用 cloud send 前检查将要被推到新分支上的未提交文件里有没有密钥。

## 核验链接（2026-12-04 查阅）

- [Cursor is now Grok Build（官方公告，2026-11-30）](https://grok.com/news/cursor-is-now-grok-build)
- [社区论坛同步公告](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)
- [Pricing and plans · Grok Help](https://grok.com/help/account-and-billing/pricing)
- [The X Subscription 定价](https://docs.grok.com/x-subscription/pricing)
- [Legacy Grok Build plans](https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans)
- [Models & pricing](https://docs.grok.com/build/agents-window/models-and-pricing)
- [The new Grok Build CLI](https://docs.grok.com/build/whats-new)
- [Terminal UI overview](https://docs.grok.com/build/overview)
- [Permissions（Terminal UI）](https://docs.grok.com/build/features/permissions)
- [Modes and commands](https://docs.grok.com/build/modes-and-commands)
- [Grok Build changelog](https://grok.com/product/build/changelog)
