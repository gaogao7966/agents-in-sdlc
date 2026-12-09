---
title: "第 2 课 - 添加星级评分：一次快速胜利"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发的浏览器中审查，并将其合并为你的第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已经安装 Copilot CLI 并尝试过对话，是时候对项目进行第一次修改了。我们保持改动小而明确：游戏数据中已有星级评分，但首页的游戏卡片尚未显示它。你将请智能体将评分呈现出来、审查改动，然后合并为第一个拉取请求。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话。
- 请智能体对项目进行小幅修改。
- 使用 `/diff` 审查改动。
- 运行应用并在转发的浏览器中确认改动。
- 打开并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，而且评分已显示在游戏详情页上。但首页的游戏卡片只显示标题、类别、发行商和描述。作为热身练习，你将让智能体在每张卡片上显示现有评分——这是一次完全集中的小改动，非常适合第一次会话。

## 对话的组成

**对话**是你与 Copilot CLI 合作完成任务的地方。与 Copilot 应用不同，普通 CLI 对话使用终端中当前检出的仓库和 Git 分支，而不会创建专用 worktree。保存对话后，可以稍后继续相同的讨论，而文件和分支仍是磁盘上的普通 Git 状态。

对话中会看到三部分：提示和智能体回复、智能体在探索和编辑文件时的工具活动，以及可使用 `/diff` 检查的改动。

## 开始对话并请求改动

让我们开始一次新对话，着手实现该功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未启动 Copilot，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保开启新会话。
5. 使用以下提示请求改动：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件，并创建必要的代码。你现在已经使用 Copilot CLI 添加了一个新功能！

## 审查差异

所有 AI 生成的改动在合并前都应审查，即使改动很小。现在就在 Copilot CLI 中查看变更。

1. 输入 `/diff` 并检查每个变更文件。
2. 确认游戏卡片在有评分时显示数值，且 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖了两种状态。
4. 审查 Copilot运行检查的结果，并要求它修复任何失败。
5. 完成审查后，按 <kbd>Esc</kbd>退出差异屏幕。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 是概率性而非确定性的，因此你的确切代码可能有所不同。应审查行为，而不是期待某种精确实现。

## 检查改动

当然，我们不应只读代码就假定它能工作。让 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的用户界面。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示满分为五的评分。
4. 返回 Copilot并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 打开并合并第一个拉取请求

你现在已经创建了该功能！接下来可以创建拉取请求（PR）以合并新代码。

1. 请默认智能体提交改动：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查变更文件和检查。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI 发布了第一个改动！具体来说，你：

- 在功能分支上开始了一次聚焦的 Copilot 对话。
- 指示智能体对游戏卡片进行小幅修改。
- 使用 `/diff`审查改动。
- 在转发的浏览器中运行应用并确认星级评分。
- 打开并合并了第一个拉取请求。

接下来，你将[从筛选 issue 开始，并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
