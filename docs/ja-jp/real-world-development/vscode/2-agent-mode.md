---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの小さな更新でも、複数ファイルの更新やテスト実行が必要になることが一般的です。開発者の作業では、必要なファイルを特定し、変更し、テストを実行し、デバッグし、見落としたファイルを見つけて再度更新する、といった工程を繰り返します。

ここで Copilot エージェントモードが役立ちます。

Copilot エージェントモードは IDE 内でより自律的に動作します。開発者と同様に、既存プロジェクト構造の調査、必要な更新、テストなどタスクの実行、発見した誤りの自動修正を行います。エージェントモードを使用してサイトへ新機能を導入する方法を確認します。

> [!NOTE]
> 名前は似ていますが、エージェントモードとクラウドエージェントは異なる体験向けに設計されています。エージェントモードは IDE内で作業し、迅速なフィードバックと対話を可能にします。クラウドエージェントはチームメンバーと同様に非同期で動作し、Issue とプルリクエスト経由で対話するペアプログラマーとして設計されています。

この演習で学ぶ内容は、次のとおりです。

- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定し、連携した変更を行う方法。
- GitHub Copilot エージェントモードが UI とデータレイヤー全体へ新機能を実装する方法。
- コードベースへマージする前に、Copilot エージェントモードが生成した変更とテストを確認する方法。

## シナリオ

ゲーム一覧が増えるにつれて、ユーザーはカテゴリと出版社で絞り込める必要があります。前の演習で publishers helper を追加したため、ここでは残りのデータレイヤー、UI、テスト作業を Copilot エージェントモードで完了します。

## Tailspin Toys Web サイトを実行する

変更を行う前に、Tailspin Toys Web サイトを確認して現在の機能を理解します。

この Web サイトは、開発者をテーマにしたボードゲーム向けクラウドファンディングプラットフォームです。ゲーム一覧と詳細を表示します。Web サイトは単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページは Drizzle ORM を使用して frontmatter 内からローカル SQLite データベースを直接照会し、バックエンド APIやクライアント側 UIフレームワークは分離していません。再利用可能なデータアクセス helper は `src/lib/` にあり、標準 DOM API を使用する小規模でスコープされた Astro `<script>` で対話機能を追加します。

### Web サイトを起動する

実行を簡単にするため、単一の Astro 開発サーバーを起動する `npm run dev` タスクを用意しています。GitHub Codespaceで次の手順を実行します。

1. Codespace に戻ります。前の演習から `main` に戻っています。
2. <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押して Codespace 内に新しいターミナルウィンドウを開きます。
3. フィルタリング作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備が完了すると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` をブラウザーで開くプロンプトダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながらターミナルの Astro サーバーアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace 使用時は、ターミナルの localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` へ自動転送されます。これは Codespaceへのプライベートトンネルで、この環境が Web サーバーをホストします。

### Web サイトを確認する

Web サイトが起動したら機能を確認できます。主な機能は次のとおりです。

- **ホームページ:** ボードゲームのタイトル、画像、説明を一覧表示します。
- **ゲーム詳細ページ:** ゲームを選択すると、タイトル、説明、出版社、カテゴリなど詳細を含むページへ移動します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を開始する前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。重要な箇所は各手順で指定します。

Web サイトの初期実装は機能していますが、新しい機能を追加して強化します。まずバックログを確認します。テンプレートからプロジェクトをセットアップすると、Issue のバックログが自動作成されます。GitHub Copilot に一覧表示させます。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。**Agent** はファイル全体の計画と実装、ターミナルコマンド実行、ツール呼び出しを自律的に行います。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定モデルを推奨しているわけではありません。ワークショップ作成時に Claude Sonnet 4.5 を使用したため instructionsに含めています。コード提案の一貫性を保ち、良好な体験を提供することを目的しています。ただし、LLM は確率的なため、提案がワークショップの例と異なる場合があります。これは正常で想定されます。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使用する場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信し、GitHub リポジトリのバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して Issue一覧コマンドを実行します。
5. 生成された Issue一覧を確認します。

