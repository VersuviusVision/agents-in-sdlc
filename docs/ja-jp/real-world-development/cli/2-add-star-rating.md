---
title: "レッスン 2 - 星評価の追加: 最初の成果"
description: "Copilot CLI を使用してゲームカードに小さな変更を加え、転送されたブラウザーで確認し、最初の pull request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したため、プロジェクトへの最初の変更を行います。変更は小規模にします。ゲームのデータにはすでに星評価がありますが、ホームページのゲームカードには表示されていません。エージェントに表示を依頼し、変更を確認して、最初の pull request としてマージします。

このレッスンでは、次の操作を行います。

- 機能ブランチで対象を絞った Copilot の会話を開始します。
- プロジェクトに小規模な変更を依頼します。
- `/diff` を使用して変更を確認します。
- アプリを実行して、転送されたブラウザーで変更を確認します。
- 最初の pull request を作成してマージします。

## シナリオ

Tailspin Toys のゲームカードには星評価が表示されていません。ただし、データには既に `starRating` 値が含まれています。各カードに評価を表示し、評価がない場合は明示的な代替表示を使用する必要があります。

## 会話の構成

Copilot CLI の会話は、プロンプトとエージェント応答を交互に行うストリームです。エージェントはコードを編集し、コマンドを実行し、結果を報告できます。

## 会話を開始して変更を依頼する

1. Codespace に戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
3. 次のコマンドで Copilot を開始します。

   ```bash
   copilot
   ```

4. `/new` を入力し、<kbd>Enter</kbd> を押して新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   On the feature branch we just created, update the game cards on the home page to show the existing starRating. If starRating is null, show the text "No rating yet". Make sure the cards display a numeric rating out of five when present and add tests covering both states.
   ```

## 差分を確認する

1. `/diff` を入力し、変更されたすべてのファイルを確認します。
2. 評価がある場合は数値評価が表示され、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. 両方の状態をテストで確認します。
4. Copilot が実行したチェック結果を確認し、失敗があれば修正を依頼します。
5. 確認が完了したら <kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot を含む生成 AI は確率的であり、決定的ではありません。正確な実装の一致ではなく、動作を確認してください。

## 変更を確認する

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the Tailspin Toys app so I can verify the star-rating changes in my browser.
   ```

2. Codespaces がポート `4321` を利用可能になったら、**Open in Browser** を選択します。
3. ゲームカードに評価が 5 点満点で表示されることを確認します。
4. Copilot にサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初の pull request を作成してマージする

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit these changes on the current feature branch with a concise commit message.
   ```

2. `/pr create` を入力します。Copilot CLI は既存のコミットをプッシュして PR を作成し、PR URL を表示します。
3. Copilot CLI の URL を選択して PR を開きます。
4. 変更されたファイルとチェックを確認します。
5. 準備ができたら **Merge pull request** を選択し、マージを確認します。
6. Codespace に戻り、`/exit` で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git switch main
   git pull
   ```

## まとめと次のステップ

- 機能ブランチで Copilot の会話を開始しました。
- ゲームカードの小規模な変更をエージェントに依頼しました。
- `/diff` で変更を確認しました。
- 転送されたブラウザーで星評価を確認しました。
- 最初の pull request を作成してマージしました。

## リソース

- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
