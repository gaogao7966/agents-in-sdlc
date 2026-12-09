---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、オプションのクラウド委任に使用するスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様に、GitHub Copilot CLI には操作用のスラッシュコマンドが多数用意されています。これらのコマンドは高度な機能、内部情報、追加の設定オプションを提供します。`/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などのコマンドはすでに使用しました。ここでは、他の便利なコマンドをいくつか確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` を使用して Copilot の会話コンテキスト管理を確認する。
- `/model` を使用して利用可能なモデルを確認する。
- `/share` によるセッションのエクスポートまたは共有方法を理解する。
- 並行作業、worktree、クラウドエージェントへの委任を行うオプションコマンドを確認する。

## シナリオ

主要な CLI ワークフローは完了しました。ここでは、コンテキスト管理、モデル切り替え、セッション共有、必要に応じて [Copilot cloud agent][about-cloud-agent] に作業を委任するなど、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

規模が大きい、または複雑なタスクでは、モデルの最大コンテキストウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動的にコンパクト化し、スラッシュコマンドで確認または手動でコンパクト化できます。

1. Codespace に戻り、まだ開いていない場合はリポジトリのルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、およびコンテキストがシステム instructions、ツール、メッセージ、空き領域のどのように分割されているかを確認します。
4. 会話をコンパクト化します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を入力して結果を比較します。会話がすでに小規模な場合は、大きな変化がない場合があります。

> [!NOTE]
> コンテキストウィンドウがいっぱいになると、Copilot CLI は会話を自動的にコンパクト化します。タイミングを自分で選択する場合は `/compact` を使用します。無関係なタスクに切り替えて新しい会話を開始する場合は `/clear` または `/new` を使用します。

## モデルを選択する

モデルによって得意分野は異なり、開発者の好みも異なります。Copilot CLIでは、使用するモデルを一覧表示して選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用量情報を確認します。
3. 現在のモデルを使用するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力して学習内容を共有すると、全員が AI ツールの利用方法を向上できます。`/share` コマンドでは、セッションを Markdown または HTML ファイルにエクスポートしたり、共有可能なリンクを作成したり、GitHub gist に公開したりできます。

1. `/help` を入力し、インストールされたバージョンの `/share` オプションを確認します。
2. このセッションを共有する場合は、ローカルの Markdown エクスポートには `/share file` など、目的に合った保存先を選択します。
3. エクスポートした内容を他のユーザーに送信または公開する前に確認します。セッションエクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容を公開しないでください。

## オプション: 拡張または委任

ワークショップの主要部分は完了です。Copilot CLI は規模の大きなタスク向けのコマンドも提供します。

- `/fleet` は独立したサブタスクをサブエージェントに分割し、並行実行できます。
- `/worktree` は個別タスク用の分離された Git worktree を作成できます。
- `/delegate` はタスクを Copilot cloud agent に送信します。cloud agent は非同期で作業し、プルリクエストを作成する場合があります。

これらのコマンドは追加の worktree またはリモート作業を作成する可能性があるため任意です。試す前に、新しく適切にスコープされたタスクを開始し、通常のワークフローで結果を確認してください。非同期エージェントの詳細については、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI のスラッシュコマンドを使用すると、設定、セッション共有、内部動作の確認ができます。このレッスンでは、次のことを行いました。

- `/context` と `/compact` を使用して Copilot の会話コンテキスト管理を確認した。
- `/model` を使用して利用可能なモデルを確認した。
- `/share` によるセッションのエクスポートまたは共有方法を理解した。
- 並行作業、worktree、クラウドエージェントへの委任を行うオプションコマンドを確認した。

Copilot CLI には他にもスラッシュコマンドがあり、さらに多くの機能があります。[学習した内容の確認][next-lesson]と、学習を継続するための次のステップを確認して、この旅を締めくくりましょう。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
