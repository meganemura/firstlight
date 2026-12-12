# 実行状況の確認、失敗の調査、再実行

[firstlight](../../README.ja.md)

## コマンド

```text
firstlight run [name|pattern|"command"...] [-- command...] [--no-cache] [--cwd DIR] [--json]
firstlight run --failed [--no-cache] [--cwd DIR] [--json]
firstlight results [--wait] [--new] [--cwd DIR] [--json]
firstlight follow [--cwd DIR] [--json]
firstlight stop [--cwd DIR] [--json]
firstlight init [script|pattern...] [--write [--force]] [--cwd DIR] [--json]
firstlight --help
```

- `run` は前回の実行を停止してチェックを開始し、最初の `failed` または `timed_out`、あるいは全件終了時に戻ります。
  同じ作業ツリーで成功済み、または 2 回失敗したチェックは[結果を再利用](../selection/README.ja.md#結果の再利用)します。
  `--no-cache` なら選択した全件を実行します。
- `run --failed` は[前回成功しなかったチェックだけを再実行](#失敗したチェックの再実行)します。
- `results` は最新の状態、終了コード、経過時間を表示し、`failed` と `timed_out` には診断情報、ログのパス、末尾 40 行（診断があれば 10 行）を付けます。
  `--wait` は全件終了まで待ち、`--new` は[新しい失敗だけ](#新しい失敗だけを表示する)を報告します。
- `follow` は[最新の実行の状態変化](#実行状況の追跡)を逐次表示します。
- `stop` は実行中のチェックをキャンセルします。
  実行中のものがなければ何もせず 0 で終了します。
- `init` は `package.json` のスクリプトから設定を提案し、`--write` で[設定ファイルを作成](../configuration/README.ja.md#設定ファイルの作成)します。

`running` と `pending` には残り時間の目安が、`next: firstlight results --wait` には全体の残り時間が表示されるので、残りの結果をいつ取得すればよいかがわかります。

```text
lint failed (exit 1, 0.4s)
  log: /.../lint.log
    src/a.ts:3:1 unused variable x
test running (3.5s, about 8.0s left)
types pending (about 12s left)
run 01K...: 1 failed, 2 running
next: firstlight results --wait (about 12s left)
```

保存された履歴から、名前と `run` コマンドが同じ直近の `passed` の `elapsed_ms` を使って予測します。
スクリプトや直接指定したコマンドも同様で、`lint:js` は常に `npm run lint:js` として扱います。
失敗、タイムアウト、キャンセルは途中で停止したため除外します。
実行中は所要時間から経過時間を引き、超過したら `past its usual 9.0s` のように表示します。
待機中は自身の所要時間に `after` の最長残り時間を加えます。
全体の残り時間は未完了のチェックのうち最長のものです。
自身か前提チェックの履歴がなければ、そのチェックと全体の予測を表示しません。
10 秒未満は小数第 1 位まで、それ以上は整数で表示します。

## 失敗したチェックの再実行

`firstlight run --failed` は直近の実行で成功しなかったチェック（`failed`、`timed_out`、`skipped`、`cancelled`、`unknown`）を再実行します。
まだ実行中なら先に停止し、その際にキャンセルしたものも対象に含めます。
`firstlight run <name>` と同じく現在の `firstlight.json` を参照し、`after` の前提チェックも含めます。
同じ作業ツリーで成功した前提チェックの結果は再利用します。
コマンドラインで指定した `package.json` スクリプトやシェルコマンドはそのまま再実行し、設定から削除されたチェックは除きます。

履歴がない場合、直近の実行が全件成功した場合、成功しなかったチェックがすべて設定から削除された場合は検証対象がありません。
何も起動せず `"do":"firstlight run"` を含むエラーを表示して 1 で終了します。
`--failed` にチェック名は指定できません。

毎回最新の実行を参照するため、繰り返すと前回も成功しなかったものだけに絞られます。
全件に戻すには `firstlight run` を実行します。

## 実行状況の追跡

`firstlight follow` は最新の実行に接続し、各チェックの状態変化を最初から 1 行ずつ表示します。
途中からでも履歴をすべて確認でき、最後に `results --wait` と同じサマリーと終了コードを返します。

```text
lint running
test running
lint failed (exit 1, 0.4s)
  log: /.../lint.log
    src/a.ts:3:1 unused variable x
test passed (exit 0, 10.4s)
run 01K...: 1 failed, 1 passed
next: firstlight run --failed
```

`running` には開始時に予測できた残り時間を表示します。
失敗やタイムアウト時は `run` と同じ[診断情報](#診断情報)とログ末尾が付きます。
成功結果の再利用は `cached from run 01K...`、監視プロセスが消えたチェックは最後に `unknown` と表示されます。
`--json` では状態変化ごとに `results --json` と同じ形式のオブジェクトを出し、失敗時は診断行が続き、最後にサマリーを出力します。

バッファリングせず逐次出力するので、Claude Code の Monitor などで各チェックの完了を検知できます。
`follow` は読み取り専用で、`events.jsonl` に書き込むのは監視プロセスだけです。
履歴がなければ `"do":"firstlight run"` を含むエラーを表示します。

## 新しい失敗だけを表示する

`firstlight results --new` は新たな失敗だけを報告します。
既存の失敗があっても、それを増やしていないことを変更の合格条件にできます。

```text
typecheck failed (exit 2, 1.4s)
  src/a.ts:4:26 TS2304 Cannot find name 'missing'.
  (1 diagnostic already in run 01K...)
  log: /.../typecheck.log
    ...
not new: 1 failure already in the previous run, 2 passed
run 01K...: 1 new failure
next: firstlight run --failed
```

`run --failed` や `run <name>` では一部しか実行されないため、比較元はチェックごとに選びます。
今回より前に保存された実行のうち、名前と `run` が同じで `passed`、`failed`、`timed_out` のいずれかになった最新のものを使います。
`cancelled`、`skipped`、未完了は判定できないので除きます。

新しい失敗と判定する条件は次のとおりです。

- [診断情報](#診断情報)がある場合は、前回の同じチェックにファイル、ルール、メッセージが一致する診断がないこと。
  行と列は無視するため、場所を移しただけの場合や同じファイルに同じエラーがもう 1 件増えた場合は新規扱いになりません。
- 診断がない失敗やタイムアウトは、前回が失敗でもタイムアウトでもないこと。
- 比較元がなければすべて新規です。
  `no earlier run to compare with, so every failure counts as new` と表示し、一部だけなら `no earlier result for lint, so its failures count as new` のように表示します。

新しい失敗のあるチェックとその新しい診断、判定できないチェック（`pending`、`running`、`cancelled`、`unknown`）を列挙します。
成功、スキップ、既知の失敗は `not new:` に件数をまとめます。
スキップは原因となった `after` の失敗で判定します。

合否判定には `firstlight results --new --wait` で全件の完了を待ちます。
新しい失敗、`pending`、`running`、`cancelled`、`unknown` があれば 1、既知の失敗だけの場合を含め、それ以外は 0 で終了します。

`--json` では全チェックに `new`（新しい失敗の有無）と `baseline`（比較元 ID または `null`）を追加し、失敗時には既知の診断数 `old_diagnostics` も付けます。
後続行には新しい診断だけを出し、20 件を超えた分は `more_diagnostics` に数を記録します。
サマリーには `new`（新しい失敗があるチェック）、`new_failures` と `old_failures`（新旧の失敗数。
診断 1 件、または診断のない失敗 1 チェックを 1 件と数えます）、`no_baseline`（比較元のないチェック）を追加します。

```json
{"type":"check","name":"typecheck","status":"failed","exit_code":2,"elapsed_ms":1412,"log":"/.../typecheck.log","eta_ms":0,"overdue":false,"cached_from":null,"new":true,"baseline":"01K...","old_diagnostics":1,"tail":["..."]}
{"type":"diagnostic","check":"typecheck","file":"src/a.ts","line":4,"col":26,"rule":"TS2304","message":"Cannot find name 'missing'."}
{"type":"summary","run":"01K...","failed":["typecheck"],"running":[],"passed":[],"cancelled":[],"next":"firstlight run --failed","eta_ms":0,"new":["typecheck"],"new_failures":1,"old_failures":1,"no_baseline":[]}
```

## 診断情報

チェックが失敗またはタイムアウトしたとき、パーサーがあればログを解析し、ログ末尾の前に問題を共通形式で表示します。

```text
typecheck failed (exit 2, 1.4s)
  src/a.ts:1:14 TS2322 Type 'number' is not assignable to type 'string'.
  src/a.ts:2:26 TS2304 Cannot find name 'missing'.
  log: /.../typecheck.log
    > app@1.0.0 typecheck
    > tsc --noEmit
    ...
```

各行は `file:line:col rule message` 形式で、ツールが報告しない項目は省略します。
診断があればログは末尾 10 行に短縮し、診断は最大 20 件まで表示して残りは `(N more diagnostics in the log)` と示します。
パーサーがない場合や何も検出されない場合は通常どおり末尾 40 行を表示します。

| パーサー | 解析対象 | `rule` |
| --- | --- | --- |
| `tsc` | `path(line,col): error TSxxxx: message` と `--pretty` の `path:line:col - error TSxxxx: message` | `TSxxxx` コード |
| `vitest` | 標準レポーターの各 `FAIL` ブロック、エラー、リポジトリ内の最初のスタックフレーム | 完全名 `suite > test`。読み込み失敗時はなし |
| `node-test` | `node --test` の spec レポーターの `failing tests` 部分または TAP、リポジトリ内の最初のスタックフレーム | 完全名 `suite > test` |
| `archstrict` | `archstrict check` の `[rule] path:line:col` と根拠を示す行 | ルール ID |

メッセージはエラーの先頭行です。
末尾が `:` なら次の行も取り込み、`Expected values to be strictly equal: 7 !== 6` のように表示します。
リポジトリ内はルートからの相対パスで、色や CRLF 改行は解析に影響しません。

`firstlight.json` の `parser` で指定します。
省略時は `run` の単純なコマンドや `&&` でつないだコマンドから `tsc`、`vitest`、`node --test`、`archstrict` を判別します。
`npx`、`pnpm exec`、`node_modules/.bin/`、先頭の `NAME=value` にも対応します。
`npm run <script>` と `npm test` は `package.json` の中を 1 段階だけたどります。
`tsc --noEmit && vitest run` などは対応する各パーサーを順に適用し、それぞれ他のツールの行を読み飛ばします。
`||`、`;`、パイプがあると最後にどのツールが出力するか決まらないので推定しません。
実行開始時に決定した解析方法は後の `results` でも使います。
テキストが対象なので `archstrict check --json` などの JSON 出力からは診断を抽出できません。

`--json` ではチェックのオブジェクトの直後に診断を 1 行ずつ出力します。

```json
{"type":"check","name":"typecheck","status":"failed","exit_code":2,"elapsed_ms":1412,"log":"/.../typecheck.log","eta_ms":0,"overdue":false,"cached_from":null,"tail":["> app@1.0.0 typecheck","> tsc --noEmit","..."]}
{"type":"diagnostic","check":"typecheck","file":"src/a.ts","line":1,"col":14,"rule":"TS2322","message":"Type 'number' is not assignable to type 'string'."}
{"type":"diagnostic","check":"typecheck","file":"src/a.ts","line":2,"col":26,"rule":"TS2304","message":"Cannot find name 'missing'."}
```

不明な `line`、`col`、`rule` は `null` です。
20 件を超えた場合は省略した件数をチェックの `more_diagnostics` に入れます。

### depug の記録と再実行

vitest で [depug](https://www.npmjs.com/package/@meganemura/depug) のレポーターを使うと、テスト失敗ごとに記録ファイルと再実行コマンドが出力されます。
firstlight は該当する診断の下にこの 2 行を追加します。

```text
test failed (exit 1, 3.2s)
  test/names.test.ts:6:10 quotes a word with a space AssertionError: Expected values to be strictly equal: "'a b'" !== 'a b'
    evidence: /.../tmp/depug/run-20261012-101024-1110/001-quotes-a-word-with-a-space.json
    rerun: npx depug rerun -- npx vitest run "test/names.test.ts" -t "^quotes a word with a space$"
  log: /.../test.log
```

`--json` では診断に `evidence`（絶対パス）と `rerun`（コマンド）を追加します。
該当情報がなければ両方とも省略します。

depug の再実行コマンドのファイル名とテストの完全名を vitest の `FAIL` 見出しと照合します。
vitest は ` > `、depug は空白で名前をつなぐため、`a > b c` と `a b > c` のように区別できないことがあります。
どちらかで同じファイルと名前の失敗が重複した場合や depug の出力がない場合は何も追加しません。
depug の行がないログでも従来の診断は変わりません。
`run`、`results`、`results --new`、`follow` に共通です。

## テスト結果

各チェックが実行したテストの結果を記録し、失敗したテストにはそのテストだけを再実行するコマンドを付けます。

```text
test failed (exit 1, 3 tests, 1 failed, 0.4s)
  test/math.test.mjs:6 math > subtracts Expected values to be strictly equal: 2 !== 1
    rerun: node --test --test-name-pattern="^subtracts$" "test/math.test.mjs"
  tests: /.../test.tests.jsonl
  log: /.../test.log
```

失敗はファイルと行、ルールとしてテストの完全名、メッセージとしてエラーの冒頭、さらに `rerun` を含む診断になります。
`results --new` で既知の失敗と区別でき、繰り返した失敗を再利用しても失敗したテストの情報が残ります。
テスト結果は同じテストの vitest や node:test の解析結果に優先しますが、ファイルの読み込み失敗など記録できないものはパーサーが報告します。
状態行にテスト数、`tests:` に成功分も含む全結果と所要時間を収めたファイルを表示します。

テストランナーごとに専用のレコーダーが結果を書き込みます。

| ランナー | 記録方法 | `rerun` |
| --- | --- | --- |
| node:test | `NODE_OPTIONS` に `--import` を追加。`node --test` がテストファイルごとに起動したプロセスだけで動作 | `node --test --test-name-pattern="^<name>$" "<file>"`。スイート名を含まないため同じファイルの同名テストは両方実行 |
| vitest | [vitest 用セレクター](../selection/README.ja.md#vitest-のテスト選択)と同じ `firstlight/node/vitest-setup` を `setupFiles` に指定。環境変数では設定できないためこの 1 行が必要 | `npx vitest run "<file>" -t "^<suite> <test>$"` または [depug](#depug-の記録と再実行) で一致した再実行コマンド |
| minitest 5 と 6 | `RUBYOPT` に `-r` を追加（Ruby 3.2 以降） | `ruby -Ilib -Itest <file> --name 'Class#test_name'`、Rails なら `bin/rails test <file>:<line>` |
| RSpec 3 | `SPEC_OPTS` に `--require` を追加 | `rspec '<example id>'`（例 `rspec './spec/a_spec.rb[1:2]'`）。ループで同じ行に複数定義しても 1 件を指定可能 |

各レコーダーは既存の環境変数に追記し、ランナーのログは変えません。
Bundler 経由なら再実行に `bundle exec` が付きます。
再実行の起点はルートなので、`cd web && npm test` のようにサブディレクトリで実行した場合は `cd web &&` が付きます。
未対応のランナーやテストを実行しないチェックでは従来どおりログだけを解析します。
子プロセスで別のテストを起動すると `FIRSTLIGHT_TESTS` が引き継がれて内側の結果も記録されるため、除外したいときは子の環境からこの変数を外します。

`--json` ではテストが 1 件でも終わると、チェックの実行中でも件数とファイルを含む `tests` が追加されます。

```json
{"type":"check","name":"test","status":"failed",...,"tests":{"passed":2,"failed":1,"skipped":0,"file":"/.../test.tests.jsonl"}}
{"type":"diagnostic","check":"test","file":"test/math.test.mjs","line":6,"col":null,"rule":"math > subtracts","message":"Expected values to be strictly equal: 2 !== 1","rerun":"node --test --test-name-pattern=\"^subtracts$\" \"test/math.test.mjs\""}
```

結果は JSON Lines で完了したテストごとに 1 行です。
項目は `file`、`line`（テストの行。
node:test では失敗時に例外を投げたテストファイル内の行、成功時は `null`）、`name`、`status`（`passed`、`failed`、`skipped`）、`duration_ms`、`message`、`rerun`、`cwd`（実行ディレクトリで、`file` と `rerun` の起点）です。
`jq -s 'sort_by(.duration_ms) | reverse | .[:5]' <file>` で遅い順に 5 件を表示できます。
他のランナーも、各チェックに設定される `FIRSTLIGHT_TESTS` のファイルに同形式で追記すれば連携できます。
