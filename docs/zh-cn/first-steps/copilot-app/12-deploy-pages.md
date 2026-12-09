---
title: "第 12 课 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot 应用配置 Pages 工作流，审查其拉取请求，并验证运行中的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 部署，让 Space Quiz 可以公开访问。Copilot 可以准备工作流并指导部署，但你仍需负责审查变更并确认网站已上线。

在本课中，你将：

- 请 Copilot 配置 GitHub Pages 部署。
- 合并前审查工作流和拉取请求。
- 跟踪部署并验证已发布的网站。

## 场景

Space Quiz 已经位于 GitHub 仓库中，但人们仍需要一种简单的方法来尝试它。使用 GitHub Pages 发布这个单文件网站，无需服务器或运行时依赖，即可通过公共 URL 访问。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送此提示前，请审查审批设置和目标仓库。启用 **Approve all** 后，不应期望出现单独的确认提示。

在 `space-quiz` 的 Copilot 应用会话中，发送以下提示：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和拉取请求

1. 确认只有在仓库尚未存在 README 时才添加 README。
2. 审查拉取请求中的变更，包括工作流的构建和部署步骤、触发器及权限。
3. 确认工作流从默认分支部署，而不是从未合并的拉取请求部署。
4. 请求修正并审查更新后的差异。在授权合并前，等待所需的拉取请求检查通过。

## 授权合并与部署

> [!WARNING]
> 以下提示授权智能体合并已审查的拉取请求、更改仓库的 Pages 设置并发布网站。只有在完成审查并确认仓库和拉取请求后才能发送。审批设置可能允许这些操作在没有其他确认提示的情况下执行。

将 `<PR_NUMBER>` 替换为你审查过的拉取请求编号，然后发送此单独提示：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段图：已合并的 space-quiz 拉取请求；成功运行的 GitHub Actions Deploy website，其中包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的运行中 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行，直到成功。
2. 打开报告的 URL 并确认 Space Quiz 能正常加载。

如果智能体无法启用 Pages 或合并拉取请求，请按照它提供的具体说明操作。只有在部署成功且实时网站能够加载后，才能将任务视为完成。

## 总结和后续步骤

你的 Space Quiz 现已作为实时网站提供，并且你已验证部署，而不是仅依赖智能体的报告。继续[第 13 课：回顾与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
