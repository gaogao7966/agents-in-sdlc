---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前面几个练习中，你要求 Copilot 云智能体承担三项独立任务，以改善用户体验和添加功能。云智能体异步且自主运行，但监控任务仍然很重要。

[GitHub.com 上的智能体页面][agents-page]等工具可用于管理分配给云智能体的任务。在此 mission control 中可查看所有打开了 PR 的智能体任务、查看已执行操作，甚至引导进行中的会话。

在本课中，你将：

- 使用智能体页面监控云智能体任务；
- 引导进行中的会话以请求额外功能。

## 场景

分配智能体创建高对比度模式后，团队希望同时添加浅色模式。由于更新网站样式和切换功能的工作已在进行，将此功能纳入是合乎逻辑的。你需要引导智能体，同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

打开 [Copilot 智能体页面](https://github.com/copilot/agents)，查看分配给 Copilot 的任务，包括：

- 更新代码库文档；
- 生成用于修改游戏的 API；
- 为网站添加高对比度模式。

选择一个运行中的任务，审查 Copilot 执行的操作，例如：

- 从仓库检出代码；
- 创建 Copilot 工作环境；
- 设置 MCP服务器；
- 执行完成任务所需的步骤。

> [!NOTE]
> 具体步骤会因 Copilot 工作状态和采用的方法而异。

右侧还会出现拉取请求（PR）窗格，可据此查看 PR 和已更改文件。

## 引导云智能体

现在让 Copilot 在实现高对比度模式的同时添加浅色模式：

1. 选择与添加高对比度模式有关的会话。确切标题会因 Copilot 名称和工作状态而异。

    ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察几分钟，直到它完成设置并开始工作。
3. 在 **Steer active session while Copilot is working**对话框中输入：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务及引导对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示。
5. 观察 Copilot 如何确认提示并将它纳入工作流程。

## 让 Copilot 完成工作

Copilot 会根据更新后的任务继续工作。它会在当前步骤完成后，将新要求纳入流程。过程可能需要几分钟，可借此回顾已学到的内容。

## 总结和后续步骤

本课介绍了智能体页面——监控和引导 GitHub Copilot 云智能体任务的中心。在此 mission control 中，可跟踪所有进行中和已完成的任务，审查工作并重定向进行中的任务以调整范围或提供更多指导。

你已：

- 使用 mission control 和智能体页面监控云智能体任务；
- 重定向进行中的会话以请求额外功能。

下一步，[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
