---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、用意されていたフィルタリングの Issue を見つけた。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初の pull request (PR) を手動でマージした。
- フィルタリングの Issue から始めて、Plan モードで方針を決め、Autopilot モードで構築して、Interactive モードでレビューした。
- カスタム指示でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行した。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを確認した。
- 要件、テストカバレッジ、スキルの結果、ブラウザーでの根拠を評価する QA カスタムエージェントを作成して選択した。
- フィルタリングの変更全体をレビューし、フィルタリング PR に対して Agent Merge を許可した。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使うスラッシュコマンドを確認した。

## 作成したもの

このワークショップには、それぞれ更新済みの `main` から作成したブランチで進める、2 つの PR の節目があります。

1. **星評価**: 既存の `starRating` と未評価であることを示す表示を、ゲームカードに追加する。
2. **フィルタリングと品質ワークフロー**: フィルタリングを実装し、指示を更新して機能に適用する。`quality-checks` レポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加する。

フィルタリングの計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップを簡潔にするため、この作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を介した Copilot のブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA はこれらの結果と、要件およびテストカバレッジの確認をまとめてから PR に進みました。

追加のテストは、実際に不足している部分を補うものである必要があります。QA を実行してもテストを追加する必要がない場合、それが正しいこともあります。マージを許可する前にコードと根拠をレビューし、変更後は影響を受ける根拠を再度確認してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業結果を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成して、MCP サーバーを設定しました。会話をまたいでこれらのカスタマイズを再利用し、チームのニーズに合わせて調整できます。指示は標準を定め、スキルは繰り返し実行するタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。**Plan** は構築前に方針を検討するとき、**Interactive** は範囲を絞った変更で確認を続けたいとき、**Autopilot** は範囲が明確なタスクに適しています。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャと同じくらい、コンテキストも重要です。何を、なぜ、どのように構築したいかを明確に説明すると、結果が大きく変わります。

## さらに試す

基本的なワークフローを確認できました。Copilot CLI には、ほかにも次のような機能があります。

- `/review` でコードレビューエージェントに変更を分析してもらう。
- `/rubber-duck` で問題を相談し、別の視点を得る。
- `/fleet` で独立したサブタスクを並行して調整する。
- `/worktree` で別のタスクを分離する。
- `/delegate` で Copilot cloud agent にタスクを送信する。

## 次のステップ

どのツールも、使い続けることが上達への近道です。実際のコードや趣味のコードに使ってみましょう。長年考えていた小さなアプリを作るのもよいでしょう。学んだことをチームと共有し、チームのメンバーからも学びましょう。ドキュメントも引き続き確認してください。

Tailspin Toys をターミナルから拡張したい場合は、オプションの[Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境も確認する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または[Copilot cloud agent ワークショップ][cloud]を参照してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
