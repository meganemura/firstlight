# 結果の再利用と変更の影響を受けるテストの選択

[firstlight](../../README.ja.md)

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
