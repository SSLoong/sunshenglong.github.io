---
title: 让编码 Agent 自己证明改对了：给酒店、景区与行程页面的 AI 改动附上截图、录屏和性能数据
date: 2026-12-16 10:00:00
categories:
  - AI编程
cover: /images/agent-verify-evidence-hero.jpg
tags:
  - 编码 Agent
  - 验证路径
  - PR Artifacts
  - 截图录屏
  - 性能数据
  - 酒店详情
  - 景区详情
  - 行程编辑
  - 大前端
description: Grok Build 于 2026 年 12 月 14 日发布工程指南《Reinventing the SDLC around superintelligence》，指出 Agent 若不能观察自己改动的结果，就只能依赖工程师告诉它是否成功；建议先搭一条验证路径，并在动手前约定「什么证据能让工程师相信改动有效」。GitHub 于 2026 年 12 月 15 日将 Pull request artifacts 推入公开预览，可把截图、录屏、性能分析等挂到 PR，并绑定到具体 commit。同日 changelog 还写明 Copilot 在支持 cloud sessions 的界面上可用 computer use，能在云端沙箱里操作桌面应用和预装浏览器，并分享截图与视频。本文结合海星出游 H5、Flutter 与 Native 混合客户端，以酒店详情、景区详情、行程编辑为例，给出一份「先约定证据、再让 Agent 产出、评审对照证据、复发项固化进 lint/CI」的建议方法，并沉淀「Agent 改动验收证据清单」。这是建议稿，不是团队实测。
---

