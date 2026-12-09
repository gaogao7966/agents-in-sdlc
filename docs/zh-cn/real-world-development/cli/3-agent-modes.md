---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 达成方案共识，使用 Autopilot 根据 issue 构建筛选功能，并使用 Interactive 模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们先为项目添加了一个小功能；较大的改动则需要更健全的流程。幸运的是，GitHub Copilot CLI 能够与组织现有的流程配合工作，确保构建正确的内容。本课是若干课中的第一课，你将遵循典型的智能体驱动开发流程：先通过 issue 发起功能，使用 Plan 定义需求，再在 Autopilot 模式中实现，确保代码有效、功能符合预期，最后成功合并。

> [!NOTE]
> 在后续的功能工作流中，你将继续使用相同的对话和分支。通常，不同文件类型会使用不同分支或 PR，但这里采用简化方式，以便专注核心概念。

在本课中，你将：

- 从 GitHub issue 开始一次新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 在 Autopilot 模式中实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

随着功能推进，你将更新仓库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并打开功能 PR。

## 场景

Tailspin Toys 的目录不断增长，访问者需要按类别和发行商缩小游戏范围。待办事项 issue 已描述该功能，但诸如组合类别等细节需要在编码前达成共识。你将使用 Plan 模式解决这些决策，然后通过 Autopilot 授权进行有边界的实现。

## 背景

将 AI 编码智能体引入开发流程不会改变基本原则；如果说有什么变化，那就是这些原则变得更加重要！大多数开发人员遵循类似流程：

1. 从描述所需工作的 issue 开始。
2. 制定要构建内容的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 完成代码审查且持续集成成功后，合并代码。

> [!NOTE]
> 团队和组织的具体做法可能有所不同，但大多数都与上述流程相似。

坚持这一标准流程，可确保 AI 生成的代码符合需求，并经过与人工编写代码相同的审查。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **Interactive**：你和智能体共同工作。智能体提出改动，并在继续前等待你的输入。
- **Plan**：智能体首先制定计划，不允许编辑项目文件。
- **Autopilot**：智能体自主工作——编写代码、运行测试并迭代，直到任务完成。

从 Plan 模式开始，审查计划，然后使用 Autopilot 实现。

## 从 issue 开始

开始筛选工作前，返回 Codespace 并确保仓库和终端已就绪。

1. 返回 Codespace；如果已停止，请先重启。
2. 确认星级评分 PR 已合并。
3. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按两次 <kbd>Tab</kbd>打开 **Issues** 标签页。
7. 按 <kbd>A</kbd>显示所有 issue。
8. 使用方向键选中名为 **Allow users to filter games by category and publisher** 的 issue。
9. 按 <kbd>C</kbd>将该 issue 添加到提示，并返回 **Session** 标签页。

注意提示现在以 `#7`（或类似编号）开头。`#`允许你将 GitHub 上的 issue 或拉取请求（PR）纳入上下文。

## 规划筛选功能

规划让你有机会确定实现功能或执行任务的方法，再交给 Copilot。复杂任务值得花一点时间规划。现在切换到 Plan 模式，并请 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的 issue 引用之后，输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 开始构建计划！它会先探索项目，再确定最佳方法。

3. 过程中，Copilot 可能询问筛选功能应如何工作。根据你的偏好回答；这里没有唯一正确答案！
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动以审查计划。
6. 如果计划中的任何部分与你的决定不符，请请 Copilot 修改。

## 批准 Autopilot

计划已经编写并审查完毕，现在可以实现它！让 Copilot 使用 Autopilot 完成工作。

Autopilot 可以迭代解决问题，直到它认为任务已经完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中标签相近的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准可能立即开始实现，因此请先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，请先解决设置问题，再将检查视为完成。

## 审查并验证实现

代码生成后，需要像审查其他代码一样进行审查，然后才能合并。现在同时审查代码并运行网站，以确认一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与 issue 和规划期间的决定进行比较。
4. 完成代码审查后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot解决任何失败。

## 探索新功能

代码看起来没问题——但能运行吗？像之前一样启动应用，并通过 Codespaces 转发端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试类别筛选、发行商筛选以及计划中约定的组合。
4. 确认重置和空结果行为与 issue 和你的决定一致。
5. 返回 Codespace，并请 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

你已使用不同的对话模式构建并审查了一个功能。在本课中，你：

- 从 GitHub issue 开始一次新的 Copilot 对话。
- 在 Plan 模式中定义了需求。
- 在 Autopilot 模式中实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，我们会更深入地了解代码如何生成，以确保它遵循文档化的实践，[使用自定义指令][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
