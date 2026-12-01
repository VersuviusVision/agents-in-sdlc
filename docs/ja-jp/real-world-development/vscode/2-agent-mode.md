---
title: "演習 2 - Agent モード"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

この演習では、VS Code の Copilot Chat agent モードを使用してフィルタリング機能を実装します。issue を確認し、アプリを起動し、変更をレビューし、テストを実行します。

この演習で行うこと：

- Agent モードを選択して Copilot に作業を依頼します。
- backlog の issue を確認します。
- UI、データ層、テストにまたがるフィルタリングを実装します。
- ローカルで動作を確認します。

> [!NOTE]
> この演習では、変更前後を比較できる別の会話を開始します。通常はファイル種別ごとに複数の会話や PR を使用しますが、ワークショップでは主要概念に集中するために簡略化します。

## Tailspin Toys のウェブサイトを実行する

1. Codespace またはローカルの dev container を開きます。
2. ターミナルで依存関係をインストールします。

   ```bash
   npm install
   ```

3. 開発サーバーを起動します。

   ```bash
   npm run dev
   ```

4. ポート `4321` をブラウザーで開きます。

## Agent モードを開始する

1. Copilot Chat ビューを開きます。
2. エージェントのドロップダウンから **Agent** を選択します。
3. issue に基づくフィルタリング機能の実装を依頼します。

   ```plaintext
   Read the backlog issue for category and publisher filtering. Implement filtering on the Tailspin Toys home page, update the data query as needed, and add tests. Follow repository instructions and explain what you change.
   ```

4. エージェントの作業を監視し、承認が必要な操作を確認します。

## backlog と要件を確認する

次のような issue を確認します。

- カテゴリでゲームをフィルターできる。
- 出版社でゲームをフィルターできる。
- 複数フィルターを組み合わせられる。
- リセット操作がある。
- 結果がない場合の表示がある。

> [!TIP]
> 要件が曖昧な場合は、エージェントに実装前の質問を依頼してください。

## 実装を確認する

1. 変更されたファイル一覧を確認します。
2. **Changes** ビューで差分を確認します。
3. UI、データ層、テストの変更を確認します。
4. Copilot にテスト、lint、型チェックを実行させます。
5. 失敗がある場合は修正を依頼します。

## 機能をブラウザーで確認する

1. 開発サーバーを起動します。
2. カテゴリフィルターを使用します。
3. 出版社フィルターを使用します。
4. 結合フィルターを確認します。
5. リセットと結果なしの動作を確認します。

> [!NOTE]
> AI が生成したコードは必ず確認してください。動作、テスト、セキュリティ、不要な変更を評価します。

## まとめと次のステップ

- VS Code の Agent モードを使用しました。
- issue からフィルタリング要件を確認しました。
- UI、データ層、テストを実装しました。
- ブラウザーで機能を検証しました。

## リソース

- [VS Code の Agent モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
