---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用更新通常涉及多个文件，且需要运行测试。Copilot 智能体模式可在 IDE 中更自主地工作：探索项目结构、协调更新、运行测试并修复发现的错误。

> [!NOTE]
> 智能体模式和云智能体面向不同体验。智能体模式在 IDE 中快速反馈并互动；云智能体异步工作，并通过 issue 和拉取请求与团队协作。

在本练习中，你将了解：

- 智能体模式如何探索项目、定位相关文件并协调修改；
- 它如何跨界面和数据层实现新功能；
- 合并前如何审查智能体生成的改动和测试。

## 场景

随着游戏列表增长，需要按类别和发行商筛选。上一课已添加发行商辅助函数，现在通过智能体模式补齐数据层、界面和测试。

## 启动 Tailspin Toys 网站

网站是面向桌游开发者主题的众筹平台，可展示游戏列表和详情。它是单个 Astro 应用，在构建时渲染静态 HTML；页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，没有独立后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，交互通过使用标准 DOM API 的 Astro `<script>`实现。

1. 返回 Codespace并确认已回到 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开终端。
3. 创建筛选分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 启动网站：

   ```bash
   npm run dev
   ```

服务器就绪后会显示类似：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 出现打开浏览器的对话框时，可选择关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择终端中的地址 `http://localhost:4321`。

在 Codespace 中，localhost 链接会重定向到私有的 `<codespace-name>-4321.app.github.dev`地址。

## 浏览网站

运行后可探索：

- **首页**：展示游戏名称、图片和描述；
- **游戏详情页**：选择游戏后查看其标题、描述、发行商和类别。

## 使用 Copilot 浏览待办事项

打开 Copilot Chat 面板并选择 **New Chat**。

1. 在 Chat 的智能体下拉菜单中选择 **Agent**。
2. 从可用模型中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 模型建议具有概率性，可能与研讨会说明有所不同，这是正常现象。

3. 使用以下提示查看待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出 issue 的命令。
5. 审查生成的列表及 Copilot 的优先级建议。

## 审查指令文件

先审查用于向 Copilot 提供上下文的 UI 指令：

1. 打开 `.github/instructions/ui.instructions.md`。
2. 注意其包含：
   - 架构概述；
   - 组件设计、可测试性和无障碍性原则；
   - Astro、Tailwind CSS 和 Drizzle 等指令文件链接。

> [!TIP]
> 指令文件可引用其他指令和项目文件；路径相对于指令文件，可支持复用并拆分复杂指导。

## 实现筛选功能

筛选至少需要三类更新：

- 在 `src/lib/`中添加或完善数据层筛选逻辑；
- 添加或更新筛选行为测试；
- 更新游戏列表页以增加筛选界面。

测试必须通过才能合并。

1. 在 Chat 中继续当前对话或选择 **New Chat**。
2. 选择 **Add Context**、**Instructions**和 **ui**指令。
3. 确认已选择 **Agent**。
4. 确认已选择 **Claude Sonnet 4.5**。
5. 发送：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot 会探索项目、定位数据辅助函数、界面和测试，然后修改文件并运行测试。
7. 在提示运行测试时选择 **Continue**。
8. 在生成和测试过程中可出现失败；Copilot 会迭代修复，直到任务完成且无错误。
9. 审查生成代码是否存在问题。

> [!CAUTION]
> 始终审查 Copilot 或任何 AI 工具生成的代码。

10. 返回浏览器并探索筛选功能。
11. 确认工作正常并审查代码后，在 Copilot Chat 中选择 **Keep**。

## 总结和后续步骤

恭喜！你已使用 Copilot 智能体模式为 Tailspin Toys 网站添加新功能，并了解了：

- 智能体模式如何跨界面、数据层和测试实现功能；
- 智能体如何探索项目并协调修改；
- 合并前如何审查生成改动和测试。

接下来，使用 [Playwright MCP服务器测试功能][next-lesson]并为筛选功能打开 PR。

## 附加探索：实现分页

随着游戏列表增长，还需要分页。可根据本课所学提示 Copilot 实现分页，并考虑：

- 遵循现有最佳实践和指令；
- 决定是否允许选择页面大小或固定大小；
- 在提示中明确提供所需指导；
- 必要时迭代要求改动并提供上下文。

## 资源

- [Copilot ask、edit 和 agent 模式：作用及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
