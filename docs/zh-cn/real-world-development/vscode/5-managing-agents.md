---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

智能体模式中的 Copilot 会自主探索代码库、提出和编辑改动并运行命令。因为工作在本机实时进行，VS Code 中的 Copilot Chat 可显示每次工具调用和文件编辑。你可在行内审查差异、接受或拒绝单项改动，并通过后续提示调整工作。

在本练习中，你将：

- 实时监控无障碍智能体的工作；
- 审查并接受建议的文件改动；
- 在会话中途引导智能体添加浅色模式切换。

## 场景

[练习 4][previous-lesson]中的无障碍智能体正在实现高对比度模式。工作进行中时，设计团队希望用户还能切换浅色模式。无需重新开始对话，可引导现有会话扩展工作。

## 监控 Copilot 的进度

1. 返回练习 4 的 Copilot Chat。
2. 智能体工作时，可滚动聊天查看工具调用、文件读取、编辑和终端命令。
3. 智能体提出文件改动时，差异会以内联方式出现：
    - 选择 **Keep**接受改动；
    - 选择 **Undo**撤销改动并让智能体重新尝试。
4. 可在聊天顶部打开 **Files changed**查看本次会话修改的完整工作集。

> [!NOTE]
> 工具调用需要权限时（例如运行终端命令），智能体会显示 **Allow**提示。仅批准你认可的命令。

等待智能体完成高对比度模式实现，并审查总结。

## 引导智能体添加浅色模式

继续相同会话可保留组件、样式和 local-storage模式等上下文。

1. 在 Copilot Chat 输入框发送：

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. 智能体会继续探索已有改动并提出浅色模式的添加。
3. 逐项审查新差异，并选择 **Keep**或 **Undo**。
4. 如果智能体的方向不符合预期，可选择聊天输入旁的 **Stop**停止，并发送澄清提示。

> [!TIP]
> 引导进行中的会话比重新开始更快。可要求简化 CSS、纠正方向或扩展范围，例如“不要添加第三个切换控件，将浅色模式集成到现有设置面板”。

## 审查工作集

提交前快速检查所有改动：

1. 打开 VS Code 的 **Source Control**。
2. 审查完整改动文件列表，应包含 Astro组件、样式和相关测试。
3. 打开若干文件并逐项查看差异，确认自定义智能体的无障碍模式已体现：ARIA 属性、键盘导航、语义化 HTML 和 local-storage持久化。
4. 满意后，在 Source Control 中暂存并提交。

## 总结和后续步骤

你已使用 Copilot Chat 智能体模式实时监控和引导会话，并通过后续提示扩展工作而不丢失上下文。

本课内容包括：

- 实时监控智能体工作；
- 接受或拒绝单项文件改动；
- 使用后续提示在会话中途引导智能体。

下一课会发布无障碍工作为 PR，并审查本地自定义智能体在实验中生成的改动。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
