# firstlight

firstlight は、コーディングエージェントがリント、型検査、テストなどを並列実行するためのツールです。

すべてのチェックを同時に開始し、最初の失敗が判明した時点で制御を返すので、エージェントはすぐに修正に取りかかれます。
他のチェックはバックグラウンドで続き、後から結果を確認できます。
`firstlight run` を再実行すると、前回の実行でまだ動いているチェックを停止してからやり直します。

- [チェックの選択と依存関係の設定](https://github.com/meganemura/firstlight/blob/main/docs/configuration/README.ja.md)
- [実行状況の確認、失敗の調査、再実行](https://github.com/meganemura/firstlight/blob/main/docs/results/README.ja.md)
- [結果の再利用と変更の影響を受けるテストの選択](https://github.com/meganemura/firstlight/blob/main/docs/selection/README.ja.md)
- [並列実行、出力、終了コード、保存先](https://github.com/meganemura/firstlight/blob/main/docs/runtime/README.ja.md)
- [開発手順](https://github.com/meganemura/firstlight/blob/main/docs/development/README.ja.md)

## インストール

Node.js 24 以上が必要です。

```sh
npm i -D firstlight
npx firstlight --help
```

インストールせずに一度だけ実行することもできます。

```sh
npx firstlight run
```

`firstlight.json` がないとき、`firstlight run` は `package.json` の `lint`、`typecheck`、`test`、`archstrict` を実行します。
対象を選ぶには `firstlight init` が提案する設定を確認してからファイルに書き込みます。

```sh
npx firstlight init typecheck test check:architecture
npx firstlight init typecheck test check:architecture --write
```

[設定ファイルの作成](https://github.com/meganemura/firstlight/blob/main/docs/configuration/README.ja.md#設定ファイルの作成)を参照してください。

## エージェントの作業手順

1. チェックを開始します。

   ```sh
   firstlight run lint typecheck test
   ```

最初の失敗またはタイムアウト時に、そのログの末尾 40 行、他の全チェックの状態、次のコマンドを表示して戻ります。
   出力を解析できる場合は[診断情報](https://github.com/meganemura/firstlight/blob/main/docs/results/README.ja.md#診断情報)を先に表示し、ログは末尾 10 行に絞ります。
   すべて成功すると 1 行だけ表示し、終了コード 0 で終了します。

他のチェックが実行中なら、次のコマンドは `firstlight results --wait` です。

2. 問題を修正します。
   失敗したテストには、そのテストだけを再実行する `rerun:` コマンドが付きます（[テスト結果](https://github.com/meganemura/firstlight/blob/main/docs/results/README.ja.md#テスト結果)）。
   この間も他のチェックは続きます。

3. 残りの結果を確認します。

   ```sh
   firstlight results --wait
   ```

`firstlight follow` で各チェックの完了をリアルタイムに確認することもできます。

4. 成功しなかったチェックだけを再実行します。
   全件終了時に失敗があると、`results` と `follow` は次のコマンドを案内します。
   手順 1 の処理が残っていればキャンセルされます。

   ```sh
   firstlight run --failed
   ```

またはすべてのチェックをやり直します。

   ```sh
   firstlight run lint typecheck test
   ```

## エージェントを使ったセットアップ

[setup-firstlight スキル](https://github.com/meganemura/firstlight/blob/main/skills/setup-firstlight/SKILL.md) をエージェントに渡すと、CI のコマンドをもとにチェックを設定し、結果を再利用できる条件を検証します。

## ライセンス

MIT

[English](README.md)
