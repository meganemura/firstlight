# チェックの選択と依存関係の設定

[firstlight](../../README.ja.md)

## `run` の引数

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
| `parser` | 失敗時のログ解析方法。`tsc`、`vitest`、`node-test`、`archstrict` または `["tsc", "vitest"]` のような順序付きリスト。省略時は `run` から推定し、`none` で[診断情報](../results/README.ja.md#診断情報)を無効にします。 |
| `select` | 前回の全件成功以降の変更を標準入力で受け、影響するテストを出力するコマンド。`runSelected` が必要です。[テストの選択](../selection/README.ja.md#テストの選択)と同梱の[vitest 用セレクター](../selection/README.ja.md#vitest-のテスト選択)を参照。 |
| `runSelected` | `vitest run {tests}` のように ID の位置を `{tests}` で示す実行コマンド。`select` が必要です。 |
| `fullOn` | `["package-lock.json", "vitest.config.ts"]` など、変更時にセレクターを使わず `run` を実行するパターン。`*` は同一ディレクトリ内、`**` は階層をまたぎます。`select` が必要です。 |
| `paths` | `["src/**", "package.json"]` など読み取るパスのパターン。全件成功後はそれ以降の変更が一致した場合だけ再実行します。[変更パスによるチェックの選択](../selection/README.ja.md#変更パスによるチェックの選択)を参照。 |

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
- 推定できる場合は `parser` を記録します（[診断情報](../results/README.ja.md#診断情報)）。
  `tsc --noEmit && vitest run` のように `&&` でつないだ場合は各パーサーのリストになります。
- 保存済みの成功時に既定の 600 秒の 3 分の 1 を超えた場合は、所要時間の 3 倍を分単位で切り上げて `timeoutSec` を設定します。
- `left out:` は `lint`、`typecheck`、`test`、`check`、`archstrict` で始まり提案に含まれないスクリプトと追加コマンドを表示します。
- `--json` は `{"type":"init","file","written","existed","config","left_out","next"}` の 1 オブジェクトを表示します。

リポジトリのルートは現在のディレクトリで `git rev-parse --show-toplevel` を実行した結果です。
失敗した場合は現在のディレクトリを使います。
`--cwd DIR` を指定すると `DIR` を起点にします。
