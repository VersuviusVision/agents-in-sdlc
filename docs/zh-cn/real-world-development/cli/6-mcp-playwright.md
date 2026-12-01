---
title: "第 6课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并使用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

正如前文所述，编写代码远不止编写代码本身。我们需要处理数据、外部服务，还需要让 Copilot 能使用更多自动化功能。这时就会用到 MCP 服务器。MCP 服务器让 Copilot 能超越 CLI 内置功能，获得更多工具和服务。

在本课中，你将：

- 了解 Model Context Protocol（MCP）及 Copilot CLI 如何使用它。
- 如果尚未提供，则添加 Playwright MCP 服务器。
- 请智能体驱动浏览器并探索筛选功能。

## 场景

虽然单元测试和端到端测试很重要，但验证 UI 更新需要实际与 UI 交互。你希望让 Copilot像用户一样使用正在开发的网站，以进一步自动化更改验证过程，并提高对更新能否按预期运行的信心。

## 什么是 Model Context Protocol（MCP）？

[Model Context Protocol（MCP）][mcp-blog-post]为 AI 智能体提供了与外部工具和服务通信的方式。借助 MCP，AI 智能体可以实时与外部工具和服务通信，从而访问最新信息并代表你执行操作。

这些工具和资源通过 MCP 服务器访问；MCP 服务器充当 AI 智能体与外部工具和服务之间的桥梁。每个 MCP 服务器代表 AI 智能体可以访问的一组不同工具和资源。

常见的 MCP 服务器包括：

- **[GitHub MCP 服务器][github-mcp]**：提供用于管理 GitHub 存储库、issue 和拉取请求的 API。
- **[Playwright MCP 服务器][playwright-mcp-server]**：使用 Playwright 提供浏览器自动化能力。

可用的 MCP 服务器还有很多。GitHub 提供了 [MCP 注册表][mcp-registry]，以增强生态系统的可发现性并促进贡献。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前，请审阅其源代码、确认发布者，并考虑安全影响。

## 添加 Playwright MCP 服务器

如果 Playwright MCP 服务器尚未提供，请添加它，以便 Copilot 能像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI 已配置 Playwright MCP，请跳过以下设置步骤并继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令，打开添加 MCP 服务器对话框：

   ```plaintext
   /mcp add
   ```

3. 将名称输入为 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，然后按 <kbd>Tab</kbd>。
5. 将以下内容粘贴到 **Command** 对话框：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新的 MCP 服务器。
7. 按 <kbd>Esc</kbd>退出 MCP 对话框。

## 请 Copilot 使用 Playwright 探索功能

之前你已手动确认功能能够按预期运行。现在使用 Copilot 中提供的 Playwright MCP 服务器完成相同检查！

1. 使用以下提示，请 Copilot 使用 Playwright MCP 服务器验证功能：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 实际上不必明确要求 Copilot 使用 MCP 服务器，因为它通常会自行判断。但既然你知道它应使用该服务器，适当引导也不失为好办法！这有助于获得更一致的结果，并节省少量令牌。

2. 观察 Copilot 在浏览器中列出并执行确认功能所需的各个步骤。
3. 阅读报告并确认一切运行正常。

Copilot 会启动服务器，使用 Playwright 与网站交互，停止服务器，并向你提供报告。

## 总结与后续步骤

恭喜，你已在 Copilot CLI 中使用 Playwright MCP 服务器，在真实浏览器中探索功能！总结如下：

- 了解了 Model Context Protocol（MCP）及 Copilot CLI 如何使用它。
- 在服务器尚未提供时添加了 Playwright MCP 服务器。
- 请智能体驱动浏览器并探索筛选功能。

下一步，你将[创建 QA 自定义智能体][next-lesson]，把技能和浏览器工具整合到专家角色中。

## 资源

- [什么是 MCP，为什么所有人都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP 服务器][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
