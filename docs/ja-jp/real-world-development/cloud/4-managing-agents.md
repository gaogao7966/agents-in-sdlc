---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、Copilot cloud agent にユーザー体験の改善と機能追加という 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの監視機能は重要です。

GitHub.com の[エージェントページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。この mission controlから、オープンなプルリクエストを持つすべてのエージェントタスクを確認できます。実行された操作を調査し、進行中のセッションを操作して作業を誘導できます。

このレッスンでは、次のことを行います。

- エージェントページを確認して cloud agent タスクを監視する。
- 進行中のセッションを操作して追加機能を依頼する。

## シナリオ

ハイコントラストモードを作成するエージェントを割り当てた後、チームはライトモードも追加する良いタイミンングだと判断しました。サイトスタイルと切り替え機能の更新をすでに行っているため、この機能を含めるのが自然です。エージェントの作業を操作して、ライトモードもハイコントラストモードとともに追加させます。

## Copilot cloud agent タスクを確認する

Copilot cloud agent に割り当てられているすべてのタスクの現在の状態を確認します。

1. [Copilot エージェントページ](https://github.com/copilot/agents)へ移動します。
2. メインペインと左ペインのタスク一覧を確認します。コードベースのドキュメント更新、ゲーム変更 API の生成、Web サイトへのハイコントラストモード追加など、割り当てたタスクが表示されます。
3. 実行中のタスクを選択し、Copilot が実行したタスクを確認します。リポジトリのチェックアウト、Copilot環境の作成、MCP サーバーのセットアップ、割り当てタスク完了の手順などがあります。

> [!NOTE]
> 表示される正確な手順は、Copilot の作業状態と実行方法によって異なります。

4. 右側に表示されるプルリクエスト（PR）ペインにも注意してください。追加監視のために PR と変更ファイルを確認できます。

## cloud agent を操作する

アクティブなタスクを確認したので、ハイコントラストモードの作業中にライトモード切り替えも追加するよう Copilot に依頼します。

1. ハイコントラストモード追加に関するセッションを選択します。タイトルは Copilot が使用する名前と現在の作業状態によって異なります。

    ![mission controlのアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップ完了と作業開始を示すまで数分間セッションを確認します。次のようなメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを追加します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![操作ダイアログを強調したエージェントページの cloud agent タスクスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業フローに追加する様子を確認します。

## Copilot に作業を任せる

前回と同様に、Copilot が更新されたタスクを実行します。メッセージ送信時に作業中だった特定のステップが完了した後、新しいリクエストをフローに組み込みます。

この作業にも数分かかるため、これまで学んだことを振り返る良いタイミングです。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent タスクの中央ハブであるエージェントページを確認しました。この mission controlで、アクティブまたは完了したすべてのタスクを追跡し、実行された作業を確認し、進行中のタスクのリダイレクトや追加ガイダンスを行えます。

- mission controlとエージェントページを確認して cloud agent タスクを監視した。
- 進行中のセッションをリダイレクトして追加機能を依頼した。

Copilot がアクセシビリティ機能の実装を完了したら、[Copilotが作成したプルリクエストの反復改善][next-lesson]へ進みます。

## リソース

- [Copilot エージェントページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
