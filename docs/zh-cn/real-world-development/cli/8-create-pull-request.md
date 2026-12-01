---
title: "第 8课 - 创建并合并功能 PR"
description: "统一审阅筛选、指令、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证（QA）配置和测试都保存在同一个分支上。现在可以一起审阅并创建拉取请求。星级评分 PR 是你亲自合并的；这次将允许 **Agent Merge** 管理流程。

> [!NOTE]
> 通常会将功能、指令更新、技能更新和 QA 智能体拆成多个独立 PR。为了精简工作坊，本工作坊将完整的筛选和质量工作流保存在同一个会话和分支中，所有工作都会进入此 PR。

在本课中，你将：

- 了解 Agent Merge 及其如何自动化合并生命周期。
- 检查完整的功能更改和验证证据。
- 创建筛选 PR。
- 只在审阅完成后启用 Agent Merge，并确认 PR 已合并。

## 场景

在整个筛选工作流中，你使用 Copilot 规划、实现并验证了一项功能。Tailspin Toys 希望自动化剩余的 PR 工作，同时将合并授权继续掌握在开发者手中。

## Agent Merge 简介

**Agent Merge** 会自动处理落地拉取请求所需的剩余工作。启用后，Copilot 会处理阻碍 PR 的问题，例如修复失败的持续集成（CI）检查、回复审阅意见，以及在需要时变基；如果存储库允许，还会启用 GitHub 自动合并。

到目前为止，你都是亲自选择 **Merge pull request**。Agent Merge 可以承担这项责任。启用前，请审阅工作并确认其已准备就绪。

## 使用 Agent Merge 管理 PR

代码已经创建完成，现在一起审阅、创建 PR，并让 Agent Merge 管理流程的剩余部分。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项列表中选择 **Default**，然后选择 <kbd>Enter</kbd>。
4. 使用命令 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 Agent Merge。
6. Copilot 会监视 PR 上的持续集成流程。一切成功后，它会执行合并。
7. 确保看到类似“PR #14 was squash-merged successfully”的 Copilot 消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需批准、分支保护、合并队列、存储库设置或缺失权限。如果被阻止，请阅读报告原因，并在存储库允许时手动完成已审阅的合并。

## 总结与后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及现在的拉取请求流程。你：

- 了解了 Agent Merge 及其如何自动化合并生命周期。
- 检查了完整的功能更改和验证证据。
- 创建了筛选 PR。
- 只在审阅后启用 Agent Merge，并确认 PR 已合并。

下一步，你将[探索更多实用的 Copilot CLI 斜杠命令][next-lesson]，包括上下文、模型、共享和可选 cloud 委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
