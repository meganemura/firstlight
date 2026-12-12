# Choose checks and configure dependencies

[firstlight](../../README.md)

## Arguments of `run`

`firstlight run` reads like npm-run-all's `run-p`, the parallel runner:

```sh
firstlight run lint typecheck test
firstlight run "lint:*" test
```

A check is any shell command, so a project does not need Node or a `package.json`. Node is only needed to run firstlight itself. A Ruby project can pass its commands directly:

```sh
firstlight run "bundle exec rubocop" "bundle exec rspec"
```

or keep them in `firstlight.json`:

```json
{
  "checks": {
    "rubocop": { "run": "bundle exec rubocop" },
    "rspec": { "run": "bundle exec rspec", "timeoutSec": 900 }
  }
}
```

and run `firstlight run`, or `firstlight run rspec` for one of them.


`run` is the parallel `run-p` equivalent. Each argument is one of:

| Argument | Meaning |
| --- | --- |
| a word, like `test` | The check of that name in `firstlight.json`, together with the checks it is `after`. Without such a check, the `package.json` script of that name, run as `npm run test`. |
| a pattern, like `"lint:*"` | Every `package.json` script it matches, in `package.json` order. As in npm-run-all, `*` matches inside one `:`-separated segment and `**` matches across segments: `lint:*` matches `lint:js` and `lint:css` but not `lint:js:fix`, and `test:**` matches all three levels. Only `*` is special. Quote a pattern so the shell does not expand it. |
| an argument with whitespace, like `"bundle exec rspec"` | A shell command. Its check name is the command itself. |
| any argument after `--` | A shell command, one per argument, even a single word: `firstlight run lint -- make "bundle exec rspec"` runs the `lint` check or script, `make`, and `bundle exec rspec`. Put `--cwd` and `--json` before `--`. |

The checks run in argument order, and a configured check's `after` checks come just before it. An argument repeated, or a pattern that matches a name already given, runs once. Two different checks under one name are refused. A word that is neither a configured check nor a script, and a pattern that matches no script, stop firstlight with the error envelope, which lists the configured checks and the scripts.

With no arguments, `firstlight run` runs every check in `firstlight.json`, or, without that file, the `package.json` scripts `lint`, `typecheck`, `test`, and `archstrict` that exist.

firstlight has no sequential `run-s` mode and none of npm-run-all's other flags. To run a check only after another passes, give it `after` in `firstlight.json`.

## Config

`firstlight.json` at the repository root:

```json
{
  "checks": {
    "build": { "run": "npm run build" },
    "types": { "run": "tsc --noEmit", "after": ["build"] },
    "test": { "run": "node --test", "after": ["build"], "timeoutSec": 600 }
  }
}
```

| Key | Meaning |
| --- | --- |
| `run` | A command string. firstlight runs it with `/bin/sh -c` in the repository root. stdout and stderr go to one log file. |
| `after` | Checks that must pass before this one starts. If one of them does not pass, this check is `skipped`. |
| `timeoutSec` | Seconds before firstlight stops the check and records `timed_out`. The default is 600. |
| `parser` | How to read the check's log when it fails: `tsc`, `vitest`, `node-test`, or `archstrict`, or a list of them, like `["tsc", "vitest"]`, read in order. Without it, firstlight infers the parser from `run`. `none` turns diagnostics off for this check. See [Diagnostics](../results/README.md#diagnostics). |
| `select` | A selector: a command that reads the changes since the check's last full pass on stdin and prints the tests they reach. It needs `runSelected`. See [Selecting tests](../selection/README.md#selecting-tests), and [Selecting vitest tests](../selection/README.md#selecting-vitest-tests) for the selector the package ships. |
| `runSelected` | The command that runs the selected tests, with `{tests}` where their ids go, like `vitest run {tests}`. It needs `select`. |
| `fullOn` | Path globs whose change runs the full `run` command without asking the selector, like `["package-lock.json", "vitest.config.ts"]`. `*` stays inside one directory and `**` crosses directories. It needs `select`. |
| `paths` | Path globs the check reads, like `["src/**", "package.json"]`. Once the check has passed in full, it runs again only when a file changed since then matches one of them. See [Running checks by changed paths](../selection/README.md#running-checks-by-changed-paths). |

A check name in `firstlight.json` must match `[A-Za-z0-9][A-Za-z0-9._:-]*`, so that an argument that names it cannot also read as a pattern or a command. firstlight rejects unknown keys, unknown `after` names, cycles, and an unknown `parser` before it starts anything.

Without `firstlight.json`, each of the `package.json` scripts `lint`, `typecheck`, `test`, and `archstrict` that exists becomes a check that runs `npm run <name>`, with no `after`.

Other scripts whose name starts with one of those words or with `check` (`check:architecture`, `test:mutation`, `check`) are not run, because such a script can chain the others or take hours. `firstlight run` names them instead, after its result:

```text
passed 2 checks in 79.5s (run 01K...)
not run: check:architecture, test:mutation (without firstlight.json, only lint, typecheck, test, archstrict run; name a script, like firstlight run check:architecture, or write firstlight.json with firstlight init)
```

With `--json`, the summary gains `"not_run": ["check:architecture", "test:mutation"]`. When none of the four scripts exists, the error envelope names those scripts and suggests running them.

### Starting a config

`firstlight init` proposes a `firstlight.json` from the `package.json` scripts and prints it. It writes nothing until `--write` is given, and `--write` does not replace an existing `firstlight.json` without `--force`.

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

- With no names, the proposal holds the scripts `lint`, `typecheck`, `test`, and `archstrict` that exist. Names and patterns (`"check:*"`, as in `run`) pick any scripts instead. A shell command is not a script, so add it to `firstlight.json` by hand.
- Each check is named after its script and runs `npm run <script>`, the same command `firstlight run <script>` runs, so the runs before `init` still count for reused passes and time estimates.
- `parser` is written when firstlight can infer it from the script (see [Diagnostics](../results/README.md#diagnostics)). A script that chains commands with `&&`, like `tsc --noEmit && vitest run`, gets the list of its commands' parsers.
- `timeoutSec` is written when a kept run passed the same check in more than a third of the default 600 seconds: three times that duration, rounded up to whole minutes.
- `left out:` names the scripts that look like checks (they start with `lint`, `typecheck`, `test`, `check`, or `archstrict`) and that the proposal does not hold, with the command that adds them.
- `--json` prints one object: `{"type":"init","file","written","existed","config","left_out","next"}`.

The repository root is `git rev-parse --show-toplevel` from the current directory, or the current directory when that fails. `--cwd DIR` starts from `DIR` instead.

---

[Japanese](README.ja.md)
