---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルタリング、instructions、skill の更新、QA プロファイル、テストをまとめて確認し、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、skill の更新、品質保証（QA）プロファイル、テストを 1つのブランチに保存しました。ここでは変更全体を確認し、pull request を作成します。星評価の PR は手動でマージしました。今回は **Agent Merge** を使用してマージプロセスを管理します。

> [!NOTE]
> 通常は機能、instruction の更新、skill の更新、QA エージェントを複数の PR に分割します。ワークショップでは、フィルタリングと品質に関する作業全体を 1つの会話とブランチにまとめ、この PR に含めています。

このレッスンでは、次の操作を行います。

- Agent Merge とマージライフサイクルの自動化を理解します。
- 機能変更と検証結果を確認します。
- フィルタリング PR を作成します。
- 確認後に Agent Merge を有効化し、PR がマージされたことを確認します。

## シナリオ

フィルタリングの実装と品質向上の変更が 1つのブランチに集約されています。確認後に PR を作成し、Agent Merge を有効化します。

## Agent Merge の概要

Agent Merge は、check の完了を確認し、承認要件やブランチ保護ルールに従い、PR をマージするための Copilot CLI コマンドです。

> [!IMPORTANT]
> Agent Merge は必須承認、ブランチ保護、merge queue、リポジトリ設定、権限を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合はマージを手動で完了してください。

## Agent Merge を使用して PR を管理する

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. オプション一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` を使用して新しい PR を作成します。
5. `/pr agentmerge` を使用して agent merge を有効化します。
6. Copilot は PR の継続的インテグレーションを監視します。すべて成功するとマージを実行します。
7. Copilot が「PR #14 was squash-merged successfully.」のようなメッセージを表示することを確認します。

## まとめと次のステップ

- Agent Merge とマージライフサイクルの自動化を理解しました。
- 機能変更と検証結果を確認しました。
- フィルタリング PR を作成しました。
- 確認後に Agent Merge を有効化し、PR がマージされたことを確認しました。

## リソース

- [Copilot CLI を使用した pull request の管理][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
