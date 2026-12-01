---
title: "第 4课 - 使用自定义指令指导 Copilot"
description: "探索存储库指令、添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，应让 Copilot 能获得相应指导。[指令文件][instruction-files]不仅描述你希望生成*什么*代码，还描述代码应*如何*组织。筛选功能已构建完成，现在将探索 Copilot 使用的指令、添加文档标准，并将它应用到代码中。

在本课中，你将：

- 了解存储库指令和按路径限定的指令文件如何传递给智能体。
- 更新指令文件以确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

与任何优秀的开发团队一样，Tailspin Toys 为开发实践制定了一系列指南和要求，包括：

- 注释应说明意图和非显而易见的决策，而不是重述代码。
- `db/` 和 `src/lib/` 中的导出函数应使用 TSDoc/JSDoc 文档化用途、参数和返回值，并在存在时包含可注入的 `db` 参数。
- 可复用的 Astro 组件应文档化其 `Props` 契约，并在相关代码变化时更新注释。
- 保留现有的格式化和 lint 指导。

通过指令文件，你可以确保 Copilot 获得正确的信息，从而按照上述实践执行任务。

## 指令文件

自定义指令允许你向 Copilot 提供上下文和偏好，使它更好地理解你的编码风格和需求。该强大功能可以帮助 Copilot 给出更相关的建议和代码片段。你可以指定首选编码规范、库，甚至希望在代码中包含的注释类型。你可以为整个存储库创建指令，也可以为特定类型的文件创建任务级上下文。

有两类指令文件：

- `.github/copilot-instructions.md`：向 Copilot 的**每个**存储库请求发送的单一指令文件。它应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指南。

> [!NOTE]
> 其他指令格式和支持因环境而异。在依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索本项目中的自定义指令文件

初始项目已包含一组指令文件。修改前先探索已有内容，以观察影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中（不在终端中）打开 `.github/copilot-instructions.md`。
3. 浏览该文件，注意项目简介及编码指导。这些指令适用于此存储库中与 Copilot 的每次交互。
4. 打开 `.github/instructions`文件夹并浏览其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段，它设置确定指令适用文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，并注意它指向其他指令文件和现有项目文件的链接。这样可以将大型指令集拆分为较小的可复用文件，并为 Copilot 指向生成代码时可参考的示例。

## 更新指令文件以符合团队指导

现有文件是不错的起点，但仍有空缺。修改核心的 `copilot-instructions.md`，确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md`中找到标题为 **Code formatting guidance** 的章节，该章节通常位于第 35 行左右。
2. 将以下内容作为最后一项添加：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库指令。保存更新后的指令后，请退出并恢复筛选对话，使 Copilot 在不丢失功能上下文的情况下使用新指导。

1. 如果筛选对话仍处于打开状态，请输入 `/exit`关闭它。Copilot CLI 会自动保存对话。
2. 在 `game-filters-cli` 分支的存储库根目录恢复保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认已检出 `game-filters-cli`分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并阅读已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确描述代码。

## 总结与后续步骤

你了解了 Copilot CLI 如何从指令文件获取上下文，并将新标准应用到功能中。具体来说，你：

- 了解了存储库指令和按路径限定的指令文件如何传递给智能体。
- 更新了指令文件以确保遵循编码标准。
- 看到了指令文件对代码的影响。

下一步，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot - 指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
