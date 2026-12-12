# firstlight

firstlight は、コーディングエージェントがリント、型検査、テストなどを並列実行するためのツールです。

すべてのチェックを同時に開始し、最初の失敗が判明した時点で制御を返すので、エージェントはすぐに修正に取りかかれます。
他のチェックはバックグラウンドで続き、後から結果を確認できます。
`firstlight run` を再実行すると、前回の実行でまだ動いているチェックを停止してからやり直します。

`firstlight run` は npm-run-all の並列実行コマンド `run-p` と同じ感覚で使えます。

```sh
firstlight run lint typecheck test
firstlight run "lint:*" test
```

任意のシェルコマンドをチェックとして実行できます。
Node が必要なのは firstlight 自体を動かすときだけで、対象プロジェクトに Node や `package.json` は不要です。
たとえば Ruby ならコマンドを直接渡せます。

```sh
firstlight run "bundle exec rubocop" "bundle exec rspec"
```

また、`firstlight.json` に登録しておくこともできます。

```json
{
  "checks": {
    "rubocop": { "run": "bundle exec rubocop" },
    "rspec": { "run": "bundle exec rspec", "timeoutSec": 900 }
  }
}
```

`firstlight run` で一括実行し、個別に実行するときは `firstlight run rspec` のように指定します。

## エージェントの作業手順

1. チェックを開始します。

   ```sh
   firstlight run lint typecheck test
   ```

