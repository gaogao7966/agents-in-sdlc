---
title: "练习 3 - 使用 Playwright MCP服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你已使用智能体模式构建筛选功能。打开 PR 前，应确认它在浏览器中确实可用。无需亲自逐项点击，可连接 **Playwright MCP服务器**，让 Copilot 驱动真实浏览器测试功能，再发布分支并打开 PR。

在本练习中，你将：

- 了解模型上下文协议（MCP）以及 MCP服务器如何通过新工具扩展 Copilot；
- 将 Playwright MCP服务器添加到工作区；
- 请 Copilot 使用浏览器手动测试筛选功能；
- 发布分支并为筛选工作创建拉取请求。

## 什么是模型上下文协议（MCP）？

智能体模式能够访问编辑器之外的工具时会更加强大。[模型上下文协议（MCP）][mcp-blog-post]为 Copilot 提供了标准方式，以与外部工具和服务通信。

![展示智能体模式内部工作及其如何与上下文、LLM 和工具交互的图，包括 MCP服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

MCP服务器充当 AI 智能体与外部工具和服务之间的桥梁，并负责管理通信。每个服务器代表一组可访问的工具和资源。

常见 MCP服务器包括：

- **[GitHub MCP服务器][github-mcp-server]**：提供管理 GitHub 仓库的 API，可创建仓库、更新内容以及管理 issue 和 PR。
- **[Playwright MCP服务器][playwright-mcp-server]**：提供浏览器自动化功能，可导航页面、填写表单和选择按钮。

GitHub 提供 [MCP 注册表][mcp-registry]以促进发现和生态贡献。

> [!CAUTION]
> 应像对待项目依赖一样审慎处理 MCP服务器。使用前，审查源代码、确认发布者并评估安全影响。

## 审查 MCP 配置

`.vscode/mcp.json`配置当前 VS Code 工作区可用的 MCP服务器。

1. 在 Codespace 中打开该文件。
2. 应已看到 `github`服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

该条目随项目模板提供，使 Copilot 能读取上一课中的 issue。它使用[远程 GitHub MCP服务器][remote-github-mcp-server]，无需本地安装；首次使用工具时会通过 GitHub 完成认证。

## 添加 Playwright MCP服务器

在 `.vscode/mcp.json`中，在 `github`旁添加 `playwright`：

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

保存文件。与远程 `github`服务器不同，`playwright`是本地服务器；VS Code 会运行 `npx @playwright/mcp@latest`启动它。`--headless`使浏览器在 Codespace 中无界面运行。

> [!NOTE]
> Tailspin Toys 已使用 Playwright 测试端到端功能，因此浏览器通常已经安装。如果 Copilot 报告缺少浏览器，可运行 `npx playwright install chromium`再试。

## 启动并信任服务器

VS Code 会按需启动 MCP服务器。在 `.vscode/mcp.json`中选择 `playwright`条目上方的 **Start**启动并确认配置。若提示确认是否信任服务器，请审查配置后选择信任。

## 测试筛选功能

保持应用运行，并请 Copilot 使用 Playwright MCP服务器：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

应用需运行在 `http://localhost:4321`。停止开发服务器时可重新启动。Copilot 将通过浏览器逐步验证并报告。对照 issue 验收标准审查；若发现问题，请请 Copilot 修复后再打开 PR。

## 发布分支并创建拉取请求

确认功能正常后：

1. 在 Codespace 中打开 **Source Control**并审查 Copilot 改动。
2. 选择 **+**暂存改动。
3. 使用 **Sparkle**按钮生成提交消息。

   ![Source Control 面板中的改动](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**推送 `filtering-vscode`分支。

在 Copilot Chat 中选择 **New Chat**并确认已选择 **Agent**。发送：

```text
Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
```

根据需要选择 **Continue**允许操作。首次使用 GitHub 工具时可能要求认证。Copilot 找到 issue并创建 PR 后，打开生成链接审查，不要立即合并。

## 总结和后续步骤

本课中，你：

- 了解了 MCP及其对 Copilot 功能的扩展；
- 添加了 Playwright MCP服务器；
- 在交付前使用真实浏览器测试筛选功能；
- 发布分支并打开筛选 PR。

接下来，[创建自定义智能体][next-lesson]以简化无障碍审查等聚焦任务。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
