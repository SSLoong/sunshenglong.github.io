---
title: Claude Code 的 Code Mode：auto 模式审的是整段脚本，看不到运行时算出的值
date: 2026-11-30 10:00:00
categories:
  - AI编程
tags:
  - Claude Code
  - Code Mode
  - REPL
  - 权限粒度
  - 技术负责人
description: 2026年11月12日 Anthropic 在 Claude Code v2.1.323 推出 Code Mode（实验性），团队容易把「一段脚本编排多个工具调用」听成「可以自主执行」。这是错误的决策单元——真正要定的是 auto 模式下 classifier 审查的是整段 JS 代码、看不到运行时算出的值，hook 和 deny/ask 规则仍对 Bash/REPL 生效，sandbox 只限制 shell 命令。
---

2026 年 11 月 12 日，Anthropic 在 **Claude Code v2.1.323** 推出了 **Code Mode（实验性功能）**。官方说法是：Claude writes JavaScript that makes several tool calls in one step。团队容易把这句话听成「Claude 可以自主执行任务」，问「我们要不要开 Code Mode」。**这是错误的决策单元。**

真正要问的是：**Code Mode 是编排能力的改变（用 JS 一次编排多个工具调用）还是模型能力的跃升？auto 模式下 classifier 审查的粒度是什么、能看到哪些信息？hook 和 deny/ask 规则对哪些工具名生效？sandbox 限制的边界在哪里？以及这个实验性功能在哪些版本、平台、表面可用、哪些还不能用。** 把这些混在一起，就是把 Agent 能力、权限/审批粒度、安全边界、可用范围搅成一锅粥，最后上线发现「开了 Code Mode，hook 拦不住运行时拼出来的命令」或者「Bedrock 上跑不起来」。

本文依据截至 **2026-11-30** 的 Anthropic 官方文档（https://code.claude.com/docs/en/code-mode 与 changelog）解读，**不是**本团队实测。我会在文末列出官方链接供核验。

![封面:Code Mode改变的是编排和审批粒度，不是自主执行开关](/images/claude-code-mode-hero.jpg)

*概念配图：Code Mode 不是「自主执行」开关，而是把审批粒度从逐个工具调用改成整段脚本；左侧传统模式每个调用分别审批，右侧 Code Mode 对整段脚本审批一次。*

<!--more-->

## 先拆清四层：编排能力、权限/审批粒度、安全边界、可用范围不能混为一谈

技术负责人选型时最常见的错误，是把 **Agent 编排能力**、**权限/审批粒度**、**安全边界（hook/rule/sandbox）**、**可用版本与平台** 当成一回事。Code Mode 这次推出让这个问题更明显：同一个「Code Mode」名称同时出现在编排能力（写 JS 编排工具调用）、审批粒度（auto 模式 classifier 审查整段代码）、工具名（hook/rule 对 `REPL` 生效）、版本要求（v2.1.323+）四个层面，每个层面有自己的决策边界。

![分层:编排、审批粒度、安全边界、可用范围四层决策不可混为一谈](/images/claude-code-mode-flow.jpg)

*分层示意：Code Mode 在四个层面同时存在——编排能力（JS 一次编排多个调用）、审批粒度（classifier 审整段脚本）、安全边界（hook/rule/sandbox）、可用范围（版本/平台/表面）。*

### 第一层：Code Mode 是编排能力的改变，不是模型能力的跃升

