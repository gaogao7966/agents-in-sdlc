---
title: "练习 0：准备工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，需要做好准备。你将创建自己的 Tailspin Toys 仓库副本，并启动可用于编辑指令文件和审查云智能体成果的 [codespace][codespaces]。

## 设置实验仓库

先从 [模板][template-repository]创建代码仓库副本。新实例包含实验所需的全部文件。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template**，再选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果研讨会由 GitHub 或 Microsoft 主持，请遵循导师说明；否则，请在你有权使用 GitHub Copilot 的组织中创建仓库。

    ![输入仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下创建的仓库路径（**organization-or-user-name/repository-name**），后续实验中会用到。

## 创建 codespace

接下来使用 codespace 完成练习。

[GitHub Codespaces][codespaces]是一个云端开发环境，可直接在浏览器中编写、运行和调试代码，并提供包含多语言、扩展和工具支持的完整 IDE。

1. 打开新建的仓库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，再选择 **+** 按钮创建新的 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

创建 codespace 可能需要几分钟，但仍比手动安装所有服务快得多。这段时间可用于探索 GitHub Copilot 的其他功能。

> [!CAUTION]
> 后续练习会回到此 codespace。暂时先保留浏览器标签页。

> [!NOTE]
> 本研讨会支持在 codespace 或本地 [dev container][dev-containers]中运行。两者都能确保环境具备顺利完成所需的前置条件。如果选择本地运行，请在 VS Code 中打开克隆仓库，并在提示时选择 **Reopen in Container**；VS Code 会构建与 codespace 相同的 dev container。

## 总结

恭喜，你已创建实验仓库副本，并开始创建之后与 Copilot 云智能体协作所使用的 codespace！

## 下一步

接下来添加云智能体要遵循的自定义指令。继续阅读[练习 1：自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建仓库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
