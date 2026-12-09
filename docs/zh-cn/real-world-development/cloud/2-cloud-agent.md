---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都会面临技术债务，如未解决的安全问题、需要更新的遗留代码或因缺少时间而搁置的功能请求。GitHub Copilot 云智能体可异步更新代码和添加功能。任务完成后，它会生成供开发人员审查的草稿 PR，从而交付繁琐任务并加速开发。

你将通过 Copilot 云智能体探索：

- 自定义生成代码的环境；
- 确保操作安全；
- 清晰界定 issue 范围的重要性；
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有若干技术债务亟待处理。承包商留下了文档不足的旧版本代码。首要任务是为应用中所有导出的函数添加 TSDoc 注释。

设计团队还希望在游戏详情页展示同类相关游戏，以便用户继续浏览。此功能暂不要求完善，只需可用于 UX 验收测试。

这些任务容易被优先级更低的待办事项取代，也非常适合交给 Copilot 云智能体异步处理。

## Copilot 云智能体简介

[Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可在后台工作，方式与人类开发人员相似。可通过[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)启动任务。分配后，Copilot 会创建草稿 PR 跟踪进度、设置环境并开始工作。任务运行中或完成后，你都可查看会话；准备审查时，它会在 PR 中提及你。

## 清晰界定指令的重要性

GitHub Copilot 中没有魔法；任务仍需思考。即使看似直接的操作也可能在深入后变得复杂，因此应[谨慎界定交给云智能体的任务][cloud-agent-best-practices]。将它视为 AI 结对程序员：分阶段工作、学习、试验并随时调整。

## 仓库中的自定义指令

在分配工作前，请只读查看仓库已有指令：

- `.github/copilot-instructions.md`：查看 **Code standards**，尤其是 TypeScript 约定和 TSDoc 注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter 对 `**/*.test.ts`文件的作用。

将 `Code lacks documentation`issue 分配给云智能体时，留意生成 PR 中的 TSDoc 注释、TypeScript 约定和注释头。

## 为 Copilot 云智能体设置开发环境

创建代码通常需要特定环境和设置脚本。云智能体使用 [GitHub Actions][github-actions]作为环境，使用 `.github/workflows/copilot-setup-steps.yml`中的[特殊设置工作流][setup-workflow]完成准备。

实验已预配置该工作流，使 Copilot 可访问 Node.js、项目依赖、Playwright 浏览器以及迁移并预置的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"
on: workflow_dispatch
env:
  ASTRO_TELEMETRY_DISABLED: "1"
jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

该工作流包含名为 `copilot-setup-steps`的作业。Copilot 开始处理 PR 前，该作业会在 GitHub Actions 中运行。可在仓库的 **Actions** 标签页手动触发 `workflow_dispatch`，以验证环境配置。

## 添加文档

在 GitHub 上创建新 issue：

1. 打开仓库，选择 **Issues**。
2. 选择 **New issue**，再选择 **Blank issue**。
3. 标题设为 `Code lacks documentation`。
4. 描述设为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

5. 创建 issue。
6. 在右侧选择 **Assign to Copilot**并确认分配。
7. 在 Pull Requests 中打开标题类似 `[WIP]: Code lacks documentation`的草稿 PR。
8. 等待 Copilot 完成环境设置、分析项目并制定计划。
9. 审查其待办事项和任务，跟踪会话直至提出解决方案。

## 为游戏详情页添加相关游戏区域

可继续将第二个任务交给云智能体：

1. 在仓库中选择 **Issues**，再选择 **New issue**。
2. 标题设为 `Show related games on the game details page`。
3. 描述设为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. 创建 issue，并在右侧选择 **Assign to Copilot**。

分配后，issue 首条评论中会出现眼睛表情，表示 Copilot 正在处理。无需主动监控，完成后再审查即可。

## 总结和后续步骤

本课介绍了 [Copilot 云智能体][copilot-agents]：可将 issue 异步交给 Copilot，以处理技术债务、开发功能或迁移框架。

下一步，使用自定义智能体指导工作。[云智能体也可使用 MCP 服务器][cloud-agent-mcp]。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
