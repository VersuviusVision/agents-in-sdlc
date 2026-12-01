---
title: "第 7课 - 创建并使用 QA 智能体"
description: "创建一个可组合 issue 需求、quality-checks 技能和 Playwright MCP 的 QA 自定义智能体。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已经使用 `quality-checks` 技能运行自动化检查，并通过 Playwright MCP 在浏览器中观察筛选体验。现在，将这些能力整合到一个具有明确 QA 流程的自定义智能体中。

在本课中，你将：

- 了解自定义智能体如何使用指令、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，并根据筛选 issue 审阅其发现。

## 场景

Tailspin Toys 希望在创建拉取请求（PR）前，对需求、代码质量、自动化检查、测试覆盖率和浏览器行为进行一致的审查。自定义智能体可以协调该 QA 流程，并提供可复用的报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown 配置中定义的 Copilot 专门版本。该配置描述智能体的用途、指令和可用工具。在本工作坊中，你将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

你使用过的自定义项承担着不同职责：存储库指令描述团队标准；`quality-checks` 技能封装可重复的检查；Playwright MCP 提供浏览器工具；QA 配置则告诉 Copilot 如何使用这些能力评估需求并报告发现。它不会取代这些能力，也不需要另开会话。

## 创建 QA 配置

创建功能 PR 前，请 Copilot 创建可复用的 QA 配置。该配置将定义 QA 执行的检查以及必须遵循的边界。

1. 返回 Codespace，并确认筛选对话处于交互模式。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新智能体前，请审阅其配置，确认 Copilot 已包含预期的 QA 工作流和边界。这样可避免不完整或过于宽泛的智能体在你只想验证功能时修改功能。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 是必需的；`name` 为可选项，但包含它可为智能体提供清晰的显示名称。
3. 阅读配置中的指令，确认 QA 从需求开始、遵循存储库指令、运行 `quality-checks` 技能，并使用 Playwright MCP。
4. 确认 QA 会报告支持证据、修改实现代码前先询问，并且不会提交更改或创建拉取请求。
5. 如果生成的配置遗漏了任何职责或边界，请在继续前请默认智能体修改。

## 针对 issue 运行 QA

Copilot CLI 会在对话开始时加载项目智能体。创建配置后，请恢复同一个筛选对话，再选择 QA，以便它使用已在上下文中的 issue 和规划决策。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于刚创建该智能体，它可能不会立即出现在可用智能体列表中。实际上它已存在，上述命令会激活它。

2. 使用以下提示，请 QA 智能体审阅功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体开始工作！
4. 完成后，请阅读它提供的报告！

## 总结与后续步骤

你已向工作流添加可复用的专家角色，并审阅了其工作。在本课中，你：

- 了解了自定义智能体如何使用指令、技能和 MCP 工具。
- 创建并检查了可复用的质量保证配置。
- 选择了 QA 智能体，并根据筛选 issue 审阅了其发现。

现在，实现、技能更新、QA 配置、测试和验证报告都已准备好接受审阅。下一步，[将在功能 PR 中将它们整合并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
