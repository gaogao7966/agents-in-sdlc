---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

正如我们已经强调的，编写代码不仅是编写代码本身，还需要处理数据、外部服务，并允许 Copilot 使用更多自动化工具。这正是 MCP 服务器发挥作用的地方。MCP（Model Context Protocol）服务器让 Copilot 能扩展到 CLI 内置功能之外，为它提供更多工具和服务。

在本课中，你将：

- 了解模型上下文协议（MCP）以及 Copilot CLI 如何使用它。
- 在 Playwright MCP 尚不可用时添加该服务器。
- 请智能体驱动浏览器并探索筛选功能。

## 场景

虽然单元测试和端到端测试很重要，但验证界面更新仍需要实际与界面交互。你希望 Copilot 能像用户一样使用正在开发的网站，以进一步自动化变更，并增强对更新行为符合预期的信心。

## 什么是模型上下文协议（MCP）？

[模型上下文协议（MCP）][mcp-blog-post]为 AI 智能体提供了与外部工具和服务通信的方式。通过 MCP，AI 智能体能够实时与外部工具和服务通信，从而访问最新信息并代你执行操作。

这些工具和资源通过 MCP 服务器访问；MCP 服务器充当智能体与外部工具和服务之间的桥梁。每个 MCP 服务器代表一组可供 AI 智能体访问的工具和资源。

常见的现有 MCP 服务器包括：

- **[GitHub MCP 服务器][github-mcp]**：提供用于管理 GitHub 仓库、issue 和拉取请求的 API。
- **[Playwright MCP 服务器][playwright-mcp-server]**：提供使用 Playwright 的浏览器自动化功能。

还有许多其他 MCP 服务器。GitHub 提供了 [MCP 注册表][mcp-registry]，以提高生态系统的可发现性并促进贡献。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前，请审查其源代码，确认发布者，并考虑安全影响。

## 添加 Playwright MCP 服务器

如果 Playwright MCP 服务器尚不可用，请添加它，以便 Copilot 能像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI 已配置 Playwright MCP，请跳过以下设置步骤并继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令，以打开添加 MCP 服务器的对话框：

   ```plaintext
   /mcp add
   ```

3. 在 name 字段中输入 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，然后按 <kbd>Tab</kbd>。
5. 在 **Command** 对话框中粘贴：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新 MCP 服务器。
7. 按 <kbd>Esc</kbd>退出 MCP 对话框。

## 请 Copilot 通过 Playwright 探索功能

之前你已手动确认功能符合预期。现在可以使用 Copilot 中的 Playwright MCP 服务器完成相同验证！

1. 使用以下提示，请 Copilot 使用 Playwright MCP 验证功能：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 实际上无需明确要求 Copilot 使用 MCP 服务器，因为它通常会自行发现并使用。由于你知道应使用哪个工具，适当提示仍有助于指引方向，并有助于获得更一致的结果、节省 token。

2. 查看 Copilot 在浏览器中执行的各个步骤，以确认功能正常。
3. 阅读报告并确保一切行为符合预期。

Copilot 将启动服务器、使用 Playwright 与网站交互、停止服务器并提供报告。

## 总结和后续步骤

恭喜，你已使用 Playwright MCP 服务器在 Copilot CLI 中的真实浏览器里探索了功能！回顾一下，你：

- 了解了模型上下文协议（MCP）及其用途。
- 添加了 Playwright MCP 服务器（如果尚未安装）。
- 请智能体在浏览器中驱动筛选功能并进行验证。

接下来，你将[创建一个 QA 自定义智能体][next-lesson]，将技能和浏览器工具合并为专家角色。

## 资源

- [MCP 是什么，为什么人人都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP 服务器][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
