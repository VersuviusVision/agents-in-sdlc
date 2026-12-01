---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 件の pull request、再利用可能なカスタマイズ、参考リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使用し、Tailspin Toys にわたる継続的なワークフローを完了しました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、用意されたフィルタリング issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初の pull request（PR）を手動でマージしました。
- フィルタリング issue を起点に、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードで確認しました。
- カスタム instruction でエージェントをガイドし、既存の `quality-checks` skill をカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol（MCP）サーバーを追加し、実際のブラウザーでフィルタリングを確認しました。
- 要件、カバレッジ、skill の結果、ブラウザーの証拠を評価する品質保証（QA）カスタムエージェントを作成して選択しました。
- フィルタリングの変更全体を確認し、フィルタリング PR の Agent Merge を承認しました。
- コンテキスト、モデル、共有、クラウドへの委任に使用するスラッシュコマンドを確認しました。

## 作成した成果

ワークショップには、更新された `main` を起点にそれぞれ個別のブランチを持つ 2つの PR マイルストーンがあります。

1. **星評価:** ゲームカードで既存の `starRating` と明示的な未評価状態を表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instructions を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを追加します。

フィルタリングの計画から PR の作成まで、同じ会話とブランチを使用しました。ワークショップを効率化するため、この作業を 1つの PR にまとめました。

## 検証の種類

コードは、単体テストによる自動チェック、ブラウザーでの直接確認、MCP を使用した Copilot によるブラウザー確認など、複数の方法で検証しました。`quality-checks` skill は単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は、これらの結果を要件とテストカバレッジの確認と合わせて PR 前に評価しました。

追加するテストは、実際の不足を埋める必要があります。新しいテストを追加する必要のない QA 実行でも、正しい場合があります。マージを承認する前にコードと証拠を確認し、変更後は影響を受ける証拠を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールによって、作業の内容が変わります。このワークショップでは、instructions を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。チームのニーズに合わせてカスタマイズを調整し、複数の会話で再利用してください。instructions は基準を設定し、skills は繰り返し可能なタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選択します。構築前にアプローチを検討する場合は **Plan**、対象を絞った変更を継続的に確認する場合は **Interactive**、明確な範囲のタスクには **Autopilot** を使用します。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選択します。

インフラストラクチャと同様にコンテキストも重要です。作成するもの、理由、方法を明確に説明すると、出力に大きな違いが生じます。

## その他の確認事項

ここまでで主要なワークフローを確認しました。次の CLI 機能も確認できます。

- `/review`: コードレビューエージェントに変更の分析を依頼します。
- `/rubber-duck`: 問題を一緒に検討し、別の視点を得ます。
- `/fleet`: 独立したサブタスクを並列で調整します。
- `/worktree`: 別のタスクを分離します。
- `/delegate`: タスクを Copilot cloud agent に送信します。

## 次のステップ

ツールを使いこなす最善の方法は、継続して使用することです。本番コード、趣味のコード、以前から構想していた小さなアプリケーションなどに利用してください。学んだことをチームで共有し、チームの経験から学びましょう。ドキュメントもあわせて確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Conciergeシリーズ][foundry] を続けてください。他の環境を比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud] を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI を使用した pull request の管理][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
