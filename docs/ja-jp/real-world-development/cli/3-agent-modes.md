---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "Plan でアプローチを合意し、Autopilot で issue からフィルタリングを構築し、Interactive モードで結果を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

小規模な機能を追加しましたが、大きな変更には堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存のワークフローに沿って作業できるため、適切なものを適切な方法で構築できます。ここでは issue を起点に機能を生成し、コードを検証し、動作を確認して、最終的にプロジェクトへマージするエージェント主導の開発プロセスを確認します。

> [!NOTE]
> 機能ワークフローでは同じ会話とブランチを使用します。通常はファイル種別ごとに異なるブランチや PR を使用しますが、ここでは主要な概念に集中するために簡略化します。

このレッスンでは、次の操作を行います。

- GitHub issue から新しい Copilot 会話を開始します。
- Plan モードで要件を定義します。
- Autopilot モードで新機能を実装します。
- コードを確認します。
- 転送されたブラウザーで機能を手動検証します。

## シナリオ

フィルタリング機能は issue で説明されています。Copilot CLI のモードを使用して要件を計画し、実装し、確認します。

## バックグラウンド

ソフトウェア開発チームは issue の作成から始め、実装前に計画をレビューし、コードをビルドしてテストし、動作を手動確認し、PR を作成することが一般的です。チームや organization により詳細は異なりますが、基本的な流れは似ています。

> [!NOTE]
> 実装前に、チームの規約と issue の要件を確認してください。

## 会話モード

- **Interactive:** ユーザーとエージェントが協力します。エージェントが変更案を提示し、続行前に入力を待ちます。
- **Plan:** エージェントが先に計画を作成し、プロジェクトファイルの編集をブロックします。
- **Autopilot:** エージェントがコードの作成、テストの実行、反復を行い、タスクの完了を目指します。

## issue から開始する

1. Codespace に戻ります。停止している場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
4. `main` を更新し、フィルタリング用のブランチを作成します。

   ```bash
   git switch main
   git pull
   git switch -c game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** という issue を選択します。
9. <kbd>C</kbd> を押して issue をプロンプトに追加し、**Session** タブに戻ります。

## フィルタリング機能を計画する

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプト下のモード表示が **Plan** であることを確認します。
2. issue を追加した状態で、次のプロンプトを入力します。

   ```plaintext
   Review this issue and create a detailed implementation plan. Ask me questions if requirements are unclear. Do not edit any project files.
   ```

3. Copilot からフィルタリング方法について質問されたら、希望する動作に基づいて回答します。
4. 計画が完了したら、<kbd>Control</kbd>+<kbd>E</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）を押して計画を展開します。
5. 計画をスクロールして確認します。
6. 決定事項に合わない部分があれば修正を依頼します。

## Autopilot を承認する

1. **Accept plan and build on autopilot (recommended)** または、インストール済みバージョンで類似のラベルのオプションを選択します。
2. プロンプト下のモード表示が **Autopilot** であることを確認します。
3. Copilot が計画に沿って反復し、コードを生成してテストを実行する様子を確認します。

> [!NOTE]
> 承認すると実装がすぐに開始されるため、先に計画を確認してください。依存関係の不足やポート競合が報告された場合は、チェックを完了済みとして扱う前にセットアップを解決してください。

## 実装を確認して検証する

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードにします。モード表示が **Plan** または **Autopilot** ではなくなることを確認します。
2. `/diff` を入力し、フィルタリングの実装とテストを確認します。
3. 結果を issue と計画時に行った決定と比較します。
4. コードを確認したら <kbd>Esc</kbd> を押して差分ビューを終了します。
5. プロジェクトチェックの出力を確認し、失敗があれば Copilot に解決を依頼します。

## 新しい機能を確認する

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app on port 4321 so I can test filtering in a browser.
   ```

2. Codespaces がポート `4321` を利用可能になったら、**Open in Browser** を選択します。
3. カテゴリフィルター、出版社フィルター、計画で決定した組み合わせを試します。
4. リセット動作と結果なしの動作が issue と決定事項に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## まとめと次のステップ

- GitHub issue から新しい Copilot 会話を開始しました。
- Plan モードで要件を定義しました。
- Autopilot モードで機能を実装しました。
- コードを確認しました。
- 転送されたブラウザーで機能を手動検証しました。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
