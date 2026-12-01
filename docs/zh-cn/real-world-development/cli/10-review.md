---
title: "第 10课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义设置以及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在一个连续的 Tailspin Toys 工作流中使用了 GitHub Copilot CLI。你完成了以下工作：

- 准备 Codespace，安装 Copilot CLI，探索项目，并找到预置的筛选 issue。
- 添加星级评分，在转发的浏览器中审阅结果，并手动合并第一个拉取请求（PR）。
- 从筛选 issue 开始，在计划模式中确定方案，在自动驾驶模式中构建功能，并在交互模式中审阅。
- 使用自定义指令指导智能体，然后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol（MCP）服务器，并用它在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审阅完整的筛选更改，并授权 Agent Merge 合并筛选 PR。
- 探索用于上下文、模型、共享以及可选 cloud 委派的斜杠命令。

## 已交付的成果

本工作坊包含两个 PR 里程碑，均位于更新后的 `main` 所派生的独立分支上：

1. **星级评分：**在游戏卡片上显示现有的 `starRating`，并明确显示未评分状态。
2. **筛选与质量工作流：**实现筛选，更新并将指令应用到该功能，自定义 `quality-checks` 报告，创建 QA 配置，并包含相应测试。

从规划筛选功能到创建 PR，你始终使用同一个会话和分支。为了精简工作坊流程，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自浏览器检查，以及 Copilot 通过 MCP 进行的浏览器探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按照你的新格式报告结果。QA 会在 PR 前汇总这些结果，同时审阅需求和测试覆盖率。

新增的测试应弥补真实的覆盖空缺；无需新增测试的 QA 运行也可能是正确的。授权合并前，请审阅代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

你提供给 Copilot 的上下文和工具会影响其工作。在本工作坊中，你更新了指令、自定义了技能、创建了 QA 配置，并配置了 MCP 服务器。在不同会话中复用这些自定义设置，并根据团队需求进行调整。指令用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专家角色，MCP 服务器用于连接外部工具。审阅实际更改和工具结果，不要只看智能体的摘要。

根据任务匹配**模式和模型**。使用 **Plan** 在构建前思考方案，使用 **Interactive** 在聚焦更改时保持参与，使用 **Autopilot** 完成范围明确的任务。日常编辑可选择较快的模型，复杂工作可选择能力更强的模型。

上下文的重要性不亚于基础设施。清楚说明要构建*什么*、*为什么*以及*如何*构建，会显著改变产出。

## 更多探索

核心工作流已经涵盖。下面是一些值得进一步了解的 CLI 功能：

- `/review`：请代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：并行编排独立子任务。
- `/worktree`：隔离不同任务。
- `/delegate`：将任务委派给 Copilot cloud agent。

## 后续步骤

提高对任何工具的熟练度，最好的方法就是持续使用！可以用它处理生产代码、个人项目，也可以用于构思已久却一直未完成的小型应用。与团队分享你的经验，并学习团队成员的经验。和往常一样，也请继续探索文档。

如果想从终端进一步扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他环境，请探索 [VS Code 工作坊][vscode]、[GitHub Copilot 应用工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
