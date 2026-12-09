---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]可为开发工作流中的特定任务或领域创建专业 AI 助手。通过 `.github/agents`目录中的 Markdown 文件，可向 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识。团队可将无障碍、安全或测试等专业经验编入可复用智能体。

自定义智能体由项目 `.github/agents`或全局 `~/.copilot/agents`中的 Markdown 文件定义。文件至少包含 `name`和 `description`的 YAML frontmatter，后接行为与指令提示。

### 自定义智能体与智能体技能

自定义智能体是执行者，[智能体技能][agent-skills-concept]是工具。自定义智能体拥有独立上下文，可编排技能乃至其他智能体。本实验中的无障碍智能体会根据无障碍指南审查和更新网站，并可调用 PR 工作流或测试技能。

> [!NOTE]
> 没有唯一正确的编写方式。应通过测试和迭代找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

在本练习中，你将：

- 审查现有无障碍自定义智能体；
- 在 Copilot Chat 中使用该智能体实现高对比度模式。

## 场景

Tailspin Toys 致力于让所有用户都能无障碍使用众筹平台。用户反馈指出，部分人因文字与背景对比度不足而难以阅读深色主题。设计团队要求实现可切换的高对比度模式。

## 审查无障碍自定义智能体

仓库已包含无障碍自定义智能体：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 查看包含 `name`和 `description`的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体的 `name`和 `description`为必需项。

3. 审查后续章节，包括：
   - 为无障碍网站生成代码时的核心职责；
   - 无障碍最佳实践；
   - HTML、CSS 和 JavaScript 示例；
   - 常见陷阱和错误。

## 在 Copilot Chat 中使用自定义智能体

VS Code 会在 Copilot Chat 底部的智能体下拉菜单中显示自定义智能体。

1. 确认已选择 **Agent**。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

2. 打开聊天底部的智能体下拉菜单。
3. 选择 **Accessibility agent**。
4. 发送：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot 会探索代码库并提出修改。每项修改都会在聊天中以内联差异和文件路径显示。
6. 聊天顶部的 **Files changed**会更新，以显示智能体修改的工作集。

> [!NOTE]
> 该过程可能需要几分钟。智能体会修改实际文件，包括 Astro组件、CSS和相关测试。

## 总结和后续步骤

本课介绍了面向特定任务的 GitHub Copilot [自定义智能体][custom-agents]。可将团队专业知识和标准编入可复用智能体，使 Copilot 更有效地执行特定工作。

下一步将[监控并引导智能体工作][next-lesson]，审查改动并在相同会话中添加浅色模式。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]

---

| [← 上一课：使用 Playwright MCP服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