从官方文档的定位看（[Code Mode 文档](https://code.claude.com/docs/en/code-mode)）：

**无 Code Mode**：Claude asks for tool calls such as Bash, Read, or Edit directly and reads each result before it decides what to do next。

**有 Code Mode**：Claude writes a piece of JavaScript that makes the tool calls, and Claude Code runs that code in your session。

官方给了一个例子：如果你让 Claude 提升重试上限，Claude 可能写这段代码来查找文件、编辑、跑测试，最后一行返回文件路径和测试输出给 Claude：

```javascript
const files = await $`rg -l "function retryPolicy" src`.text();
const target = files.trim().split("\n")[0];
await edit(target, "maxAttempts: 3", "maxAttempts: 5");
({ edited: target, tests: $`npm test -- retryPolicy`.nothrow() });
```

**重点在于**：Code Mode 让 Claude 写 JavaScript 来 **编排** 多个工具调用（parallel、chaining、只返回 Claude 需要的部分），而不是让 Claude **能做更多事**。这是 **Agent / 编排能力** 的改变，不是模型推理能力的跃升。官方文档写得很清楚：**In the conversation, you see the tool calls, such as the edit's diff, and not the code. To read the code, press `Ctrl+O` to open the transcript viewer.**

也就是说：用户在对话里看到的还是工具调用（例如 edit 的 diff），只是这些调用是由一段 JS 编排出来的，而不是 Claude 一次问一个。要看 JS 代码本身，要按 `Ctrl+O` 打开 transcript viewer。

### 第二层：auto 模式下 classifier 审查的是整段脚本，看不到运行时算出的值

这是本文的核心：**Code Mode 改变了审批/权限的粒度**。

官方文档明确写（[Permissions and long-running code](https://code.claude.com/docs/en/code-mode#permissions-and-long-running-code)）：

> **Auto mode**: the classifier reviews each piece of code before it runs, **not each tool call**. It **doesn't see values computed at run time**, such as a path taken from search output, so keep rules or hooks for calls you must control.

翻译过来就是：

- **Auto 模式下，classifier 审查的是每段代码，不是每个工具调用。**
- **Classifier 看不到运行时算出的值**（例如从搜索结果里取的路径）。
- **所以，对于必须控制的调用，要保留 rules 或 hooks。**

**这不是「Code Mode 可以/不能自主执行」的能力问题，而是审批粒度的改变：**

- **传统模式**：每个工具调用单独提交给 classifier（如果在 auto 模式）或单独 prompt 用户（如果在其他模式）。Classifier / 用户看到的是 `Bash("rm -rf /data")`、`Edit("config.json", ...)`。
- **Code Mode auto 模式**：Classifier 审查的是这段 JS 代码：`const target = ...; await $\`rm -rf ${target}\``，**但看不到 `target` 在运行时会是什么值**。

**决策相关的差异是：在 auto 模式下，一个命令可以通过 classifier 审查，但它运行时拼出来的实际路径、实际命令可能是 classifier 没看到的。** 这就是为什么官方文档强调「keep rules or hooks for calls you must control」。

### 第三层：hook 和 deny/ask 规则对 `Bash` / `REPL` / MCP 工具名仍生效，但命令可能拼成组合形式

官方文档写得很清楚（[Permission checks](https://code.claude.com/docs/en/code-mode#permission-checks)）：

> To control tool calls in the code, write `deny` and `ask` permission rules and `PreToolUse` hooks **under the tool's usual name**, such as `Bash` or an MCP tool's name.

也就是说：**Code Mode 并没有绕过 hook 和 rules，它们仍对 `Bash`、`REPL`、MCP 工具名生效。**

**但有一个关键变化**：

> If you have a `PreToolUse` hook that allows or blocks shell commands, make it check **each part of a command, as Bash rules do**. In Code Mode, a `git push` in a folder named `app` can reach your hook as **`cd 'app' && git push`**.

翻译过来就是：**在 Code Mode 下，一个 `git push` 可能会以 `cd 'app' && git push` 的形式到达你的 hook。** 如果你的 hook 只匹配 `git push`，它可能拦不住 `cd 'app' && git push`。

**要检查代码本身**（而不是代码运行的工具调用），官方建议：

> To check the code itself, write a `PreToolUse` hook that matches **`REPL`**, the tool that runs the code, and read the JavaScript from `tool_input.code`.

**也就是说**：如果你想在代码运行前审查代码本身，要 hook `REPL` 这个工具名，并从 `tool_input.code` 读取 JavaScript。

**另一个重要提醒（官方 WARNING）**：

> Bash rules match command text, so Claude can run a denied command in a form the rule doesn't match, with or without Code Mode. For limits that don't depend on command text, see sandboxing.

这说明：**即使没有 Code Mode，依赖命令文本匹配的 Bash rules 也可能被绕过**（例如换个写法）。Code Mode 只是让这个问题更明显。要做不依赖命令文本的限制，要用 sandbox。

### 第四层：sandbox 只限制 shell 命令，JS 本身和文件/MCP 调用在 sandbox 外

官方文档明确写（[Limit shell commands with the sandbox](https://code.claude.com/docs/en/code-mode#limit-shell-commands-with-the-sandbox)）：

> Your sandbox settings apply to **the shell commands that code runs**. The **JavaScript itself** and its **file, web, and MCP tool calls** run **outside the sandbox**. To isolate the JavaScript and those calls too, run Claude Code in a container or virtual machine.

翻译过来就是：

- **Sandbox 设置只应用于代码运行的 shell 命令。**
- **JavaScript 本身、以及它的文件/web/MCP 工具调用，运行在 sandbox 外。**
- **要隔离 JavaScript 和这些调用，需要在容器或虚拟机里跑 Claude Code。**

**另一条**：

> To keep commands in the sandbox when code requests to run them unsandboxed, turn on strict sandbox mode. In auto mode, the classifier reviews the code that makes the request, and the command has no separate review.

这说明：**在 auto 模式下，如果代码请求 unsandboxed 执行，classifier 审查的是请求的代码，命令本身没有单独审查。**

![权限分层:classifier、hook/rule、sandbox三层边界](/images/claude-code-mode-permissions.jpg)

*权限分层示意：Classifier 审查整段脚本（看不到运行时值），hook/rule 对 Bash/REPL 工具名仍生效（但命令可能拼成组合形式），sandbox 只限制 shell 命令（JS 本身和文件/MCP 调用在 sandbox 外）。*

## 可用范围：v2.1.323+，云提供商需 v2.1.331+，terminal only，实验性

官方文档的 Requirements 部分写得很清楚（[Requirements](https://code.claude.com/docs/en/code-mode#requirements)），我逐条核对（2026-11-30）：

### 版本

- **Claude Code v2.1.323 or later**，on either release channel。
- **云提供商（Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry）需 v2.1.331 or later**（2026-11-23 添加）。
- 老版本会 start without Code Mode，可能带或不带 `it isn't open to your account yet` 的原因。

**重点**：早期有二手报道说「Code Mode 在 Bedrock 上不工作」。那是因为 v2.1.323 只支持直连 Anthropic API 或 Console account。**v2.1.331（2026-11-23）才添加了云提供商支持。** 不要用过时的二手报道。

### 账户或提供商

- Claude subscription、Console account、或云提供商（Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry）。
- **不可用**：gateway、Claude for Government。
- 如果通过 Enterprise Admin Console 登录到云提供商，需要 Agent Platform，或 Amazon Bedrock without the Mantle endpoint。

### 组织

- 组织不能用 **HIPAA configuration** 或 **zero data retention**。

### 模型

- **Claude Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2**。
- 如果通过 deployment name 或 application inference profile 选模型，要问管理员这个名字指向的是否是这些模型之一。

### 表面（Surface）

- **只支持 terminal 里的交互 `claude` session**。
- **不支持**：VS Code panel、Desktop app、cloud sessions、`claude -p`（Agent SDK 里除非明确写支持）。

**也就是说**：这是 **native terminal only** 的实验性功能，不是所有 Claude Code 表面都可用。

### 其他要求

- **Agent teams**：要用 Code Mode with agent teams on，需 v2.1.326 or later。Teammates 在默认 in-process display mode 下跑 Code Mode，在 split panes 里不跑。
- **Mods**：要用 Code Mode with a mod that hooks tool calls，需 v2.1.327 or later。
- **Telemetry settings**：要用 Code Mode with feature-flag fetching off or OpenTelemetry events and metrics on，需 v2.1.329 or later。Keep tracing off on any version。

### 恢复（Resume）

- **只能在 Code Mode on 的情况下恢复 Code Mode session**。
- 如果在 Claude subscription 或 Console account 上跑过 Code Mode session，**不能在云提供商（如 Bedrock）上恢复**。

### 限制

- **Unavailable features**：Remote Control、Claude in Chrome、computer use。
- **Moving the session**：不能移到 Desktop app、不能变成 background session、`/fork` 不能 start background copy。

## Code Mode 的工作流：从启用到 subagent、关闭、组织级屏蔽

### 启用 Code Mode

官方文档的步骤（[Try Code Mode](https://code.claude.com/docs/en/code-mode#try-code-mode)）：

1. **检查版本**：`claude --version`，如果老于 v2.1.323（云提供商需 v2.1.331），运行 `claude update`。
2. **设置环境变量**：`CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`。可以在 shell 里设（试用），或在 `~/.claude/settings.json` 的 `env` block 里设（每次都开）。
3. **确认**：第一次启用时，Claude Code 会问你确认。选 **Yes, turn on Code Mode**。
4. **检查状态**：session 顶部附近应该看到这行：`Code Mode (experimental) is on · this session can be resumed only with Code Mode on`。
5. **试用任务**：给 Claude 一个需要多次工具调用的任务，例如「读项目里所有 Markdown 文件，列出指向不存在本地文件的链接」。
6. **查看代码**：按 `Ctrl+O` 打开 transcript viewer，展开 Code row 看 JavaScript。

**重点**：**项目的 settings 文件不能开启 Code Mode**（官方原话：Claude Code ignores this variable in a project's settings files, so a repository you clone can't turn on Code Mode for you）。这是安全设计：克隆的仓库不能替你开启 Code Mode。

### 在 subagent 里用 Code Mode

官方文档写（[Use Code Mode in subagents](https://code.claude.com/docs/en/code-mode#use-code-mode-in-subagents)）：

> If your subagent has a `tools` list, add **`REPL`** to the list so that the subagent uses Code Mode:

```yaml
tools: Read, Bash, REPL
```

**也就是说**：要让 subagent 用 Code Mode，要在 `tools` 列表里加 `REPL`。

### 关闭 Code Mode

- 从 shell、`~/.claude/settings.json`、任何 `--settings` 文件里移除 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE`，然后 start new session。
- 或者保留变量，但改成 `0`。**有一处是 `0` 就会关，即使另一处是 `1`。**

### 组织级屏蔽 Code Mode

管理员可以在 managed settings 里设 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=0`，这样组织里没人能用 Code Mode：

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_CODE_MODE": "0"
  }
}
```

**重点**：

- 如果用户能通过云提供商连接，要通过 MDM 或 managed settings file 部署这个设置。**如果用户在 shell 或 user settings 里设了云提供商变量（如 `CLAUDE_CODE_USE_BEDROCK`），可能在不接收 server-managed settings 的情况下启动 Code Mode。**
- 已经在 Code Mode session 里的用户会留在里面，直到退出或重启 Claude Code。之后，用户会启动在无 Code Mode 状态，并且不能恢复 Code Mode sessions，只要 `0` 还在。
- **不能从 managed settings 给用户开启 Code Mode**（只能屏蔽，不能开启）。

## 长时间运行代码、后台运行、权限 prompt 与 countdown

### 长时间运行

官方文档写（[Long-running code](https://code.claude.com/docs/en/code-mode#long-running-code)）：

- **等待模式（Waiting）**：Claude 在代码完成后才回复，代码在 10 分钟后停止。在 Manual 和 `acceptEdits` 模式下，权限 prompt 时花的时间不计入 10 分钟（v2.1.328 之前会计入）。
- **后台模式（Background）**：可以继续和 Claude 对话，代码可以跑最多 2 小时。

**要后台运行，session 要在 auto 或 `bypassPermissions` 模式启动。** 如果 Claude 还在等，检查：

- 在 v2.1.328 之前的版本，并且从 `claude --resume` 列表选的 session：退出，更新 Claude Code，然后用 Code Mode on 跑同样的 `claude --resume` 命令。要留在当前版本，把 `--resume` 换成 `--continue`。
- 传了工具名给 `--tools`：在 auto 模式启动新 session，Code Mode on，不带那个 flag。
- Session 最初在 auto 或 `bypassPermissions` 模式启动：按 `Shift+Tab` 回到那个模式。如果还不行，退出，然后 `claude --continue --permission-mode auto` with Code Mode on。
- Session 最初在其他模式启动：如果 auto 模式对你可用，退出，然后 `claude --permission-mode auto` with Code Mode on 启动新 session。在 v2.1.331 or later，如果你恢复老 session，Claude 还会等。

### 权限 prompt 与 countdown

在 auto 模式下，如果你在 classifier 反复屏蔽后自己批准了代码，可能会被问到那段代码里的工具调用，以及更早还在跑的代码里的调用。在 auto 模式下，如果 `ask` rule 或 `PreToolUse` hook on `REPL` 让你批准代码，也会这样。

**没连 IDE 时，prompt 可能显示倒计时**：

```text
Claude Code will automatically block this request in 1:59, to avoid holding up an unattended session
```

要在倒计时结束前回答。否则那个调用会被拒，后续会显示倒计时的调用会被拒而不 prompt。要再看到 prompt，给 Claude 发个消息。

### 停止正在跑的代码

- **Claude 正在回复或等代码时**：按 `Esc`。
- **后台代码，Claude 已经回复完**：在 session 里运行 `/tasks`，选正在跑的 task，按 `x`。

停止代码后，检查 `/tasks` 里有没有代码启动的 subagents、shell commands、MCP calls 还在跑。要停一个，选它，按 `x`。

## OpenTelemetry 监控：tool_decision / tool_result 事件，classifier_verdict，以及秘密值

官方文档写（[Monitor Code Mode with OpenTelemetry](https://code.claude.com/docs/en/code-mode#monitor-code-mode-with-opentelemetry)）：

如果你收集 OpenTelemetry events，你的 backend 会收到代码里的工具调用的 `tool_decision` 和 `tool_result` 事件，在每个工具的常规名字下（如 `Bash`）。要更新你的查询和设置：

- **找出代码里的调用**：filter on `tool_use_id` values that start with `repl_` or `toolu_cc_`。`REPL` 工具（运行代码的）有自己的事件，没有这两个前缀。
- **读 classifier verdicts**：在 auto 模式下，被 classifier 对代码的审查覆盖的调用没有 `classifier_verdict`。要找 verdict，看 `REPL` 工具的 `tool_decision` events，它们有那个调用的 `request_id`。如果找到多个，events 不会显示是哪段代码做的调用。
- **把秘密值挡在 backend 外**：代码可以读一个值（如文件里的 token），并传给另一个调用。如果你的 backend 不应该收到这些值，**leave `OTEL_LOG_TOOL_DETAILS` unset**。

## Hooks：检查代码本身、检查代码输出、redact 敏感值

### 检查代码本身（PreToolUse hook on REPL）

要在代码运行前审查代码，写一个 `PreToolUse` hook 匹配 `REPL`，从 `tool_input.code` 读 JavaScript：

```json
{
  "permissions": {
    "ask": ["REPL"]
  }
}
```

测试：启动新 session，给 Claude 一个任务。你会看到一个 prompt，里面没有代码。要在回答前读代码，按 `Ctrl+O`，展开 Code row，再按 `Ctrl+O` 回来。

**如果在 auto 模式下批准，代码会启动，即使 classifier 会屏蔽它，并且它的项目编辑和只读命令会不经 prompt 就跑。** 如果 Claude 报告代码不能启动 subagent，移除这条 rule。

### 检查代码输出（PostToolUse hook on REPL）

要检查或 redact 代码返回的东西，写一个 `PostToolUse` hook 匹配 `REPL`。同一个 hook 在后台代码完成时和代码抛错时都会跑。

在 hook 里，从 `tool_response` 读输出，它有这些字段：

```json
{
  "code": "(await $`cat notes.txt`.text())",
  "result": "deploy token: abc123",
  "stdout": "",
  "stderr": "",
  "toolsUsed": ["Bash"]
}
```

**要隐藏部分输出**，返回一个改过的 `tool_response` 副本作为 `updatedToolOutput`，这样构建：

- **改文本**：redact `result`、`stdout`、`stderr`、`error`。Handle a `result` that's missing or `null`，expect `error` only when the code failed or was stopped。
- **保持形状**：return `code`、`stdout`、`stderr` as strings，return `error` as a string or leave it out。If you break this shape, Claude gets the original output。
- **移除图片、PDF、page errors**：if the copy has `images`、`documents`、`imagePagesFailed` to hide，set that field to `[]`。
- **移除长输出的路径**：on v2.1.331 or later，omit `uncutOutputNote` from the copy。The field gives Claude a path to the uncut text。

例子：要隐藏 `notes.txt` 结果里的 deploy token，打印这个 JSON：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "updatedToolOutput": {
      "code": "(await $`cat notes.txt`.text())",
      "result": "deploy token: REDACTED",
      "stdout": "",
      "stderr": "",
      "toolsUsed": ["Bash"]
    }
  }
}
```

**WARNING**：Don't rely on this hook to hide a value in a **refused tool call's input**, such as a Bash command. The `refusedCalls` field can repeat that input, and Claude reads it unchanged。

## Troubleshooting：Code Mode doesn't start、hook 拒调用、hook 失败后调用还跑

官方文档有一张很长的 troubleshooting 表（[Code Mode doesn't start](https://code.claude.com/docs/en/code-mode#code-mode-doesnt-start)），我挑几条关键的：

### Code Mode doesn't start

如果 session 顶部附近看到 `Code Mode (experimental) isn't available`，原因会跟在同一行，`/status` 也会显示。找到原因，做改动，启动新 session。常见原因：

| 原因包含 | 怎么办 |
| --- | --- |
| `it isn't open to your account in this version` or `it isn't open to your account yet` | 如果版本老于 v2.1.323，更新。否则，检查网络连接，再试一次。如果原因还在，改天再试。 |
| `it only works directly with the Anthropic API` or `it only works with the Anthropic API` | 如果用云提供商 without gateway，更新 Claude Code 到 v2.1.331 or later。如果用 gateway，follow next row。 |
| `it isn't offered yet through a gateway or proxy` | 如果管理员设了 gateway、你需要它、或者用 Claude for Government，关掉 Code Mode 以停止看到这行。否则，移除 gateway 的 settings 和 key，直连。可以保留 `HTTPS_PROXY`。 |
| `it doesn't work with an API key helper` | 移除 `apiKeyHelper`、`ANTHROPIC_AUTH_TOKEN`、任何 `Authorization` or `X-Api-Key` header in `ANTHROPIC_CUSTOM_HEADERS`。然后 sign in or set `ANTHROPIC_API_KEY`。 |
| `it only works with Opus 5.5, Sonnet 5.5 and later models` | 传支持的模型的全名，例如 `--model claude-opus-5-5`。避免 aliases 如 `sonnet`，它们在某些提供商上选老模型。 |
| `OpenTelemetry tracing is on` | Unset `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA`、`ENABLE_ENHANCED_TELEMETRY_BETA`、`ENABLE_BETA_TRACING_DETAILED` if you can work without traces。 |
| `it doesn't yet work with the plugin` | 更新 Claude Code 以满足 mods requirement。要留在当前版本，运行 `/plugin`，disable 原因里提到的每个 plugin。 |
| `your organization's settings don't allow it` | 问管理员关于 managed setting。 |

如果看不到 Code Mode 的行，运行 `claude --version`。如果版本老于 v2.1.323，更新。然后检查 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` 是否在 shell 或 user settings 里是 `1`，并从那些和任何 `--settings` file 里移除任何 `0`。

### Tool call refused by a hook

如果 Claude 报告 refused call，问它要 error text。这些错误意味着你的 `PreToolUse` hook 没给 decision：

- **`the hook did not finish`**：hook 超时了，或 agent hook 结束时没 decision。提高 hook 的 `timeout`，或在 `command` 或 `http` hook 上设 `"onFailure": "continue"`。
- **`the hook failed`**：hook 在代码里的调用上失败了，例如因为它启动不了。在 debug log 里找失败，修它。预期这个错误在 v2.1.329 之前。在更新版本上，在 session 期间关掉 feature-flag fetching 后可以看到它。

### Tool call ran after a hook failed

要在 hook 失败时停止代码里的调用，用 `command` 或 `http` hook 并设 `"onFailure": "block"`。如果几个 settings files 有那个 hook，在每个里给它同样的 `onFailure` value。

**On v2.1.329 or later**，对 `command` and `http` hooks 预期这些结果：

| `onFailure` | Hook 超时 | Hook 以其他方式失败，如 missing script |
| --- | --- | --- |
| Not set | Refused | Goes on to permission checks, with rare exceptions |
| `"block"` | Refused | Refused |
| `"continue"` | Goes on to permission checks | Goes on to permission checks |

## 技术负责人可执行的边界清单

如果你要评估 Code Mode 进生产，建议按以下顺序落地：

### 1. 先确认版本、平台、表面、组织配置

- **版本**：Claude Code v2.1.323+（直连 Anthropic API 或 Console account），或 v2.1.331+（云提供商）。
- **云提供商**：Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry。**不支持** gateway、Claude for Government、Amazon Bedrock Mantle endpoint。
- **组织**：不能用 HIPAA configuration 或 zero data retention。
- **模型**：Claude Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2。
- **表面**：只 terminal 里的交互 `claude` session。**不支持** VS Code panel、Desktop app、cloud sessions。

**如果团队用 Bedrock 或其他云提供商，检查版本是否 v2.1.331+（2026-11-23 添加）。** 不要用过时的二手报道（早期说 Bedrock 不支持）。

### 2. 明确 auto 模式下 classifier 审查粒度：看代码、看不到运行时值，保留 rules/hooks

- **Classifier 审查整段代码，不审查每个工具调用。**
- **Classifier 看不到运行时算出的值**（例如从搜索结果取的路径、从文件读的 token）。
- **对必须控制的调用，保留 `deny`/`ask` rules 和 `PreToolUse` hooks。**

**决策边界**：在 auto 模式下，一个命令可以通过 classifier，但它运行时拼出来的实际路径、实际命令可能是 classifier 没看到的。**这不是「Code Mode 可以/不能自主执行」的能力问题，而是审批粒度的改变。**

### 3. 检查现有 hook 和 rules：Bash rules 要匹配组合形式，要控制代码本身就 hook REPL

- **Bash rules 和 hooks 仍生效，但命令可能拼成组合形式**（如 `cd 'app' && git push`）。
- **如果 hook 只匹配 `git push`，可能拦不住 `cd 'app' && git push`。** Make it check each part of a command, as Bash rules do。
- **要检查代码本身**，hook `REPL`，从 `tool_input.code` 读 JavaScript。
- **要检查代码输出或 redact 敏感值**，写 `PostToolUse` hook on `REPL`，返回改过的 `tool_response` 副本作为 `updatedToolOutput`。

**官方 WARNING**：Bash rules match command text, so Claude can run a denied command in a form the rule doesn't match, with or without Code Mode。For limits that don't depend on command text, see sandboxing。

### 4. 明确 sandbox 边界：只限制 shell 命令，JS 和文件/MCP 调用在外

- **Sandbox 设置只应用于代码运行的 shell 命令。**
- **JavaScript 本身、文件/web/MCP 工具调用，运行在 sandbox 外。**
- **要隔离 JavaScript 和这些调用，要在容器或虚拟机里跑 Claude Code。**

**如果团队对敏感操作有严格隔离要求**，只依赖 sandbox 不够——要在容器/VM 里跑 Claude Code。

### 5. 实验性功能：先在非生产环境试，准备好可能撤回或变更

官方文档开头的 NOTE：

> Code Mode is experimental and **off by default**. It **may change or be removed in any release**. To share feedback, run `/feedback`.

**也就是说**：

- 实验性功能，默认关闭。
- **可能在任何版本被改变或移除。**
- 不要把它当成稳态功能部署到生产关键路径。

**建议**：

- 先在非生产环境（开发、staging）试用。
- 给团队准备好「如果 Anthropic 下个版本撤回 Code Mode」的降级路径。
- 监控每次 Claude Code 更新的 changelog，看 Code Mode 是否有变更。

### 6. 组织级屏蔽策略：managed settings 设 0，MDM 部署，注意云提供商绕过

**如果组织决定暂不允许 Code Mode**，管理员应：

- 在 managed settings 里设 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=0`。
- **如果用户能通过云提供商连接**，通过 MDM 或 managed settings file 部署这个设置。
- **注意**：如果用户在 shell 或 user settings 里设了云提供商变量（如 `CLAUDE_CODE_USE_BEDROCK`），可能在不接收 server-managed settings 的情况下启动 Code Mode。

**也就是说**：组织级屏蔽不是万能的——用户可能通过云提供商绕过。要真屏蔽，要结合 MDM、网络策略、云提供商 IAM。

### 7. OpenTelemetry 监控：filter tool_use_id 前缀，找 classifier_verdict on REPL，unset OTEL_LOG_TOOL_DETAILS

**如果团队收集 OpenTelemetry events**：

- **找代码里的调用**：filter `tool_use_id` starts with `repl_` or `toolu_cc_`。
- **读 classifier verdicts**：看 `REPL` 工具的 `tool_decision` events。
- **挡秘密值**：leave `OTEL_LOG_TOOL_DETAILS` unset if your backend shouldn't receive those values。

### 8. 明确告诉团队：这是编排改变，不是自主执行开关

**避免误解**：

- **不要说「Code Mode 让 Claude 可以自主执行」。** 应该说「Code Mode 让 Claude 写 JS 编排多个工具调用，审批粒度从逐个调用变成整段脚本」。
- **不要说「Code Mode 在 auto 模式下不经审查就跑」。** 应该说「auto 模式下 classifier 审查代码本身，但看不到运行时算出的值，所以要保留 rules/hooks」。
- **不要说「Bedrock 不支持 Code Mode」。** 应该说「v2.1.331+（2026-11-23）支持 Bedrock 等云提供商，早期版本不支持」。

## 核验链接（发布前请再次确认）

以下链接核对日期：**2026-11-30**

1. [Run tool calls from code with Code Mode（官方文档）](https://code.claude.com/docs/en/code-mode)
2. [Claude Code Changelog](https://code.claude.com/docs/en/changelog)
3. [Claude Code v2.1.323 Release（GitHub）](https://github.com/anthropics/claude-code/releases/tag/v2.1.323)

---

**孙升隆（SSLoong）**，devloong.com，技术负责人。本文依据截至 2026-11-30 的官方文档解读，不是本团队实测。如官方页与本文有出入，以官方最新页为准。
