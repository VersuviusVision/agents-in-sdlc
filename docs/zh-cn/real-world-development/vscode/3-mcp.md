---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：代理模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚使用代理模式构建了筛选功能。创建拉取请求前，应确认它在浏览器中确实可以正常工作。无需亲自逐步操作应用，只需连接 **Playwright MCP 服务器**，让 Copilot 驱动真实浏览器测试功能，然后发布分支并创建 PR。

在本练习中，你将：

- 了解 Model Context Protocol（MCP）及 MCP 服务器如何通过新工具扩展 Copilot，
- 将 Playwright MCP 服务器添加到工作区，
- 请 Copilot 使用它在浏览器中手动测试筛选功能，
- 发布分支并为筛选工作创建拉取请求。

## 什么是 Model Context Protocol（MCP）？

代理模式能够触达编辑器之外时，能力会大幅增强。Model Context Protocol（MCP）正是实现这一点的方式，它为智能体提供了与外部工具和服务通信的标准方法。

![代理模式内部工作以及它如何与上下文、LLM 和工具（包括 MCP 服务器和 VS Code扩展提供的工具）交互的示意图](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI 智能体提供与外部工具和服务通信的方式。借助 MCP，AI 智能体可以实时与外部工具和服务通信，从而使用资源访问最新信息，并使用工具代表你执行操作。

这些工具和资源通过 MCP 服务器访问；MCP 服务器充当 AI 智能体与外部工具和服务之间的桥梁。MCP 服务器负责管理 AI 智能体与外部工具（如现有 API 或 NPM 包等本地工具）之间的通信。每个 MCP 服务器代表一组可供 AI 智能体访问的工具和资源。

常见的现有 MCP 服务器包括：

- **[GitHub MCP 服务器](https://github.com/github/github-mcp-server)**：提供一组用于管理 GitHub 存储库的 API。它允许 AI 智能体创建存储库、更新现有存储库，以及管理 issue 和拉取请求。
- **[Playwright MCP 服务器](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化能力。它允许 AI 智能体导航网页、填写表单和选择按钮。

还有许多可访问不同工具和资源的 MCP 服务器。GitHub 提供 [MCP 注册表](https://github.com/mcp)，以增强生态系统的可发现性并促进贡献。

> [!CAUTION]
> 安全方面，应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前，请仔细审阅源代码、确认发布者，并考虑安全影响。只使用可信的 MCP 服务器，并谨慎授予对敏感资源或操作的访问权限。

## 审阅 MCP 配置

`.vscode/mcp.json`文件配置此 VS Code 工作区中可用的 MCP 服务器。

1. 在 codespace 中打开 `.vscode/mcp.json`。
2. 应能看到已为你配置的 `github`服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

此 `github`条目由项目模板提供，因此上一练习中 Copilot 能读取你的 issue 待办事项。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，无需本地安装；VS Code 会通过 HTTP连接到它，并在 Copilot 首次使用其工具时提示使用 GitHub 进行身份验证。

## 添加 Playwright MCP 服务器

现在添加第二个服务器。[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可控制的浏览器，这正是测试功能所需。

1. 在 `.vscode/mcp.json`中，将 `playwright`条目添加到 `github`旁边，使文件如下所示：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code 会通过运行 `npx @playwright/mcp@latest`在你的机器上启动它。`--headless`标志表示 Playwright 在无可见窗口的情况下运行浏览器，这对于没有桌面的 codespace 是必需的。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright 进行端到端测试，因此 Playwright 所需的浏览器通常已经安装。如果 Copilot 报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

## 启动并信任服务器

VS Code 会**按需**启动 MCP 服务器：第一次需要服务器工具时，VS Code 会启动它并请你确认是否信任。

1. 在 `.vscode/mcp.json`中，`playwright`条目上方会出现 **Start**操作。选择它立即启动服务器，并确认配置正确。
2. 如果 VS Code 询问是否信任服务器，请审阅配置并选择信任，以便服务器启动。

手动启动是可选的；如果跳过该步骤，VS Code 会在下一步 Copilot 首次需要工具时启动服务器，并提示你信任它。

## 测试筛选功能

[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可驱动的真实浏览器。智能体可以打开页面、导航、应用筛选，并向你读取结果，然后总结观察内容，无需亲自逐步操作应用。

其内部基于页面的[无障碍树][playwright-mcp-server]而不是截图。这意味着智能体以按钮、链接、列表项等结构化且带标签的元素进行推理，与辅助技术处理方式相同；一次功能检查也可以作为轻量级无障碍检查。

服务器已连接且应用正在运行后，请 Copilot 运行刚构建的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP 服务器启动浏览器，逐步执行并报告发现。请将摘要与 issue 中的验收标准对照；如果发现问题，请提出后续问题或让它修复代码，再创建拉取请求。

> [!NOTE]
> 此测试要求应用运行在 `http://localhost:4321`。如果已停止开发服务器，请先重新启动，再发送提示。Copilot 首次使用 Playwright MCP 服务器时可能需要下载浏览器；如果报告缺少浏览器，请让它运行 `npx playwright install chromium`并重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能可正常运行后，即可创建拉取请求（PR），供团队审阅。首先发布 `filtering-vscode`分支。

1. 在 codespace 中打开 **Source Control**面板，并审阅 Copilot 所做的更改。
2. 选择 **+**图标暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。

   ![Source Control 面板中所做更改的截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到存储库。

## 创建拉取请求

创建拉取请求的方法有很多，包括通过 github.com 和 GitHub 命令行界面（CLI）。既然已经使用 GitHub Copilot，就让它代为创建 PR！它可以找到相关 issue 并创建与其关联的 PR。

1. 打开 Copilot Chat 面板，选择 **New Chat**开始新会话。
2. 确信智能体下拉菜单中选择了 **Agent**，以便 Copilot 使用 GitHub 工具。
3. 请 Copilot 为你创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据提示选择 **Continue**，允许 Copilot 收集信息并执行操作。首次使用 GitHub 工具时，可能会提示使用 GitHub 验证；按照提示操作。
5. 注意 Copilot 如何搜索 issues、找到正确 issue 并创建 PR。
6. 选择 Copilot 生成的链接审阅拉取请求，但暂时**不要合并**。

## 总结与后续步骤

恭喜！在本练习中，你：

- 了解了 Model Context Protocol（MCP）及 MCP 服务器如何通过新工具扩展 Copilot，
- 将 Playwright MCP 服务器添加到工作区，
- 在交付前使用它在浏览器中手动测试筛选功能，
- 发布分支并为筛选工作创建了拉取请求。

你使用 MCP 服务器*测试*了功能；但 MCP只是扩展 Copilot 的一种方式。下一步，[创建自定义智能体][next-lesson]以简化无障碍审阅等专注任务。

## 资源

- [什么是 MCP，为什么所有人都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP 服务器][playwright-mcp-server]
- [GitHub MCP 服务器][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
