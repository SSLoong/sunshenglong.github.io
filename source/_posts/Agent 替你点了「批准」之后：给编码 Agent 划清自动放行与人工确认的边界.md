---
title: Agent 替你点了「批准」之后：给编码 Agent 划清自动放行与人工确认的边界
date: 2026-12-17 10:00:00
categories:
  - AI编程
cover: /images/agent-auto-review-boundary-hero.jpg
tags:
  - 编码 Agent
  - 自动审核
  - Approve for me
  - 沙箱
  - 权限规则
  - 操作分级
  - 混合客户端
  - 大前端
description: OpenAI Developers 于北京时间 2026 年 12 月 17 日 02:29 在 X 上宣布，Codex 桌面端从当日起把「Approve for me」设为默认审批设置：需要审批的操作先由另一个 AI 审核者检查，通过后继续执行，被拒时可以改用更安全的做法或停下来询问；官方 Auto-review 文档写明「The reviewer can make mistakes」。Grok Build 于 2026 年 12 月 16 日发布企业更新，涉及 HTTP secrets、Agent 改设置须管理员批准、自定义 RBAC 等权限治理能力。本文结合海星出游 H5、Flutter 与 Native 混合客户端，以酒店详情、景区详情、行程编辑为例，讨论怎样按操作风险给编码 Agent 分级，怎样用沙箱、deny/ask 规则、分支保护与 CI 把边界固定下来，并说明操作被自动批准不等于结果已经验收。文末给出一份「Agent 操作分级清单」。这是建议方案，不是团队实测。
---

