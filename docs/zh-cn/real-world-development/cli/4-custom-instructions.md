---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索仓库指令，添加文档规范，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

上下文是使用生成式 AI 的关键。如果任务需要以特定方式完成，就应让该指导对 Copilot 可见。[指令文件][instruction-files]不仅描述你想要*什么*代码，还描述代码应*如何*组织。既然筛选功能已经构建完成，接下来你将探索 Copilot 使用的指令、添加文档规范，并将其应用于代码。

在本课中，你将：

- 探索仓库指令和按路径限定的指令文件如何传递给智能体。
- 更新指令文件，以确保遵循编码规范。
- 查看指令文件对代码的影响。

## 场景

作为一个成熟的开发团队，Tailspin Toys 有一套开发实践指南和要求，其中包括：

- 注释应说明意图和非显而易见的决策，而不是重复代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；存在可注入 `db` 参数时也应包含。
- 可复用的 Astro 组件应记录其 `Props` 契约，并在相关代码变更时保持注释同步。
- 保留现有的格式化和 lint 指导。

通过指令文件，可确保 Copilot 获得与上述实践一致的正确信息。

## 指令文件

自定义指令允许你提供上下文和偏好，使 Copilot 更好地理解你的编码风格和要求。这是一个强大的功能，可以帮助你获得更相关的建议和代码片段。你可以指定首选编码约定、库，以及希望代码包含的注释类型。指令可以面向整个仓库，也可以为特定类型的文件提供任务级上下文。

指令文件有两种：

- `.github/copilot-instructions.md`：单个指令文件，仓库中的每个请求都会发送给 Copilot。该文件应包含大多数请求都相关的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他指令格式和支持因环境而异。依赖特定格式前，请参阅[自定义指令支持参考][custom-instructions-support]。

## 探索此项目中的自定义指令文件

为便于入门，初始项目中已包含一组指令文件。在进行修改并观察效果前，先探索它们。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览该文件，注意项目的简要说明和编码指导。这些指令适用于此仓库中的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它设置决定指令适用于哪些文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`并注意它指向其他指令文件及现有项目文件的链接。这可将较大的指令集拆分为较小、可复用的文件，并引导 Copilot 参照示例。

## 更新指令文件以匹配团队指导

现有文件已是良好起点，但仍有缺口。修改核心的 `copilot-instructions.md` 文件，确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md`中找到标题为 **Code formatting guidance** 的章节，位置约在第 35 行。
2. 将以下内容添加为该章节的最后一个项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

对话开始时，Copilot CLI 会加载仓库指令。保存更新后的指令后，退出并恢复筛选对话，以便 Copilot 在不丢失功能上下文的情况下获取新指导。

1. 如果筛选对话仍在进行，输入 `/exit`关闭它。Copilot CLI 会自动保存对话。
2. 在位于 `game-filters-cli` 分支的仓库根目录中，恢复保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话并确认已检出 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并逐一查看修改后的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认它们准确说明了代码。

## 总结和后续步骤

你探索了 Copilot CLI 如何从指令文件获取上下文，并将新标准应用于功能。具体而言，你：

- 探索了仓库指令和按路径限定的指令文件如何传递给智能体。
- 更新了指令文件以确保遵循编码规范。
- 查看了指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot——指令文件集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[awesome-copilot]: https://awesome-copilot.github.com/
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
