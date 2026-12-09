---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業を確認する

このラボでは、ユーザー体験の改善と機能追加に関する複数のタスクで GitHub Copilot を使用しました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、ハイコントラストモードとライトモード切り替えを含むアクセシビリティ機能の実装を依頼しました。コード変更を確認し、必要に応じて Copilot にフィードバックして作業を改善します。

### シナリオ

生成 AI を追加しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードは常にレビューし、通常の DevOps プロセスに従います。チーム全体へレビューを開始する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能の GitHub Copilot 提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は監督なしで非同期にタスクを実行するため、安全性を確保するセキュリティ制約があります。

- Copilotはリポジトリへの読み取り権限と、コード用ブランチへの**書き込み権限のみ**を持つ。
- cloud agentは GitHub Actions 内で動作し、作業用の個別の一時的環境を作成する。
- GitHub Actions ワークフローは実行前に人間の承認が必要。
- [外部リソースへのアクセスは既定で制限される](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも含まれる。

## 生成されたドキュメントを確認する

GitHub Copilot cloud agent が生成した最初の PR、コードへのドキュメント追加を確認します。github.comの標準 PR インターフェイスを使用します。

> [!NOTE]
> PR を確認すると、GitHub Copilotがファイアウォールによってブロックされた警告が表示される場合があります。これは**想定内**です。Copilotは既定で外部リソースへのアクセスが制限され、外部 MCP サーバーへの呼び出しも含まれます。[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. リポジトリへ戻ります。
2. **Pull Requests** を選択して一覧を開きます。
3. **Add missing documentation**などのタイトルの PRを開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PRには **[WIP]** フラグが付いています。その場合は完了まで待ちます。数分かかる場合があります。

4. 準備ができたら **Files changed** タブを選択して変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成された TSDoc doc コメントやドキュメントを含む更新コードを確認します。正確な変更は環境によって異なります。

   TSDoc doc コメント、TypeScript規約、コメントヘッダーを確認します。これらは演習 2 の開始時に確認したカスタム instruction ファイルから適用されています。

6. 更新を確認して問題がなければ、**Conversation** タブへ戻ってスクロールします。
7. ワークフローが承認待ちであるインジケーターが表示されます。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェックセクションでワークフローがキューイングされます。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilotとのプルリクエスト作業は一方的ではありません。PR 内やコードのインラインコメントで、チームメンバーと同様に **@copilot** をタグ付けできます。Copilot はコメントを認識し、新しいセッションを開始して対応します。結果は非決定的なため、依頼内容を固定することはできません。更新依頼の例は次のとおりです。

- 各コードファイルの先頭に目的を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc doc コメントを追加する。
- Astro アプリ構造を説明する README を作成する。

1. コードベースで確認したいドキュメント更新を依頼し、他のユーザーと同様に **@copilot** をタグ付けします。上記のアイデアまたは独自の提案を使用できます。
2. **View Session** を選択して、Copilot が更新作業を行う様子を確認します。新しいセッションが開始されます。
3. **Back to pull request** を選択して PRへ戻れます。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択して変更を確認します。

問題がなくなるまで反復できます。問題がない場合は、PR をドラフトから ready に変更し、main ブランチへマージします。

![Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能を確認する

ゲーム詳細ページに関連ゲームを表示する Issue のために Copilot が生成した PRを確認します。

1. GitHub.comのリポジトリへ戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page**などのタイトルの PRを選択します。
4. **Files changed** タブを選択して生成されたコードを確認します。
5. 更新を確認して問題がなければ、**Conversation** タブへ戻ってスクロールします。
6. ワークフロー承認待ちのインジケーターが表示されます。
7. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR チェックセクションでワークフローがキューイングされます。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespaceでこのブランチへ切り替え、関連ゲーム機能を手動テストできます。Codespaceに移動し、ターミナルを開いて次のコマンドを実行します（`<branch-name>` は Copilot が作成したブランチ名、たとえば **copilot/fix-8**）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot は関連ゲーム機能を構築しました。前回と同様に、Copilot cloud agent と反復して更新を依頼できます。たとえば、表示する関連ゲームの数を調整したり、コメントヘッダーと TSDoc doc コメントを追加するよう依頼できます（カスタム instructions の更新前に割り当てたため、注意してください）。**Conversation** タブでコメントを追加すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能を確認する

カスタムアクセシビリティエージェントを使用して実装されたアクセシビリティ機能を確認します。この PRには、演習 3で割り当てたハイコントラストモードと、演習 4で mission controlから依頼したライトモードの両方が含まれるはずです。

1. GitHub.comのリポジトリへ戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website**などのタイトルの PRを選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PRには **[WIP]** フラグが付いています。その場合は完了まで待ちます。

4. **Files changed** タブを選択して生成されたコードを確認します。
5. 特に次の項目をレビューします。
   - モード切り替え用のトグル UI コンポーネント。
   - ユーザー設定を保持するローカルストレージの使用。
   - ハイコントラストモードとライトモードの CSS／スタイル変更。
   - アクセシビリティ属性（ARIA ラベル、キーボードナビゲーションなど）。
   - モード切り替えを管理する JavaScript／TypeScript コード。

6. 更新を確認して問題がなければ、**Conversation** タブへ戻ってスクロールします。
7. ワークフロー承認待ちのインジケーターが表示されます。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR チェックセクションでワークフローがキューイングされます。問題がなければ、単一の Astro アプリのプロジェクトチェックが成功します。
10. **任意:** Codespaceでこのブランチへ切り替え、アクセシビリティ機能を手動テストできます（`<branch-name>` を Copilot が作成したブランチ名に置き換えます）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリケーションを起動し、ブラウザーでハイコントラストモードとライトモードの切り替えをテストし、リロード後も設定が保持されることを確認します。

カスタムアクセシビリティエージェントが、アクセシビリティのベストプラクティスに沿って Copilot に機能実装を誘導する様子を確認できます。アクセシビリティ上の懸念や改善点があれば、前の PRと同様にコメントで **@copilot** をタグ付けして更新を依頼できます。

## 任意演習 — 委任を継続する

cloud agent は実際のバックログ項目を任せられるときに最も効果的です。リポジトリへ Issue を追加し、Copilotに割り当てる習慣を作ります。

- ゲーム詳細ページに支援者関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agentハーネスを完了しました。このレッスン全体で、次を行いました。

- **リポジトリに含まれるカスタム instruction ファイルを確認**し、後で cloud agent の出力への影響を確認しました。
- **Issue を Copilot cloud agentに割り当て**、環境セットアップ、計画、非同期実行を確認しました。
- アクセシビリティ用の**カスタムエージェントを作成して使用**し、ハイコントラストモードとライトモード切り替えを追加しました。
- **Copilot エージェントページを mission controlとして使用**し、進行中のアクセシビリティセッションを監視・操作しました。
- **cloud agent のプルリクエストを確認して反復改善**し、`@copilot` をタグ付けして変更を依頼し、ワークフローを承認しました。

## 確認と次のステップ

Cloud agent ハーネスを完了しました。他のハーネスはここで練習した内容を補完します。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE内で Copilot Chat エージェントモードと MCP統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — ターミナルから 2 件のレビュー済み変更を提供し、Plan モード、Autopilot モード、エージェントスキル、カスタム QA エージェント、Playwright MCP、Agent Merge、cloud agentへの任意の `/delegate`ブリッジを使用します。

自分のリポジトリで次のアイデアを試してください。

- リファクタリングまたはテストカバレッジの Issue を cloud agent に割り当てる。
- 別の領域向けカスタムエージェントを作成する。
- 別のスタック向けに `copilot-setup-steps.yml`を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent ファイアウォールの設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
