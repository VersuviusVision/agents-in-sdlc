---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在最近几节练习中，你要求 Copilot cloud agent 承担了三项独立任务，分别用于改善用户体验和添加功能。虽然 cloud agent 可异步且自主运行，但监控这些任务仍然很重要。

GitHub.com 上的[智能体页面][agents-page]等工具可用于管理分配给 cloud agent 的任务。在这个任务控制中心中，可以查看包含开放拉取请求（PR）的所有智能体任务，探索其执行操作，甚至引导进行中的会话以提供指导。

在本课中，你将：

- 浏览智能体页面以监控 cloud agent任务。
- 引导进行中的会话以请求更多功能。

## 场景

分配智能体创建高对比度模式后，团队认为同时添加浅色模式也很合适。既然正在更新站点样式并添加切换功能，将这项功能纳入范围是顺理成章的。你需要引导智能体的工作，使其同时添加浅色模式和高对比度模式。

## 审阅 Copilot cloud agent 任务

查看分配给 Copilot cloud agent 的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 注意主窗格和左侧窗格中的任务列表。你应能看到已分配给 Copilot 的任务，包括：
    - 更新代码库文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务。审阅 Copilot 已执行的任务，可能包括：
    - 从存储库检出代码。
    - 为 Copilot 创建环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各个步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 工作的状态和采用的方法而有所不同。

4. 还要注意右侧出现的拉取请求（PR）窗格。借助该窗格，可以查看 PR 和已更改的文件，以进行更多监控。

## 引导 cloud agent

既然已经看到哪些任务处于活动状态，接下来请求 Copilot 在处理高对比度模式时同时包含浅色模式切换。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而有所不同。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它表示已完成设置并开始工作。当看到类似下面的消息时，说明工作已开始。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的 cloud agent任务和突出显示的引导进行中会话对话框截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认提示，并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 将继续处理更新后的任务！发送消息后，它会在完成当时正在执行的步骤后，把新请求纳入工作流程。

与之前一样，该过程需要几分钟；正好可以暂停并回顾迄今为止所学和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot cloud agent任务的中央中心。借助这个任务控制中心，可以跟踪所有进行中和已完成的任务，审阅正在执行的工作，甚至重新定向进行中的任务以调整范围或提供更多指导。

你探索了以下概念：

- 使用任务控制中心和智能体页面监控 cloud agent任务。
- 重新引导进行中的会话以请求更多功能。

Copilot 已完成无障碍功能的工作，现在可以将注意力转向[迭代审阅 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
