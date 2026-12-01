---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot 置于代理模式后，它会自主探索代码库、提出更改、编辑文件并运行命令。由于这些操作实时发生在你的机器上，VS Code 中的 Copilot Chat 会实时展示每次工具调用和文件编辑。你可以在行内审阅每个差异、接受或拒绝单项更改，也可以通过后续提示引导对话，无需离开编辑器即可优化或扩展工作。

在本练习中，你将：

- 实时监控无障碍智能体的工作。
- 审阅并接受建议的文件编辑。
- 在会话中引导智能体添加浅色模式切换，并与高对比度模式并存。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了额外请求：他们希望增加浅色模式切换，以便觉得默认主题过暗的用户使用。无需从头开始新对话，可直接引导现有会话扩展工作。

## 监控 Copilot 的进度

Copilot Chat 视图会展示智能体执行的每一步，包括读取的文件、运行的命令和提出的编辑。每项文件编辑都会以内联差异以及 **Keep** / **Undo** 控件出现在聊天中。

1. 返回练习 4 的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天以查看每次工具调用。你会看到文件读取、文件编辑以及它请求运行的终端命令。
3. 智能体提出文件编辑时，会以内联形式显示差异：
    - 选择 **Keep**接受更改。
    - 选择 **Undo**撤销更改，让智能体重新尝试。
4. 也可打开聊天顶部的 **Files changed**指示器，查看本次会话中智能体修改的完整工作集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式实现。应能看到一条总结所做更改的最终消息。

## 引导智能体添加浅色模式

高对比度模式已就位，现在扩展同一对话以添加浅色模式切换。由于继续使用同一聊天会话，智能体会保留此前工作中的上下文，包括已修改的组件、采用的样式方法和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会从中断处继续，检查已有更改，并为浅色模式提出新增内容。
3. 像审阅高对比度模式一样审阅每项新增编辑，使用 **Keep**或 **Undo**处理每个差异。
4. 如果智能体朝不希望的方向工作（例如试图以不合适的方式重构切换 UI），可使用聊天输入框旁的 **Stop**按钮停止，然后发送澄清性的后续消息。

> [!TIP]
> 引导进行中的会话比重新开始更快。可用后续提示请求调整（“简化 CSS — 使用 CSS 变量，而不是复制选择器”）、纠正方向（“不要添加第三个切换控件，把浅色模式集成到现有设置面板中”），或扩展范围（“也为两个切换控件添加键盘快捷键”）。

## 审阅工作集

提交工作前，快速检查智能体涉及的全部内容。

1. 在 VS Code 中打开 **Source Control**视图。
2. 审阅完整的已更改文件列表。应能看到 Astro 组件、样式及相关测试的更新。
3. 打开几个已更改文件并逐一检查差异。确认其中体现了自定义智能体的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML，以及通过本地存储持久保存。
4. 满意后，在 Source Control 面板中暂存并提交更改；将在[下一课][next-lesson]中发布它们。

## 总结与后续步骤

你使用 Copilot Chat 代理模式监控并引导进行了中的会话：在每项文件编辑落地时审阅，接受或拒绝更改，并发送后续提示在不丢失上下文的情况下扩展工作。

在本课中，你：

- 实时监控了智能体的工作。
- 接受和拒绝了单项文件编辑。
- 使用后续提示在会话进行中引导智能体。

下一课会将无障碍工作发布为拉取请求，并审阅本地自定义智能体在整个实验中产生的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用代理模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
