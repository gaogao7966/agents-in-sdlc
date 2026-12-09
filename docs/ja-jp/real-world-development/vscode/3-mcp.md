---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードを使用してフィルタリング機能を構築しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認します。アプリを手動で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーを操作させて機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol（MCP）と、MCP サーバーが Copilot のツールを拡張する仕組みを理解する。
- ワークスペースに Playwright MCP サーバーを追加する。
- Copilot にブラウザーでフィルタリング機能を手動テストさせる。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成する。

## Model Context Protocol（MCP）とは

エージェントモードはエディターの外部へアクセスできることで、さらに強力になります。Model Context Protocol（MCP）はその仕組みであり、エージェントが外部ツールやサービスと対話するための標準です。

![エージェントモードの内部構造と、MCP サーバーや VS Code 拡張機能から提供されるツールを含むコンテキスト、LLM、ツールとの相互作用を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使用すると、AI エージェントは外部ツールやサービスとリアルタイムに通信でき、リソース経由で最新情報を取得し、ツール経由でユーザーの代わりに操作を実行できます。

これらのツールとリソースには MCP サーバー経由でアクセスします。MCP サーバーは AI エージェントと外部ツール／サービスの橋渡し役です。既存 API、NPM パッケージなどのローカルツールなど、各 MCP サーバーはアクセス可能な特定のツールとリソースを管理します。

代表的な MCP サーバーには次があります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server):** GitHub リポジトリを管理する API セットへのアクセスを提供します。リポジトリ作成、更新、Issueやプルリクエスト管理などを実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp):** Playwright を使用したブラウザー自動化機能を提供し、Web ページの移動、フォーム入力、ボタン選択などを実行できます。

GitHub はエコシステムでの発見性と貢献を高めるため、[MCP レジストリ](https://github.com/mcp)を提供しています。

> [!CAUTION]
> セキュリティ上、MCP サーバーはプロジェクトの他の依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティ上の影響を検討してください。信頼できる MCP サーバーのみを使用し、機密リソースや操作へのアクセス付与には注意してください。

## MCP 設定を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで利用可能な MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. 次のように `github` サーバーがすでに設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクトテンプレートに含まれているため、前の演習で Copilot がバックログの Issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使用するためローカルインストールは不要です。VS Code が HTTP経由で接続し、Copilot がツールを最初に使用する際に GitHub 認証を求めます。

## Playwright MCP サーバーを追加する

ここでは 2 番目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は Copilot に制御可能なブラウザーを提供します。

1. `.vscode/mcp.json` に `github` と並べて `playwright` エントリを追加し、次の構成にします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル**サーバーです。VS Code は `npx @playwright/mcp@latest` を実行してローカルで起動します。`--headless` フラグはブラウザーを表示ウィンドウなしで実行し、デスクトップを持たない Codespaceで必要です。

> [!NOTE]
> Tailspin Toys プロジェクトではエンドツーエンドテストに Playwright を使用しているため、必要なブラウザーは通常すでにインストールされています。ブラウザーがないという報告がある場合は、Copilot に `npx playwright install chromium` を実行させて再試行してください。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**オンデマンド**で起動します。Copilot がサーバーのツールを初めて必要としたときに VS Code が起動し、信頼確認を求めます。

1. `.vscode/mcp.json` の `playwright` エントリ上に **Start** 操作が表示されます。選択してサーバーを起動し、設定が正しいことを確認します。
2. サーバーを信頼するか確認されたら、設定を確認して信頼を選択します。

手動起動は任意です。省略した場合も、次の手順で Copilot がツールを初めて使用するときにサーバーが起動し、信頼確認が表示されます。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使用すると、Copilot が実ブラウザーを操作できます。作業確認のために自分でページを操作する代わりに、エージェントがページを開き、移動、フィルター適用、結果取得を行い、結果を報告します。会話を離れずに機能の動作を最速で確認できます。

内部では、Playwright MCP サーバーはスクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使用します。ボタン、リンク、リスト項目など、支援技術と同じ構造化されたラベル付き要素を基に判断するため、機能チェックが簡易アクセシビリティ確認にもなります。

サーバーを接続しアプリを起動したら、Copilot に構築したフィルタリング機能を実行させます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。Issue の受入基準と照らして要約を確認します。問題があればフォローアップ質問を行うか、プルリクエスト作成前に修正を依頼してください。

> [!NOTE]
> このテストではアプリが `http://localhost:4321`で動作している必要があります。開発サーバーを停止した場合は、プロンプト送信前に再起動してください。Copilot が Playwright MCP サーバーを初めて使用する場合はブラウザーをダウンロードする必要があります。ブラウザーがないと報告されたら、`npx playwright install chromium` を実行させて再試行してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したら、チームがレビューできるプルリクエスト（PR）を作成します。最初に `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更をステージングします。
3. **Sparkle** ボタンを使用してコミットメッセージを生成します。

   ![変更を示す Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリへプッシュします。

## プルリクエストを作成する

github.com または GitHub CLIなど、PR の作成方法はいくつかあります。すでに GitHub Copilot を使用しているため、Copilot に作成させます。関連 Issue を見つけ、Issue に関連付けた PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. エージェントドロップダウンで **Agent** を選択し、Copilot が GitHubツールを使用できるようにします。
3. Copilot に PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、情報収集と操作に必要な作業を Copilot に許可します。GitHubツールの初回使用時は GitHub 認証を求められる場合があります。指示に従って許可してください。
5. Copilot が Issue を検索し、正しい Issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択してプルリクエストを確認します。まだ**マージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol（MCP）と、MCP サーバーが Copilot のツールを拡張する仕組みを理解しました。
- Playwright MCP サーバーをワークスペースに追加しました。
- 出荷前にブラウザーでフィルタリング機能を手動テストするために使用しました。
- ブランチを公開し、フィルタリング作業の PR を作成しました。

MCP サーバーを機能テストに使用しました。MCP は Copilot を拡張する方法の一つです。次は、アクセシビリティレビューなどの専門タスクを効率化する[カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCP とは何か、なぜ注目されるのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
