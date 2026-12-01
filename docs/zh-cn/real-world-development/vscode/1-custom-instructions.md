---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：代理模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应了解相关背景，就应确保该上下文可被访问。向 Copilot 共享特定上下文的方法有很多，其中最重要的是[指令文件][instruction-files]，它用于说明代码生成应遵循的指导。

在本练习中，你将：

- 了解项目级上下文、编码指南和文档标准如何通过存储库自定义指令及按路径限定的指令文件传递给 Copilot，
- 在现有指令下为筛选功能生成第一个数据切片（发行商 helper），
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准，
- 重新运行相同提示并观察生成的代码采用新标准，
- 将指令更新和筛选切片提交到 `main`，使下一练习可使用更新后的指导。

> [!CAUTION]
> 生成的代码可能与部分既定标准不一致。Copilot具有非确定性。本练习的重点是观察更新指令后行为的变化趋势，而不是要求逐字符匹配输出。

## 指令文件

### 场景

作为合格的开发团队，Tailspin Toys 制定了一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应使用 TSDoc 文档注释向代码添加文档。
- 应在每个文件开头添加注释块，说明文件用途。

通过指令文件，可确保 Copilot 获得与上述实践一致所需的正确信息。

### 自定义指令

自定义指令允许向 Copilot 提供上下文和偏好，使它更好地理解编码风格和需求。此功能可帮助 Copilot 给出更相关的建议和代码片段。你可以指定首选编码规范、库，甚至希望在代码中包含的注释类型。可以为整个存储库创建指令，也可以为特定文件类型创建任务级上下文。

指令文件有两类：

- `.github/copilot-instructions.md`：向 Copilot 的**每个**存储库请求发送的单一指令文件。此文件应包含项目级信息，例如技术栈、构建内容概览、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可为特定任务或文件类型创建，用于提供特定语言（如 TypeScript 或 Astro）或创建 UI 组件、编写一组新单元测试等任务的指南。

> [!NOTE]
> 在 IDE 中工作时，指令文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一编辑建议。
>
> 生成代码时，Copilot Chat、Copilot CLI 和 Copilot cloud agent 都会使用存储库级指令及带有 `applyTo`frontmatter 的 `*.instructions.md`文件。
>
> 最后，Copilot[支持使用其他标准的指令文件][custom-instructions-support]，包括 `AGENTS.md`和 `CLAUDE.md`文件。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出本工作坊范围，但示例项目展示了典型方法。总体而言：

- 将 `copilot-instructions.md`中的指令集中于项目级指导，例如构建内容说明、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro组件、数据层）或特定任务提供具体指令。
- 使用自然语言，保持指导清晰，并提供代码应当与不应当呈现的示例。

创建指令文件没有唯一方式，就像使用 AI 没有唯一方式一样。通过实验，你会找到最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应拥有完善的指令文件集合。探索本项目时，会发现诸如 [UI 更新][ui-instructions]和 [Astro][astro-instructions]等任务的指令文件。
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
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段：它设置相对于存储库根目录的 glob，用于确定指令适用哪些文件。例如，匹配 `**/*.test.ts`的 TypeScript 测试文件会应用这些指令。
5. 注意该文件中针对本项目创建单元测试的具体指令。
6. 最后，打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意指向其他指令文件（如 `unit-tests.instructions.md`）及项目现有文件的链接。这使大型指令集可以拆分为较小的可复用文件，并让 Copilot 在生成代码时参考示例。（其中的路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**章节记录了项目编码标准，但尚未要求在代码中添加文档。接下来的步骤中，你将添加 TSDoc 文档注释和文件注释头的规则。

## 为更改创建分支

下面遵循最佳实践，为更改创建分支。

1. 从上一练习返回 codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下方练习前，请返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**开始干净的新对话。模式和模型选择因练习而异；需要时，各步骤会具体说明。

要观察自定义指令的影响，先在当前指令文件作用下发送提示。稍后更新指令并重新发送相同提示，以观察差异。

