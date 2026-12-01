---
title: "练习 2 - 使用 Copilot Agent Mode 添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用中即使是最简单的更新通常也需要修改多个文件，并执行运行测试等操作。开发者通常要逐一找到所需文件、进行更改、运行测试、调试、发现漏掉的文件、再次更新；工作流程往往如此。

这正是 Copilot Agent Mode 发挥作用的地方。

Copilot Agent Mode 在 IDE 中具备更强的自主性。它的行为类似开发者：先探索现有项目结构、执行必要更新、运行测试等任务，并自动修复发现的错误。下面探索如何使用 Agent Mode 为站点引入新功能。

> [!NOTE]
> 虽然名称相似，agent mode 和 cloud agent 面向两类不同体验。Agent mode 在 IDE 中执行任务，支持快速反馈和交互；cloud agent 是异步工作的结对编程伙伴，像团队成员一样通过 issue 和拉取请求与你交互。

在本练习中，你将了解：

- Copilot Agent Mode 如何探索项目、识别相关文件并协调更改。
- GitHub Copilot Agent Mode 如何跨 UI 和数据层实现新功能。
- 如何在合并代码前审阅 Copilot Agent Mode生成的更改和测试。

## 场景

随着游戏列表不断增长，你希望允许用户按类别和发行商筛选。上一练习已添加发行商 helper，现在将使用 Copilot Agent Mode完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

开始修改前，先探索 Tailspin Toys 网站，以了解其当前功能。

该网站是面向开发者主题桌游的众筹平台，可列出游戏并显示游戏详情。它是一个单一 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM直接在 frontmatter 中查询本地 SQLite 数据库；没有独立后端 API 或客户端 UI 框架。可复用的数据访问 helper 位于 `src/lib/`中，交互使用较小且范围明确的 Astro `<script>`以及标准 DOM API 添加。

### 启动网站

为方便运行网站，项目提供了 `npm run dev`任务，可启动单个 Astro 开发服务器。按照以下步骤在 GitHub Codespace 中运行：

1. 返回 codespace。完成上一练习后，应回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）在 Codespace 中打开新终端。
3. 为筛选工作创建并切换到新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4.运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，应能看到类似下面的横幅，其中包含 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现提示打开 `http://localhost:4321`浏览器窗口的对话框，请选择 **x**关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择终端中的 Astro服务器地址 `http://localhost:4321`，即可打开网站。

> [!NOTE]
> 在 codespace 中选择 Codespace 终端里的 localhost URL，会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向当前承载网站服务器的私有隧道。

### 探索网站

网站运行后，可探索其功能。主要功能包括：

- **首页**：显示带有标题、图片和描述的桌游列表。
- **游戏详情页**：选择游戏后，会进入包含标题、描述、发行商和类别等更多信息的详情页。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下方练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始干净的新对话。模式和模型选择因练习而异；需要时，各步骤会具体说明。

网站初始实现可正常运行，但希望通过新增能力进行增强。先审阅待办事项。在根据模板设置项目时，系统已自动创建 issue 待办事项；请 GitHub Copilot列出这些条目。

1. 从 Chat 视图的智能体下拉菜单中选择 **Agent**。**Agent**智能体可自主规划并实现跨文件更改、运行终端命令并调用工具。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并不表示偏好任何特定模型。编写本工作坊时使用的是 Claude Sonnet 4.5，因此教学中包含该模型。希望收到的代码建议足够一致，以保证良好体验。但由于 LLM具有概率性，收到的建议可能与工作坊中描述的有所不同，这是正常且预期的情况。

> [!NOTE]
> 由于 LLM具有概率性，Copilot可能使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot发送以下提示以询问待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出全部 issue 的命令。
5. 审阅生成的 issue 列表。

注意 Copilot会根据其认为对用户最有用的事项自动确定优先级。

## 审阅指令文件

在让智能体开始生成代码前，最好审阅将用于向 Copilot提供工作上下文的指令文件。此处将利用[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件，其中包含向网站添加功能时应遵循的上下文。

1. 在 codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 注意添加功能时应遵循的总体指导，包括：
   - 架构概览。
   - 组件设计、可测试性和无障碍性原则。
   - 指向不同文件类型专用指令文件的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件可以引用其他指令文件以及项目中的文件。路径相对于指令文件所在位置。这样可以复用内容、把复杂指令拆分为更易管理的小块，并提供示例和模板。

## 实现筛选功能

要完成筛选，应用中至少需要进行三个独立更新：

- 在数据层（`src/lib/`）添加或优化剩余筛选逻辑。
- 为筛选行为添加或更新测试。
- 更新游戏列表页以引入筛选 UI。

此外，合并代码前，测试必须运行且通过。Copilot Agent Mode 可以执行这些任务！下面添加功能。

1. 可以在当前 Copilot 对话中继续，也可以选择 **New Chat**开始新对话。
2. 选择 **Add Context**、**Instructions**，并选择 **ui**指令文件。

   ![选择 UI 指令文件示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确信 Chat 视图的智能体下拉菜单中仍选择了 **Agent**。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确信模型仍选择了 **Claude Sonnet 4.5**。
5. 根据待办事项中的相关 issue，使用以下提示请 Copilot实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot首先探索项目并定位与所需功能相关的文件。应能看到它找到数据层 helper、UI 和测试，然后开始修改文件并运行测试。

   ![Copilot探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot会执行多项任务，例如探索项目、修改文件和运行测试。具体耗时取决于任务和代码库的复杂度。过程中，代码编辑器中可能出现 **Keep**和 **Undo**按钮。Copilot完成后，所有更改都会各有一个 **Keep**或 **Undo**选项，无需在工作进行中逐一选择。

7. 根据 Copilot提示，选择 **Continue**运行测试。

   ![Copilot Chat 窗格询问用户是否运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程可能出现暂停，甚至看到测试失败。这是正常的！Copilot会在代码生成和测试之间反复迭代，直到任务完成且未检测到错误。

   ![Copilot Agent Mode完整聊天会话截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码以检查潜在问题。

> [!CAUTION]
> 请记住，审阅 Copilot 或任何 AI 工具生成的代码始终很重要。

10. 返回正在运行网站的浏览器，探索新功能！
11. 确信一切正常且已审阅代码后，在 Copilot Chat 窗口选择 **Keep**。

## 总结与后续步骤

恭喜！在本练习中，你探索了如何使用 GitHub Copilot Agent Mode为 Tailspin Toys 网站添加新功能。你了解了：

- GitHub Copilot Agent Mode如何跨 UI 和数据层实现新功能。
- Copilot Agent Mode如何探索项目、识别相关文件并协调更改。
- 如何在合并代码前审阅 Copilot Agent Mode生成的更改和测试。

下一步，[使用 Playwright MCP 服务器测试功能][next-lesson]并为它创建拉取请求。

### 奖励探索练习 - 实现分页

随着游戏列表不断增长，将需要启用分页。使用本练习所学技能，请 Copilot更新站点以实现分页。代码注意事项包括：

- 遵循现有最佳实践，包括使用现有指令文件。
- 考虑分页的实现方式，例如允许用户选择页面大小或硬编码页面大小。
- 编写提示时，要为 Copilot提供实现所需的指导。
- 可能需要与 GitHub Copilot反复迭代、请求更改并提供上下文。这是使用 Copilot时的常规流程！

## 资源

- [Copilot Ask、Edit 和 Agent 模式：用途与使用时机][choose-mode]
- [VS Code 中的 Agent Mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
