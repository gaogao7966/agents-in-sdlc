---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app を使用して Pages ワークフローを設定し、プルリクエストをレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使用して、Space Quiz を一般公開します。Copilot がワークフローを準備し、デプロイを案内しますが、変更のレビューとサイトが稼働していることの確認は学習者の責任です。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages デプロイの設定を依頼する。
- ワークフローとプルリクエストをマージ前にレビューする。
- デプロイ状況を確認し、公開されたサイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、ユーザーが簡単に試せる公開方法が必要です。単一ファイルのサイトを GitHub Pages に公開すると、サーバーやランタイム依存関係を追加せずに公開 URL から利用できます。

## Copilot にデプロイの準備を依頼する

> [!WARNING]
> プルリクエストを作成すると、コードをコミットしてプッシュする場合があります。プロンプトを送信する前に、承認設定とデプロイ先リポジトリを確認してください。**Approve all** を選択している場合は、個別の確認プロンプトは表示されません。

Copilot app の `space-quiz` セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. README はリポジトリに存在しない場合のみ追加されたことを確認します。
2. プルリクエストの変更をレビューし、ワークフローのビルドとデプロイ手順、トリガー、権限を確認します。
3. マージされていないプルリクエストではなく、デフォルトブランチからデプロイされることを確認します。
4. 修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要なプルリクエストチェックがすべて完了するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みのプルリクエストのマージ、リポジトリの Pages 設定変更、サイトの公開をエージェントに承認するものです。レビューを完了し、リポジトリとプルリクエストを確認した後にのみ送信してください。承認設定により、追加の確認なしにこれらの操作が実行される場合があります。

`<PR_NUMBER>` をレビューしたプルリクエストの番号に置き換えて、この別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![3 構成の図: マージされた space-quiz プルリクエスト、Build website、Upload artifact、Deploy to Pages のステップを含む GitHub Actions Deploy website 実行、公開された yourname.github.io/space-quiz/ の Space Quiz](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで進行状況を確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化またはマージを実行できない場合は、エージェントから提示された手順に従ってください。デプロイが成功し、公開サイトが読み込まれるまでタスクは完了とみなさないでください。

## まとめと次のステップ

Space Quiz が公開サイトとして利用可能になり、エージェントの報告だけに頼らずデプロイを確認しました。[レッスン 13: レビューと次のステップ][next-lesson] に進んでください。

[next-lesson]: ../13-review/
