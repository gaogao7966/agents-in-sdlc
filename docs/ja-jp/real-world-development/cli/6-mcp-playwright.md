---
title: "レッスン 6 - Playwright MCP を使用して機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

すでに説明したように、コード作成以上の作業があります。データや外部サービスを扱い、Copilot で追加の自動化を利用できるようにする必要があります。ここで MCP サーバーが役立ちます。MCP サーバーは Copilot を CLI の組み込み機能だけに依存させず、より多くのツールとサービスを利用できるようにします。

このレッスンでは、次のことを行います。

- Model Context Protocol（MCP）と、Copilot CLI が MCP を使用する仕組みを理解する。
- 利用できない場合は Playwright MCP サーバーを追加する。
- エージェントにブラウザー操作とフィルタリング機能の確認を依頼する。

## シナリオ

ユニットテストとエンドツーエンドテストは重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。ユーザーと同じ方法で作業中の Web サイトを操作できるようにして変更をさらに自動化し、更新が期待通りに動作する確信を高めます。

## Model Context Protocol（MCP）とは

[Model Context Protocol（MCP)][mcp-blog-post] は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使用すると、AI エージェントは外部ツールやサービスとリアルタイムに通信できます。最新情報へのアクセスやユーザーの代わりの操作が可能になります。

これらのツールとリソースには MCP サーバー経由でアクセスします。MCP サーバーは AI エージェントと外部ツール／サービスの橋渡し役です。各 MCP サーバーは、AI エージェントが利用できる特定のツールとリソースを提供します。

代表的な MCP サーバーには次があります。

- **[GitHub MCP Server][github-mcp]:** GitHub リポジトリ、Issue、プルリクエストを管理する API へのアクセスを提供します。
- **[Playwright MCP Server][playwright-mcp-server]:** Playwright を使用したブラウザー自動化機能を提供します。

他にも多数の MCP サーバーがあります。GitHub はエコシステムの発見と貢献を促進する [MCP レジストリ][mcp-registry]を提供しています。

> [!CAUTION]
> MCP サーバーはプロジェクトの他の依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティ上の影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用できない場合は、ユーザーと同じ方法で Copilot が Web サイトを操作できるよう追加します。

> [!NOTE]
> Playwright MCP がすでに Copilot CLI に設定されている場合は、セットアップ手順を省略して次のセクションへ進んでください。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. Name に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. サーバータイプとして **STDIO** を <kbd>Enter</kbd> で確認し、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）を押して新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright を使用して Copilot に機能を確認させる

これまで機能の動作を手動で確認しました。ここでは Copilot で利用できる Playwright MCP サーバーを使用して同じ確認を行います。

1. 次のプロンプトを使用し、Copilot に Playwright MCP サーバーで機能を検証させます。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常、使用する MCP サーバーを自動的に判断するため、明示的に指定する必要はありません。ただし、何を使用すべきかが分かっている場合は、方向を示すことで一貫した結果を得やすく、不要なトークン消費も抑えられます。

2. Copilot がブラウザーで機能を確認する手順を列挙する様子を確認します。
3. レポートを読み、すべての動作が期待通りか確認します。

Copilot はサーバーを起動し、Playwright を使用して Web サイトを操作し、サーバーを停止してレポートを提示します。

## まとめと次のステップ

Copilot CLI から実ブラウザーで Playwright MCP サーバーを使用して機能を確認できました。

- Model Context Protocol（MCP）と、Copilot CLI の MCP 利用方法を理解しました。
- 利用できない場合は Playwright MCP サーバーを追加しました。
- エージェントにブラウザー操作とフィルタリング機能の確認を依頼しました。

次は、スキルとブラウザーツールを専門的な役割として統合する [QA カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ注目されるのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
