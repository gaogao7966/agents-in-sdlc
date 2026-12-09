---
title: "実世界の開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオと、完成度の高いアプリケーション、共有バックログを使用して、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用します。変更の計画、コードの作成、動作のテスト、プルリクエストのレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

あなたは、ボードゲームをテーマにしたクラウドファンディングを提供する架空の企業「Tailspin Toys」の新人開発者です。チームのバックログは、すぐに取り掛かれる GitHub Issue として登録されています。フィルタリングやページネーションなどの機能開発に加え、アクセシビリティやコーディング規約などの品質向上項目も含まれています。

## 環境を選択する

GitHub Copilot は、作業場所を問わず利用できます。作成方法に合った環境を選択してください。各ワークショップは専用のセットアップから始まり、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルからエージェントアシスタントを使用します。Plan モードと Autopilot モード、instructions、skills、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを操作します。

### [GitHub Copilot app][app]

デスクトップアプリで並行エージェントセッションを実行し、セッションモードを切り替え、キャンバスで共同作業を行い、GitHub Issue とプルリクエストを管理します。

### [GitHub Copilot cloud agent][cloud]

非同期エージェントに GitHub Issue を割り当て、作業を指示、進行状況を監視し、エージェントが作成したプルリクエストをレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れることなく、Copilot Chat のエージェントモード、MCP サーバー、カスタムエージェントを操作します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