北京时间 **2026 年 12 月 17 日 02:29**（X 帖时间为 2026-12-16 18:29:15 UTC），[OpenAI Developers 在 X 上发帖](https://x.com/OpenAIDevs/status/2133268232807358505)：「Starting today, “Approve for me” is the default approval setting in the Codex desktop app.」也就是说，Codex 桌面端从当日起把「Approve for me」设为默认审批设置。帖子同时说明：如果你本人或 ChatGPT Business / Enterprise 管理员已经选过审批设置，原设置不变；用 ChatGPT 登录时，自动审核不计入用量额度。紧接着的[官方跟帖](https://x.com/OpenAIDevs/status/2133268244849184933)解释了机制：另一个 AI 审核者会对照你的请求和工作区策略检查符合条件的操作；通过则继续，被拒则 Codex 可以尝试更安全的做法或停下来等你输入；想自己审，就在输入框下方选「Ask for approval」。

官方 [Auto-review 文档](https://developers.openai.com/codex/concepts/sandboxing/auto-review.md) 里有一句值得单独拎出来：**「The reviewer can make mistakes. Keep your sandbox and workspace restrictions in place and check the results of sensitive tasks.」**（审核者可能出错。请保留沙箱和工作区限制，并检查敏感任务的结果。）

同一周，Grok Build 在 **2026 年 12 月 16 日**发布了[企业更新](https://grok.com/news/grok-build-enterprise-updates)，其中几项和权限治理直接相关：HTTP secrets 让云端 Agent 只拿到占位凭据，真实凭据由出口代理在请求发往允许的主机时才注入；Agent 代改团队设置时「always require admin approval」（始终需要管理员批准），并且 Privacy Mode、网络出口这类敏感控制不对 Agent 开放；此外还支持自定义 RBAC 角色。

两件事放在一起看，方向是一致的：**审批这件事正在从「每次弹窗等人点」转向「事先定好规则，由系统或另一个 AI 代为判断」。** 这能省掉大量打断，但也带来一个容易被忽略的混淆。本文的核心判断是：

> **批准 Agent 执行某个动作，不等于批准它写出的代码可以合并，更不等于把高危操作交了出去。**

本文依据截至 **2026-12-17** 的上述来源，结合海星出游（北京智旅星途科技有限公司）大前端负责的 H5、Flutter 与 Native 混合客户端，以酒店详情、景区详情、行程编辑为例，写一份「给编码 Agent 划清自动放行与人工确认边界」的实践笔记。**这是建议方案，不是已经做过的团队实测。文中的分级清单和配置片段都是示意，需要按项目实际工具和版本调整；文中不引用任何实测指标。**

![封面：编码 Agent → 自动审核 → 边界 → 人工确认，批准操作不等于批准代码合并](/images/agent-auto-review-boundary-hero.jpg)

*概念配图：编码 Agent 执行改页面代码、本地构建、跑测试等操作，需要越界审批的交给自动审核；越过边界的签名与证书配置、发版与上传应用商店、支付与订单逻辑，以及合并前验收，仍由人工确认。页脚标明这是建议方案而非实测。*

<!--more-->

## 先分层：这次变化改的是「谁来点批准」，不是「能做什么」

沿用前几篇的分层，避免把几件事揉成一句「Agent 更自主了」：

1. **模型能力**：写代码、理解需求的质量。这次变化与模型能力无关。
2. **Agent 能力**：能否执行命令、改文件、访问网络、调用 MCP 工具。这次变化也没有扩大 Agent 本身能做的事。
3. **默认权限 / 审批配置**：这次变化落在这一层。官方文档写明，在标准工作区设置下，「Approve for me」和「Ask for approval」两种模式**使用同一个沙箱**。变的是需要审批的请求由谁判断：以前是人，默认之后是审核者 AI。
4. **计费 / 版本前提**：官方写明，用 ChatGPT 登录时，符合条件的 Auto-review 检查不计入 Codex 用量额度。另外，**CLI 不会自动切换**：文档写的是 CLI 默认仍请你自己审，除非配置或托管策略指定了别的审核者，要用自动审核需设置 `approvals_reviewer = "auto_review"`，并配合 `on-request` 这类交互式审批策略。已经手动选过设置、或受工作区审批策略约束的用户，设置也不变。

所以不要把默认审批配置的变化理解成「某一侧从此能自主执行、另一侧不能」。沙箱、可写目录、网络规则这些真正决定边界的东西，在切换前后是同一套。

## 自动审核到底审什么、不审什么

官方文档对触发条件写得很具体，值得逐条看：

- **大多数已经有权限的操作，不会再单独审核。** 沙箱、命令规则和工具设置决定哪些操作需要审批；只有需要审批的请求才会交给审核者。
- **会触发自动审核的操作**包括：请求提升沙箱权限的 shell / exec 调用；匹配到 `decision = "prompt"` 命令规则的命令（包括沙箱内的命令）；需要审批的目标网络请求；在允许的可写目录之外改文件；根据工具注解或审批模式需要审批的 MCP / 应用工具调用。
- **明确的拒绝规则仍然生效。** 文档举例：测试需要下载缺失依赖、而网络访问需要审批时，审核者可以检查下载目标和它与请求的关系；但一条明确的网络 deny 规则仍然会拦住这次下载。
- **审核者会拦截的风险类型**：把私有数据、密钥或凭据发往不可信目标；探查凭据、token、cookie 或会话材料；削弱系统安全或让防护保持关闭；可能造成不可逆损害的破坏性改动。
- **审核者能看到什么**：具体的审批请求和一段简短记录，通常包括你的消息、可见的助手更新、相关工具调用及结果，不含隐藏的推理过程；审核者也可以做只读检查，比如删除某个目录前先看一眼里面有什么。
- **被拒之后**：Codex 会收到拒绝原因，并被要求改用更安全的做法或停下来问你，**不得绕过拒绝**。审核超时则该操作不执行，超时本身不代表操作不安全。CLI 在同一轮里连续 3 次被拒、或最近 50 次审核里有 10 次被拒时，会中断这一轮。
- **Computer Use 的应用级访问提示直接交给用户**，符合条件的 Computer Use 工具调用可以另行触发自动审核。

还有一条限制原文写得很清楚：**「Auto-review only evaluates eligible approval requests.」** 它只评估符合条件的审批请求，而且「The reviewer can misinterpret your intent or miss a risk, especially when a task involves untrusted content」（审核者可能误解你的意图或漏掉风险，尤其是任务涉及不可信内容时）。文档建议保留沙箱限制、监控和工作区策略。

由此可以推出一个工程上很实用的结论：**沙箱内、规则已放行的操作根本不会经过审核者。** 如果你给了很宽的放行规则，比如整类 `curl` 或 `python`，这些命令就在审核之外直接执行。官方文档也提醒，宽泛的前缀规则「often erase the boundary Auto-review is meant to guard」（常常抹掉自动审核本应守住的边界），建议用 `["cargo", "test"]`、`["pnpm", "run", "lint"]` 这类精确前缀。文档还指出，在 `approval_policy = "never"`、`:danger-full-access` 或 `--yolo` 下，操作可能根本不会产生需要审核的越界审批请求。

## 社区讨论里的几个提醒

我核对了原帖下能检索到的回复和相关公开帖，有几条和本文判断直接相关，按原话引用：

- [@kr4chinin 的回复](https://x.com/kr4chinin/status/2133284687993000248)：「Approving each action is not the same as checking the result.」（批准每一个动作，不等于检查了结果。）并说在他们的 Agent 流程里，修复要等当前 HEAD 上的 CI 通过才算完成。
- [@sedZeplinn 的回复](https://x.com/sedZeplinn/status/2133273906207400399)：「this swaps who approves, not what's allowed.」（这次换的是谁来批准，不是允许做什么。）
- [@indulkar_ai 的帖子](https://x.com/indulkar_ai/status/2133272731156095022)（提及 @OpenAIDevs，带 #AndroidDev 标签）：「On Android I'd still gate anything touching keystores, signing configs or a Play upload.」（在 Android 上，凡是涉及密钥库、签名配置或上传 Google Play 的操作，我仍然会设人工关卡。）
- [@dhaundiyalcp 的回复](https://x.com/dhaundiyalcp/status/2133269176475427203) 建议花几分钟写清楚哪些事始终需要人：生产凭据、推送到 main、任何 `rm -rf`。

这些是用户观点，不是官方结论，但方向一致：**默认自动审核之后，要花心思的地方从「点不点」转到了「规则怎么写」和「结果怎么验」。**

## 按操作风险给编码 Agent 分级

结合海星出游 H5、Flutter 与 Native 混合客户端的日常，我建议把编码 Agent 的操作分成四级。分级依据不是「难不难」，而是**出错后能不能撤回、影响会不会出仓库**。

![Agent 操作分级：自动放行、自动审核、人工确认、禁止](/images/agent-risk-tier-matrix.jpg)

*概念配图：四级分级示意，风险从左到右递增。这是建议分级，需按项目实际配置调整。*

### 一级：自动放行

影响局限在本地工作区和功能分支，出错可以靠 Git 撤回的操作：

- 读取代码、文档、配置文件（不含密钥文件）；
- 在沙箱内修改普通业务页面代码，例如酒店详情的房型卡片、景区详情的门票套餐、行程编辑的列表项；
- 本地构建：Flutter 的调试构建、H5 的本地构建、Android / iOS 的本地 debug 构建；
- 跑单元测试、widget test、lint、格式化。

这类操作本来就不需要审批，交给 Agent 自主完成即可。放行范围尽量用精确的命令前缀描述，不要整类放开。

### 二级：交给自动审核

需要越过沙箱、但通常和任务直接相关、影响仍可控的操作：

- 下载依赖等需要审批的网络访问，审核者可以核对目标域名；
- 修改依赖清单和构建配置（如 `pubspec.yaml`、`package.json`、Gradle 依赖）；
- 在允许的可写目录之外写文件，例如相邻仓库、缓存目录；
- 需要审批的 MCP 工具调用。

前提是先把规则写好：允许访问哪些域名、哪些目录可写。自动审核是在这套规则之上做判断，不能替代规则本身。

### 三级：必须人工确认

出错后难以撤回、会影响线上用户、发布渠道或资金的操作：

- **签名与证书配置**：Android 的 `signingConfigs`、keystore 文件及其口令；iOS 的证书、描述文件、导出配置、fastlane match 等配置；
- **发版与上传应用商店**：打包 release、上传 Google Play / App Store / 各安卓渠道、提交审核、灰度放量相关脚本；
- **支付与订单核心逻辑**：下单、支付参数拼装、退款、订单状态流转，以及酒店、景区的价格与库存展示逻辑中会影响成交金额的部分；
- **H5 与 Native 桥接、热更新 / 离线包发布配置**：一处改动可能同时影响多个端；
- **git push 到受保护分支、合并 PR、打 tag**；
- **修改 CI 配置、权限规则本身**：能改规则的操作，等于能改边界。

这里有个容易踩的坑：**在「Approve for me」模式下，`prompt` 规则匹配到的命令会交给自动审核者，而不是交给人。** 官方文档把「匹配到 `decision = "prompt"` 命令规则的命令」列为自动审核的触发条件之一。所以对必须由人确认的操作，`prompt` 本身不等于人工确认：要么把这类命令设为 `forbidden`，让 Agent 在本机根本执行不了，改由 CI 或有权限的人手动执行；要么在处理这类任务时切回「Ask for approval」，由人逐项审。更稳的兜底放在仓库侧，见下文的分支保护与 CI。

### 四级：禁止

- 读取、打印或外发生产环境凭据、线上数据库连接信息；
- 访问或导出线上用户数据；
- 关闭安全防护、跳过证书校验、禁用 CI 检查。

这类操作应尽量让 Agent 在物理上拿不到：生产凭据不落在开发机和 Agent 环境里。Grok Build 企业更新里的 HTTP secrets 就是这个思路：Agent 只拿到占位凭据，真实凭据由出口代理在请求发往允许的主机时注入，并且「never appear in logs, commits」（不会出现在日志和提交里）。其他工具未必有同样机制，但「让 Agent 接触不到真实凭据」这个原则是通用的。

## 把边界固定在工程机制里，而不是靠每次点弹窗

人工点弹窗的问题不只是打断，而是点多了就不再认真看。社区里也有人说自己以前基本是一路按回车。所以边界要落在机制上。

![多层防线：沙箱隔离、deny/ask 规则、自动审核、分支保护与 CI、合并前人工验收](/images/agent-guardrail-layers.jpg)

*概念配图：五层防线，从沙箱隔离到合并前人工验收，风险逐层兜底。页脚提醒：操作被自动批准，不等于结果已经验收。*

### 1. 沙箱隔离

让 Agent 默认只能写工作区，网络默认受限。Codex 的权限配置可以限定权限档位，工作区管理员还可以通过托管配置限定允许的审批策略、审核者和权限档位，例如不把完全访问档位列入允许范围。其他编码 Agent 各有自己的沙箱和权限模型，原则相同：**先缩小能碰到的范围，再谈谁来审批。**

### 2. deny / ask 规则

把三级、四级操作写成明确规则。Codex 的命令规则写在配置层旁边 `rules/` 目录下的 `.rules` 文件里，用 `prefix_rule` 定义命令前缀和 `allow` / `prompt` / `forbidden` 三种决定，多条规则同时匹配时取最严格的一条（`forbidden` > `prompt` > `allow`）；官方注明规则功能仍处于实验阶段。下面是**示意**片段：

```python
# 示意：精确放行常用检查命令
prefix_rule(pattern = ["flutter", "test"], decision = "allow")
prefix_rule(pattern = ["pnpm", "run", "lint"], decision = "allow")

# 示意：发版、上传、推送不让 Agent 自行执行
prefix_rule(pattern = ["fastlane"], decision = "forbidden")
prefix_rule(pattern = ["git", "push"], decision = "forbidden")

# 示意：禁止破坏性操作
prefix_rule(pattern = ["git", "push", "--force"], decision = "forbidden")
```

三个要点：

- **拒绝规则优先于审核者。** 官方文档明确说，明确的网络 deny 规则仍然会拦住下载，即使审核者本来可以放行。
- **规则文件本身不能被 Agent 随意改。** 规则可以放在管理员通过 `requirements.toml` 强制下发的配置里，或放在受保护的位置，改规则本身需要人确认。
- **注意命令包装。** 规则文档说明，对能安全拆分的 `bash -lc` 命令链会逐条评估；但涉及重定向、命令替换、环境变量等写法时，整段脚本按一次调用评估，规则不一定能按预期命中。这也是为什么高危操作还要靠仓库侧和凭据隔离兜底。

### 3. 自动审核

在规则之上，把需要越界审批的常规操作交给自动审核，减少打断。可以定期回看审核记录：Codex 默认把自动审核的会话记录保存在 `~/.codex/sessions`，官方文档也建议在调整策略或权限前，让 Codex 分析这些历史记录。回看的重点是：哪些请求被批准了、批准得是否合理，哪些请求反复需要审批、能不能通过收窄权限或补充精确规则来减少。

### 4. 分支保护与 CI

Agent 侧的规则只能管住 Agent 在本机做什么，管不住代码最终怎么进主干。所以高危路径还要靠仓库侧兜底：

- 主干分支开启保护，要求 PR 评审通过、CI 通过后才能合并；
- 对签名配置、发版脚本、支付与订单目录设置 **CODEOWNERS** 或等价的指定评审人规则；
- CI 里加检查：签名相关文件（如 `key.properties`、keystore、证书）不应出现在提交中；改动了 Android 签名配置、iOS 签名配置、发版脚本、支付模块目录时，自动标记并要求额外评审；
- 密钥扫描，防止凭据被写进代码或日志。

### 5. 合并前人工验收

这一层留给下一节展开。

## 回到三个页面：操作全自动放行，合并前仍要人看

以酒店详情、景区详情、行程编辑为例。假设一次需求是「酒店详情页房型卡片增加会员价标签」，编码 Agent 在沙箱内改代码、本地构建、跑 widget test，全程没有弹窗，自动审核也没有拦下任何东西。这只能说明：**Agent 执行的每个动作都被允许了。** 它不能说明：

- 会员价标签在未登录、非会员、会员三种状态下都显示正确；
- 价格字段没有被误改，金额精度和币种格式没有问题；
- H5 与 Flutter 两端展示一致；
- 改动没有顺手碰到支付或下单入口的跳转逻辑。

所以合并前仍然要人工核查：

| 页面 | 合并前人工核查重点 | 可对照的验收证据 |
| --- | --- | --- |
| 酒店详情 | 价格与会员价展示、房型可订状态、进入下单页的参数 | 改前 / 改后截图（桌面与移动并排）、房型展开与售罄态录屏 |
| 景区详情 | 门票套餐价格、日期与场次选择、库存或售罄提示 | 各数据态截图、套餐切换录屏 |
| 行程编辑 | 增删改与排序后的保存结果、未保存离开提示、跨端同步 | 编辑流程录屏、未保存提示截图 |
| 所有页面 | diff 是否只改了需求范围内的文件；是否触及签名、发版、支付、桥接目录 | CI 结果、CODEOWNERS 评审记录 |

这和上一篇讲的「给 AI 改动附上截图、录屏和性能数据」是同一条线：**前一篇解决「结果有没有证据」，这一篇解决「操作放行之后，谁来确认结果」。** 证据可以让人工验收更快，但不能替代人工验收本身；尤其是涉及价格、支付、订单的改动，即使截图看起来没问题，也要看一眼相关 diff。

## 「Agent 操作分级清单」

下面这份清单可以作为项目配置思路的起点，按团队使用的工具改写成具体规则。**这是建议清单，不是已落地的配置。**

| 风险级别 | 典型操作 | 推荐机制 | 兜底检查 |
| --- | --- | --- | --- |
| 自动放行 | 读取代码与文档；沙箱内改普通业务页面代码；本地 debug 构建；跑单测、widget test、lint | 沙箱内允许，配精确命令前缀 | CI 跑测试与 lint；PR 附验收证据 |
| 自动审核 | 需审批的依赖下载；改依赖清单与构建配置；可写目录外写文件；需审批的 MCP 调用 | 限定允许的域名与目录，越界请求交给自动审核 | 定期回看审核记录；依赖变更在 PR 中单独列出 |
| 人工确认 | Android / iOS 签名与证书配置；keystore；发版与上传应用商店脚本；支付与订单核心逻辑；H5 与 Native 桥接及热更新配置；push 到受保护分支、合并、打 tag；修改 CI 与权限规则 | `forbidden` 禁止 Agent 本机执行，或处理此类任务时切回「Ask for approval」；分支保护 + CODEOWNERS 指定评审人 | CI 对相关目录改动做标记并要求额外评审；合并前人工看 diff 与证据 |
| 禁止 | 读取或外发生产凭据；访问或导出线上用户数据；关闭安全防护、跳过证书校验、禁用 CI 检查 | deny / forbidden 规则；生产凭据不放进 Agent 环境 | 密钥扫描；CI 检查敏感文件是否被提交 |

配套的几条落地建议：

1. **先盘点，再写规则。** 列出仓库里签名、发版、支付、订单、桥接相关的目录和脚本，再决定各自落在哪一级。
2. **规则写窄。** 放行规则用精确前缀，不要整类放开；宽规则会让操作绕开审核。
3. **默认设置要主动确认。** 默认值会变，而且已手动选过的设置不会被覆盖。每个人当前处于哪种审批模式，值得各自看一眼输入框下方的权限设置。
4. **把「操作放行」和「结果验收」分开记录。** PR 描述里分别写清：Agent 执行过程中有没有被拒或被人工确认的操作；改动附了哪些验收证据。
5. **定期回看。** 看审核记录和 CI 拦截记录，把反复出现的问题固化成规则或检查。

## 小结

- Codex 桌面端把「Approve for me」设为默认，改变的是**谁来判断需要审批的操作**，沙箱和规则没有因此放宽；官方文档也写明审核者可能出错。
- Grok Build 的企业更新从另一个角度说明同一件事：凭据尽量不让 Agent 直接看到，Agent 代改设置始终要管理员批准，敏感控制不对 Agent 开放。
- 对混合客户端来说，本地构建、跑测试、改普通页面代码可以放行或交给自动审核；签名与证书、发版与上传应用商店、支付与订单核心逻辑必须人工确认；生产凭据和线上数据应让 Agent 接触不到。
- 边界要写进沙箱、deny/ask 规则、分支保护和 CI，而不是依赖每次点弹窗。
- **操作被自动批准，不等于结果已经验收。** 酒店详情、景区详情、行程编辑的改动，合并前仍然要人看 diff 和验收证据。

## 参考来源

以下链接核对日期：**2026-12-17**

1. [OpenAI Developers（@OpenAIDevs）在 X 上的公告（2026-12-16 18:29:15 UTC，北京时间 2026-12-17 02:29:15；Codex 桌面端「Approve for me」成为默认审批设置、已选设置不变、ChatGPT 登录时自动审核不计入用量额度）](https://x.com/OpenAIDevs/status/2133268232807358505)
2. [OpenAI Developers 官方跟帖（2026-12-16 18:29:18 UTC，北京时间 2026-12-17 02:29:18；审核者对照请求与工作区策略、被拒后改用更安全做法或停下询问、可切换「Ask for approval」）](https://x.com/OpenAIDevs/status/2133268244849184933)
3. [OpenAI Codex 文档：Auto-review（桌面端默认、CLI 需配置、触发条件、拦截类型、拒绝与超时行为、配置与规则、审核者可能出错的说明）](https://developers.openai.com/codex/concepts/sandboxing/auto-review.md)
4. [Grok Build 企业更新：Windows VMs, custom RBAC, and more（标注 2026 年 12 月 16 日；HTTP secrets、Agent 改设置须管理员批准、自定义 RBAC 等）](https://grok.com/news/grok-build-enterprise-updates)
5. [@kr4chinin 的回复：Approving each action is not the same as checking the result](https://x.com/kr4chinin/status/2133284687993000248)
6. [@sedZeplinn 的回复：this swaps who approves, not what's allowed](https://x.com/sedZeplinn/status/2133273906207400399)
7. [@indulkar_ai 的帖子：Android 上涉及 keystores、signing configs 或 Play upload 仍应设关卡](https://x.com/indulkar_ai/status/2133272731156095022)
8. [@dhaundiyalcp 的回复：写清楚哪些事始终需要人](https://x.com/dhaundiyalcp/status/2133269176475427203)

---

**孙升隆（SSLoong）**，devloong.com，技术负责人。本文依据截至 2026-12-17 的 OpenAI Developers X 帖、Codex Auto-review 官方文档、Grok Build 企业更新及 X 上的公开讨论整理。这是面向出行客户端大前端的「编码 Agent 操作分级」建议方案，**不是海星出游已完成的团队实测**，文中清单与配置片段均为示意。如原文与本文有出入，以原文为准。
