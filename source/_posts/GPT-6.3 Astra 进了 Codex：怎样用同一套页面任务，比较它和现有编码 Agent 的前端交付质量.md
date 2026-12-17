---
title: GPT-6.3 Astra 进了 Codex：怎样用同一套页面任务，比较它和现有编码 Agent 的前端交付质量
date: 2026-12-14 10:00:00
categories:
  - AI编程
cover: /images/gpt63-astra-codex-compare-hero.jpg
tags:
  - GPT-6.3 Astra
  - Codex
  - 编码 Agent
  - 前端交付
  - 酒店详情
  - 景区详情
  - 行程编辑
  - Persistent
  - 大前端
description: OpenAI 于官方介绍页发布 GPT-6.3 Astra，称内部设计师与早期测评者认为其前端设计更有风格创意、更贴合响应式；在 855 组网站提示上，评审更偏好 Astra 相对 GPT-6.2 Astra 的站点近五分之四。Codex CLI 0.177.3 于 2026-12-11 23:26:08 UTC（北京时间 12 月 12 日 07:26:08）发布，写明 GPT-6.3 Astra 成为 bundled catalog 的默认模型，并提到 Persistent reasoning。Artificial Analysis 在 X 上称 Astra 在 Intelligence Index 上以 64 分位列第二、落后 Claude Fable 5.2 一分且单位任务成本约为后者的四分之一，并写明 Codex 搭配 GPT-6.3 Astra 在 Coding Agent Index 上取得 55 分。本文结合海星出游H5、Flutter 与 Native 混合交付，给出一份「同一套页面任务、两边对比」的建议方法与记录表模板，不是团队实测。
---

