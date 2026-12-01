---
title: "练习 5：迭代审阅 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审阅工作成果

在本实验中，你已与 GitHub Copilot 共同完成若干项工作，重点是改善用户体验并添加功能。你要求 Copilot 为代码添加文档，为设计团队构建相关游戏功能，以及实现高对比度和浅色模式切换等无障碍功能。下面审阅代码更改，并在必要时向 Copilot 提供反馈以改进工作。

### 场景

正如多次强调的那样，软件设计和 DevOps 的基本原则不会因生成式 AI 的加入而改变。始终应审阅生成的代码，并遵循常规 DevOps 流程。现在，在向团队其余成员开放审阅前，先审阅 GitHub Copilot 针对文档、相关游戏功能和无障碍功能提出的建议。

## 安全与 GitHub Copilot cloud agent

由于 Copilot cloud agent 异步且无人监督地执行任务，它采用了若干安全约束，以确保安全性，包括：

- Copilot 对存储库只有读取权限，只能向将用于代码的分支写入。
- cloud agent 在 GitHub Actions 内运行，并创建独立的临时环境。
- 所有 GitHub Actions 工作流都需要人工批准后才能运行。
- [默认限制对外部资源的访问](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审阅生成的文档

先探索 GitHub Copilot cloud agent 创建的第一个拉取请求（PR），即为代码添加文档。可使用 GitHub.com 的标准 PR 界面完成。

> [!NOTE]
> 浏览 PR 时可能看到 GitHub Copilot 被防火墙阻止的警告。这是**正常情况**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如有需要，可[自定义或禁用 Copilot cloud agent 防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation**或更完善名称的拉取请求。

> [!NOTE]
> 如果 Copilot仍在处理任务，拉取请求会包含 **[WIP]**标记。这时请等待 Copilot 完成工作；该过程可能需要几分钟，可利用时间休息或回顾已学内容。

4. 拉取请求准备就绪后，选择 **Files changed**标签页并审阅更改。

    ![Files changed 标签页](../../../_images/shared-pr-files-changed.png)

5. 浏览新更新的代码，其中包括新创建的 TSDoc 文档注释和其他文档。具体更改会因情况而异。

    检查时，注意 TSDoc 文档注释、TypeScript 约定和注释头。这些来自练习 2 开头审阅的自定义指令文件。

6. 如果更新无误，返回 **Conversation**标签页并向下滚动。
7. 应能看到某些工作流正在等待批准的提示。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流会在拉取请求的检查部分排队。如无异常，应能看到单个 Astro 应用的项目检查通过；该过程可能需要几分钟。

## 向 GitHub Copilot 请求修改

与 PR 中的 Copilot 协作不是单向过程。你可以像标记团队其他成员一样，在 PR 或代码行内评论中标记 Copilot。Copilot 会看到这些评论并触发新会话来处理。由于结果具有非确定性，无法提供固定的修改措辞。可请求 Copilot 更新的示例包括：

- 在每个代码文件顶部添加说明用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用结构。

1. 添加请求更改生成文档的评论，并像标记普通用户一样标记 **@copilot**。可使用上述建议之一，也可以提出其他希望看到的文档改进。
2. 选择 **View Session**观察 Copilot执行工作。注意 Copilot 会启动新会话进行更新。
3. 可选择 **Back to pull request**返回拉取请求。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，应能在拉取请求中看到新提交。
5. 选择 **Files changed**标签页审阅更改。

可以持续迭代到满意为止。满意后，可将 PR 从草稿转为可审阅状态，并合并到主分支。

![将 PR 转为可审阅](../../../_images/ex7-ready-for-review.png)

## 审阅相关游戏功能

返回 Copilot 为解决游戏详情页显示相关游戏 issue 而生成的 PR。

1. 在 GitHub.com 上返回存储库。
2. 选择 **Pull Requests**标签页。
3. 选择标题类似于 **Show related games on the game details page**或更完善名称的 PR。
4. 选择 **Files changed**标签页审阅生成的代码。
5. 更新无误后，返回 **Conversation**标签页并向下滚动。
6. 应能看到某些工作流正在等待批准。
7. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8. 工作流会排入拉取请求的检查部分。如无异常，应能看到单个 Astro 应用的项目检查通过；该过程可能需要几分钟。
9. **可选：**可在 Codespace 中切换到此分支，手动测试相关游戏功能。打开终端并运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，可以与 Copilot cloud agent 迭代请求更新。例如，可以请求调整相关游戏数量，或确保添加注释头和 TSDoc 文档注释（请记住，分配该任务时你尚未更新自定义指令！）。与之前一样，可在 **Conversation**标签页添加评论提出请求，Copilot 会启动新会话处理。

## 审阅无障碍功能

最后，审阅使用自定义无障碍智能体实现的无障碍功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 在任务控制中心请求的浅色模式。

1. 在 GitHub.com 上返回存储库。
2. 选择 **Pull Requests**标签页。
3. 选择标题类似于 **Add high contrast mode to website**或更完善名称的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会包含 **[WIP]**标记。这时请等待 Copilot 完成工作；该过程可能需要几分钟。

4. 选择 **Files changed**标签页审阅生成的代码。
5. 审阅实现时，重点关注：
   - 用于切换模式的切换控件
   - 使用本地存储持久保存用户偏好
   - 高对比度和浅色模式的 CSS 或样式更改
   - 无障碍属性（ARIA 标签、键盘导航等）
   - 管理模式切换的 JavaScript/TypeScript代码

6. 更新无误后，返回 **Conversation**标签页并向下滚动。
7. 应能看到某些工作流正在等待批准。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流会排入拉取请求的检查部分。如无异常，应能看到项目检查通过；该过程可能需要几分钟。
10. **可选：**可在 Codespace 中切换到此分支，手动测试无障碍功能。打开终端并运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确认它们符合预期且跨页面重新加载后仍可保持。

请注意，自定义无障碍智能体如何指导 Copilot 遵循无障碍最佳实践实现这些功能。如果发现无障碍问题或改进空间，可像之前的 PR 一样，在评论中标记 **@copilot**请求更新。

## 可选练习 - 继续委派

当你可以把真实待办事项交给 cloud agent 并将注意力转向其他工作时，它会发挥最大效用。可向存储库再创建一些 issue 并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问 helper 添加输入验证和错误处理。

## 总结

你已完成 Cloud agent 学习路径。在这些课程中，你：

- **检查了此存储库提供的自定义指令文件**，以便稍后观察它们在 cloud agent 输出中的效果。
- **将 issue 分配给 Copilot cloud agent**，并观察它异步设置环境、规划并执行。
- **创建并使用了无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为任务控制中心**，监控并引导进行中的无障碍会话。
- **审阅并迭代 cloud agent 的拉取请求**，通过标记 `@copilot`请求修改并批准工作流。

## 审阅与后续步骤

你已完成 Cloud agent 学习路径。如果希望继续探索，其他学习路径可以补充你在这里练习的内容：

- 🖥️ **[VS Code 学习路径](../../vscode/)** - 直接在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 学习路径](../../cli/)** - 在终端中使用 Plan 和 Autopilot 模式、智能体技能、QA 自定义智能体、Playwright MCP 和 Agent Merge，交付两项已审阅的更改，并可通过可选 `/delegate`桥接回 cloud agent。

在自己的存储库中，可以尝试以下后续任务：

- 将重构或测试覆盖率 issue 分配给 cloud agent。
- 为其他领域创建自定义智能体。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub issues 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent 防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
