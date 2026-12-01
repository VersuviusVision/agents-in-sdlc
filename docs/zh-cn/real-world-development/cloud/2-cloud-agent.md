---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

可能几乎没有组织不受技术债务困扰，例如未解决的安全问题、需要更新的旧代码，或因没有时间实施而长期搁置在待办事项中的功能请求。GitHub Copilot cloud agent 能执行更新代码、添加功能等任务，而且完全采用自主方式。智能体完成工作后，会生成可供人类开发者审阅的草稿 PR，以便开发者卸下繁琐任务、加快开发进程，并专注于更宏观的事项。

你将通过 Copilot cloud agent 探索以下内容：

- 自定义用于生成代码的环境。
- 确保操作安全执行。
- 明确界定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些希望解决的技术债务。最初受聘创建第一版站点的承包商留下了不理想的文档，甚至完全没有文档。作为第一步，团队希望为应用中所有导出函数添加 TSDoc 文档注释。

此外，设计团队希望改善游戏发现体验，希望每个游戏详情页都显示相关游戏，即同类别的其他作品，以便用户继续浏览。团队尚不需要完善实现，只希望得到可用于 UX 验收测试的可用版本。这是当前阻碍，但还有其他优先级更高的 issue。

这些任务都很容易被推后，适合分配给 Copilot cloud agent。Copilot cloud agent 会异步处理，让开发者专注于其他任务；完成后再回来审阅 Copilot 的工作并确认一切符合预期。

## 介绍 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以在后台执行任务，方式与人类开发者类似。它也可以像与人类协作一样，通过多种方式工作，包括[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始任务。可在运行中或完成后深入查看 Copilot 会话。准备好供你审阅解决方案时，它会在拉取请求中标记你！

## 明确界定指令的重要性

GitHub Copilot 并不神奇；你无法跳过思考环节。即使看似直接的操作，深入后也可能包含复杂性，因此请[谨慎界定分配给 Copilot cloud agent 的任务][cloud-agent-best-practices]。把它当作 AI结对编程伙伴：分阶段工作、学习、实验并持续调整。生成式 AI 的加入不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令及其对 Copilot 的指导作用。如果已完成自定义指令实践，应已看到 `.github/copilot-instructions.md`的作用；如果尚未完成，现在是快速了解它的好时机。在向 Copilot cloud agent 分配工作前，只读查看此存储库已有的指令文件，以便稍后识别其效果。

在存储库的 GitHub Web UI 或已运行的 codespace 中打开以下文件：

- `.github/copilot-instructions.md` - 审阅 **Code standards**章节，特别是 TypeScript 约定和 TSDoc 文档注释的要求。
- `.github/instructions/unit-tests.instructions.md` - 注意其中的 `applyTo`frontmatter，它将指令限定在 `**/*.test.ts`文件。

下一节将 `Code lacks documentation`issue 分配给 cloud agent 时，请留意生成的拉取请求中的 TSDoc 文档注释、TypeScript约定和注释头；这些来源于上述指令文件。后续练习审阅 PR 时会再次说明。

## 为 Copilot cloud agent 设置开发环境

无论参与者是谁，创建代码通常都需要特定环境和运行设置脚本，以确保环境状态良好。将任务分配给以类似软件工程师方式工作的 Copilot 时同样如此。

cloud agent 在工作时使用 [GitHub Actions][github-actions]作为环境。可创建[专用设置工作流][setup-workflow]来自定义环境，该工作流配置在 `.github/workflows/copilot-setup-steps.yml`中，并在 Copilot 开始工作前运行。这样它就能访问所需开发工具和依赖项。实验已预先完成这些配置，以保证工作坊流程顺畅：

```yaml
name: "Copilot Setup Steps"

# 允许从存储库的“Actions”标签页测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

它看起来与其他 GitHub 工作流文件相似，但有几个关键点：

- 它包含一个名为 `copilot-setup-steps`的单一作业。Copilot 开始处理拉取请求前，该作业会在 GitHub Actions 中执行。
- `workflow_dispatch`触发器允许从存储库的 **Actions**标签页手动运行工作流，便于测试工作流是否成功，而无需等待 Copilot运行。

## 添加文档

人人都理解文档的重要性，但多数项目要么文档过时，要么完全缺少文档。这类技术债务常常得不到处理，会降低生产力、增加代码维护难度，并让新开发者更难融入团队。幸运的是，Copilot 擅长创建文档，这正是适合交给 Copilot cloud agent 的 issue。它会在后台生成所需文档，后续练习再回来审阅成果。

1. 在新的浏览器标签页中打开 github.com 上的存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**打开新建 issue 对话框。
4. 选择 **Blank issue**创建新 issue。
5. 将 **Title**设置为 `Code lacks documentation`。
6. 将 **Description**设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create**创建 issue。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests**标签页。
11. 打开标题类似于 `[WIP]: Code lacks documentation`的新生成 PR。如果列表中没有新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，应能看到 Copilot 已创建待办事项列表。

> [!NOTE]
> Copilot 在 PR 中的待办事项可能需要几分钟才出现。Copilot 会创建环境（运行上述工作流）、分析项目并确定解决问题的最佳方法。

13. 审阅列表及待执行任务。
14. 向下滚动拉取请求时间线，应能看到 Copilot 已开始处理 issue 的更新。
15. 选择 **View session**按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 如果没有看到更新后的状态，可能需要刷新窗口。

16. 注意可以滚动查看实时会话以及 Copilot 如何解决问题，包括探索代码、理解状态、暂停思考并确定方案、创建代码。

该过程可能需要几分钟。Copilot cloud agent 的主要目标之一是异步执行任务，让你专注于其他工作。接下来，将利用这一特性，同时向 Copilot cloud agent 分配另一项任务，并着手编写代码为应用添加功能。

## 为游戏详情页添加相关游戏部分

如前所述，Copilot cloud agent 的一大优势是能够分工：你处理一组任务时，它处理另一组任务。为设计团队添加相关游戏部分可能不需很久，但节省的时间可用于其他任务。下面将任务分配给 Copilot cloud agent！

1. 返回 github.com 上的存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**打开新建 issue 对话框。
4. 选择 **Blank issue**使用空白模板。
5. 将 **Title**设置为：`Show related games on the game details page`
6. 将 **Description**设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create**创建 issue。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

  ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

片刻后，应能在 issue 的第一条评论中看到一组眼睛表情 👀，表示 Copilot 正在工作！

![Copilot 用眼睛表情表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正在认真处理第二项请求！Copilot cloud agent 的工作方式类似软件工程师，因此无需持续监控，只需完成后审阅。现在将注意力转向创建和使用自定义智能体。

## 总结与后续步骤

本课介绍了 [GitHub Copilot cloud agent][copilot-agents]。使用 cloud agent，可以将 issue 异步分配给 Copilot，使其处理技术债务、创建新功能或协助将代码迁移到其他框架。

你探索了以下概念：

- 自定义用于生成代码的环境。
- 确保操作安全执行。
- 明确界定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

cloud agent 在后台认真工作，现在可以将注意力转向创建和使用自定义智能体。[Copilot cloud agent 也可使用 MCP 服务器][cloud-agent-mcp]，并能获得之前课程探索过的自定义指令。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub issues 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