Copilot はユーザーにとって有用なものを基に、項目の優先順位付けまで行います。

## instruction ファイルを確認する

エージェントにコード生成を開始させる前に、Copilotへ作業コンテキストを提供する instruction ファイルを確認します。[ユーザーインターフェイス（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)ファイルには、サイトへ機能を追加する方法に関するコンテキストがあります。

1. Codespaceで `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の方法に関する全体ガイダンスを確認します。次を含みます。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト可能性、アクセシビリティの原則。
   - Astro、Tailwind CSS、Drizzle など、ファイル形式別の instruction ファイルへのリンク。

> [!TIP]
> instruction ファイルでは、他の instruction ファイルやプロジェクトファイルを参照できます。パスは instruction ファイルの位置からの相対パスです。これにより再利用、複雑な instructions の小分割、例やテンプレートの提供が可能になります。

## フィルタリング機能を実装する

フィルタリングを完了するには、少なくともアプリケーションへ 3 つの更新が必要です。

- データレイヤー（`src/lib/`）の残りのフィルタリングロジックを追加または改善する。
- フィルタリング動作のテストを追加または更新する。
- ゲーム一覧ページを更新し、フィルタリング UI を導入する。

さらに、マージ前にテストを実行して成功させる必要があります。Copilot エージェントモードはこれらのタスクを実行できます。

1. Copilotとの現在の会話を継続するか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** を選択して UI instruction ファイルを指定します。

   ![UI instruction ファイル選択の例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで **Agent** を選択したままにします。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** を選択したままにします。
5. バックログの関連 Issue の要件に基づいて機能実装を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、必要な機能に関連するファイルを特定する様子を確認します。データレイヤー helper、UI、テストを検出し、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクトファイルを調査するスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> プロジェクト調査、ファイル変更、テスト実行など複数タスクを実行します。タスクやコードベースの複雑さによって数分かかる場合があります。作業中にエディターへ **Keep** と **Undo** ボタンが表示される場合があります。Copilot の作業完了時には、すべての変更に対して **Keep** または **Undo** が表示されます。作業中に選択する必要はありません。

7. Copilot のプロンプトに従い、**Continue** を選択してテストを実行します。

   ![テスト実行の確認を求める Copilot Chat ペインのダイアログスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したりテストが失敗したりする場合があります。問題ありません。Copilot はコード生成とテストを反復し、タスク完了時にエラーがない状態を目指します。

   ![Copilot エージェントモードの完成したチャットセッションを示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに潜在的な問題がないか確認します。

> [!CAUTION]
> CopilotやAIツールが生成したコードは常にレビューすることが重要です。

10. サイトが起動しているブラウザーへ戻り、新機能を確認します。
11. 動作とコードを確認して問題がない場合、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot エージェントモードを使用して Tailspin Toys サイトへ新機能を追加しました。

- GitHub Copilot エージェントモードが UI とデータレイヤー全体へ新機能を実装する方法。
- Copilot エージェントモードがプロジェクトを調査し、関連ファイルを特定し、連携した変更を行う方法。
- コードベースへマージする前に、生成された変更とテストを確認する方法。

次は、[Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### ボーナス演習：ページングを実装する

ゲーム一覧が増えるため、ページングを有効化する必要があります。この演習で学んだスキルを使用し、Copilot にページング実装を依頼します。考慮事項は次のとおりです。

- 既存の instruction ファイルを使用するなど、既存のベストプラクティスに従う。
- ページサイズの選択をユーザーに許可するか固定するか、ページング実装方法を検討する。
- プロンプトに目的の実装に必要なガイダンスを含める。
- GitHub Copilotとの反復が必要になる場合があります。変更を依頼し、コンテキストを提供するのが Copilot との通常の流れです。

## リソース

- [Copilot の Ask、Edit、Agent モード: 役割と使用場面][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
