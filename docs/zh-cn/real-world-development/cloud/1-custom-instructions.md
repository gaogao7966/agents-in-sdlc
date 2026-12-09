---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：准备工作][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。任务需要特定方式完成时，或 Copilot 应了解背景信息时，应确保该上下文可访问。[指令文件][instruction-files]正是提供此类指导的方式，使 Copilot 不仅理解*做什么*，也理解*如何做*。

在本练习中，你将：

- 了解项目上下文、编码指南和文档标准如何通过仓库自定义指令及按路径限定的指令文件传递给 Copilot；
- 向 `.github/copilot-instructions.md`添加新的仓库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 不同，本练习不会进行前后对比提示；Copilot 云智能体在 GitHub issue 上异步工作，因此无法实时并排展示影响。稍后审查云智能体生成的拉取请求时，你将看到指令文件的影响。

## 指令文件

### 场景

成熟的开发团队会制定开发实践指南和要求。Tailspin Toys 规定：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应通过 TSDoc 注释将文档添加到代码中。
- 应在每个文件顶部添加注释块，说明文件用途。

通过指令文件，Copilot 能获得符合这些实践的正确信息。

### 自定义指令

自定义指令允许你提供上下文和偏好，使 Copilot 更好地理解编码风格和要求。你可以指定首选编码约定、库以及注释方式。指令既可用于整个仓库，也可为特定文件提供任务级上下文。

指令文件分为两类：

- `.github/copilot-instructions.md`：每次仓库请求都会发送给 Copilot 的单个指令文件，应包含项目级信息。
- `.github/instructions/*.instructions.md`：为特定任务或文件类型提供指导。

> [!NOTE]
> IDE 中的指令文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。Copilot Chat、Copilot CLI 和 Copilot 云智能体都会使用仓库级指令和带 `applyTo` frontmatter 的 `*.instructions.md`文件。

### 管理指令文件的最佳实践

- 将 `copilot-instructions.md`聚焦于项目级指导，如项目概述、结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体指导。
- 使用自然语言，提供清晰的指导和正反示例。

没有唯一的指令文件或 AI 使用方式；应通过实验确定最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护完善的指令文件集合。可参考项目中的 [UI 更新][ui-instructions]和 [Astro][astro-instructions]指令。
>
> Copilot 也可以帮助生成指令文件。每个界面的入口不同，例如 VS Code 中为 **Configure Chat → Generate Agent Instructions**，Copilot CLI 中为 `/init`。
>
> 想找模板？可浏览 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

打开仓库中的指令文件：

1. 打开 `.github/copilot-instructions.md`。
2. 浏览项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。特别查看 **Code standards**中的 GitHub Actions 工作流指导。
3. 打开 `.github/instructions`并浏览其中的 Astro、Drizzle、测试等指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部的 `applyTo` 字段及其确定的 glob。
5. 阅读该文件为项目单元测试提供的具体指令。
6. 打开 `.github/instructions/drizzle.instructions.md`并查看底部指向其他指令文件和现有文件的链接。

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**记录了项目编码标准，但尚未要求代码内文档。下一步将添加 TSDoc 和文件注释头规则。

## 添加新的仓库标准

新建分支后编辑指令文件：

1. 在终端创建并切换分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. 打开 `.github/copilot-instructions.md`。
3. 找到约第 27 行的 **Code formatting requirements**章节。
4. 在现有标准下方添加：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. 保存 `copilot-instructions.md`。

> [!TIP]
> 仓库级指令适合项目范围标准；`*.instructions.md`适合特定语言、文件类型或任务。

## 提交、推送并合并指令更新

云智能体从 issue 指向的分支读取指令。分配 issue 时，智能体会从 `main`创建分支，因此更新必须合并到 `main`。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud`到 `main`的拉取请求并合并。之后分配给云智能体的 issue 就能读取这些指令。

> [!TIP]
> 本研讨会也可直接在 `main`上提交以简化流程；分支步骤只是模拟真实项目中的做法。

## 总结和后续步骤

你已了解 Copilot 如何从项目指令文件获取上下文，并向 `.github/copilot-instructions.md`添加了新的仓库级标准。接下来分配给云智能体的拉取请求会体现该标准。

下一步，[将第一个 issue 分配给 Copilot 云智能体][next-lesson]。

## 资源

- [自定义 GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot——指令文件、自定义智能体等资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
