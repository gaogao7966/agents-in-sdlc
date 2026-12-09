---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]允许你为开发工作流中的特定任务或领域创建专业 AI 助手。通过在仓库的 `.github/agents`文件夹中定义 Markdown 文件，可向 Copilot 提供聚焦的指令、最佳实践、编码模式和领域知识，使它更有效地完成特定工作。团队可将专业知识编入可复用智能体，例如强制遵循 [WCAG][wcag]合规性的无障碍智能体、遵循安全编码实践的安全智能体或维持一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents`文件夹或全局 `~/.copilot/agents`中的 Markdown 文件定义。每个文件至少包含 `name`和 `description`的 YAML frontmatter，后接定义智能体行为、专业领域和指令的 Markdown 提示。

### 自定义智能体与智能体技能的区别

[自定义智能体][custom-agents-concept]与[智能体技能][agent-skills-concept]存在重叠，但职责不同：自定义智能体是执行者，技能是工具。自定义智能体拥有自己的上下文窗口，可在工作中编排技能乃至其他智能体。

> [!NOTE]
> 没有唯一正确的自定义智能体编写方式。应像使用其他 AI 能力一样，通过测试和迭代找到适合环境和场景的方法。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

在本练习中，你将探索：

- 如何定义自定义智能体；
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于让所有用户都能无障碍使用众筹平台，不受视力或偏好限制。用户反馈显示，当前深色主题的文字与背景对比度不足，某些用户难以阅读。设计团队要求实现可随时切换的高对比度模式。

由于无障碍性至关重要，你希望尽快实现该功能，并使用自定义智能体生成实现。

## 审查无障碍自定义智能体

仓库已包含一个无障碍自定义智能体。先审查其内容：

1. 返回 codespace并打开 `.github/agents/accessibility.md`。
2. 查看包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体的 `name`和 `description`frontmatter 为必需项。

3. 浏览后续章节，了解智能体如何指导 Copilot：
   - 生成无障碍网站时的核心职责；
   - 无障碍最佳实践；
   - HTML、CSS 和 JavaScript 示例；
   - 常见陷阱和错误列表。

## 创建并分配 issue

Copilot agents 是集中监控和处理环境中智能体任务的位置。现在分配一个创建高对比度模式的任务：

1. 打开仓库并选择 **Issues**。
2. 选择 **New issue**，再选择 **Blank issue**。
3. 标题设为 `Add high contrast mode to website`。
4. 描述设为：

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

5. 创建 issue。
6. 在右侧选择 **Assign to Copilot**。
7. 在列表中选择 **Accessibility agent**。

    ![云智能体分配界面，突出显示自定义智能体和 accessibility](../../../_images/ex5-select-custom-agent.png)

8. 选择 **Assign**。Copilot 将在后台开始处理任务。

## 总结和后续步骤

本课介绍了面向特定任务和领域的[自定义智能体][custom-agents]。通过将团队专业知识和标准编入可复用智能体，Copilot 能更有效地执行特定类型的工作。

在高对比度模式实现过程中，接下来可关注如何从 mission control [监控和引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [组织中准备使用自定义智能体][org-custom-agents]
- [企业中准备使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
