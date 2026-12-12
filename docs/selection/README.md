# Reuse results and select affected tests

[firstlight](../../README.md)

## Reused results

When a check already passed in a kept run on the same working tree, with the same command, `firstlight run` does not run it again. It reports the earlier pass:

```text
test passed (cached from run 01K..., 10.4s originally)
```

If every selected check is reused, `run` starts no check and exits 0 at once: `passed 4 checks in 0.2s (4 cached, run 01K...)`. A check that is `after` a reused check starts right away. This saves the slow checks when an agent runs again after changing nothing, or after a failure in a different check.

A failure is reused too, once it has repeated: when two runs that really ran the check on the same key both failed, and no run on that key passed, the next run reports the failure with the log of the run that had it, and does not run the check:

```text
test failed (cached from run 01K..., 10.4s originally)
...the last lines of that run's log...
firstlight: not run; failed in run 01K... on the same working tree with the same command. Change something, or run it again with --no-cache if the failure came from outside the tree or may be flaky
```

The first run again after a failure still runs the check, because a failure can come from outside the tree, like a service that was down or a flaky test, and that run is how an agent finds out. A third run of the same failure on the same tree only repeats what the agent already knows. Coding agents do this often: in a 2026 study of 1,200 agent sessions, running unchanged tests again was one of three wasteful habits found in most tasks ([arXiv:2609.30725](https://arxiv.org/abs/2609.30725)). A failure counts only when the command itself exited non-zero; a check that could not start, timed out, or was cancelled is never reused. A check that passed once on a key never gets a reused failure on that key.

firstlight compares a cache key. The key of a check is the SHA-256 of:

- the tree key: the git tree hash of the working tree, tracked and untracked files, without ignored files. firstlight computes it with `git add -A` and `git write-tree` against a temporary index of its own, so the real index, the staged changes, and the refs do not change. The blobs of changed files go into the object store as loose objects, which `git gc` removes later like any other unreferenced object;
- the check's `run` command;
- the keys of its `after` checks.

The name of a check and its `timeoutSec` are not part of the key. `firstlight.json` is part of the tree unless it is ignored, so an edit to it runs every check again.

A `timed_out`, `cancelled`, `skipped`, or `unknown` check runs again. firstlight finds a result in the kept runs, newest first, so a pruned run stops being a source. A result that was itself reused names the run that really ran the check, with that run's time, so a chain of unchanged runs keeps one origin.

The limits:

- Environment variables are not part of the key. A check whose result depends on one gives the earlier result after that variable changes.
- Files outside the repository, ignored files (for example `node_modules/`), the installed tools, and the state of a network service are not part of the key.
- The tree is hashed once, when the run starts. An edit made while a check runs is not in the key of that run.
- A directory that is not the root of a git repository has no tree key, and nothing is reused there. A git failure has the same effect.

In these cases, run `firstlight run --no-cache`. It runs every selected check, and still records the keys, so a later run can reuse its passes.

## Running checks by changed paths

A check with `paths` runs again only when a file it reads has changed:

```json
{
  "checks": {
    "lint": { "run": "npm run lint", "paths": ["src/**", "test/**", "eslint.config.js"] },
    "docs": { "run": "npm run docs:check", "paths": ["*.md", "docs/**"] },
    "test": { "run": "npm test" }
  }
}
```

firstlight compares the working tree with the tree of the check's newest full pass, the same comparison a selector gets, with deletions included. When git lists changes and none of them matches a glob in `paths`, that pass still holds, and the check passes without a process:

```text
lint passed (not run: no file of 2 changed files since run 01K... matches its paths)
```

A skipped check is not a new full pass, so the next run still counts from the old one: a change the skip saw does not go missing later. The check runs in full when it has not passed in full in a kept run yet, when git cannot list the changes, when a changed file matches, and under `firstlight run --full`. A check without `paths` always runs. The globs work like `fullOn`: `*` stays inside one directory and `**` crosses directories, so `**/*.md` does not match `README.md` at the root, and `*.md` does.

`paths` is the coarse filter and a selector the fine one. A check with both asks `paths` first, and its selector only when a changed file matches. With `--json`, a skipped check's line has `"narrowed": {"base": "01K...", "files": [...], "tests": [], "command": null, "paths": [...]}`, and its `exit_code` is `null`.

A glob list is a declaration that firstlight cannot check. A check that reads a file outside its `paths`, such as a shared config, passes on old evidence after that file changes. Name such files in `paths`, and run `firstlight run --full` before a merge.

## Selecting tests

A check with a selector runs only the tests that the changes reach, once it has passed in full:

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

firstlight knows no language. It decides when to narrow a check, gives the selector the changes, and runs the tests that the selector returns. A selector is any command that reads one JSON object on stdin and prints one JSON object on stdout. A selector for one language records during the full run which tests reach which files, and selects from that record later. For vitest, the package ships one: see [Selecting vitest tests](#selecting-vitest-tests).

**Recording.** When a check with `select` runs its full `run` command, firstlight creates a directory for it in the run's state and sets `FIRSTLIGHT_RECORD` to that directory's absolute path for the check's process. A recorder in the test run can write its map there. firstlight removes the directory when it prunes the run. A narrowed run does not set `FIRSTLIGHT_RECORD`.

**Selecting.** In a later run, firstlight finds the newest kept run where the check ran its full `run` command and passed. It lists the files that changed between that run's tree and the current tree (`git diff --name-status --no-renames`, tracked and untracked files, with deletions). Then it runs `select` with `/bin/sh -c` in the repository root, without `FIRSTLIGHT_RECORD`, and writes this object to its stdin:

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

`base.record` is `null` when the full run left no record directory. A rename is a deletion and an addition.

The selector prints one of these on stdout and exits 0:

```json
{"tests": [{"id": "src/a.test.ts"}, {"id": "src/b.test.ts", "reason": "imports src/a.ts"}]}
{"full": "the record is older than the test files"}
```

Each test needs `id`, a non-empty string. Other fields stay in the run record. An id that is named twice runs once. firstlight puts the ids, each quoted for the shell and separated by spaces, in place of `{tests}` in `runSelected`, in the selector's order, and runs that command:

```text
test passed (selected 2 tests for 3 changed files since run 01K..., 3.1s)
```

When the selector selects no test, the check passes without a process. Its log holds one line that says so:

```text
test passed (selected 0 tests for 3 changed files since run 01K...)
```

**Full runs.** firstlight runs the full `run` command when:

- the check has not passed its full command in a kept run;
- no file changed since that run;
- git could not list the changes;
- a changed file matches `fullOn` (firstlight then does not run the selector);
- the selector printed `{"full": "<reason>"}`;
- the selector exited with a code other than 0, did not answer within 60 seconds, or printed anything other than one of the two objects above;
- `run --full` was given. `run --no-cache` still selects; it only stops reuse.

When a check with a selector had a full pass to count from and still ran in full, its status line says why. The reason for a failed selector includes the first lines of its stderr:

```text
test passed (full run: the selector exited 1 (stderr: cannot read the record), 10.2s)
```

A narrowed run never becomes the base of a later narrowing, so the changes always count from a full pass. Every full run that passes is a new base with a new record, including one that the selector asked for or one after a failed selector. The selected command is part of the cache key, so the same selection on the same tree is reused like any other result. The selector still runs first, because only its answer names that command.

In `--json`, the check line gets `narrowed` when the selector selected the tests: `{"base": "<run id>", "files": [...], "tests": [{"id": "...", ...}], "command": "..."}`, where `command` is `null` when it selected none. It gets `full_run` when the check ran in full after all: `{"base": "<run id>", "reason": "..."}`. `run.json` records both fields under the same names, keyed by check.

The limit is the selector's record. A test that reads a file at run time, or starts the code as a child process, reaches that code only when the recorder sees it. Put the files that every test depends on in `fullOn`, and run `firstlight run --full` before a merge.

## Selecting vitest tests

The package ships a selector for Node projects that test with vitest. Its recorder is a vitest setup file: during a full run, it records which functions each test file ran, in the test's own worker and in every Node process the test started. `firstlight-node select` reads that record and selects a test file only when a change touched code that the test file ran. Running the code is what counts, not importing it: a test that starts the CLI as a child process reaches the CLI's code, and a test that imports a module but never calls a function does not reach that function.

Two settings go in the vitest config:

```ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    setupFiles: ["firstlight/node/vitest-setup"],
    experimental: { viteModuleRunner: false },
  },
});
```

and the selector goes in the check:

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

`--passWithNoTests` keeps a narrowed run green when the selected files hold no test that vitest's `include` matches, such as a new `*.test.ts` file outside it.

**Requirements.**

- vitest with `test.experimental.viteModuleRunner: false` (tested with vitest 4.1.11). Node then loads each module itself, and V8's coverage names the file of each function. Through vite's module runner, V8 names no file. The recorded positions are positions in the source, because Node runs JavaScript as written and TypeScript with its types replaced by spaces. Code that needs a transform before Node can run it (an `enum`, JSX, decorators) cannot be recorded this way.
- One test file per worker: `isolate: true`, the default. Tested with the default `forks` pool. When two test files ran in one worker, the selector asks for the full run and says so.
- The recorder first in `setupFiles`. V8 under-reports the functions of a module that loaded before its coverage started, so a module that an earlier setup file imports loses functions from the map, and a change to one of them selects too few tests.
- A process that a test starts keeps `NODE_V8_COVERAGE` in its environment. A process started with an environment that leaves it out is not recorded.

**Recording.** The setup file does nothing unless `FIRSTLIGHT_RECORD` is set, so it can stay in the config. When it is set, which firstlight does only for the full run of a check with a selector, the setup file starts V8's precise coverage in the worker and sets `NODE_V8_COVERAGE` for the processes that the test starts. Each test file gets a directory under `$FIRSTLIGHT_RECORD/raw/` with its path, the worker's coverage, and one coverage file for each Node process that exited without a signal. The setup file reads nothing.

The first selection from a recording turns the raw coverage into `map.json` in the same directory and removes the raw files. The map holds, for each source file in the repository and outside `node_modules`, the functions that any test compiled, and for each test file, the source files it loaded and the functions it ran.

**Selection.** For each changed file that no `--ignore` glob matches:

- A changed test file selects itself: a test file in the recording, or a new file named `*.test.*` or `*.spec.*` with a JavaScript or TypeScript extension. A deleted test file is never selected.
- A changed source file that a test loaded is diffed between the base tree and the current tree (`git diff -U0`), and each changed line goes to the innermost function whose body holds it. A test file is selected when it ran one of those functions. A function's body starts on the line after its first line, so a change to a function's name or signature counts as a change to the code around the function. A change outside every function body (an import, a top-level statement, a function that no test compiled) selects every test file that loaded the source file. A deleted source file selects every test file that loaded it.
- A source file with a JavaScript or TypeScript extension (`.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.mts`, `.cts`, `.tsx`) that no test loaded selects nothing.
- Any other file asks for the full run, because a test can read it at run time and coverage does not see a read: `{"full": "test/fixtures/a.json is not code and no recording covers it"}`.

`--always <glob>` selects every recorded test file that matches. Use it for a test of built output: the recording names `dist/cli.js`, not the `src/cli.ts` it was built from. `--ignore <glob>` leaves out every changed file that matches. The globs work like `fullOn`: `*` stays inside one directory and `**` crosses directories, so `**/*.md` does not match `README.md` at the root, and `*.md` does.

Each selected test's id is its path relative to the repository root, and its `reason` names the change, such as `"src/math.ts changed in triple"`, `"src/math.ts changed outside any function"`, `"changed"`, or `"--always"`.

**Full runs.** Beside firstlight's own reasons, the selector asks for the full run when the base run left no recording (the setup file is not in the vitest config, or vitest ran without firstlight), when two test files ran in one worker, when another version of `firstlight-node` wrote the map, and when a changed file is not code.

**Limits.** The vitest config, `globalSetup` files, and any other code that runs outside a test file's worker are not recorded: put them in `fullOn`. A new source file that a test loads by listing a directory, not by an import, selects nothing until a file that loads it changes. A process killed by a signal writes no coverage. A test whose inputs change from run to run, such as a property test, can run a function in one run and not in the next, and the selection follows the run that was recorded: two recordings of this repository's suite differed in 1 to 6 of about 3,580 pairs of a test file and a function it ran, all in one property test file. `--always '**/*.property.test.ts'` runs such tests on every change. Run `firstlight run --full` before a merge.

### Measured on this repository

These numbers come from this repository's own suite of 32 test files. They were measured on a 4-CPU machine with 15 GB of memory, Node 24.22.0, and vitest 4.1.11, with two vitest workers and no other job running. The scripts are in `scripts/` and read the test check of `firstlight.json`, so they measure the selection that firstlight runs.

**Safety.** Each mutant that Stryker killed is a bug that a test caught. `scripts/selector-safety.mjs` gives the selector a change at exactly the lines of each such mutant and checks that the selection holds the test file that killed it. The recording comes from the full suite at the same tree. Stryker's run over `src/` (the `mutate` list in `stryker.config.json`) killed 2,198 mutants:

- The selection held the killing test file for every mutant: 0 misses.
- The 4 mutants in `src/node/layout.ts` got the full run, because `fullOn` names that file.
- A narrowed selection held 7.7 of the 32 test files on average.

Stryker stops at the first test that kills a mutant, so each mutant has one killing test. A selection without it could still hold another test that kills the mutant, so this count of misses can only be too high.

Stryker cannot measure `src/cli.ts` and `src/supervisor.ts`, because the tests reach them only through child processes, which never see Stryker's active mutant. `scripts/selector-children.mjs` draws a seeded sample from Stryker's 936 mutants of those files and of the selector's bin and recorder. It applies each mutant in a temporary git worktree, runs the selected test files, and runs the whole suite when they pass. In 40 mutants drawn with seed 1, all of them in `src/cli.ts` and `src/supervisor.ts`:

- The selected files caught 32.
- The whole suite caught none of the other 8, so no test could have caught them.
- No mutant was caught by the whole suite and missed by the selection.
- The selection held 10.9 of the 32 test files on average.

**Cost.** `scripts/selector-history.mjs` replays this repository's commits. For each commit that changes code, it records the full suite at the parent commit and asks the selector about the commit's changes. Of 24 such commits, 14 were narrowed, to a median of 70% and a mean of 62% of the test files. 10 ran in full: 6 changed a file that `fullOn` names (`package-lock.json`, `vitest.config.ts`, `test/helpers.ts`, `src/node/layout.ts`), and 4 changed a file that is not code, such as a test fixture.

The four newest narrowed commits were timed, three runs each, as medians in seconds. The one-minute load average was between 2.4 and 4.0 during these runs, from the runs themselves:

| Commit | Selected | Full suite | Full suite, recording | Selected tests |
| --- | --- | --- | --- | --- |
| 56f5a94 | 25 of 29 | 46.3 | 53.6 | 45.6 |
| 06fe7b1 | 19 of 27 | 43.8 | 50.9 | 43.1 |
| 5ab251f | 24 of 27 | 41.0 | 47.6 | 40.2 |
| c1c10c9 | 1 of 32 | 53.9 | 62.4 | 3.9 |

The slowest test files set the time. `test/new.test.ts` (21 seconds in a full run), `test/cache.test.ts` (13), and `test/run.test.ts` (12) start the CLI as a child process, and the CLI runs code from most of `src/`. A change that reaches the CLI selects them, so a narrowed run of 19 to 25 files takes almost as long as the full run. A change that reaches only the pure modules, the selector, or no code at all saves most of the time: c1c10c9 changed only `scripts/`, and only `test/pack.test.ts` ran, through `--always`.

**Recording.** The full suite with the recorder on took 16% longer at each of the four commits, 6.6 to 8.5 seconds. A recording of the full suite wrote 451 raw coverage files, 129 MB in all: one for each test file's worker and one for each Node process that a test started. The first selection turned them into a map of 64 KB.

To run the measurements again (Stryker writes `reports/mutation/mutation.json`, so run the two Stryker steps one at a time):

```sh
FIRSTLIGHT_RECORD=/tmp/record npx vitest run --maxWorkers=2
npx stryker run --concurrency 2 --reporters json,clear-text
node scripts/selector-safety.mjs /tmp/record reports/mutation/mutation.json
npx stryker run --concurrency 2 --mutate src/cli.ts,src/supervisor.ts,src/node/cli.ts,src/node/vitest-setup.ts --ignoreStatic --reporters json
node scripts/selector-children.mjs /tmp/record reports/mutation/mutation.json --sample 40 --seed 1
node scripts/selector-history.mjs --time 4 --repeat 3
```

On that machine, the first Stryker run took 14 minutes, the sample of 40 mutants 31 minutes, and the history replay 37 minutes. `selector-children.mjs` reads `/proc` to find the processes a mutant leaves behind, so it runs on Linux only.

---

[Japanese](README.ja.md)