1. 关闭上一练习中的编辑器标签页，使 Copilot只获取所需上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道 helper 应放置的位置。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**，使 Copilot 可以应用文件更改。

   ![Chat 视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会涉及 helper 文件及其测试。
6. 注意建议的 helper 是一个类型化函数，以 `db`客户端作为第一个参数，并返回类型化的发行商数组；这是 `.github/instructions/drizzle.instructions.md`（适用于 `src/lib/*.ts`）中的数据层约定。
7. 注意建议代码**缺少** TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> 由于 Copilot具有概率性，即使不作要求，它也可能添加文档注释。如果发生这种情况也没关系；指令更新后一致性改善仍然是练习重点。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md`用于向 Copilot 提供项目级信息。确保文档化存储库编码标准，以改进代码建议。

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

## 重新运行提示并观察变化

1. 返回 Copilot Chat并选择 **New Chat**清除缓冲区。
2. 回到 `src/lib/publishers.ts`，让 Copilot 聚焦于正确文件。
3. 发送与之前相同的提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意建议文件现在以类似以下注释块开头：

   ```typescript
   /**
    * Tailspin Toys 众筹平台的发行商数据访问助手。
    * 提供用于从数据库检索发行商信息的函数。
    */
   ```

5. 注意建议函数现在包含类似以下的 TSDoc 注释：

   ```typescript
   /**
    * 返回包含所有发行商的 id 和 name 的列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 一个解析为发行商对象数组的 Promise。
    */
   ```

你已引导 Copilot 遵循新的项目标准，并将其应用于下一练习将继续构建的真实代码。

## 提交指令并推送分支

指令文件与存储库中的其他资源一样，应使用与其他项目内容相同的源代码控制方法管理。下面提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端窗口。
2. 在终端运行以下命令确认指令更新和 helper 更改：

   ```bash
   git status
   ```

3. 暂存并提交指令更新以及 Copilot 为 helper 基础修改的所有文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支已推送后，应创建拉取请求，并将其关联到待办事项中的文档标准 issue。可以手动操作，但 Copilot 可以借助已连接到项目的 GitHub 工具代为完成。请提示 Copilot 查找 issue、创建关闭该 issue 的 PR，然后合并。

> [!NOTE]
> 这是第一个让 Copilot 在 GitHub 上代你执行操作的练习。项目模板已将 GitHub 工具连接到工作区，因此无需设置；Copilot 第一次使用工具时，VS Code 可能提示登录 GitHub。按照提示允许操作。稍后练习会介绍该连接（Model Context Protocol）的工作方式。

1. 在 codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat视图，并确认智能体选择器中已选择 **Agent**。
3. 请 Copilot 查找与更新指令文件相关的 issue，并从当前分支创建 PR，说明指令更新以及为即将进行的筛选工作添加的发行商 helper：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 开始查找 issue 并创建 PR。
5. 当提示 **Allow**Copilot代表你执行 GitHub 操作时，请审阅命令并酌情选择 **Allow**。
6. PR 创建后，请 Copilot 合并 PR 并将分支返回 `main`：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当提示允许 Copilot 执行 GitHub 操作和 shell 命令时，请审阅命令并酌情选择 **Allow**。

你现在已经借助 GitHub Copilot 创建并合并了拉取请求！

## 总结与后续步骤

你了解了 Copilot 如何从本项目的指令文件获取上下文，并在 VS Code 中使用 Copilot Chat：

- 发送代码生成提示并观察在现有指令下 Copilot 的产出，
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准，
- 重新运行相同提示并观察建议代码采用新标准，
- 将指令更新和 helper 基础提交到 `main`，供下一练习构建。

下一步，在[代理模式][next-lesson]中应用这些指令，让 Copilot 在代码库中添加新功能。

## 资源

- [用于 GitHub Copilot 自定义的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义指令][personal-instructions]
- [Awesome Copilot - 指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
