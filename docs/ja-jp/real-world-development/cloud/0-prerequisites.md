---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を開始する前に、必要な準備を行います。Tailspin Toys リポジトリのコピーを作成し、instruction ファイルの編集と cloud agent の作成物の確認に使用する [Codespace][codespaces] を起動します。

## ラボリポジトリをセットアップする

作成するコード用にリポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれます。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]に移動します。
2. ラボリポジトリのページで **Use this template** ボタンを選択し、自分用のリポジトリのコピーを作成します。続いて **Create a new repository** を選択します。

    ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft 主催のイベントとしてワークショップを受講している場合は、メンターが提供する手順に従ってください。それ以外の場合は、GitHub Copilot にアクセスできる organization に新しいリポジトリを作成できます。

    ![リポジトリテンプレートの設定を入力](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリのパス（**organization-or-user-name/repository-name**）をメモしてください。ラボの後半で参照します。

## Codespace を作成する

次に、Codespace を使用してラボの演習を完了します。

[GitHub Codespaces][codespaces] はクラウドベースの開発環境で、ブラウザー上でコードの記述、実行、デバッグを行えます。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

    ![Code ボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンを選択して新しい Codespace を作成します。

    ![新しい Codespace を作成](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかりますが、各サービスを手動でインストールする場合よりも速いです。この間、GitHub Copilot のその他の機能を確認できます。

> [!CAUTION]
> 今後の演習でこの Codespace に戻ります。一時的にブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは Codespace またはローカルの [dev container][dev-containers] 内で実行するよう設計されています。どちらも、スムーズに進めるために必要な前提条件が環境に揃っています。ローカルで実行する場合は、クローンしたリポジトリを VS Code で開き、プロンプトが表示されたら **Reopen in Container** を選択してください。VS Code は Codespace と同じ dev container をビルドします。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボリポジトリのコピーを作成し、Copilot cloud agent と並行して作業する Codespace の作成プロセスも開始しました。

## 次のステップ

cloud agent が従うカスタム instructions を追加します。[演習 1 - カスタム instructions][next-lesson] に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
