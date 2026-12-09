---
title: "练习 0：准备工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要做好准备。你将创建自己的 Tailspin Toys 仓库副本、启动 [codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 正常运行。

## 设置实验仓库

从 [模板][template-repository]创建仓库副本。新实例包含实验所需文件。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在仓库页面选择 **Use this template**，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果研讨会由 GitHub 或 Microsoft 主持，请遵循导师说明；否则，在你有权使用 GitHub Copilot 的组织中创建仓库。

    ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下仓库路径（**organization-or-user-name/repository-name**），后续会用到。

> [!NOTE]
> **待办事项已准备好**
>
> 从模板创建仓库后，会自动创建一批 GitHub issue。整个研讨会都会使用这些 issue，无需自行创建。

## 创建 codespace

[GitHub Codespaces][codespaces]是云端开发环境，可直接在浏览器中编写、运行和调试代码，并提供包含多语言、扩展和工具的完整 IDE。

1. 打开新建的仓库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，再选择 **+** 按钮创建 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

创建可能需要几分钟，但仍比手动安装所有服务快得多。

> [!CAUTION]
> 后续练习会回到此 codespace。暂时保留浏览器标签页。

> [!NOTE]
> 本研讨会可在 codespace 或本地 [dev container][dev-containers]中运行。两者都会提供完整前置条件。若选择本地运行，请在 VS Code 中打开克隆仓库，并在提示时选择 **Reopen in Container**。

## 使用 GitHub Copilot Chat 和智能体模式

若要使用 Copilot Chat 智能体模式，需要安装 GitHub Copilot Chat 扩展；在 GitHub Codespace 中通常已预装。

> [!TIP]
> 如果尚未安装，可从 [Visual Studio Code Marketplace][copilot-chat-extension]安装，或在扩展视图中搜索 **GitHub Copilot Chat**并选择 **Install**。

1. 返回 codespace。
2. 如果编辑器右侧未显示 Copilot Chat，请选择顶部的 **Copilot Chat**图标。
3. 在 Copilot Chat 窗口输入 `Hello world`并按 Enter。
4. 未认证时，按提示登录 GitHub 帐户并完成认证。

    ![Copilot Chat 身份验证提示示例](../../../_images/ex1-copilot-authentication.png)

## 总结

恭喜，你已创建实验仓库副本，并开始为编写代码而创建的 codespace！

## 下一步

继续阅读[练习 1：自定义指令][next-lesson]，向 Copilot 传授项目规范。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
