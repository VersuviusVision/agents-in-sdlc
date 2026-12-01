---
title: "第 3课 - 智能体模式：计划和自动驾驶"
description: "使用 Plan 确定方案，用 Autopilot 根据 issue 构建筛选功能，再用 Interactive 模式审阅结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们先向项目添加了一个小功能，但较大的更改需要更完善的流程。幸运的是，GitHub Copilot CLI 可以融入组织现有的工作流程，确保我们以正确方式构建正确的内容。这是若干课中的第一课，你将遵循典型的智能体驱动开发流程：先使用 issue 生成新功能，再确保代码有效、功能符合预期，最终成功合并到项目中。

> [!NOTE]
> 在完整的功能工作流中，你将始终使用同一个对话和分支。通常，不同文件类型会使用不同分支或 PR，但为了专注于核心概念，本工作坊采用精简方式。

在本课中，你将：

- 从 GitHub issue 开始新的 Copilot 对话。
- 在 Plan 模式中确定需求。
- 使用 Autopilot 模式实现新功能。
- 审阅代码。
- 在转发的浏览器中手动验证功能。

继续实现该功能时，你会更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并创建功能 PR。

## 场景

Tailspin Toys 的目录不断扩大，访客需要按类别和发行商筛选游戏。待办 issue 描述了该功能，但类别组合等细节在编码前需要达成一致。使用 Plan 模式解决这些决策，再通过 Autopilot 授权进行有界实现。

## 背景

把 AI 编码智能体引入开发流程不会改变软件开发的基本原则；如果说有影响，只会使这些原则更加重要！大多数开发者遵循如下流程：

1. 从描述待办工作的 issue 开始。
2. 制定需要构建的计划。
3. 构建并审阅代码。
4.运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7.代码审阅完成且持续集成成功后，合并代码。

> [!NOTE]
> 具体步骤会因团队和组织而异，但大多是上述主题的变体。

坚持这种标准流程，可以确保 AI 生成的代码符合既定需求，并像手写代码一样经过相同的验证过程。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **Interactive**：你和智能体共同工作。智能体会建议更改，并在继续前等待你的输入。
- **Plan**：智能体先创建计划，且不能编辑项目文件。
- **Autopilot**：智能体自主工作，编写代码、运行测试并迭代，直到任务完成。

先进入 Plan 模式，审阅计划，再使用 Autopilot 实现。

## 从 issue 开始

开始筛选工作前，请返回 Codespace，确保存储库和终端已准备就绪。

1. 返回 Codespace。如果 Codespace 已停止，请先重启再继续。
2. 确信星级评分 PR 已合并。
3. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues** 标签页。
7. 按 <kbd>A</kbd>显示全部 issues。
8. 使用方向键高亮标题为 **Allow users to filter games by category and publisher** 的 issue。
9. 按 <kbd>C</kbd>将 issue 添加到提示，并返回 **Session** 标签页。

注意提示现在以 `#7`（或相近编号）开头。`#`允许将 GitHub 上的 issue 或拉取请求（PR）纳入上下文。

## 规划筛选功能

规划阶段让你有机会在交给 Copilot 前确定实现功能或执行任务的方法。对于任何复杂任务，花一点时间规划通常都是好主意。下面切换到计划模式，请 Copilot 创建计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在前一步添加的 issue 引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 开始构建计划！它会先探索项目，再确定最佳方案。

3. 过程中，Copilot 可能会询问筛选功能应如何工作。根据你的偏好回答；这里没有唯一正确答案！
4.计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动以审阅计划。
6. 如果计划的某些部分与你的决策不符，请请 Copilot 修改。

## 批准自动驾驶

计划已编写并审阅完成，现在可以实现它！使用 Autopilot，让 Copilot 开始工作。

Autopilot 会允许 Copilot 反复迭代问题，直到它认为任务已完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或选择已安装版本中名称相近的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能会立即开始实现，因此先审阅计划。如果 Copilot 报告缺少依赖或端口冲突，应先解决设置问题，再将检查视为完成。

## 审阅并验证实现

代码生成后，在合并前必须像审阅其他代码一样审阅它。下面同时审阅代码并运行站点，以确保一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与 issue 以及规划期间作出的决策进行比较。
4.代码审阅完成后，按 <kbd>Esc</kbd>退出差异视图。
5. 审阅项目检查的输出，并请 Copilot 修复所有失败项。

## 探索新功能

代码看起来不错，但能否运行？与之前一样启动应用，并通过 Codespaces 转发端口打开站点。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试类别筛选、发行商筛选，以及规划中约定的组合。
4. 确认重置行为和空结果行为符合 issue 和你的决策。
5. 返回 Codespace，并请 Copilot 停止其启动的开发服务器。

## 总结与后续步骤

你使用了不同的对话模式构建并审阅功能。在本课中，你：

- 从 GitHub issue 开始了新的 Copilot 对话。
- 在 Plan 模式中确定了需求。
- 使用 Autopilot 模式实现了新功能。
- 审阅了代码。
- 在转发的浏览器中手动验证了功能。

下一步，[使用自定义指令][next-lesson]深入了解代码如何遵循文档化实践。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 呍令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
