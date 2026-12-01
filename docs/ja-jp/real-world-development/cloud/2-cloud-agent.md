---
title: "演習 2 - Cloud Agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: カスタム instructions][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

この演習では、GitHub issue を Copilot cloud agent に割り当て、非同期でコードを生成します。実行環境、issue、セッションの進行状況を確認しながら、エージェントが作成する pull request をレビューします。

この演習で行うこと：

- cloud agent が使用できるリポジトリと環境を確認します。
- カスタム instructions を追加したブランチをプッシュします。
- 新しい issue を作成して Copilot に割り当てます。
- エージェントダッシュボードでセッションを監視します。

## シナリオ

Tailspin Toys のゲーム詳細ページから関連ゲームを表示する機能を追加します。issue を作成し、Copilot cloud agent に実装を依頼します。

## cloud agent が使用する環境

Copilot cloud agent はリポジトリの一時的な作業環境で変更を実行します。リポジトリの setup ワークフローが必要な場合、`.github/workflows/copilot-setup-steps.yml` で依存関係のインストールや初期化を定義できます。

プロジェクトの既存 instructions を確認し、cloud agent が次を理解できることを確認してください。

- プロジェクトの技術スタック。
- コーディング規約とテスト方法。
- ドキュメント標準。
- アプリを起動するためのセットアップ手順。

## 準備した issue を確認する

リポジトリにはテンプレートから作成された backlog が含まれています。github.com の **Issues** タブを開き、以下に相当する issue を確認します。

- 関連ゲームをゲーム詳細ページに表示する。
- 要件、対象ファイル、受け入れ基準を確認する。

## issue を作成して Copilot に割り当てる

1. リポジトリの GitHub ページを新しいブラウザータブで開きます。
2. **Issues** タブを選択し、**New issue** を選択します。
3. タイトルに次を設定します。

   ```text
   Show related games on the game details page
   ```

4. 説明には、関連ゲームの表示方法、フィルター条件、テスト要件などを記述します。
5. 必要に応じてラベルを設定します。
6. 右側の **Assignees** を選択し、**Copilot** を割り当てます。
7. issue を作成します。

> [!NOTE]
> Copilot に issue を割り当てるには、リポジトリと organization の設定で cloud agent が有効になっている必要があります。

## セッションを監視する

1. [Copilot agents page](https://github.com/copilot/agents) を開きます。
2. 実行中の task を選択します。
3. エージェントがリポジトリの調査、変更、テスト、pull request 作成を行う状況を確認します。
4. 完了したら、作成された pull request を開きます。

## pull request を確認する

1. PR の説明と変更対象を確認します。
2. **Files changed** タブで差分を確認します。
3. 必要なチェックが実行されたか確認します。
4. 要件を満たしているか、不要な変更がないかを確認します。
5. 問題があれば PR コメントで修正を依頼します。

## まとめと次のステップ

- cloud agent が使用するリポジトリ環境を確認しました。
- issue を作成して Copilot に割り当てました。
- エージェントダッシュボードで進行状況を監視しました。
- 作成された pull request を確認しました。

## リソース

- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-best-practices]: https://docs.github.com/copilot/concepts/agents/coding-agent/best-practices
