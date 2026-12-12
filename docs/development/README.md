# Development

[firstlight](../../README.md)

## Development

```sh
npm ci
npm test              # vitest, with Hegel property tests
npm run typecheck     # tsc --noEmit; Node runs the sources directly
npm run archstrict    # module boundaries and the layer order
npm run mutation      # Stryker, with the agent reporter
npm run build         # tsc to dist/, the JavaScript the package ships
npm pack --dry-run    # the tarball's file list; prepack runs the build
```

`test/pack.test.ts` packs the package, installs the tarball into a temporary project, and runs the installed `firstlight` bin, so `npm test` covers the published form too. Releases follow [docs/releasing.md](../../docs/releasing.md).

A failed test prints a depug evidence file and the command that reruns that one test.

firstlight checks itself. `firstlight.json` in this repository runs `typecheck`, `test`, `archstrict`, and a `mutation` run scoped to `src/checks.ts` and `src/config.ts`, all in parallel. After a full pass, `test` runs only the test files that `firstlight-node select` picks, from source, and always `test/pack.test.ts`, which tests `dist/`. A change to `src/node/layout.ts` runs the full suite, because the recorder imports that file before the coverage starts:

```sh
node src/cli.ts run
```

---

[Japanese](README.ja.md)
