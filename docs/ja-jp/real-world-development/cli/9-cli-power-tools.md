---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキストの管理、モデルの選択、セッションの共有、クラウドへの委任に使用するスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様に、GitHub Copilot CLI には操作に使用する多数のスラッシュコマンドがあります。これらのコマンドは高度な機能、内部情報、追加の設定オプションを提供します。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` などのコマンドを使用しました。ここでは、その他の便利なコマンドを確認します。

このレッスンでは、次の操作を行います。

- `/context` と `/compact` を使用して、Copilot の会話コンテキスト管理方法を確認します。
- `/model` を使用して利用可能なモデルを確認します。
- `/share` を使用してセッションをエクスポートまたは共有する方法を学習します。
- 並列作業、worktree、cloud agent への委任に使用するオプションのコマンドを確認します。

## シナリオ

主要な CLI ワークフローを完了しました。ここでは、コンテキストの管理、モデルの切り替え、セッションの共有、必要に応じた [Copilot cloud agent][about-cloud-agent]への作業委任など、追加の機能を確認します。

## Copilot CLI のコンテキストを確認する

規模が大きい、または複雑なタスクでは、モデルの最大コンテキストウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動的に圧縮し、スラッシュコマンドで確認または手動圧縮できます。

1. Codespace に戻り、まだ開いていない場合はリポジトリのルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム instruction、ツール、メッセージ、空き領域にどのようにコンテキストが分割されているかを確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を入力し、結果を比較します。会話が短い場合は大きな変化がないことがあります。

> [!NOTE]
> コンテキストウィンドウがいっぱいになると、Copilot CLI は自動的にコンテキストを圧縮します。圧縮するタイミングを選びたい場合は `/compact` を使用します。無関係なタスクに切り替えて新しい会話を開始する場合は、`/clear` または `/new` を使用します。

## モデルを選択する

モデルによって得意な分野が異なり、開発者によって設定の好みも異なります。Copilot CLI では、利用可能なモデルを一覧表示し、使用するモデルを選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを維持するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力して学習内容を共有すると、AI ツールの使い方を改善できます。`/share` コマンドを使用すると、セッションを Markdown または HTML ファイルにエクスポートしたり、共有可能なリンクを作成したり、GitHub gist に公開したりできます。

1. `/help` を入力し、インストール済みバージョンで利用できる `/share` オプションを確認します。
2. このセッションを共有する場合は、ニーズに合った保存先を選択します。ローカルの Markdown エクスポートには `/share file` を使用できます。
3. エクスポートした内容を他のユーザーに送信したり公開したりする前に確認します。セッションのエクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクまたは gist の公開は任意です。チームが共有を意図していないリポジトリまたは会話の内容は公開しないでください。

## オプション: スケールアウトまたは委任

ワークショップの主要部分は完了です。Copilot CLI には、大規模なタスク用のコマンドも用意されています。

- `/fleet`: 独立したサブタスクをサブエージェントに分割し、並列で実行します。
- `/worktree`: 別のタスク用に分離された Git worktree を作成します。
- `/delegate`: タスクを Copilot cloud agent に送信します。cloud agent は非同期で作業し、pull request を作成する場合があります。

これらのコマンドは、追加の worktree またはリモート作業が発生する可能性があるため任意です。試す前に、対象を明確に絞った新しいタスクを開始し、通常のワークフローで結果を確認してください。非同期エージェントの詳細については、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI のスラッシュコマンドを使用すると、設定の変更、セッションの共有、内部での処理状況を確認できます。このレッスンでは、次の操作を行いました。

- `/context` と `/compact` を使用して、Copilot の会話コンテキスト管理方法を確認しました。
- `/model` を使用して利用可能なモデルを確認しました。
- `/share` を使用してセッションをエクスポートまたは共有する方法を学習しました。
- 並列作業、worktree、cloud agent への委任に使用するオプションのコマンドを確認しました。

Copilot CLI には、より多くのスラッシュコマンドが用意されています。[学習内容を振り返り][next-lesson]、学習を継続する次のステップを確認しましょう。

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
