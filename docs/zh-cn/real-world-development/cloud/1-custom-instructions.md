---
title: "练习 1 - 自定义指令（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot cloud agent →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应了解相关背景，就应确保该上下文可被访问。[指令文件][instruction-files]正是提供此类指导的方式，因此 Copilot 不仅能理解你希望做*什么*，还能理解你希望*如何*完成。

在本练习中，你将：

- 了解项目级上下文、编码指南和文档标准如何通过存储库自定义指令及按路径限定的指令文件传递给 Copilot，
- 在 `.github/copilot-instructions.md`中添加一项新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 学习路径不同，本练习不会运行前后对比提示；Copilot cloud agent 异步处理 GitHub issues，因此很难实时并排展示影响。审阅本学习路径中的拉取请求时，将看到指令文件对 cloud agent 产出的影响。

## 指令文件

### 场景

作为合格的开发团队，Tailspin Toys 制定了一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应使用 TSDoc 文档注释向代码中添加文档。
- 应在每个文件开头添加注释块，说明文件用途。

通过指令文件，可以确保 Copilot 获得与上述实践一致所需的正确信息。

### 自定义指令

自定义指令允许向 Copilot 提供上下文和偏好，使其更好地理解编码风格和需求。此功能有助于引导 Copilot 给出更相关的建议和代码片段。你可以指定首选编码规范、库，甚至希望在代码中包含的注释类型。可以为整个存储库创建指令，也可以为特定文件类型创建任务级上下文。

指令文件有两类：

- `.github/copilot-instructions.md`：为存储库的**每个**请求发送给 Copilot 的单一指令文件。此文件应包含项目级信息，适用于大多数发给 Copilot 的聊天或 CLI 请求，例如技术栈、构建内容概览、最佳实践和其他全局指导。
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型创建，用于提供特定语言（如 TypeScript 或 Astro）或创建 UI 组件、编写一组新单元测试等任务的指南。

> [!NOTE]
> 在 IDE 中工作时，指令文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一编辑建议。
>
> 生成代码时，Copilot Chat、Copilot CLI 和 Copilot cloud agent 都会使用存储库级指令及带有 `applyTo` frontmatter 的 `*.instructions.md`文件。
>
> 最后，Copilot 还[支持使用其他标准的指令文件][custom-instructions-support]，包括 `AGENTS.md`和 `CLAUDE.md`文件。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出本工作坊范围，但示例项目展示了典型方法。总体而言：

- 将 `copilot-instructions.md`中的指令集中于项目级指导，例如构建内容说明、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体指令。
- 使用自然语言，保持指导清晰，并提供代码应当与不应当呈现的示例。

创建指令文件没有唯一方式，就像使用 AI 没有唯一方式一样。通过实验，你会找到最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应拥有完善的指令文件集合。探索本项目时，你会发现诸如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]等任务的指令文件。
>
> Copilot 也能帮助生成指令文件。不同界面会采用不同方式（例如 VS Code 中的**配置聊天 → 生成智能体指令**，或 Copilot CLI 中的 `/init`）；相关课程会在适当位置说明。
>
> 正在寻找模板或起点？探索 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索本项目中的自定义指令文件

花一点时间阅读此存储库提供的指令文件：一个核心 `copilot-instructions.md`以及用于各种任务的 `*.instructions.md`集合。在编辑器或 GitHub Web UI 中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，注意项目简述以及 **Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**等章节。在 **Code standards**下，注意嵌套的 **GitHub Actions Workflows**指南。这些适用于与 Copilot 的所有交互。
3. 打开 `.github/instructions`文件夹并浏览。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段：它设置相对于存储库根目录的 glob，用于确定指令适用哪些文件。例如，任何 TypeScript 测试文件（如匹配 `**/*.test.ts`）都会匹配。
5. 注意该文件中针对本项目创建单元测试的具体指令。
6. 最后，打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意指向其他指令文件（如 `unit-tests.instructions.md`）以及项目中现有文件的链接。这使大型指令集可以拆分为较小的可复用文件，并让 Copilot 在生成代码时参考示例。（其中的路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**章节记录了项目的编码标准，但尚未要求在代码中添加文档。接下来的步骤中，你将添加 TSDoc 文档注释和文件注释头的规则。

## 添加新的存储库标准

下一步是本课程中唯一需要编辑的操作：添加一项项目级规则，要求通过 TSDoc 文档注释和文件级注释头在代码中记录文档。cloud agent 在后续学习路径中处理你分配的 issue 时会遵循此规则。

编辑前，先创建工作分支（cloud agent 会从 issue 指向的分支读取指令，但仍应整洁地提交编辑）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前文所述，`.github/copilot-instructions.md`用于向 Copilot 提供项目级信息。确保文档化存储库编码标准，以改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**章节，通常位于第 27 行附近。注意它记录了项目编码标准，但尚未规定代码内文档，这也是生成的 helper 缺少文档注释的原因。
3. 在现有标准正下方添加以下 Markdown，指示 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 如前一课所见，可在存储库级使用 `.github/copilot-instructions.md`提供全局指导，也可使用 `*.instructions.md`为特定语言、文件类型或任务提供指导。刚添加的文档注释规则属于项目级标准，因此应放在存储库级文件中。

## 提交、推送并合并指令更新

cloud agent 会从 issue 指向的分支读取指令文件。当你在下一练习中向 Copilot 分配 issue 时，Copilot 将从 `main`创建分支，因此指令更改必须进入 `main`才能被 cloud agent 读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud`到 `main`的拉取请求并合并。随后 cloud agent 在处理下一练习中分配的 issue 时会读取这些指令。

> [!TIP]
> 如果希望本工作坊直接在 `main`上工作，可以跳过分支，直接提交到 `main`。保留分支步骤，是为了让工作坊贴近真实项目的处理方式。

## 总结与后续步骤

你了解了 Copilot 如何从指令文件获取上下文，并在 `.github/copilot-instructions.md`中添加了新的存储库级标准。本学习路径其余拉取请求中会看到该标准发挥作用。

下一步，[向 Copilot cloud agent 分配第一个 issue][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot - 指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
