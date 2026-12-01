---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]允许你创建专门面向开发工作流中特定任务或领域的 AI 助手。通过在存储库的 `.github/agents`文件夹中使用 Markdown 文件定义智能体，可以为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，引导它更有效地执行特定工作。团队可以将专业知识编入可复用智能体，例如强制遵循 [WCAG][wcag] 合规性的无障碍智能体、遵循安全编码实践的安全智能体，或维持一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents`文件夹中的 Markdown 文件，或全局 `~/.copilot/agents`中的文件定义。每个文件都有至少包含 `name`和 `description`字段的 YAML frontmatter，后接定义智能体行为、专业能力和指令的 Markdown 提示。

### 自定义智能体与智能体技能

自定义智能体与[智能体技能][agent-skills-concept]在逻辑上有所重叠。两者主要都通过 Markdown 文件定义，并告诉 AI 如何执行操作。最清晰的区分是：**自定义智能体**是执行者，**技能**是工具。

自定义智能体拥有自己的上下文窗口，并可在完成工作时编排技能甚至其他智能体。在本实验中，无障碍自定义智能体会根据无障碍指南审阅并更新站点；执行过程中，它可能调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一的“正确”方式。与任何 AI 应用一样，应通过测试和迭代找到适合各自环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于确保所有用户（无论视觉能力或偏好如何）都能访问其众筹平台。近期用户反馈指出，文本与背景颜色之间的对比度不足，导致部分用户认为当前深色主题难以阅读。为解决这一无障碍问题，设计团队要求实现可由用户开启或关闭的高对比度模式。

由于无障碍性至关重要，你希望尽快完成实现。接下来将使用自定义智能体生成该功能。

在本练习中，你将：

- 审阅现有的无障碍自定义智能体。
- 在 Copilot Chat 中使用无障碍智能体实现高对比度模式。

## 审阅无障碍自定义智能体

系统已为你创建了一个无障碍自定义智能体。审阅其内容，以了解它将如何指导 Copilot。

返回 codespace，打开终端，并从 `main`创建一个新的无障碍工作分支（将练习 3 的筛选 PR 与此工作分开）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中带有 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体要求 frontmatter 中包含 `name`和 `description`。

3. 扫描并审阅后续章节，其中包含：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍方面的最佳实践。
   - HTML、CSS 和 JavaScript 代码示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat 中使用自定义智能体

VS Code 会在 Copilot Chat 底部的智能体下拉菜单中展示 `.github/agents`中定义的每个自定义智能体。你可以选择一个自定义智能体，使聊天会话遵循该智能体的指令和工具。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下方练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始新对话。模式和模型选择因练习而异；需要时，各步骤会具体说明。

1. 如果尚未选择，请从 Chat 视图的智能体下拉菜单中选择 **Agent**。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 在聊天视图底部选择智能体下拉菜单（其中显示当前智能体，默认是 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍智能体发送以下提示：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 开始工作：探索代码库、提出更改并编辑项目文件。每项编辑都会以内联形式出现在聊天中，并附带文件路径和可审阅的差异。
6. 编辑落地时，**Files changed**指示器会更新，以便查看智能体修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会实际修改存储库，例如编辑 Astro 组件、CSS 和相关测试。

下一练习会审阅并引导这项进行中的工作。

## 总结与后续步骤

本课介绍了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是专门面向特定任务和领域的 AI 助手。使用自定义智能体，可以将团队的专业知识和标准编入可复用智能体，引导 Copilot 更有效地完成特定工作。

你探索了以下概念：

- 如何定义自定义智能体。
- 如何在 Copilot Chat 代理模式中使用自定义智能体。

下一步，[监控并引导智能体的工作][next-lesson]：在更改发生时审阅，并为同一个会话添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot 中的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
