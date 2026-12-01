---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Copilot app を使用して Pages ワークフローを設定し、pull request を確認して公開中の Space Quiz を検証します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使用してデプロイし、Space Quiz を公開します。Copilot はワークフローの準備とデプロイ手順の案内ができますが、変更を確認し、サイトが公開されていることを確認する責任はユーザーにあります。

このレッスンでは、次の操作を行います。

- Copilot に GitHub Pages のデプロイを設定するよう依頼します。
- マージ前にワークフローと pull request を確認します。
- デプロイの進行状況を確認し、公開されたサイトを検証します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、ユーザーが簡単に試せる公開方法が必要です。単一ファイルのサイトを GitHub Pages で公開すると、サーバーやランタイムの依存関係を追加せずに、公開 URL で利用できるようになります。

## Copilot にデプロイを準備してもらう

> [!WARNING]
> pull request の作成では、コードのコミットとプッシュが行われる場合があります。送信する前に承認設定とデプロイ先リポジトリを確認してください。**Approve all** を選択している場合は、別の確認プロンプトが表示されない可能性があります。

Copilot app の `space-quiz` セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと pull request を確認する

1. リポジトリに README がない場合だけ README が追加されていることを確認します。
2. ビルド手順、デプロイ手順、トリガー、権限など、pull request のワークフロー変更を確認します。
3. ワークフローが未マージの pull requestではなく、デフォルトブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された差分を確認します。必要な pull request チェックが通過するまで待ってから、マージを承認します。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、エージェントによる pull request のマージ、リポジトリの Pages 設定変更、サイトの公開を承認するものです。レビューを完了し、リポジトリと pull request を確認してから送信してください。承認設定によっては、追加の確認プロンプトなしにこれらの操作が実行される場合があります。

確認した pull request の番号で `<PR_NUMBER>` を置き換えて、別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz の pull request、Build website、Upload artifact、Deploy to Pages の各ステップを含む GitHub Actions の Deploy website 実行の成功、公開された yourname.github.io/space-quiz/ の Space Quiz を示す 3 段階の図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを検証する

1. GitHub Actions のデプロイ実行が成功するまで進行状況を確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化や pull request のマージを実行できない場合は、エージェントが示す具体的な手順に従います。デプロイが成功し、公開されたサイトを読み込めることを確認するまで、タスクは完了したものとして扱わないでください。

## まとめと次のステップ

Space Quiz は公開サイトとして利用できるようになり、エージェントの報告だけに頼らずデプロイを検証しました。[レッスン 13: 確認と次のステップ][next-lesson] に進んでください。

[next-lesson]: ../13-review/
