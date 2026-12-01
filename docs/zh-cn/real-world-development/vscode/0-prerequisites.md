---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要先完成准备工作。你将创建 Tailspin Toys 存储库的副本、启动用于工作的 [codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已正常运行。

## 设置实验存储库

要为即将创建的代码创建存储库副本，请根据[模板][template-repository]创建实例。新实例将包含实验所需的全部文件，后续练习都会使用它。

1. 在新的浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面选择 **Use this template**按钮，以创建自己的存储库副本，然后选择 **Create a new repository**。

    ![使用此模板按钮](../../../_images/ex0-use-template.png)

3. 如果你是在由 GitHub 或 Microsoft 主持的活动中参加本工作坊，请按照导师提供的说明操作。否则，可以在能够访问 GitHub Copilot 的组织中创建新存储库。

    ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建的存储库路径（**组织或用户名/存储库名称**），实验后续步骤会用到该路径。

> [!NOTE]
> **待办事项已准备就绪**
>
> 根据模板创建存储库时，系统会自动创建 GitHub issue 待办事项。整个工作坊都会使用这些 issue，无需自行创建。

## 创建 codespace

接下来使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是一种基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能齐全的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的存储库。
2. 选择绿色的 **Code**按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**标签页，然后选择 **+**按钮创建新的 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

Codespace 的创建过程需要几分钟，但比手动安装全部服务快得多！在此期间，可以探索其他 GitHub Copilot 功能，下一部分会进行介绍。

> [!CAUTION]
> 你将在后续练习中返回此 codespace。暂时请在浏览器标签页中保持其打开状态。

> [!NOTE]
> 本工作坊可在 codespace 或本地[开发容器][dev-containers]中运行。两者都能确保环境已安装顺利运行所需的全部先决条件。如果希望在本地运行，请在 VS Code 中打开克隆的存储库，并在出现提示时选择 **Reopen in Container**；VS Code 会构建与 codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和代理模式

要访问 GitHub Copilot Chat 代理模式，IDE 中需要安装 GitHub Copilot Chat 扩展；如果使用 GitHub Codespace，通常已经安装。

> [!TIP]
> 如果未安装 GitHub Copilot Chat扩展，可从 [Visual Studio Code Marketplace][copilot-chat-extension]安装。也可以打开 VS Code 的扩展视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装扩展后，可能需要通过 GitHub 账户进行身份验证才能启用。

1. 返回 codespace。
2. 如果编辑器右侧没有 Copilot Chat，请选择 codespace 顶部的 **Copilot Chat**图标。
3. 在 Copilot Chat 窗口中输入诸如 "Hello world" 的消息并按 Enter；这会激活 Copilot Chat。
4. 如果尚未完成身份验证，系统会提示登录 GitHub 账户。按照说明完成身份验证。

    ![Copilot Chat 身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 验证完成后，应能看到 Copilot Chat 窗口。

## 总结

恭喜，你已经创建了实验存储库副本！也已开始创建 codespace，开始编写代码时会用到它。

## 下一步

开始让 Copilot 工作。继续学习[练习 1 - 自定义指令][next-lesson]，在其中向 Copilot 传授项目约定。

## 资源

- [GitHub Codespaces 概览][codespaces]
- [通过模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
