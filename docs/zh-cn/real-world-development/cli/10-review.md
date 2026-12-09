---
title: "第 10 课 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义功能和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在连续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI。你：

- 准备了 Codespace，安装 Copilot CLI，探索项目并找到了预置的筛选 issue。
- 添加星级评分，在转发浏览器中审查结果，并手动合并第一个拉取请求（PR）。
- 从筛选 issue 开始，在 Plan 模式中定义方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义指令引导智能体，然后自定义现有的 `quality-checks` 技能并运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议（MCP）服务器，并通过真实浏览器探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整筛选改动，并为筛选 PR 授权 Agent Merge。
- 探索用于上下文、模型、共享和可选云端委派的斜杠命令。

## 交付成果

研讨会包含两个 PR 里程碑，每个里程碑都从更新后的 `main` 建立自己的分支：

1. **星级评分：**在游戏卡片上显示现有 `starRating` 和明确的未评分状态。
2. **筛选与质量工作流：**实现筛选，更新指令并应用于功能，自定义 `quality-checks` 报告，创建 QA 配置，并包含相关测试。

从规划筛选到打开 PR，你始终使用相同的对话和分支。为简化研讨会，这些工作合并到了一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动测试、自己的浏览器检查，以及 Copilot通过 MCP进行的浏览器探索。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新的格式报告。QA 将这些结果与需求和测试覆盖率审查结合起来，再进入 PR。

新增测试应填补真正的缺口；无需新增测试的 QA 运行也可能是正确的。授权合并前，应审查代码和证据，并在改动后刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响其工作。在本研讨会中，你更新了指令、自定义了技能、创建了 QA 配置，并配置了 MCP服务器。可跨对话复用这些自定义内容，并随着团队需求变化进行调整。指令设定标准，技能描述可重复任务，自定义智能体定义专家角色，MCP服务器连接外部工具。审查实际改动和工具结果，不要只看智能体摘要。

根据任务匹配**模式和模型**。使用 **Plan**在构建前思考方案，使用 **Interactive**对聚焦改动保持参与，使用 **Autopilot**处理范围明确的任务。日常编辑可选择更快的模型，复杂工作可选择能力更强的模型。

基础设施再完善，上下文仍然至关重要。清晰说明要构建*什么*、*为什么*以及*如何*构建，会显著改变输出。

## 更多探索

核心工作流已经覆盖。还有一些值得了解的 CLI 功能：

- `/review`：请代码审查智能体分析改动。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：并行编排独立子任务。
- `/worktree`：隔离独立任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

提高任何工具的熟练度，最好的方法就是持续使用！可用于生产代码、业余代码，也可用于那个你心里构想多年却一直没动手的小应用。与团队分享你的经验，并向他们学习。除此之外，请继续探索文档。

如果想从终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，可探索 [VS Code 研讨会][vscode]、[GitHub Copilot 应用研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
