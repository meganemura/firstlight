# 並列実行、出力、終了コード、保存先

[firstlight](../../README.ja.md)

## CPU の競合

firstlight は同時実行数を制限せず、すべてのチェックを一斉に開始します。
vitest や `node --test` などは単独でも全コアを使うため、並列実行で CPU を共有すると個々の処理は長くなります。
全体でも最低限、合計 CPU 時間をコア数で割った時間が必要です。
CPU 4 個のマシン、Node 24.21.0 で各 3 回測定した結果です（秒）。

| リポジトリ | チェック | 単独の合計 | 並列 | 最も遅いチェックの単独時と並列時 |
| --- | --- | --- | --- | --- |
| firstlight | typecheck, test, archstrict | 35.1 | 34.7 | test 30.9, 34.2 |
| finderscope | typecheck, test, archstrict | 62.8 | 59.4 | test 58.4, 58.9 |
| polylinedb | typecheck, test, check:architecture | 197.8 | 178.9 | test 132.0, 178.4 |

polylinedb の単独実行では test が約 2.9 コア、check:architecture が約 3.8 コアを使い、4 コアで並列化した場合の下限は約 160 秒です。
実測 179 秒はこれに近く、順次実行より約 20 秒短くなりました。
並列数を制限しても CPU 時間の合計は同じなので、各チェックへの配分が変わるだけです。
最初の失敗は早く確認でき、typecheck は単独で約 2 秒、並列でも毎回 3〜6 秒で終了しました。
なお、このマシンでは finderscope の test で単独・並列とも毎回同じ 2 件が失敗しました。

全体の所要時間より重いチェック 1 件の結果を早く知ることを優先するなら、もう一つの重いチェックを `after` で後に回します。
polylinedb で check:architecture を test の後にすると、test の結果は約 178 秒から約 132 秒に早まり、全体は約 179 秒から約 196 秒になります。

## 状態と出力

状態は `pending`、`running`、`passed`、`failed`、`timed_out`、`cancelled`、`skipped` のいずれかです。
完了前に監視プロセスが消えた場合は `unknown` と `orphan: true` を設定し、終了コードは推測しません。
シグナルによる終了コードは 128 にシグナル番号を加えた値です。

既定では色なしの簡潔なテキストを表示します。
`--json` では JSON Lines 形式でチェックごとに 1 オブジェクトと、最後にサマリーを出力します。

```json
{"type":"check","name":"lint","status":"failed","exit_code":1,"elapsed_ms":205,"log":"/.../lint.log","eta_ms":0,"overdue":false,"cached_from":null,"tail":["src/a.ts:3:1 unused variable x"]}
{"type":"check","name":"test","status":"running","exit_code":null,"elapsed_ms":null,"log":"/.../test.log","eta_ms":8012,"overdue":false,"cached_from":null}
{"type":"check","name":"build","status":"passed","exit_code":0,"elapsed_ms":10412,"log":"/.../build.log","eta_ms":0,"overdue":false,"cached_from":"01K..."}
{"type":"summary","run":"01K...","failed":["lint"],"running":["test"],"passed":["build"],"cancelled":[],"next":"firstlight results --wait","eta_ms":8012}
```

サマリーの `failed` には `failed`、`timed_out`、`skipped`、`unknown`、`running` には `pending` と `running` が入ります。
`next` は実行中なら `firstlight results --wait`、全件終了して未成功のものがあれば `firstlight run --failed`、次の操作がなければ `null` です。
各チェックの `eta_ms` は推定残りミリ秒で、完了時は `0`、不明なら `null` です。
通常より時間がかかっている場合は `overdue` が `true`、`eta_ms` が `0` になります。
`cached_from` は再利用元の実行 ID（削除済みの場合もあります）または `null` です。
再利用時の `exit_code` と `elapsed_ms` は元の実行の値で、ログは再利用元を示す 1 行です。
レコーダーが観測した場合は `tests` に成功、失敗、スキップの件数と[テスト結果](../results/README.ja.md#テスト結果)のファイルが入ります。
サマリーの `eta_ms` は全体の予測で、残りがなければ `0`、不明なら `null` です。

## 終了コード

| コマンド | 0 | 1 |
| --- | --- | --- |
| `run` | 全件成功 | 成功しなかったチェックがある |
| `results`, `follow` | `failed`、`timed_out`、`skipped`、`cancelled`、`unknown` がない | 左記の状態が 1 件以上ある |
| `results --new` | 新しい失敗がなく、`pending`、`running`、`cancelled`、`unknown` もない | 新しい失敗または判定不能なチェックがある |
| `stop` | 停止した、または実行中のものがない | firstlight 自体の失敗 |

設定の誤り、未知のコマンド、履歴がない場合など、firstlight 自体が失敗すると標準エラー出力に JSON オブジェクトを 1 つ書き、1 で終了します。

```json
{"error":"invalid firstlight.json: check \"b\" is after unknown check \"nope\"","do":"fix /repo/firstlight.json, then rerun the command"}
```

`do` に示された操作を行ってください。

## 状態の保存先

firstlight は検査対象のリポジトリに実行状態を書き込みません。
保存先は次のとおりです。

```text
${XDG_STATE_HOME:-~/.local/state}/firstlight/<repo-key>/
  current                   the latest run id
  runs/<run-id>/run.json    the run: root, supervisor pid, start time, checks,
                            cache keys, and the passes it reused
  runs/<run-id>/events.jsonl  every status change, appended by the supervisor
  runs/<run-id>/<check>.log   stdout and stderr of one check
  runs/<run-id>/supervisor.log  stderr of the supervisor itself
  runs/<run-id>/record/<check>/  what the check's recorder wrote during a
                            full run (only for a check with "select")
```

ログ名はチェック名の `[A-Za-z0-9._-]` 以外を `_` に置き換え、100 文字で切り詰めます。
`lint:js` は `lint_js.log`、`bundle exec rspec` は `bundle_exec_rspec.log` になります。
表示や `--json` のチェック名は元のままです。
大文字小文字を区別せず同じ実行内で名前が重複する場合や `supervisor.log` と競合する場合は `-2`、`-3` などを付けます。
もともと安全なファイル名のチェックは名前を維持します。
`--json` の `log` が実際のパスです。

`<repo-key>` はリポジトリのルートパスの SHA-256 の先頭 16 桁（16 進表記）です。
実行 ID は開始順に並び、最新 20 件を保存します。

実行ごとに独立した監視プロセスが 1 つ起動し、再利用した成功結果を記録し、他のチェックの起動と完了待ち、タイムアウト管理、`events.jsonl` への記録を担当します。
常駐デーモンはありません。
各チェックは別のプロセスグループで動くため、停止やタイムアウトはそこから起動したすべてのプロセスに届きます。
