---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使用すると、GitHub Copilot がクラウド上で非同期に作業できます。GitHub の Issue を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を加えてプルリクエストを作成します。作業中も別の作業を進められます。

これらの演習では、cloud agent が従うカスタム instructions を追加し、GitHub Issue を割り当てて実装させます。カスタムエージェントを確認して使用し、そのアプローチを調整します。また、エージェントダッシュボードからセッションを監視および操作し、最後にプルリクエストをレビューして結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 準備][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. カスタム instructions][ex1] | コンテキスト | cloud agent が従うカスタム instructions を追加する |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当てる |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用する |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視して操作する |
| [5.反復改善][ex5] | レビュー | PR を確認し、Copilot の作業を反復改善して次のステップを選択する |

## 準備

このワークショップに参加する前に、次の準備を確認してください。

- [ ] GitHub アカウントで、**Copilot Student、Pro、Pro+、Business、または Enterprise** プランが有効になっている
- [ ] アカウントまたは組織で Copilot cloud agent が有効になっている

> [!TIP]
> 有料プランを利用していませんか？認定学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI 機能が含まれています。このプランでもすべての演習を完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> cloud agent は **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free では利用できません。Copilot Business または Enterprise の場合は、管理者が組織で有効化する必要があります。

> [!NOTE]
> このワークショップでは MCP を扱いません。Copilot で MCP サーバーを使用する方法については、[CLI ワークショップ](../cli/)または [VS Code ワークショップ](../vscode/)を参照してください。

## はじめに

**[演習 0: 準備から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