Grok Build 在 [《Reinventing the SDLC around superintelligence》](https://grok.com/news/reinvent-the-sdlc-around-superintelligence) 里写得很直白：没有应用访问和检查行为的工具时，Agent「just a brain in a vat, dependent on an engineer to tell it whether its work succeeded」（只是缸中之脑，只能等工程师告诉它这次有没有做成）。指南建议先搭一条验证路径，让 Agent 能启动应用、进入目标功能并收集证据；动手前先约定「什么证据能让工程师相信改动有效」，例如修复后的用户流程录屏，或显示性能改善的 trace。

指南页面标注 **2026 年 12 月 14 日**。北京时间 **2026 年 12 月 15 日 05:25:41**（X 帖时间为 2026-12-14 21:25:41 UTC），[@build 在 X 上发帖](https://x.com/build/status/2132587857533690062)介绍这篇指南，原文写：「Agents already write the majority of code for top teams, yet most engineers still review changes one by one.」并指向上述页面。

隔天，GitHub Changelog 于 **2026 年 12 月 15 日**宣布两件事，正好接上「证据放哪里、Agent 怎么自己看界面」：[Pull request artifacts 进入公开预览](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/)，以及 [GitHub Copilot 在 cloud sessions 中支持 computer use](https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/)。对大前端来说，真正有用的不是再多一篇「Agent 很强」的口号，而是：**先把验证路径和证据约定写清楚，再让 Agent 把截图、录屏和性能数据挂到 PR 上，评审时对照证据，而不是只盯着 diff。**

本文依据截至 **2026-12-16** 的上述来源，结合海星出游（北京智旅星途科技有限公司）大前端负责的 H5、Flutter 与 Native 混合客户端，以酒店详情、景区详情、行程编辑为例，写一份「给 AI 改动附上验收证据」的实践笔记。**这是建议稿，不是已经做过的团队实测。作者没有在这三个页面上跑通完整的 Agent 验证闭环；文中清单刻意留空，供团队自己填。附上证据不等于跳过人工评审；登录、支付、正式下单、合并、发布仍须人确认。**

![封面：验证路径 → 改动证据 → 挂到 PR Artifacts，建议方法而非已完成的团队实测](/images/agent-verify-evidence-hero.jpg)

*概念配图：左侧是可重复的验证路径（启动应用、进入目标页面、收集证据），中间是截图、录屏与性能 trace，右侧把证据挂到 PR 并绑定 commit。页脚标明这是建议方法。*

<!--more-->

## 四层边界里，本篇主要落在 Agent 能力与交付物，不是模型榜单

继续沿用前几篇的分层，避免把不同东西揉成一句「某工具更强」：

1. **模型能力**：推理、代码生成质量。本篇不比较哪家模型分数更高。
2. **Agent 能力**：能否启动应用、进入目标页面、截图或录屏、采集性能数据、把证据挂回 PR。这是本文重点。
3. **默认权限 / 审批**：工具默认允不允许跑浏览器、开模拟器、写仓库、发评论，和配置之后能不能做不是一回事。权限差异只说明默认审批不同，不说明某一侧做不到。
4. **计费**：额度、订阅、按量计费以各产品官方最新公告为准。本文不讨论具体账单数字。

PR Artifacts 和 Copilot computer use 属于「Agent 或工作流能把什么交付物放到评审现场」这一层。它们不替代模型变强，也不自动取消人工确认点。

## 指南原文在说什么：先搭验证路径，再约定证据

Grok Build 指南的核心段落可以压成三条（均来自原文，不是转述发挥）：

1. **没有观察能力，就只能等人反馈。** 原文：「Until an agent can observe the consequences of its own work, it has no way to tell a good theory from a plausible mistake.」「Without that feedback, the engineer becomes the agent’s eyes and every attempt eventually comes back through that person.」
2. **先建一条验证路径。** 原文：「Build one verification path. Choose a feature an agent works on often. Give it a reliable way to launch the app, reach that feature, and capture evidence of what happened. Ask an agent unfamiliar with the setup to use it.」对 Web 应用，原文举例：让它跑应用并抓性能 trace，改完再抓一次，自己看有没有改善。
3. **动手前先约定证据。** 原文：「Specify the evidence before the fix. For the next task, decide what would convince an engineer the change worked. Have the agent produce that artifact as part of its work.」并写明：「A video of a repaired user flow or a trace showing a performance improvement can convey more than a claim that the tests passed, and often more than a long diff.」

指南还强调：小而可靠的 CLI，往往比「点哪里」的长说明更有用；Agent 需要一张「怎么到达功能」的地图，否则会自信地测到旁边的页面上。这些都属于**工程基础设施**，值得按关键链路来维护。

另一条和日常纠错相关：同一类错误反复出现时，不要只停在对话纠正。指南用「倒金字塔」描述约束强度——代码库与 API 最底层、静态分析其次、规则与 skill 再往上、最窄的是只存在于某次 review 评论里的纠正。原文建议：把反复纠正变成 lint，清掉旧实例后在 CI 强制执行；更深的问题则改 API，让错误路径更难写出来。

## GitHub 同日补上的两块拼图：证据挂哪里、Agent 怎么看见界面

### PR Artifacts：公开预览里放截图、录屏与分析

[Pull request artifacts 公开预览 changelog](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/)（**2026 年 12 月 15 日**）写明：

- PR 上有 **Artifacts** 标签页，给人、应用和 Agent 挂分析、演示和其他交互式证据。
- Artifact 是挂在 PR 上的 **Markdown 或 HTML** 附件；Markdown 可含图片和视频，HTML 还可以更交互。
- **每个 artifact 可以绑定到具体 commit**，从而知道它描述的是哪一版。
- 示例用途包括：界面改动前后的截图（桌面与移动布局并排）、页面加载等性能指标的可视化分析、架构图、code tour、Copilot code review 总览等。
- 公开预览对 github.com 上的所有人开放；在 Feature Preview 里启用「Pull Request Artifacts」。
- 发布方式包括：REST API `PUT /repos/{owner}/{repo}/pulls/{pr_number}/artifacts/{name}`、GitHub CLI 扩展 `gh-pr-artifact`（`gh pr-artifact`）、GitHub MCP Server **v2.3.0 或更高** 打开 `pull_request_artifacts` 特性。也可用 GitHub Actions、Agentic Workflows、Copilot automations 自动发布。

changelog 原文还写：随着 Agent 写代码和做 review 变多，评审人可以把更多时间花在「改动做了什么、对产品有什么影响」上，而不是逐行读 diff；当 Agent 附上它检查过什么的证明时，评审人可以核对其工作，并聚焦真正重要的问题。

### Copilot computer use：cloud sessions 里跑应用并分享截图 / 视频

同日另一篇 changelog 标题为 [GitHub Copilot now supports computer use in cloud sessions](https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/)。正文写明：

- 可以让 Copilot 在云端运行、测试和调试应用，而不必先在本机装好环境。
- computer use 下，Copilot 能直接操作桌面应用，并使用云端沙箱里预装的浏览器。
- 还能分享这些交互的**截图和视频**，方便你查看改动看起来怎样、行为怎样。
- 可用范围：支持 cloud sessions 的 Copilot 界面，包括 GitHub Copilot app、Visual Studio Code、github.com、GitHub Mobile。

本稿只采用 changelog 正文里的上述表述。URL 路径里出现了 linux 等字样，但正文没有展开本机 Linux 桌面的额外细则；未在正文出现的平台细节，本文不补写。

## 建议做法：三条页面，先约定证据再动手

以下是建议方法，不是已经跑通的流程。目标不是「Agent 自己合并」，而是让每一次 AI 改动都带着**可核验的证据**回到 PR。

### 三类页面各自准备什么验证路径

| 页面 | 常见端 | 建议的可重复启动方式 | 建议事先约定的证据 |
| --- | --- | --- | --- |
| 酒店详情 | 偏 H5，必要时对齐 Flutter 卡片 | 浏览器自动化：固定入口 URL 或路由、固定测试账号（若需登录则用测试环境）、固定视口宽度（如桌面与窄屏各一套） | 改前 / 改后截图（桌面与移动并排）；房型展开 / 售罄态录屏；首屏或关键接口的性能数据 |
| 景区详情 | H5 或 Flutter | Web 同上；Flutter 可用集成测试、golden / 截图工具，或在可重复的模拟器脚本里打开目标页 | 接口数据态、空态、错误态截图；门票套餐切换录屏；页面加载性能 |
| 行程编辑 | 偏 Flutter | 集成测试或截图工具；脚本需能进入编辑态、构造「有未保存改动」的状态 | 增删改、排序录屏；未保存离开提示截图；关键操作耗时或性能 trace |

![三类页面约定要交付的证据：酒店详情、景区详情、行程编辑](/images/agent-verify-evidence-types.jpg)

*概念配图：三类页面各自约定截图、录屏与性能证据；页脚提醒动手前先约定「什么证据能让工程师相信改动有效」。*

### 动手前写进任务说明的四句话

给编码 Agent 的说明里，建议固定带上这四句（按团队工具改成具体命令名）：

1. **验证路径**：用哪条命令或脚本启动，怎样进入本需求对应的页面，禁止只改代码不跑起来。
2. **完成证据**：本需求至少交付哪些截图 / 录屏 / 性能数据；桌面与移动是否都要；是否要改前对照。
3. **挂载位置**：证据写进 PR 描述，或发布为 PR Artifact，并绑定到对应 commit；文件命名规则写死。
4. **人工确认点**：登录（若涉及真实账号体系）、支付、正式下单、合并、发布、改线上配置，必须停下来等人确认，Agent 不得自行完成。

这对应指南里的「Specify the evidence before the fix」，也对应 PR Artifacts changelog 里「agents can attach proof of what it checked」的评审方式。

### 评审时怎样对照证据，而不是只读 diff

建议评审顺序：

1. **先看约定的证据是否齐全。** 缺截图、缺录屏、缺性能对照的，先退回补齐，不进入细节争论。
2. **再看证据是否绑定到正确 commit。** PR Artifacts 支持按 commit 挂载；避免看的是旧版截图、diff 却是新 commit。
3. **对照完成定义勾是 / 否。** 例如酒店详情：「390px 无横向溢出」「售罄态文案与样式正确」「从列表返回后筛选态保留」。能被录屏或截图直接证伪的项，优先看证据。
4. **最后才深入 diff。** 把时间留给架构、安全、数据一致性、桥接边界这些证据不容易一眼证明的地方。
5. **同一类问题第二次出现时，记一条「应固化」。** 能写成 lint、测试或 CI 检查的，不要只留在评论里。

## 哪些检查适合固化，让 Agent 下次少犯同样的错

指南的倒金字塔，落到出行客户端大前端，可以粗分成三档：

| 复发问题类型 | 更合适的固化位置 | 例子（示意，不是已上线规则） |
| --- | --- | --- |
| 能静态判定的坏味道 | lint / 格式化 / 结构检查 | 禁用某类任意类型压制、禁止复制历史 workaround 注释、强制组件目录约定 |
| 能自动跑起来验证的行为 | 单测、组件测、集成测、截图 / golden | 房型折叠态、行程未保存拦截、空态与错误态快照 |
| 必须看真实环境才放心的项 | 人工确认 + 可选预发巡检 | 支付、正式下单、真实登录态、对客文案与合规 |

原则是：工程师已经在评论里纠正过两次以上的点，优先问「能不能变成检查」，而不是再写一条更长的 prose 规则。指南原文也提醒：规则堆多了要做 ablation——关掉一条再跑同样任务，没差别就删掉或挪到可强制执行的地方。

## 一份可复用的「Agent 改动验收证据清单」

![Agent 改动验收证据清单：验证路径、证据约定、挂载、评审、固化、人工确认](/images/agent-verify-evidence-checklist.jpg)

*概念配图：六组验收项——验证路径、证据约定、证据挂载、评审方式、固化检查、人工确认。页脚标明：附上证据不等于跳过人工评审。*

| 分组 | 要完成的事 | 完成标记 | 负责人 |
| --- | --- | --- | --- |
| 验证路径 | 本需求有可重复的启动方式；脚本或文档能进入目标页面；不熟悉环境的 Agent 也能按说明用起来 | ☐ |  |
| 证据约定 | 动手前写明要交付的截图 / 录屏 / 性能数据；写明桌面与移动是否都要、是否要改前对照 | ☐ |  |
| 证据产出 | Agent（或工作流）实际产出约定证据；文件命名可读；敏感信息已脱敏 | ☐ |  |
| 证据挂载 | 挂到 PR 描述或 PR Artifacts；能绑定到对应 commit；评审人不用翻聊天记录找附件 | ☐ |  |
| 评审方式 | 先核对证据是否齐全且对应正确版本，再按完成定义勾是 / 否，最后才深入 diff | ☐ |  |
| 固化检查 | 复发项评估是否可进 lint / 测试 / CI；能强制执行的不长期停在评论 | ☐ |  |
| 人工确认点 | 登录（真实账号体系）、支付、正式下单、合并、发布、改线上配置必须人确认，并写进给 Agent 的说明 | ☐ |  |
| 结论口径 | 只对本次任务、本次工具与版本下结论；不把「附了证据」写成「可以免审」 | ☐ |  |

## 怎样放进日常的 AI Coding 流程

1. **先选一个高频页面搭第一条验证路径。** 指南原文就是这个顺序。酒店详情或景区详情这种 H5 页，通常比一上来就打通全部 Flutter + Native 桥接更合适。
2. **每个交给 Agent 的需求，默认带证据约定。** 没有约定证据的需求，不算准备完成。
3. **PR 模板增加「证据」一节。** 有 PR Artifacts 就挂 Artifact 并绑定 commit；暂未启用预览能力时，至少把截图和录屏链到 PR 描述，并写明对应 commit。
4. **评审清单把「证据是否齐全」放在读 diff 之前。**
5. **周会只复盘复发项，不复盘单次手感。** 问的是：哪条纠正应该变成检查，而不是谁又提醒了一次。

## 参考来源

以下链接核对日期：**2026-12-16**

1. [Grok Build 工程指南：Reinventing the SDLC around superintelligence（标注 2026 年 12 月 14 日；验证路径、动手前约定证据、录屏与性能 trace、倒金字塔约束、把复发纠正固化为 lint/CI）](https://grok.com/news/reinvent-the-sdlc-around-superintelligence)
2. [Grok Build（@build）在 X 上的介绍帖（2026-12-14 21:25:41 UTC，北京时间 2026-12-15 05:25:41；指向上述指南）](https://x.com/build/status/2132587857533690062)
3. [GitHub Changelog：Pull request artifacts are now in public preview（2026 年 12 月 15 日；Artifacts 标签页、Markdown/HTML、可含图片与视频、可绑定 commit、并排桌面/移动截图与性能分析示例、启用方式与 REST/CLI/MCP 发布方式）](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/)
4. [GitHub Changelog：GitHub Copilot now supports computer use in cloud sessions（2026 年 12 月 15 日；云端运行/测试/调试、操作桌面应用与预装浏览器、分享截图与视频、适用于支持 cloud sessions 的 Copilot 界面）](https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/)

---

**孙升隆（SSLoong）**，devloong.com，技术负责人。本文依据截至 2026-12-16 的 Grok Build 工程指南、@build 的 X 帖，以及 GitHub 关于 PR Artifacts 与 Copilot computer use 的 changelog 整理。这是面向出行客户端大前端的「给 Agent 改动附上验收证据」建议稿，**不是海星出游已完成的团队实测**，文中清单均为待填。如原文与本文有出入，以原文为准。
