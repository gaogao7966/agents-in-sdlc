---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

你已使用 GitHub Copilot 完成若干改善用户体验和添加功能的任务：添加代码文档、构建相关游戏功能，以及实现高对比度和浅色模式等无障碍功能。接下来审查代码改动，并在必要时向 Copilot 提供反馈。

### 场景

生成式 AI 不会改变软件设计和 DevOps 的基本原则。始终应审查生成的代码，并遵循正常的 DevOps 流程。审查 Copilot 关于文档、相关游戏和无障碍功能的建议后，再开放团队审查。

## 安全与 GitHub Copilot 云智能体

由于云智能体异步且无人监督地执行任务，它实施了若干安全约束：

- Copilot 对仓库只有读取权限，只能向用于编写代码的分支写入。
- 云智能体在 GitHub Actions 内运行，并创建独立、临时的工作环境。
- GitHub Actions 工作流运行前需要人工批准。
- [默认限制对外部资源的访问](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP服务器。

## 审查生成的文档

从 GitHub.com 上审查 Copilot 生成的文档 PR：

1. 打开仓库并选择 **Pull Requests**。
2. 打开标题类似 **Add missing documentation**的 PR。

> [!NOTE]
> 如果 Copilot 仍在工作，PR 会带 **[WIP]** 标记；等待其完成后再继续。

3. 选择 **Files changed**并审查变更。

    ![Files changed 标签页](../../../_images/shared-pr-files-changed.png)

4. 查看新生成的 TSDoc 注释、TypeScript 约定和注释头。这些内容来自练习开始时审查的自定义指令。
5. 确认更新无误后返回 **Conversation**并向下滚动。
6. 如果看到工作流等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

工作流通过后，Astro 应用检查也应通过。

## 向 GitHub Copilot 请求修改

可以在 PR 中像与团队成员沟通一样，通过评论或代码行内评论标记 Copilot。它会创建新会话处理反馈。可请求：

- 在每个代码文件顶部添加简要说明用途的注释头；
- 在 TypeScript 和 Astro 文件中添加 TSDoc 注释；
- 创建描述 Astro 应用结构的 README。

1. 在评论中标记 **@copilot**并请求所需修改。
2. 选择 **View Session**观察 Copilot 工作。
3. 完成后审查新的提交和 **Files changed**。
4. 满意后，将草稿 PR 转为 ready，并合并到 `main`。

![将 PR 转为 ready](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

审查 Copilot 为“在游戏详情页展示相关游戏”issue生成的 PR：

1. 打开仓库并选择 **Pull Requests**。
2. 选择标题类似 **Show related games on the game details page**的 PR。
3. 在 **Files changed**中审查生成的代码。
4. 确认无误后返回 **Conversation**并批准等待中的工作流。
5. 可以选择切换到 Copilot 创建的分支，在 Codespace 中手动测试：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

可继续在 PR 中评论，以调整相关游戏数量或补充注释头和 TSDoc 注释。

## 审查无障碍功能

最后审查自定义无障碍智能体实现的功能，应包括练习 3 中的高对比度模式以及练习 4 中要求的浅色模式：

1. 打开仓库并选择 **Pull Requests**。
2. 选择标题类似 **Add high contrast mode to website**的 PR。
3. 等待 Copilot 完成工作后，选择 **Files changed**审查：
   - 高对比度与浅色模式的切换界面；
   - 使用 local storage持久化偏好；
   - 模式对应的 CSS 或样式；
   - ARIA 标签和键盘导航等无障碍属性；
   - 管理模式切换的 JavaScript/TypeScript 代码。
4. 审查无误后批准等待中的工作流。
5. 可切换到该分支并手动测试模式切换及页面重载后的持久化。

如果发现无障碍问题，可标记 **@copilot**评论并请求更新。

## 可选练习：继续委派

可将真实待办事项交给云智能体并专注于其他工作，例如：

- 在游戏详情页创建支持者兴趣表单；
- 在游戏列表页实现分页；
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体实操模块，探索并实践了：

- 查看仓库自带的自定义指令及其对云智能体输出的影响；
- 将 issue 分配给 Copilot 云智能体并观察异步环境、规划和执行；
- 创建并使用无障碍自定义智能体；
- 使用智能体页面监控和引导会话；
- 审查并迭代云智能体 PR。

## 审查与后续步骤

可继续探索其他模块：

- [VS Code 模块](../../vscode/)：直接在 IDE 中使用 Copilot Chat 智能体模式和 MCP。
- [CLI 模块](../../cli/)：使用 Plan、Autopilot、智能体技能、QA 智能体、Playwright MCP 和 Agent Merge 完成变更。

在自己的仓库中可尝试重构、测试覆盖率或为其他技术栈配置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 issue 分配给 Copilot][assign-issue]
- [云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
