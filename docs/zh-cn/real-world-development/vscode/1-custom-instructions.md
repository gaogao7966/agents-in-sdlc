---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：准备工作][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。[指令文件][instruction-files]可向 Copilot 提供项目特定指导，使它理解代码生成的方式。

在本练习中，你将：

- 探索仓库级和按路径限定的指令如何传递给 Copilot；
- 在现有指令下生成筛选所需的发行商数据辅助函数；
- 在 `.github/copilot-instructions.md`中添加新的仓库级标准；
- 再次运行相同提示并观察代码采用新标准；
- 将指令更新和筛选辅助函数提交到 `main`。

> [!CAUTION]
> 生成的代码可能不完全符合设定标准。Copilot 具有非确定性，本练习重点是观察更新指令后的行为趋势，而不是逐字匹配输出。

## 指令文件

### 场景

Tailspin Toys 制定了若干开发实践：

- 数据层始终需要单元测试；
- UI 应采用深色模式并具有现代感；
- 应使用 TSDoc 注释记录代码；
- 每个文件顶部应有注释块说明用途。

使用指令文件可确保 Copilot 按这些实践工作。

### 自定义指令

自定义指令可提供上下文、偏好和编码约定。指令文件分为两类：

- `.github/copilot-instructions.md`：每次仓库请求都会发送给 Copilot 的项目级信息；
- `.github/instructions/*.instructions.md`：面向特定语言、文件类型或任务的指导。

> [!NOTE]
> 在 IDE 中，指令文件用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。Copilot Chat、Copilot CLI 和 Copilot 云智能体都会使用仓库级指令以及带 `applyTo` frontmatter 的指令文件。Copilot还支持 [AGENTS.md 和 CLAUDE.md 等其他指令标准][custom-instructions-support]。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的指令

1. 打开 `.github/copilot-instructions.md`并查看项目简介、**Agent notes**、**Code standards**、**Scripts**和 **Repository Structure**。
2. 打开 `.github/instructions`并浏览 Astro、Drizzle、测试等指令。
3. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部决定 `**/*.test.ts`适用范围的 `applyTo`。
4. 打开 `.github/instructions/drizzle.instructions.md`并查看底部指向其他指令和项目文件的链接。

> [!NOTE]
> **Code formatting requirements**章节记录了编码标准，但尚未要求代码内文档。下一步将添加 TSDoc 和文件注释头规则。

## 创建分支

1. 返回 Codespace并打开终端：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 打开 Copilot Chat 面板并选择 **New Chat**，以清理对话上下文。

1. 关闭先前练习的编辑器标签页。
2. 打开 `src/lib/publishers.ts`。
3. 在 Chat 的智能体下拉菜单中选择 **Agent**。
4. 发送：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并修改辅助函数及测试。
6. 由 `.github/instructions/drizzle.instructions.md`约束，辅助函数应接收 `db`客户端并返回类型化发行商数组。
7. 注意初始代码可能缺少 TSDoc 注释和文件级注释头。

## 添加新仓库标准

1. 打开 `.github/copilot-instructions.md`。
2. 找到约第 27 行的 **Code formatting requirements**。
3. 在现有标准下方添加：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存文件。

## 再次运行提示并观察变化

1. 在 Copilot Chat 中选择 **New Chat**。
2. 再次打开 `src/lib/publishers.ts`。
3. 发送相同提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 生成的文件应包含注释块，例如：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 导出的函数应包含说明用途、参数和返回值的 TSDoc 注释。

## 提交指令并推送分支

1. 在终端运行 `git status`确认更新和辅助函数改动。
2. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

可请 Copilot 查找与更新指令相关的 issue，并创建和合并 PR：

```text
Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
```

Copilot 创建 PR 后，再发送：

```text
Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
```

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
