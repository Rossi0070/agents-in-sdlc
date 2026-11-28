---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、Copilot cloud agent にユーザー エクスペリエンスの改善や機能追加を目的とする 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理するツールはいくつもあります。たとえば、GitHub.com の[エージェント ページ][agents-page]があります。このミッション コントロールでは、開いている pull request (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、実行中のセッションを導くために指示を追加したりできます。

このレッスンでは、次のことを行います。

- エージェント ページを使って cloud agent のタスクを監視する。
- 実行中のセッションに追加の機能を依頼し、作業の方向を調整する。

## シナリオ

ハイ コントラスト モードの作成をエージェントに割り当てた後、チームはライト モードも追加するよい機会だと考えました。サイトのスタイル更新と切り替え機能をすでに実装しているため、一緒に追加するのが合理的です。ハイ コントラスト モードに加えてライト モードも追加するよう、エージェントの作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインの両方に表示されるタスクの一覧を確認します。Copilot に割り当てた次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が実行した内容を確認します。たとえば、次の操作があります。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーをセットアップする。
   - 割り当てられたタスクを完了するためのさまざまな手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用したアプローチによって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。ここでは、PR と変更されたファイルを確認できます。

## cloud agent の作業を調整する

実行中のタスクを確認できたので、ハイ コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. ハイ コントラスト モードを追加しているセッションを選択します。正確なタイトルは Copilot が選んだ名前や作業状態によって異なります。

    ![ミッション コントロールのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を始めるまで数分間セッションを確認します。次のようなメッセージが表示されたら、作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェント ページの Copilot タスク。作業中のアクティブ セッションに指示するダイアログが強調表示されています](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業計画に含めたことを確認します。

## Copilot の作業を待つ

前回と同じように、Copilot は更新されたタスクに取りかかります。メッセージを送信した時点で作業中だった手順が終わると、新しい依頼が作業に取り込まれます。

今回も数分かかります。これまで学んだことや試したことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して導くための中心的な場所である Copilot agents ページを確認しました。このミッション コントロールでは、すべてのアクティブなタスクと完了したタスクを追跡し、実行中の作業をレビューして、進行中のタスクの範囲やガイダンスを調整できます。

次の概念を確認しました。

- ミッション コントロールとエージェント ページを使って cloud agent のタスクを監視した。
- 実行中のセッションに追加機能を依頼し、作業の方向を調整した。

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成した pull request の[反復と改善][next-lesson]を確認します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
