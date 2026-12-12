# 開発手順

[firstlight](../../README.ja.md)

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
リリースは [docs/releasing.md](../../docs/releasing.md) に従います。

テスト失敗時には depug の記録ファイルと、そのテストだけを再実行するコマンドが表示されます。

firstlight 自体の検査にも firstlight を使います。
このリポジトリの `firstlight.json` では `typecheck`、`test`、`archstrict`、および `src/checks.ts` と `src/config.ts` に限定した `mutation` を並列実行します。
全件成功後の `test` は `firstlight-node select` が選んだソース対象のテストと、常に `dist/` を検査する `test/pack.test.ts` を実行します。
`src/node/layout.ts` はカバレッジ開始前にレコーダーが読み込むため、変更時には全件実行します。

```sh
node src/cli.ts run
```
