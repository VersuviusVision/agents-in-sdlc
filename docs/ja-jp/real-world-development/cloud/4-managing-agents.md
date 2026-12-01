---
title: "演習 4 - エージェントの管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

この演習では、Copilot agents ページを使用して cloud agent のタスクを監視し、セッションの進行中に作業を操作します。

この演習で行うこと：

- agents ページで実行中のタスクを確認します。
- エージェントセッションに follow-up プロンプトを送信します。
- 完了した作業と pull request を確認します。

## シナリオ

アクセシビリティエージェントがハイコントラストモードを実装しています。変更の進行状況を確認し、必要に応じて方向を修正します。

## agents ページを確認する

1. [Copilot agents page](https://github.com/copilot/agents) を開きます。
2. 実行中または完了した task を選択します。
3. エージェントが実行した操作を確認します。調査、ファイル変更、テスト、pull request 作成などが含まれる場合があります。

> [!NOTE]
> 表示される手順は、Copilot の作業状態とエージェントが選択したアプローチによって異なります。

## cloud agent を操作する

1. セッションで follow-up プロンプトを送信します。
2. エージェントに、ハイコントラストモードに加えてライトモード向けの改善を提案させることができます。
3. 望ましくない方向に進んでいる場合は、停止またはキャンセルして要件を明確にします。

   ```plaintext
   Stop the current approach and keep the change focused on high-contrast mode only. Preserve existing light mode styles.
   ```

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. 完了メッセージと変更されたファイルを確認します。

## 作業を確認する

1. 作成された pull request を開きます。
2. Files changed タブで差分を確認します。
3. アクセシビリティ要件、キーボード操作、セマンティック HTML、ローカルストレージの保存を確認します。
4. 必要なチェックが通過したことを確認してからマージします。

## まとめと次のステップ

- mission control と agents ページで cloud agent のタスクを監視しました。
- セッションの進行中にエージェントを操作しました。
- 最終的な変更と pull request を確認しました。

## リソース

- [カスタムエージェントについて][custom-agents]

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/about-custom-agents
