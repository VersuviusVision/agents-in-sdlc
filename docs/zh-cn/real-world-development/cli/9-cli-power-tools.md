---
title: "第 9课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话以及可选 cloud 委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与任何优秀的 CLI 工具一样，GitHub Copilot CLI 提供了大量斜杠命令用于交互。这些命令公开了高级功能、后台信息和额外配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。下面再探索几个实用命令。

在本课中，你将：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文。
- 使用 `/model` 浏览可用模型。
- 了解 `/share` 如何导出或共享会话。
- 探索用于并行工作、worktree 和委派给 cloud agent 的可选命令。

## 场景

核心 CLI 工作流已经完成。下面来看几个额外功能：管理上下文、切换模型、共享会话，以及可选地委派工作给 [Copilot cloud agent][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理较大或较复杂的任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话，你也可以使用斜杠命令自行检查或压缩。

1. 返回 Codespace，并在尚未打开时从存储库根目录启动 Copilot CLI。
2. 输入：

   ```plaintext
   /context
   ```

3. 注意模型、当前令牌用量，以及上下文在系统指令、工具、消息和剩余空间中的划分。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本身较短，变化可能不会很明显。

> [!NOTE]
> 随着上下文窗口填满，Copilot CLI 会自动压缩上下文。希望自行选择压缩时机时使用 `/compact`。切换到无关任务并希望重新开始时，使用 `/clear`或 `/new`。

## 选择模型

不同模型具有不同优势，开发者也有不同偏好。Copilot CLI 允许列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型和用量信息。
3. 保持当前模型、选择另一个模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验有助于每个人更好地使用 AI 工具。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布到 GitHub gist。

1. 输入 `/help`，并查看当前安装版本中的 `/share`选项。
2. 如果希望共享此会话，请选择符合需求的目标，例如使用 `/share file`导出本地 Markdown。
3. 在发送给他人或发布前，请审阅导出的内容。会话导出可能包含提示、响应和项目详情。

发布链接或 gist 属于可选操作。不要发布团队无意共享的存储库或对话内容。

## 可选：扩展或委派

核心工作坊已完成。Copilot CLI 还提供适用于大型任务的命令：

- `/fleet`：在子智能体之间划分独立子任务并并行运行。
- `/worktree`：为独立任务创建隔离的 Git worktree。
- `/delegate`：将任务发送给异步工作的 Copilot cloud agent；它可能会创建拉取请求。

这些命令属于可选操作，因为它们可能创建额外的 worktree 或远程工作。尝试前，请先开启一个新的、范围明确的任务，并通过常规工作流审阅结果。如果希望深入了解异步智能体工作，请继续学习 [cloud agent 工作坊][cloud-workshop]。

## 总结与后续步骤

在 Copilot CLI 中使用斜杠命令，可以进行配置、共享会话，并查看后台运行情况。在本课中，你：

- 使用 `/context` 和 `/compact`了解了 Copilot 如何管理对话上下文。
- 使用 `/model`浏览了可用模型。
- 了解了 `/share`如何导出或共享会话。
- 探索了用于并行工作、worktree 和委派给 cloud agent 的可选命令。

还有更多斜杠命令可供探索！现在，[回顾所学内容][next-lesson]并了解继续学习的后续步骤，以结束本次旅程。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
