---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]允许你在 GitHub Copilot 中创建专门面向开发工作流中特定任务或领域的 AI 助手。通过在存储库的 `.github/agents` 文件夹中使用 Markdown 文件定义智能体，可以为 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，引导它更有效地执行特定类型的工作。团队可以将专业知识编入可复用的智能体，例如强制遵循 [WCAG][wcag] 合规性的无障碍智能体、遵循安全编码实践的安全智能体，或维持一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents` 文件夹中的 Markdown 文件或全局 `~/.copilot/agents` 中的文件定义。每个文件至少包含带有 `name` 和 `description` 字段的 YAML frontmatter，后接定义智能体行为、专业能力和指令的 Markdown 提示。

### 自定义智能体与智能体技能的区别

自定义智能体与[智能体技能][agent-skills-concept]在逻辑上有一定重叠。两者主要都由 Markdown 文件定义，并用于告诉 AI 如何执行操作。最清晰的区分方式是：**自定义智能体**是执行者，**技能**是工具。

自定义智能体拥有自己的上下文窗口，并可在完成工作时编排技能甚至其他智能体。在本实验中，无障碍自定义智能体会根据无障碍指南审阅和更新站点；执行过程中，它可能调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一的“正确”方式。与任何 AI 应用一样，应通过测试和迭代来找到适合各自环境和场景的方式。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将探索以下自定义智能体相关内容：

- 如何定义自定义智能体。
- 如何向自定义智能体分配任务。

## 场景

Tailspin Toys 臻力于确保其众筹平台对所有用户（无论视觉能力或偏好如何）都可访问。近期用户反馈指出，由于文本和背景颜色之间的对比度不足，部分用户认为当前深色主题难以阅读。为解决这一无障碍问题，设计团队要求实现可由用户开启或关闭的高对比度模式。

由于无障碍性至关重要，你希望尽快完成实现。接下来将使用自定义智能体生成该功能。

## 审阅无障碍自定义智能体

系统已为你创建了一个无障碍自定义智能体。审阅其内容，以了解它将如何指导 Copilot。

返回 codespace，然后审阅无障碍自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中带有 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体要求 frontmatter 中包含 `name` 和 `description`。

3. 然后扫描并审阅后续章节，其中介绍：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍方面的最佳实践。
   - HTML、CSS 和 JavaScript 的代码示例。
   - 常见陷阱和错误列表。

## 创建并分配 issue

任务控制中心是环境中处理所有智能体的中央位置。你可以向 Copilot cloud agent 分配任务、监控任务，甚至重新定向并提供更多指导。下面先分配一个创建高对比度模式的任务。

1. 打开你的存储库。
2. 选择 **issues** 标签页。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择 **Blank issue** 创建新 issue。
5. 将 **Title** 设置为 `Add high contrast mode to website`。
6. 将 **Description** 设置为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。
9. 从自定义智能体列表中选择 **Accessibility agent**。

    ![cloud agent 分配界面，突出显示自定义智能体和无障碍智能体](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台开始处理任务！

## 总结与后续步骤

本课介绍了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是专门面向特定任务和领域的 AI 助手。使用自定义智能体，可以将团队的专业知识和标准编入可复用的智能体，引导 Copilot 更有效地完成特定类型的工作。

你探索了以下概念：

- 如何定义自定义智能体。
- 如何向自定义智能体分配任务。

在 Copilot 着手实现高对比度模式时，现在可以将注意力转向在任务控制中心[监控并引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在组织中准备使用自定义智能体][org-custom-agents]
- [在企业中准备使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot cloud agent][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
