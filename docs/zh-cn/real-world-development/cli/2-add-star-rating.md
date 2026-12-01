---
title: "第 2课 - 添加星级评分：快速入门"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发的浏览器中审阅，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI 并尝试过一次对话，是时候对项目进行第一次修改了。保持改动范围很小：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示它。接下来请智能体将评分呈现出来、审阅更改，并将其作为第一个拉取请求合并。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话。
- 请智能体对项目进行小幅修改。
- 使用 `/diff` 审阅更改。
-运行应用，并在转发的浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，游戏详情页已经显示该评分。但主页上的游戏卡片只显示标题、类别、发行商和描述。作为热身练习，你将让智能体在每张卡片上显示现有评分；这是一项微小且独立的修改，非常适合第一次会话。

## 对话的组成

**对话**是你使用 Copilot CLI 处理任务的工作区。与 Copilot 应用不同，普通的 CLI 对话使用终端当前检出的存储库和 Git 分支，不会创建专用 worktree。保存的对话允许你稍后返回同一讨论，而文件和分支仍是磁盘上普通的 Git 状态。

在对话中，你会看到三类内容：提示词和智能体响应、智能体探索及编辑文件时的工具活动，以及可通过 `/diff` 棡查的更改。

## 开始对话并请求更改

下面开始新的对话来实现功能。

1. 返回 Codespace。
2. 如果之前的终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未打开 Copilot，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new`，然后按 <kbd>Enter</kbd>，确保已开始新会话。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件，并创建必要代码。你现在已经使用 Copilot CLI 添加了一个新功能！

## 审阅差异

所有 AI 生成的更改在合并前都应审阅，即使是小改动也不例外。现在就在 Copilot CLI 中检查更改。

1. 输入 `/diff` 并检查每个已更改的文件。
2. 确认评分存在时游戏卡片会显示数字评分；`starRating` 为 `null` 时会显示 `No rating yet`。
3. 确认测试覆盖了这两种状态。
4. 审阅 Copilot 运行的检查结果，并请它修复所有失败项。
5. 完成审阅后，按 <kbd>Esc</kbd>退出差异屏幕。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性而非确定性，因此具体代码可能会有所不同。应审阅行为，而不是期待唯一一种实现。

## 检查更改

当然，不能只阅读代码就假设它能正常工作。让 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示的评分范围为五分制。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

现在功能已经创建完成，接下来创建拉取请求（PR），将新代码合并到项目中。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择 Copilot CLI 显示的 URL，即可打开 PR。
4. 审阅已更改的文件和检查。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜！你已使用 GitHub Copilot CLI 交付了第一个更改！具体来说，你：

- 在功能分支上开始了一次聚焦的 Copilot 对话。
- 指示智能体对游戏卡片进行小幅修改。
- 使用 `/diff` 审阅更改。
- 在转发的浏览器中运行应用并确认星级评分。
- 创建并合并了第一个拉取请求。

下一步，你将[从筛选 issue 开始，并使用 Plan 和 Autopilot 模式][next-lesson]构建更大功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