最初の失敗またはタイムアウト時に、そのログの末尾 40 行、他の全チェックの状態、次のコマンドを表示して戻ります。
   出力を解析できる場合は[診断情報](#診断情報)を先に表示し、ログは末尾 10 行に絞ります。
   すべて成功すると 1 行だけ表示し、終了コード 0 で終了します。

他のチェックが実行中なら、次のコマンドは `firstlight results --wait` です。

2. 問題を修正します。
   失敗したテストには、そのテストだけを再実行する `rerun:` コマンドが付きます（[テスト結果](#テスト結果)）。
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

リポジトリ内でコーディングエージェントに次のプロンプトを渡してください。
スキルやプラグインは不要です。

```text
Set up firstlight (https://github.com/meganemura/firstlight) as this
repository's check runner. Read its README first, then:

1. Find every check a change must pass: lint, format, typecheck, tests,
   architecture checks. Look at the package.json scripts, the CI
   workflows, the Makefile or Rakefile, and AGENTS.md or CLAUDE.md. Use
   the exact commands CI runs.
2. Add firstlight as a development dependency (npm i -D firstlight) when
   the project has a package.json. Otherwise run it with npx firstlight.
   It needs Node 24 or newer.
3. Write firstlight.json. Start from `npx firstlight init <scripts>` for
   npm scripts, and add other commands by hand. For each check:
   - "after" only when it really needs another check's output.
   - "timeoutSec" when it can take longer than 600 seconds.
   - "parser" when firstlight cannot infer it and the tool is tsc,
     vitest, node --test, or archstrict.
   - "paths": the globs of every file the check reads, including its
     config files and the lockfile. Leave "paths" out when you cannot
     name them all. A check that reads a file outside its paths passes
     on old evidence, so a missing glob is worse than no "paths".
   - For vitest tests, add firstlight/node/vitest-setup to setupFiles, so
     each failed test comes with a command that reruns only that test,
     and the selector from the README section "Selecting vitest tests"
     when its requirements hold.
4. Run `npx firstlight run`, fix the configuration until every check
   passes or fails for a real reason, and run it again to see the
   reused results. Then change one file that only some checks read,
   and confirm the others say "not run: ... matches its paths".
5. Add to AGENTS.md (or CLAUDE.md): run checks with `npx firstlight run`,
   follow the "next:" line it prints, use `npx firstlight run --failed`
   after a fix, and `npx firstlight run --full` before a merge.
6. Report the checks, their paths, and the output of the runs in step 4.
```

## `run` の引数

`run` は `run-p` に相当する並列実行コマンドです。
各引数は次のいずれかです。

| 引数 | 意味 |
| --- | --- |
| `test` などの単語 | `firstlight.json` の同名のチェックと `after` の前提チェック。該当しなければ `package.json` の同名のスクリプトを `npm run test` のように実行します。 |
| `"lint:*"` などのパターン | 一致する全スクリプトを記載順に実行します。npm-run-all と同じく `*` は `:` 区切りの 1 区間、`**` は複数区間に一致します。`lint:*` は `lint:js` と `lint:css` に一致し、`lint:js:fix` には一致しません。`test:**` は 3 階層にも一致します。特殊文字は `*` だけです。シェルが展開しないよう引用符で囲みます。 |
| `"bundle exec rspec"` など空白を含む引数 | シェルコマンド。コマンド自体がチェック名です。 |
| `--` 以降の引数 | 単語 1 つでも引数ごとにシェルコマンドとして扱います。`firstlight run lint -- make "bundle exec rspec"` は lint のチェックかスクリプト、`make`、`bundle exec rspec` を実行します。`--cwd` と `--json` は `--` の前に置きます。 |

引数順にチェックを並べ、`after` で指定した前提チェックをその直前に置きます。
引数の重複やパターンとの重複は 1 回にまとめます。
同名の異なるチェックは指定できません。
設定にもスクリプトにもない名前や一致するスクリプトのないパターンを指定すると、設定済みチェックとスクリプトの一覧を含むエラーを返して停止します。

引数を省略すると `firstlight.json` の全チェックを実行します。
ファイルがなければ `package.json` の `lint`、`typecheck`、`test`、`archstrict` のうち存在するものを実行します。

逐次実行の `run-s` モードや npm-run-all のその他のフラグはありません。
別のチェックの成功後に実行したい場合は `firstlight.json` の `after` で指定します。

## インストール

Node.js 24 以降が必要です。
古い Node では全コマンドが処理開始前に `{"error":"firstlight needs Node 24 or newer (found v20.19.0)","do":"install Node 24 or newer, then rerun the same command"}` を表示し、終了コード 1 で終了します。
開発用依存関係に追加するには次を実行します。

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

[設定ファイルの作成](#設定ファイルの作成)を参照してください。

パッケージには `src/` からコンパイルした JavaScript が含まれ、実行時の依存関係はありません。
チェックアウトしたソースは Node が TypeScript の型を取り除いて直接実行するため、ビルドは不要です。

```sh
node src/cli.ts --help
```

## 設定

リポジトリのルートに置く `firstlight.json` の例です。

```json
{
  "checks": {
    "build": { "run": "npm run build" },
    "types": { "run": "tsc --noEmit", "after": ["build"] },
    "test": { "run": "node --test", "after": ["build"], "timeoutSec": 600 }
  }
}
```

| キー | 意味 |
| --- | --- |
| `run` | ルートで `/bin/sh -c` に渡すコマンド文字列。標準出力と標準エラー出力は同じログに記録します。 |
| `after` | 先に成功する必要のあるチェック。1 件でも成功しなければこのチェックは `skipped` になります。 |
| `timeoutSec` | 停止して `timed_out` と記録するまでの秒数。既定は 600 秒です。 |
| `parser` | 失敗時のログ解析方法。`tsc`、`vitest`、`node-test`、`archstrict` または `["tsc", "vitest"]` のような順序付きリスト。省略時は `run` から推定し、`none` で[診断情報](#診断情報)を無効にします。 |
| `select` | 前回の全件成功以降の変更を標準入力で受け、影響するテストを出力するコマンド。`runSelected` が必要です。[テストの選択](#テストの選択)と同梱の[vitest 用セレクター](#vitest-のテスト選択)を参照。 |
| `runSelected` | `vitest run {tests}` のように ID の位置を `{tests}` で示す実行コマンド。`select` が必要です。 |
| `fullOn` | `["package-lock.json", "vitest.config.ts"]` など、変更時にセレクターを使わず `run` を実行するパターン。`*` は同一ディレクトリ内、`**` は階層をまたぎます。`select` が必要です。 |
| `paths` | `["src/**", "package.json"]` など読み取るパスのパターン。全件成功後はそれ以降の変更が一致した場合だけ再実行します。[変更パスによるチェックの選択](#変更パスによるチェックの選択)を参照。 |

`firstlight.json` のチェック名は、パターンやコマンドと区別できるように `[A-Za-z0-9][A-Za-z0-9._:-]*` に一致する必要があります。
未知のキー、未定義の `after` 参照、循環依存、未対応の `parser` は実行前にエラーになります。

`firstlight.json` がない場合は `package.json` の `lint`、`typecheck`、`test`、`archstrict` のうち存在するものを、`after` なしで `npm run <name>` を実行するチェックとして扱います。

これらの語や `check` で始まる他のスクリプト（`check:architecture`、`test:mutation`、`check` など）は、他の処理を連続して呼んだり数時間かかったりするため実行しません。
代わりに `firstlight run` が結果の後に名前を表示します。

```text
passed 2 checks in 79.5s (run 01K...)
not run: check:architecture, test:mutation (without firstlight.json, only lint, typecheck, test, archstrict run; name a script, like firstlight run check:architecture, or write firstlight.json with firstlight init)
```

`--json` ではサマリーに `"not_run": ["check:architecture", "test:mutation"]` が加わります。
既定の 4 つがどれもない場合は、エラーに候補のスクリプト名と実行方法が表示されます。

### 設定ファイルの作成

`firstlight init` は `package.json` のスクリプトから `firstlight.json` の案を作って表示します。
`--write` を指定するまで書き込まず、既存のファイルを置き換えるにはさらに `--force` が必要です。

```text
$ firstlight init typecheck test check:architecture
would write /repo/firstlight.json:
{
  "checks": {
    "typecheck": {
      "run": "npm run typecheck",
      "parser": "tsc"
    },
    "test": {
      "run": "npm run test",
      "parser": "vitest"
    },
    "check:architecture": {
      "run": "npm run check:architecture"
    }
  }
}
left out: test:mutation (to add them: firstlight init typecheck test check:architecture test:mutation)
next: firstlight init typecheck test check:architecture --write
```

- 名前を省略すると `lint`、`typecheck`、`test`、`archstrict` のうち存在するものを選びます。
  `run` と同じく名前やパターン（`"check:*"`）で任意のスクリプトを選べます。
  シェルコマンドは手動で設定に追加します。
- チェック名はスクリプト名で、実行内容は `firstlight run <script>` と同じ `npm run <script>` なので、初期化前の履歴も結果の再利用や時間予測に使えます。
- 推定できる場合は `parser` を記録します（[診断情報](#診断情報)）。
  `tsc --noEmit && vitest run` のように `&&` でつないだ場合は各パーサーのリストになります。
- 保存済みの成功時に既定の 600 秒の 3 分の 1 を超えた場合は、所要時間の 3 倍を分単位で切り上げて `timeoutSec` を設定します。
- `left out:` は `lint`、`typecheck`、`test`、`check`、`archstrict` で始まり提案に含まれないスクリプトと追加コマンドを表示します。
- `--json` は `{"type":"init","file","written","existed","config","left_out","next"}` の 1 オブジェクトを表示します。

リポジトリのルートは現在のディレクトリで `git rev-parse --show-toplevel` を実行した結果です。
失敗した場合は現在のディレクトリを使います。
`--cwd DIR` を指定すると `DIR` を起点にします。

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
  同じ作業ツリーで成功済み、または 2 回失敗したチェックは[結果を再利用](#結果の再利用)します。
  `--no-cache` なら選択した全件を実行します。
- `run --failed` は[前回成功しなかったチェックだけを再実行](#失敗したチェックの再実行)します。
- `results` は最新の状態、終了コード、経過時間を表示し、`failed` と `timed_out` には診断情報、ログのパス、末尾 40 行（診断があれば 10 行）を付けます。
  `--wait` は全件終了まで待ち、`--new` は[新しい失敗だけ](#新しい失敗だけを表示する)を報告します。
- `follow` は[最新の実行の状態変化](#実行状況の追跡)を逐次表示します。
- `stop` は実行中のチェックをキャンセルします。
  実行中のものがなければ何もせず 0 で終了します。
- `init` は `package.json` のスクリプトから設定を提案し、`--write` で[設定ファイルを作成](#設定ファイルの作成)します。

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
| vitest | [vitest 用セレクター](#vitest-のテスト選択)と同じ `firstlight/node/vitest-setup` を `setupFiles` に指定。環境変数では設定できないためこの 1 行が必要 | `npx vitest run "<file>" -t "^<suite> <test>$"` または [depug](#depug-の記録と再実行) で一致した再実行コマンド |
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

## 結果の再利用

保存された履歴に同じ作業ツリーとコマンドでの成功があれば、`firstlight run` は再実行せずにその結果を表示します。

```text
test passed (cached from run 01K..., 10.4s originally)
```

全件の成功結果を再利用できれば、`passed 4 checks in 0.2s (4 cached, run 01K...)` のように表示し、何も起動せず直ちに 0 で終了します。
再利用したチェックを `after` に指定した後続チェックはすぐに開始できます。
変更がない場合や別のチェックだけが失敗した場合に、時間のかかる処理を省けます。

失敗も繰り返せば再利用します。
同じキーで実際に 2 回実行して両方とも失敗し、一度も成功していない場合、次回はチェックを実行せず失敗時のログとともに結果を表示します。

```text
test failed (cached from run 01K..., 10.4s originally)
...the last lines of that run's log...
firstlight: not run; failed in run 01K... on the same working tree with the same command. Change something, or run it again with --no-cache if the failure came from outside the tree or may be flaky
```

サービス停止や不安定なテストなど作業ツリー外の原因もあるため、失敗直後の 1 回は実行して確かめます。
同じ状態で同じ失敗を 3 度確認しても得られる情報は増えません。
2026 年にエージェントの 1,200 セッションを調べた研究では、変更のないテストの再実行は多くのタスクで見られた 3 つの無駄な習慣の一つでした（[arXiv:2609.30725](https://arxiv.org/abs/2609.30725)）。
失敗に数えるのはコマンド自体が 0 以外で終了した場合だけです。
起動不能、タイムアウト、キャンセルや、そのキーで一度でも成功したチェックの失敗は再利用しません。

キャッシュキーは次の情報から計算する SHA-256 です。

- 作業ツリーの Git ツリーハッシュ。
  追跡済み・未追跡の両方を含み、無視対象は除きます。
  専用の一時インデックスで `git add -A` と `git write-tree` を実行するので、実際のインデックス、ステージ済みの変更、参照は変わりません。
  変更ファイルの blob は個別のオブジェクトとして保存され、他の未参照オブジェクトと同様に後で `git gc` が削除します。
- チェックの `run` コマンド。
- `after` で指定した各チェックのキー。

チェック名と `timeoutSec` はキーに含めません。
ただし `firstlight.json` は無視対象でなければツリーに含まれるため、編集すると全件再実行になります。

`timed_out`、`cancelled`、`skipped`、`unknown` は再実行します。
保存済みの履歴を新しい順に探し、削除済みの実行は参照しません。
再利用した結果には実際に実行した回の ID と所要時間を残すので、何度再利用しても出所は同じです。

次の制約があります。

- 環境変数はキーに含まれず、結果に影響する変数を変えても以前の結果が返ります。
- リポジトリ外のファイル、`node_modules/` などの無視対象、インストール済みツール、ネットワークサービスの状態も対象外です。
- ハッシュは開始時に一度計算するため、実行中の変更は含みません。
- Git リポジトリのルート以外や Git の処理に失敗した場合はツリーキーがなく、再利用できません。

こうした場合は `firstlight run --no-cache` で選択した全件を実行します。
キーは記録されるので、後から成功結果を再利用できます。

## 変更パスによるチェックの選択

`paths` を指定すると、チェックが読み取るファイルに変更があった場合だけ再実行します。

```json
{
  "checks": {
    "lint": { "run": "npm run lint", "paths": ["src/**", "test/**", "eslint.config.js"] },
    "docs": { "run": "npm run docs:check", "paths": ["*.md", "docs/**"] },
    "test": { "run": "npm test" }
  }
}
```

セレクターと同じく、直近の全件成功時のツリーと現在の作業ツリーを削除も含めて比較します。
Git が列挙した変更がどれも `paths` に一致しなければ、以前の成功を有効とみなしプロセスを起動せずに成功とします。

```text
lint passed (not run: no file of 2 changed files since run 01K... matches its paths)
```

省略した回は全件成功として記録しないため、次回も元の成功時点から比較し、途中の変更を見落としません。
保存済みの全件成功がない場合、Git が変更を列挙できない場合、一致する変更がある場合、`firstlight run --full` を指定した場合は全件実行します。
`paths` がないチェックは常に対象です。
`fullOn` と同じく `*` は 1 ディレクトリ内、`**` は複数階層に一致します。
ルートの `README.md` は `**/*.md` には一致せず `*.md` に一致します。

両方を指定すると、まず `paths` で絞り込み、一致する変更がある場合だけセレクターに問い合わせます。
`--json` では省略したチェックに `"narrowed": {"base": "01K...", "files": [...], "tests": [], "command": null, "paths": [...]}` が付き、`exit_code` は `null` になります。

パターンが実際の依存先を網羅しているかは検証できません。
共有設定などが漏れていると変更後も古い結果で成功してしまうため、そうしたファイルも `paths` に含め、マージ前に `firstlight run --full` を実行してください。

## テストの選択

セレクターを指定すると、一度全件成功した後は変更が影響するテストだけを実行します。

```json
{
  "checks": {
    "test": {
      "run": "vitest run",
      "select": "my-selector",
      "runSelected": "vitest run {tests}",
      "fullOn": ["package-lock.json", "vitest.config.ts"]
    }
  }
}
```

firstlight は特定の言語に依存しません。
絞り込むタイミングを判断して変更をセレクターに渡し、返されたテストを実行します。
セレクターには標準入力から JSON オブジェクトを 1 つ読み、標準出力に 1 つ返す任意のコマンドを使えます。
言語別のセレクターは全件実行時にテストとファイルの対応を記録し、後からその記録を使います。
[vitest 用セレクター](#vitest-のテスト選択)は同梱しています。

**記録**
`select` のあるチェックで `run` を全件実行すると、状態保存先に専用ディレクトリを作り、その絶対パスをプロセスの `FIRSTLIGHT_RECORD` に設定します。
レコーダーはそこに対応表を保存できます。
実行履歴を削除するとディレクトリも消えます。
絞り込み時には `FIRSTLIGHT_RECORD` を設定しません。

**選択**
以降は保存済みの直近の全件成功を探し、当時と現在のツリーの差を `git diff --name-status --no-renames` で列挙します。
追跡済み、未追跡、削除を含めます。
ルートで `FIRSTLIGHT_RECORD` を設定せず `/bin/sh -c` 経由で `select` を実行し、次のオブジェクトを標準入力に渡します。

```json
{
  "version": 1,
  "check": "test",
  "tree": "<the current tree key>",
  "base": { "run": "01K...", "tree": "<the tree key of that run>", "record": "/.../runs/01K.../record/test" },
  "changes": [
    { "status": "M", "path": "src/a.ts" },
    { "status": "D", "path": "src/old.ts" }
  ]
}
```

記録用ディレクトリが残っていなければ `base.record` は `null` です。
名前変更は削除と追加として扱います。

セレクターは次のどちらかを標準出力に書き、0 で終了します。

```json
{"tests": [{"id": "src/a.test.ts"}, {"id": "src/b.test.ts", "reason": "imports src/a.ts"}]}
{"full": "the record is older than the test files"}
```

各テストには空でない文字列の `id` が必要です。
他のフィールドも履歴に残ります。
重複 ID は 1 回にまとめ、選択順に各 ID をシェル用に引用して空白でつなぎ、`runSelected` の `{tests}` に代入して実行します。

```text
test passed (selected 2 tests for 3 changed files since run 01K..., 3.1s)
```

選択が 0 件ならプロセスを起動せず成功とし、ログにその旨を 1 行記録します。

```text
test passed (selected 0 tests for 3 changed files since run 01K...)
```

**全件実行**
次の場合は `run` をそのまま実行します。

- 保存された履歴に全件成功がない。
- 前回の全件成功からファイルの変更がない。
- Git が変更を列挙できない。
- 変更ファイルが `fullOn` に一致する（セレクターも実行しません）。
- セレクターが `{"full": "<reason>"}` を返した。
- セレクターが 0 以外で終了した、60 秒以内に応答しなかった、または指定の 2 形式以外を出力した。
- `run --full` を指定した。
  `run --no-cache` は再利用だけを無効にするので選択は行います。

比較元があるのに全件実行した場合は状態行に理由を表示します。
セレクターが失敗した場合は標準エラー出力の冒頭も含めます。

```text
test passed (full run: the selector exited 1 (stderr: cannot read the record), 10.2s)
```

絞り込んだ回を比較元にすることはありません。
セレクターの要求や失敗で全件実行した場合も、成功すれば新しい記録とともに次の比較元になります。
選択後のコマンドもキャッシュキーに含むため、同じツリーで同じ選択なら結果を再利用できます。
ただしコマンドを確定するためセレクターは先に実行します。

`--json` では選択時に `narrowed` として `{"base": "<run id>", "files": [...], "tests": [{"id": "...", ...}], "command": "..."}` が付き、0 件なら `command` は `null` です。
全件実行に切り替えた場合は `full_run` に `{"base": "<run id>", "reason": "..."}` が入ります。
`run.json` にも同名でチェックごとに記録します。

選択できる範囲は記録に依存します。
実行時に読み込むファイルや子プロセスで実行するコードはレコーダーが検出できた場合だけ対象になります。
全テストが依存するファイルは `fullOn` に含め、マージ前に `firstlight run --full` を実行してください。

## vitest のテスト選択

Node プロジェクト向けに vitest 用のセレクターを同梱しています。
全件実行時に vitest のセットアップファイルが、各テストファイルのワーカーと、そこから起動した全 Node プロセスで実行した関数を記録します。
`firstlight-node select` は実行されたコードに変更がある場合だけそのテストファイルを選びます。
子プロセスで CLI を起動したテストは CLI のコードに到達しますが、インポートするだけで呼び出さない関数には到達しません。

vitest 側に次の 2 つの設定を追加します。

```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    setupFiles: ["firstlight/node/vitest-setup"],
    experimental: { viteModuleRunner: false },
  },
});
```

チェック側にはセレクターを設定します。

```json
{
  "checks": {
    "test": {
      "run": "vitest run",
      "select": "firstlight-node select --ignore '*.md' --ignore '**/*.md'",
      "runSelected": "vitest run --passWithNoTests {tests}",
      "fullOn": ["package-lock.json", "vitest.config.ts"]
    }
  }
}
```

`--passWithNoTests` を指定すると、追加した `*.test.ts` が vitest の `include` 外にあるなど、一致するテストが選択ファイル内になくても成功になります。

**必要な設定**

- vitest で `test.experimental.viteModuleRunner: false` を指定します（4.1.11 で確認）。
  Node が直接モジュールを読み込むと V8 のカバレッジに関数のファイル名が残りますが、vite のモジュールランナー経由では残りません。
  JavaScript はそのまま、TypeScript は型を空白に置き換えて実行するため位置はソースと一致します。
  `enum`、JSX、デコレーターなど事前変換が必要なコードはこの方法では記録できません。
- 既定の `isolate: true` でワーカーごとに 1 テストファイルを実行します。
  既定の `forks` プールで確認済みです。
  1 ワーカーで 2 ファイルを実行した場合は理由を示して全件実行を要求します。
- レコーダーは `setupFiles` の先頭に置きます。
  カバレッジ開始前に読み込んだモジュールは V8 が関数を過少報告するため、先の設定ファイルが読み込んだ関数が対応表から漏れ、変更時に必要なテストが選ばれないことがあります。
- テストが起動するプロセスの環境に `NODE_V8_COVERAGE` を残してください。
  この変数がなければ記録されません。

**記録**
セットアップファイルは `FIRSTLIGHT_RECORD` がなければ何もしないので設定に残せます。
セレクター付きチェックの全件実行時にだけこの変数が設定され、ワーカーで V8 の詳細カバレッジを開始し、子プロセス用に `NODE_V8_COVERAGE` を設定します。
`$FIRSTLIGHT_RECORD/raw/` の下にテストファイルごとにディレクトリを作り、パス、ワーカーのカバレッジ、シグナルを受けずに終了した各 Node プロセスのカバレッジを保存します。
セットアップ時には記録を読みません。

最初の選択時に生の記録を同じディレクトリの `map.json` に変換し、元のファイルを削除します。
対応表にはリポジトリ内の `node_modules` を除く各ソースでテストがコンパイルした関数と、各テストファイルが読み込んだソースと実行した関数を記録します。

**選択**
`--ignore` に一致しない変更ファイルを次のように扱います。

- 記録済みのテストや、JavaScript または TypeScript の拡張子を持つ新しい `*.test.*`、`*.spec.*` は変更されれば自身を選びます。
  削除したテストは選びません。
- 読み込み済みソースは基準ツリーと現在の差分（`git diff -U0`）を取り、変更行を含む最も内側の関数を実行したテストファイルを選びます。
  関数本体は先頭行の次から数え、名前やシグネチャの変更は外側のコードの変更とみなします。
  インポート、最上位の文、どのテストもコンパイルしなかった関数など本体外の変更やファイル削除では、そのファイルを読み込んだ全テストファイルを選びます。
- どのテストも読み込まなかった `.js`、`.mjs`、`.cjs`、`.jsx`、`.ts`、`.mts`、`.cts`、`.tsx` ファイルの変更では何も選びません。
- その他は実行時の読み取りをカバレッジで検出できないため、`{"full": "test/fixtures/a.json is not code and no recording covers it"}` のように全件実行を要求します。

`--always <glob>` は一致する記録済みテストを必ず選択します。
ビルド成果物のテストでは記録に `src/cli.ts` ではなく出力先 `dist/cli.js` が残るため、この指定が役立ちます。
`--ignore <glob>` は一致する変更を除外します。
`fullOn` 同様、`*` は 1 ディレクトリ内、`**` は複数階層に一致し、ルートの `README.md` は `**/*.md` には一致せず `*.md` に一致します。

ID はルートからの相対パスです。
`reason` には `"src/math.ts changed in triple"`、`"src/math.ts changed outside any function"`、`"changed"`、`"--always"` などの理由が入ります。

**全件実行**
共通の条件に加え、比較元に記録がない場合（セットアップ未設定、firstlight を使わない vitest 実行など）、同一ワーカーで 2 ファイルを実行した場合、別バージョンの `firstlight-node` が対応表を作った場合、コード以外の変更がある場合に全件実行を要求します。

**制約**
vitest 設定、`globalSetup` などワーカーの外で動くコードは記録されないので `fullOn` に含めます。
ディレクトリを列挙して読み込む新規ソースは読み込み側が変更されるまで何も選びません。
シグナルで終了したプロセスはカバレッジを書き出しません。
プロパティテストのように入力が毎回変わる場合、実行する関数も変わりますが、選択は記録時の実行に従います。
このリポジトリの 2 回の記録では、テストファイルと関数の約 3,580 組のうち 1〜6 組が異なり、すべて同じプロパティテストファイルでした。
`--always '**/*.property.test.ts'` で毎回対象にできます。
マージ前には `firstlight run --full` を実行してください。

### このリポジトリでの測定結果

このリポジトリの 32 テストファイルを、CPU 4 個、メモリ 15 GB、Node 24.22.0、vitest 4.1.11、ワーカー 2 個で、他のジョブを止めて測定しました。
`scripts/` のスクリプトは `firstlight.json` の test 設定を読み、実際の選択方法を評価します。

**検出漏れの検証**
Stryker が検出済みとした各ミュータントはテストが見つけた不具合に相当します。
`scripts/selector-safety.mjs` は各ミュータントと同じ行の変更をセレクターに渡し、検出したテストファイルが選択に含まれるかを確認します。
記録には同じツリーでの全件実行を使います。
`src/`（`stryker.config.json` の `mutate`）で Stryker が検出した 2,198 件の結果は次のとおりです。

- すべての選択に検出元のテストファイルが含まれ、漏れは 0 件でした。
- `src/node/layout.ts` の 4 件は `fullOn` 指定により全件実行になりました。
- 絞り込んだ場合の対象は 32 ファイル中平均 7.7 ファイルでした。

Stryker は最初の検出で停止するため、各ミュータントに対する検出元は 1 件です。
それが漏れても別のテストで検出する可能性があるため、この方法で数えた漏れは実際より多くなることがあります。

`src/cli.ts` と `src/supervisor.ts` は子プロセス経由でしか実行されず、子プロセスには有効なミュータントが伝わらないため、Stryker では測定できません。
`scripts/selector-children.mjs` はそれらとセレクターの実行ファイル、レコーダーに対する 936 件からシードを指定して抽出します。
一時的な git worktree に 1 件ずつ適用し、選択したテストが成功した場合は全件も実行します。
シード 1 の 40 件はすべて `src/cli.ts` と `src/supervisor.ts` にありました。

- 選択したファイルで 32 件を検出しました。
- 残る 8 件は全件実行でも検出できませんでした。
- 全件実行で検出でき、選択時に見落としたものは 0 件でした。
- 32 ファイル中平均 10.9 ファイルを選択しました。

**実行コスト**
`scripts/selector-history.mjs` はコミット履歴を再現し、コード変更ごとに親コミットの全件実行を記録して差分をセレクターに渡します。
24 コミット中 14 件で絞り込みが行われ、対象ファイルの割合は中央値 70%、平均 62% でした。
全件実行した 10 件のうち 6 件は `fullOn` 対象（`package-lock.json`、`vitest.config.ts`、`test/helpers.ts`、`src/node/layout.ts`）、4 件はフィクスチャなどコード以外の変更でした。

絞り込めた直近 4 件で各 3 回測定した所要時間の中央値（秒）です。
実行自体による 1 分間の平均負荷は 2.4〜4.0 でした。

| コミット | 選択数 | 全件 | 全件・記録あり | 選択分のみ |
| --- | --- | --- | --- | --- |
| 56f5a94 | 25 / 29 | 46.3 | 53.6 | 45.6 |
| 06fe7b1 | 19 / 27 | 43.8 | 50.9 | 43.1 |
| 5ab251f | 24 / 27 | 41.0 | 47.6 | 40.2 |
| c1c10c9 | 1 / 32 | 53.9 | 62.4 | 3.9 |

所要時間は最も遅いテストファイルに左右されます。
`test/new.test.ts`（全件時 21 秒）、`test/cache.test.ts`（13 秒）、`test/run.test.ts`（12 秒）は子プロセスで CLI を起動し、`src/` の大部分を実行します。
CLI に影響する変更ではこれらが選ばれるため、19〜25 ファイルに絞っても全件実行と大差ありません。
純粋なモジュールやセレクターだけの変更、コードに影響しない変更なら大幅に短縮できます。
c1c10c9 は `scripts/` だけの変更で、`--always` で指定した `test/pack.test.ts` だけが実行されました。

**記録の負荷**
レコーダーを有効にした全件実行は各コミットで 16%（6.6〜8.5 秒）長くなりました。
ワーカーと各 Node 子プロセスが出力したカバレッジは計 451 ファイル、129 MB で、最初の選択時に 64 KB の対応表になりました。

再測定には次を実行します。
Stryker は `reports/mutation/mutation.json` に書き込むため、2 つの Stryker の手順は順に実行してください。

```sh
FIRSTLIGHT_RECORD=/tmp/record npx vitest run --maxWorkers=2
npx stryker run --concurrency 2 --reporters json,clear-text
node scripts/selector-safety.mjs /tmp/record reports/mutation/mutation.json
npx stryker run --concurrency 2 --mutate src/cli.ts,src/supervisor.ts,src/node/cli.ts,src/node/vitest-setup.ts --ignoreStatic --reporters json
node scripts/selector-children.mjs /tmp/record reports/mutation/mutation.json --sample 40 --seed 1
node scripts/selector-history.mjs --time 4 --repeat 3
```

このマシンでは最初の Stryker 実行に 14 分、40 件のサンプルに 31 分、履歴の再現に 37 分かかりました。
`selector-children.mjs` はミュータントが残したプロセスを `/proc` で探すため Linux 専用です。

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
レコーダーが観測した場合は `tests` に成功、失敗、スキップの件数と[テスト結果](#テスト結果)のファイルが入ります。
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

## v0.1 の対象外

- 診断は上記 4 種類のパーサーに限り、それ以外のツールはログ末尾をそのまま表示します。
- 成功結果の再利用以外のキャッシュは対象外です。
  過去の実行は残り時間の予測、成功結果の再利用、`results --new` の比較に使います。
- デーモン、キュー、監視モードはありません。

## 開発

```sh
npm ci
npm test              # vitest, with Hegel property tests
npm run typecheck     # tsc --noEmit; Node runs the sources directly
npm run archstrict    # module boundaries and the layer order
npm run mutation      # Stryker, with the agent reporter
npm run build         # tsc to dist/, the JavaScript the package ships
npm pack --dry-run    # the tarball's file list; prepack runs the build
```

`test/pack.test.ts` はパッケージを固め、一時プロジェクトにその tarball をインストールして `firstlight` を実行します。
これにより `npm test` で配布形態も検証できます。
リリースは [docs/releasing.md](docs/releasing.md) に従います。

テスト失敗時には depug の記録ファイルと、そのテストだけを再実行するコマンドが表示されます。

firstlight 自体の検査にも firstlight を使います。
このリポジトリの `firstlight.json` では `typecheck`、`test`、`archstrict`、および `src/checks.ts` と `src/config.ts` に限定した `mutation` を並列実行します。
全件成功後の `test` は `firstlight-node select` が選んだソース対象のテストと、常に `dist/` を検査する `test/pack.test.ts` を実行します。
`src/node/layout.ts` はカバレッジ開始前にレコーダーが読み込むため、変更時には全件実行します。

```sh
node src/cli.ts run
```

## ライセンス

MIT

[English](README.md)