北京时间 **2026 年 12 月 12 日 07:26:08**（Asia/Shanghai；GitHub Release 的 published_at 为 2026-12-11 23:26:08 UTC），OpenAI 发布了 [Codex CLI 0.177.3](https://github.com/openai/codex/releases/tag/rust-v0.177.3)。新功能第一条写的是：「GPT-6.3 Astra is now the default model in the bundled catalog and is available on Amazon Bedrock and Google Vertex AI.」（GPT-6.3 Astra 现在是 bundled catalog 里的默认模型，并已在 Amazon Bedrock 与 Google Vertex AI 上可用。）同一次发布的缺陷修复里还写到，在 Bedrock 与 Vertex AI 上隐藏不受支持的 Persistent reasoning 选项——这说明 Codex 侧已经把 Persistent 当作一项可配置能力，而不是口头概念。

同一窗口期，OpenAI 在 [Introducing GPT‑6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) 介绍页写明：Astra 正在 ChatGPT 与 Codex 向 Plus、Pro、Business、Edu、Enterprise 用户推出，API 模型名为 `gpt-6.3-astra`。介绍页正文没有单独标出日历日，只写「rolling out starting today」。Artificial Analysis 的官网文章标注 **2026 年 12 月 11 日**，模型页的 releaseDate 也是 **2026-12-11**。结合 Codex 0.177.3 的发布时间，公开落地可以落在 **2026 年 12 月 11 日至 12 日**（北京时间）。

官方对前端的说法是一句很具体的内部评审结论：「Internal designers and early testers found GPT-6.3 Astra’s frontend designs to be more stylistically creative and responsive. Across 855 website prompts, reviewers preferred the sites built by GPT‑6.3 Astra over those built by GPT‑6.2 Astra in nearly four out of five comparisons.」（内部设计师和早期测评者认为 GPT-6.3 Astra 的前端设计更有风格创意、也更贴合响应式。在 855 组网站提示上，评审在近五分之四的对比里更偏好 Astra 相对 GPT-6.2 Astra 做出的站点。）这是**相对上一代 Astra** 的偏好，不是「已经赢过团队现有编码 Agent」的结论。

社区侧，[Artificial Analysis 的 X 长帖](https://x.com/ArtificialAnlys/status/2131467789378683090)写明两件和选型相关的事：一是在 Artificial Analysis Intelligence Index 上，GPT-6.3 Astra 以 **64** 分位列第二，落后 Claude Fable 5.2 的 **65** 一分，单位任务成本约 **$6.13** 对 **$26.54**（帖子概括为约 4 倍更低）；二是「Codex with GPT-6.3 Astra gains 2 points to 55 in the Artificial Analysis Coding Agent Index.」（Codex 搭配 GPT-6.3 Astra 在 Coding Agent Index 上取得 55 分，比此前提高 2 分。）[Artificial Analysis 官网文章](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)（标注 2026 年 12 月 11 日）补充了名次：Codex 搭配 GPT-6.3 Astra（max）在 Coding Agent Index 上从第 7 升到第 5；前两名仍是 Antigravity CLI 搭配 Gemini 4 Neon（59）和 Claude Code 搭配 Claude Fable 5.2（58）。同一篇文章也写明 Intelligence Index 上 Astra 为 64、Fable 5.2 为 65。OpenAI 介绍页的对照表把 Fable 5.2 的这一项写成 **64.8**，AA 把它取整为 65，所以「落后一分」是 AA 取整后的说法。

对大前端团队，真正有用的问题不是「Astra 是不是第一」，而是：**默认模型换了之后，酒店详情、景区详情、行程编辑这类页面，交付质量有没有可比的证据？** 本文依据截至 **2026-12-14** 的上述来源、[前端设计对比站](https://frontend-design-comparison.vercel.app/)（Front-End Benchmark，标注 Benchmark by [Diethos](https://diethos.com/)），并结合海星出游（北京智旅星途科技有限公司）大前端负责的 H5、Flutter 与 Native 混合客户端，写一份「换模型前先小范围对比」的实践笔记。**这是建议稿，不是已经做过的团队实测，也不是内部选型结论。作者没有用同一套页面任务实测 Codex（GPT-6.3 Astra）与团队当前编码 Agent 的还原度、返工、耗时或额度；文中的记录表格子刻意留空，供团队自己填。**

![封面：同一份说明与验收标准拆成两边 Agent 再汇入空白对比记录表](/images/gpt63-astra-codex-compare-hero.jpg)

*概念配图：左侧是同一份说明与验收标准，以及酒店详情、景区详情、行程编辑三张页面卡；中间分出「Codex + GPT-6.3 Astra」与「团队当前编码 Agent」两条交付线；右侧汇入一张空白的对比记录表（还原度、多端适配、返工、耗时、额度均未填数）。图为抽象示意，不是 Codex 或任何真实产品的截图，也不是实测结果。*

<!--more-->

## 接着上一篇：确认点定好之后，换默认模型先比什么

12 月 11 日的交审稿《审批默认回到本人：从 Codex 0.176.0 与 Claude Duet 的「做完再交回」，看怎样给 Agent 设人工确认点》（尚未发布）讨论的是：哪些动作可以让 Agent 在本地直接做，哪些必须停下来等人确认。那一篇回答的是「谁来批准」。这一篇往选型侧挪一步：Codex 把默认模型换成 GPT-6.3 Astra 之后，**在确认点规则不变的前提下，怎样用同一套页面任务比较前端交付质量**，避免凭一条榜单或一篇发布说明就全量切换。

## 四层边界里，本篇主要落在模型能力与 Agent 能力，但对比时四层都要记

沿用前几篇的拆法，把「Astra 进了 Codex」放进四层来看。换模型最容易犯的错，是把某一层的变化当成四层一起赢了。

![换模型前先分四层看：模型能力、Agent 能力、默认权限与审批、计费](/images/gpt63-astra-codex-compare-layers.jpg)

*概念配图：自上而下四层——模型能力、Agent 能力、默认权限与审批、计费；左侧竖条写「分开核对，不要混谈」；第三层旁标出合并、发布、配置、发送须人确认。图为方法示意，不是产品截图。*

**第一层是模型能力。** 官方写的是前端设计「more stylistically creative and responsive」，以及相对 GPT-6.2 Astra 在 855 组网站提示上的评审偏好；Coding 基准表里也给出了 Terminal-Bench 4.1、FrontierCode-AA 2.0 等分数与单位任务成本。这些说的是**模型在特定评测或内部对比里的表现**，不能直接等同于「酒店详情页在我们仓库约定下一次做对」。

**第二层是 Agent 能力。** Codex 0.177.3 把 Astra 设为默认模型，改变的是**编码 Agent 默认调用谁**；Persistent mode 官方写明出现在 Codex 与 Responses API 里，给单次请求比通常（即便 max effort）更长的工作时间，「It can work independently for hours, sometimes for more than a day」（可以独立工作数小时，有时超过一天）。Coding Agent Index 测的是模型装进 Agent harness 之后的表现，所以「Codex + Astra = 55」属于这一层，不宜和裸模型榜单混成一句「Astra 编码第一/不是第一」。

**第三层是默认权限与审批。** 0.177.3 的发布说明没有改写 0.176.0 那次「审批请求默认发给用户」的规则。上一篇交审稿已经写过：默认审批回到本人，不等于 Agent 不能在沙箱里做事，只是批准请求默认交给谁。本文继续沿用同一条团队边界——**合并、发布、改线上配置、对外发送，以及登录、支付、正式下单，必须停下来等人确认**。Persistent 模式拉长的是单次请求里模型可迭代的时间，官方介绍没有把它写成可以跳过这些确认点。

**第四层是计费。** 官方写明 API 价格相对 GPT-6.2 Astra 不变：每百万 tokens 输入 **$8**、缓存输入 **$0.40**、输出 **$40**；ChatGPT Plus、Pro、Business 用户相对 GPT-6.2 Astra 的 Astra 用量提升到 **3 倍**。AA 帖还提到低于 272K input tokens 时仍是 $8/$40，超过后整单按 $16/$60 计价。对比两边 Agent 时，额度与费用要按各工具**当前官方账单口径**记，不要沿用过时的 fast/slow request 说法去描述 Cursor 或其他工具。

## 官方与社区各自证明了什么，也各自没证明什么

先把能核到的事实和推不出去的结论分开。

**官方已经写明的：**

- Astra 在 ChatGPT 与 Codex 推出，API 名为 `gpt-6.3-astra`。
- 内部评审认为前端更有风格创意、更贴合响应式；相对 GPT-6.2 Astra，855 组网站提示里近五分之四更偏好 Astra。
- Codex 0.177.3 默认模型改为 GPT-6.3 Astra。
- Persistent mode 进入 Codex 与 Responses API；可在 Codex settings 中开启；官方举例包括动画渲染打磨、游戏多次通关找难度尖峰，以及最长约 24 小时的内部难题评测。
- API 单价相对 6.2 不变；ChatGPT 侧用量额度提高。

**Artificial Analysis 原帖已经写明的：**

- Intelligence Index：Astra 64，Fable 5.2 为 65，单位任务成本约 $6.13 对 $26.54。
- Coding Agent Index：Codex + GPT-6.3 Astra 为 55（比此前 +2）。
- 性价比叙事的主证据是「接近榜首、单位任务成本明显更低」，不是「Coding Agent 已经超过 Claude Code + Fable」。

**Artificial Analysis 官网文章已经写明的：**

- Codex + Astra 在 Coding Agent Index 上从第 7 升到第 5。
- 前两名仍是 Antigravity CLI 搭配 Gemini 4 Neon（59）和 Claude Code 搭配 Claude Fable 5.2（58）。
- Persistent reasoning 用截止时间代替推理档位，单题最长可到 24 小时；这一模式下 Intelligence Index 为 63，介于 xhigh 与 max 之间，成本约为 max 的 3 倍。AA 把截止时间设成各评测自己的时限，常常不到 24 小时，所以这组结果没有测到该模式最长的运行。

**Diethos 的 Front-End Benchmark 站证明了什么：**

- 它用**同一套商业 brief**，让多个模型各自做站点，并可切换 design skill 开/关；站点自己写明「These are exploratory comparisons, with no scores or rankings.」（探索性对比，没有分数或排名。）
- 2026 年 12 月 12 日更新：GPT 6.3 Astra 以 medium reasoning、skills 开与关各跑完全部十个 brief，每次一个新的 Codex session；19/20 次提交通过 smoke checks，skills-on 的 Linkline 在 390px 宽溢出 26px。
- 它测的是**开放或带美术指导的网站 brief 交付观感与可打开性**，不是海星出游仓库里的酒店详情、景区详情、行程编辑，也不是 Flutter / Native 混合链路。

**这些来源都没有证明的：**

- Astra 在我们团队的 H5 / Flutter / Native 约定下，一定比「团队当前编码 Agent」少返工。
- Persistent 模式可以代替人工确认合并、发布、改线上配置或对外发送。
- 某次公开榜单分数可以直接填进你们的验收单。

## 建议的对比方法：同一套页面任务，两边各做一遍

团队现有工具若没有在来源里被点名，本文**不擅自指定成某一个产品**，统一写成「团队当前在用的编码 Agent」。对比开始前，先把两边的**产品名、版本号、模型名、推理档位、是否开启 Persistent / 同类长任务模式、权限模式**写进记录表表头并固定住；中途换版本，这一轮作废重来。

### 挑三个真实需求，而不是三个玩具页

结合海星出游大前端的日常，建议各挑一个已经有设计稿或线上对照的需求：

1. **酒店详情（偏 H5，必要时对齐 Flutter 卡片信息架构）**  
   验收重点：头图与价格区首屏、房型列表折叠、设施筛选、日历与库存态展示、错误态与空态、390px / 常见 Android 宽下的响应式。
2. **景区详情（偏 H5 + Native 容器打开）**  
   验收重点：图文混排、门票套餐选择、地图或位置信息入口、分享卡片字段、Native WebView 与系统返回手势下的页面状态。
3. **行程编辑（偏 Flutter，必要时对齐 H5 预览）**  
   验收重点：日程增删改、拖拽或排序、冲突提示、未保存离开、与酒店 / 景区详情的跳转参数。

每个需求只准备**一份**说明和验收标准，两边 Agent 拿到的材料必须相同：页面目标、设计约束（字体 / 色板 / 组件库约定）、接口字段或 mock、禁止事项（不得改线上配置、不得对外发送、不得在正式环境登录支付下单）、以及「做到哪一步必须停下来等人确认」。

### 记录什么：还原度、多端适配、返工、耗时、额度

建议按「页面 × Agent」各填一行。数字由团队实测后填写；本稿只给模板。

| 页面 | Agent（写明版本与模型） | 还原度（对照设计 / 线上，1–5，空着待填） | 多端适配问题数（H5 / Flutter / Native，待填） | 返工轮次（待填） | 墙钟耗时（待填） | 额度或费用（按官方账单口径，待填） | 备注（skill 开/关、Persistent 开/关、卡在哪一步） |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 酒店详情 | Codex + GPT-6.3 Astra（写明 CLI 版本） |  |  |  |  |  |  |
| 酒店详情 | 团队当前编码 Agent（写明产品与版本） |  |  |  |  |  |  |
| 景区详情 | Codex + GPT-6.3 Astra |  |  |  |  |  |  |
| 景区详情 | 团队当前编码 Agent |  |  |  |  |  |  |
| 行程编辑 | Codex + GPT-6.3 Astra |  |  |  |  |  |  |
| 行程编辑 | 团队当前编码 Agent |  |  |  |  |  |  |

几条记分约定，避免后来吵不清楚：

- **还原度**只对照「同一份说明与验收标准」，不要临时加分项。
- **多端适配**分别记 H5、Flutter、Native 容器；某一端本轮不做，就在备注写「本轮不做」，不要记成 0 问题。
- **返工轮次**从「对照验收标准首次走查」算起；改提示词再跑算新一轮，不要把调试提示词的时间偷偷算进模型能力。
- **耗时**同时记墙钟时间和人在旁边盯梢的时间；Persistent 开着却无人值守时，墙钟会长、盯梢时间可能很短，两列都要有。
- **额度**按各工具官方后台或账单导出，分清订阅额度、API tokens、缓存命中；不要把不同产品的计量单位加总成一个「谁更省」。

## Persistent 模式适合哪些长任务，哪些步骤仍要人确认

官方对 Persistent mode 的定义很清楚：给 Astra 在**单次请求**里比通常更多的时间，甚至在 max effort 之上；它可以独立工作数小时，有时超过一天，并利用每一轮尝试改进下一轮。官方举例偏「需要反复打磨或大量试错」的任务；内部评测里还写到单题最长约 24 小时。

落到混合客户端团队，建议这样用——仍然是建议，不是已经跑过的规程：

**比较适合交给 Persistent（或同等长任务模式）继续迭代的：**

- 在**本地分支 / worktree**里，按同一份验收标准反复改酒店详情或行程编辑的布局与状态机，直到自测通过。
- 本地跑测试、lint、类型检查，失败后自行排查再提交本地提交（尚未推送到共享分支）。
- 生成走查截图、对照验收清单逐项打勾，并在备注里写清「哪一条没过」。

**仍然必须停下来等人确认的：**

- 推送到共享分支、创建或更新 PR、合并。
- 发布 H5、提交应用商店审核、触发正式部署。
- 改线上开关、灰度、接口地址、CI/CD 或远端配置。
- 以团队或个人名义对外发送消息、评论、邮件、群通知。
- 在正式 App 上登录、支付、正式下单（会占库存或产生真实订单）。

![Persistent 适合本地长迭代，到确认点仍须停下](/images/gpt63-astra-codex-compare-checklist.jpg)

*概念配图：左侧是 Persistent 适合的本地长任务（改代码、自测、走查截图，且标注「本地 / 可撤回」）；中间写「到确认点就停下」；右侧列出合并、发布、改线上配置、对外发送、登录 / 支付 / 正式下单。底部标明「建议方法，不是已完成的团队实测」。*

一句话边界：**Persistent 拉长的是 Agent 在可撤回范围内的迭代时间，不拉长团队对外承担责任的范围。** 上一篇交审稿里的确认点清单，在 Persistent 打开时仍然适用；不要因为「它已经做了很久」就默认最后几步可以自己过。

## 一份团队可复用的「换模型前先小范围对比」清单

建议在把某个新模型设成默认、或把某个编码 Agent 推成团队主力之前，由负责人按下面清单走完一轮。勾选的是「做没做」，不是「分数多少」。

| 步骤 | 要完成的事 | 完成标记 | 负责人 |
| --- | --- | --- | --- |
| 固定版本 | 写明两边产品、版本、模型、推理档位、权限模式、是否 Persistent | ☐ |  |
| 同一材料 | 三个页面共用一份说明与验收标准，禁止中途只给一边加提示 | ☐ |  |
| 范围声明 | 写明本轮做哪些端（H5 / Flutter / Native），哪些端明确不做 | ☐ |  |
| 确认点 | 合并、发布、改线上配置、对外发送、登录 / 支付 / 正式下单必须人工确认，并写进给 Agent 的说明 | ☐ |  |
| 空白记录表 | 还原度、多端问题数、返工、耗时、额度先留空，实测后再填 | ☐ |  |
| 独立会话 | 两边各开干净会话；skill / 设计指令开或关要对称记录 | ☐ |  |
| 走查人 | 由同一位同事按同一清单走查，避免「自己做自己评」 | ☐ |  |
| 结论口径 | 只对「这三个页面、这一轮版本」下结论，不外推成全公司默认工具 | ☐ |  |
| 回写配置 | 若决定调整默认模型或权限，改的是团队配置，不把批准权塞进 skill | ☐ |  |

清单用法：Agent 做到「停下来」的步骤时，应当说明它准备做什么、影响哪里、依据哪条验收标准，而不是自行判断可以继续。对比结论如果只写「观感更好」或「榜单更高」，却填不出记录表，这一轮就还不能当作切换依据。

## 团队怎么分工，才不把对比做成两个人的口味之争

大前端团队，建议角色少于工具名：

- **对比负责人：** 固定版本、准备同一份说明与验收标准、收齐记录表。
- **走查同事：** 不是本次提示词作者；按验收标准打还原度与多端问题。
- **确认人：** 合并、发布、改线上配置、对外发送的点头人，可与上一篇确认点清单同一套人。
- **验收人：** 在正式 App 上确认登录、支付、正式下单，以及 Native 关键路径。

一个人可以兼任，但「写提示词的人」和「打还原度的人」尽量分开。公开榜单和 Diethos 对比站可以当**开题参考**，不能代替这张表。

## 参考来源

以下链接核对日期：**2026-12-14**

1. [OpenAI：Introducing GPT‑6.3 Astra（前端更有风格创意与响应式、855 组提示近五分之四偏好、Persistent mode、API 价格相对 6.2 不变、ChatGPT / Codex / API 推出说明）](https://openai.com/index/introducing-gpt-6-3-astra/)
2. [Codex CLI 0.177.3 GitHub Release（published_at 2026-12-11 23:26:08 UTC，北京时间 2026-12-12 07:26:08）：GPT-6.3 Astra 成为 bundled catalog 默认模型；隐藏 Bedrock / Vertex 上不受支持的 Persistent reasoning 选项](https://github.com/openai/codex/releases/tag/rust-v0.177.3)
3. [Artificial Analysis 在 X 上的评估长帖：Intelligence Index 64 对 Fable 5.2 的 65、单位任务成本约 $6.13 对 $26.54；Codex + GPT-6.3 Astra 在 Coding Agent Index 上为 55](https://x.com/ArtificialAnlys/status/2131467789378683090)
4. [Artificial Analysis 官网文章（2026-12-11）：Intelligence Index 64 对 Fable 5.2 的 65；Coding Agent Index 上 Codex + Astra 从第 7 升到第 5，前两名为 Antigravity CLI + Gemini 4 Neon 59、Claude Code + Fable 5.2 58；超过 272K 输入 tokens 的长上下文计价；Persistent reasoning 的结果](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)
5. [Front-End Benchmark / frontend-design-comparison（Diethos）：同一 brief、skills 开/关、探索性对比且无排名；2026-12-12 更新纳入 GPT 6.3 Astra 的 Codex 构建](https://frontend-design-comparison.vercel.app/)

---

**孙升隆（SSLoong）**，devloong.com，技术负责人。本文依据截至 2026-12-14 的 OpenAI GPT-6.3 Astra 介绍页、Codex CLI 0.177.3 发布说明、Artificial Analysis 的 X 长帖，以及 Diethos Front-End Benchmark 站整理；Coding Agent Index 的名次来自 Artificial Analysis 官网文章。这是面向出行客户端大前端的「换模型前先小范围对比」建议稿，**不是海星出游已完成的团队实测**，文中记录表数字均为待填。如官方原文与本文有出入，以官方文本为准。
