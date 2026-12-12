# Follow runs, diagnose failures and rerun tests

[firstlight](../../README.md)

## Commands

```text
firstlight run [name|pattern|"command"...] [-- command...] [--no-cache] [--cwd DIR] [--json]
firstlight run --failed [--no-cache] [--cwd DIR] [--json]
firstlight results [--wait] [--new] [--cwd DIR] [--json]
firstlight follow [--cwd DIR] [--json]
firstlight stop [--cwd DIR] [--json]
firstlight init [script|pattern...] [--write [--force]] [--cwd DIR] [--json]
firstlight --help
```

- `run` stops the previous run if it is still going, starts the checks, and returns at the first `failed` or `timed_out` check, or when every check is done. A check that already passed on the same working tree, or failed there twice, is reused instead of run; see [Reused results](../selection/README.md#reused-results). `--no-cache` runs every selected check.
- `run --failed` runs only the checks that did not pass in the latest run; see [Running what failed](#running-what-failed).
- `results` reports the latest run: status, exit code, elapsed time, and for `failed` and `timed_out` checks the diagnostics, the log path, and the last 40 log lines (10 when there are diagnostics). `--wait` blocks until every check is done. `--new` reports only the failures the previous run did not have; see [Only new failures](#only-new-failures).
- `follow` prints the status changes of the latest run as they happen; see [Following a run](#following-a-run).
- `stop` cancels the checks that are still running. With nothing running, it does nothing and exits 0.
- `init` proposes a `firstlight.json` from the `package.json` scripts, and writes it with `--write`; see [Starting a config](../configuration/README.md#starting-a-config).

A `running` or `pending` check shows about how long it has left, and the `next: firstlight results --wait` line shows the time left for the whole run, so the agent knows when to pull the rest:

```text
lint failed (exit 1, 0.4s)
  log: /.../lint.log
    src/a.ts:3:1 unused variable x
test running (3.5s, about 8.0s left)
types pending (about 12s left)
run 01K...: 1 failed, 2 running
next: firstlight results --wait (about 12s left)
```

The estimate comes from the `elapsed_ms` of the newest `passed` result of a check with the same name and the same `run` command in an earlier kept run. This holds for script and command checks too: `lint:js` is the command `npm run lint:js` every time. A failed, timed-out, or cancelled result does not count, because it stopped early. A running check has that duration minus the time it has run. When it has already run longer, the line says `past its usual 9.0s` instead. A pending check has its own duration plus the longest time left of its `after` checks. The run has the longest time left of its unfinished checks. When a check, or one of its `after` checks, has no such history, firstlight shows no estimate for it, and none for the run. Times below 10 seconds keep one decimal; longer times are whole seconds.

## Running what failed

`firstlight run --failed` runs the checks of the latest run that did not pass: `failed`, `timed_out`, `skipped`, `cancelled`, and `unknown`. If the latest run is still going, it is stopped first, so a check that stop cancels runs again too. Each check resolves the way its name does in `firstlight run <name>`, against the current `firstlight.json`: a configured check comes with the checks it is `after`, and a reused pass still applies, so an `after` check that passed on the same working tree is not run again. A `package.json` script or a shell command that was given on the command line runs the same command again. A configured check that has since been removed from `firstlight.json` is left out.

When there is no run yet, or every check of the latest run passed, `run --failed` starts nothing, prints the error envelope with `"do":"firstlight run"`, and exits 1, because there is nothing it could prove. The same happens when every check that did not pass has been removed from `firstlight.json`. `--failed` takes no check names.

The latest run is the one `--failed` reads, so after `firstlight run --failed`, the next `--failed` narrows to what still fails among those checks. Run `firstlight run` to run every check again.

## Following a run

`firstlight follow` attaches to the latest run and prints one line for each status change of each check, starting from the first one, so a late caller sees the whole history. It then prints the summary lines that `results --wait` prints and exits with the code `results --wait` would give:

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

A `running` line shows the time left that firstlight estimated when the check started, when there is one. A failed or timed-out check has the same [diagnostics](#diagnostics) and log tail that `run` prints. A reused pass says `cached from run 01K...`, and a check whose supervisor died appears as `unknown` at the end. With `--json`, each change is one check object, in the same shape as `results --json`, followed by the diagnostic lines of a failed check, and the last line is the summary object.

Each line is written as it happens, with no buffering, so a tool that watches a command's output line by line, such as Claude Code's Monitor, sees each check finish. `follow` only reads the state; the supervisor stays the only writer of `events.jsonl`. With no run yet, it prints the error envelope with `"do":"firstlight run"`.

## Only new failures

`firstlight results --new` reports only the failures that were not there before, so a project that already has failures can still gate a change on not adding one:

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

The previous run is chosen per check: it is the newest kept run before the latest one in which a check with the same name and the same `run` command `passed`, `failed`, or `timed_out`. A run in which that check was `cancelled`, `skipped`, or never finished is passed over, because it proved nothing either way. This is per check, not one run for all, because `run --failed` and `run <name>` leave runs that hold only some of the checks.

A failure is new when:

- for a check with [diagnostics](#diagnostics): no diagnostic of the same check in the previous run has the same file, rule, and message. The line and column do not count, so code that only moved is not new. The cost is that a second copy of a known error, in the same file with the same rule and message, is not new either.
- for a failed or timed-out check without diagnostics: the check did not fail or time out in the previous run.
- for a check with no previous run at all: always. The output says so in one line: `no earlier run to compare with, so every failure counts as new`, or `no earlier result for lint, so its failures count as new` when only some checks have none.

The output lists each check with a new failure, with only its new diagnostics, and each check that proved nothing yet (`pending`, `running`, `cancelled`, or `unknown`). Passed checks, skipped checks, and failures that were already there are counts on the `not new:` line. A skipped check is judged through the `after` check whose failure skipped it.

`--new` works with `--wait`, and the gate use waits for every check: `firstlight results --new --wait`. It exits 1 when there is a new failure, or when a check is still `pending` or `running`, was `cancelled`, or is `unknown`, because those checks prove nothing. Otherwise it exits 0, also when the run has failures that were already there.

With `--json`, every check object of `results --json` comes, with two more fields: `new` (`true` when the check has a new failure) and `baseline` (the id of the run it was compared with, or `null`). A failed check also has `old_diagnostics`, the number of its diagnostics that were already there. Only the new diagnostics follow a check, and `more_diagnostics` counts the new ones past 20. The summary has four more fields: `new` (the checks with a new failure), `new_failures` and `old_failures` (counts, where a failure is one diagnostic, or one failed check without diagnostics), and `no_baseline` (the checks with no previous run).

```json
{"type":"check","name":"typecheck","status":"failed","exit_code":2,"elapsed_ms":1412,"log":"/.../typecheck.log","eta_ms":0,"overdue":false,"cached_from":null,"new":true,"baseline":"01K...","old_diagnostics":1,"tail":["..."]}
{"type":"diagnostic","check":"typecheck","file":"src/a.ts","line":4,"col":26,"rule":"TS2304","message":"Cannot find name 'missing'."}
{"type":"summary","run":"01K...","failed":["typecheck"],"running":[],"passed":[],"cancelled":[],"next":"firstlight run --failed","eta_ms":0,"new":["typecheck"],"new_failures":1,"old_failures":1,"no_baseline":[]}
```

## Diagnostics

When a check fails or times out, firstlight reads its log with the check's parser, if it has one, and prints the problems the tool reported in one shape, before the log tail:

```text
typecheck failed (exit 2, 1.4s)
  src/a.ts:1:14 TS2322 Type 'number' is not assignable to type 'string'.
  src/a.ts:2:26 TS2304 Cannot find name 'missing'.
  log: /.../typecheck.log
    > app@1.0.0 typecheck
    > tsc --noEmit
    ...
```

Each line is `file:line:col rule message`. A part the tool does not report is left out. With diagnostics, the log tail is 10 lines instead of 40, because the diagnostics carry the substance. A check shows at most 20 diagnostics, then `(N more diagnostics in the log)`. Without a parser, or when the parser finds nothing, the output is the log tail as before.

| Parser | Reads | `rule` |
| --- | --- | --- |
| `tsc` | `path(line,col): error TSxxxx: message`, and the `--pretty` form `path:line:col - error TSxxxx: message` | the `TSxxxx` code |
| `vitest` | the default reporter: each `FAIL` block, its error, and the first stack frame inside the repository | the test's full name, `suite > test`; none for a file that failed to load |
| `node-test` | `node --test` with the spec reporter (its `failing tests` section) or the TAP reporter; the first stack frame inside the repository | the test's full name, `suite > test` |
| `archstrict` | the text of `archstrict check`: `[rule] path:line:col` and the evidence line | the rule id |

The message is the first line of the error. A line that ends in `:` takes the next line too, so `Expected values to be strictly equal: 7 !== 6` stays whole. Paths inside the repository are relative to its root. Colors and CRLF line endings make no difference.

A check's `parser` in `firstlight.json` chooses the parser. Without one, firstlight infers it from the `run` command when the command is simple commands joined by `&&`: `tsc`, `vitest`, `node --test`, or `archstrict`, also through `npx`, `pnpm exec`, a `node_modules/.bin/` path, or a leading `NAME=value`. For `npm run <script>` and `npm test`, it reads the script's own command in `package.json`, one level deep. An `&&` list, like `tsc --noEmit && vitest run`, gets the parser of each command that has one, in order, and its diagnostics are what each parser finds; a parser skips the lines of other tools. A command with `||`, `;`, or a pipe gets no parser, because which tool's output the log ends with is not fixed. firstlight decides the parser when the run starts, so `results` reads the log the same way later. A parser reads text, so a command that prints JSON, such as `archstrict check --json`, gives no diagnostics.

In `--json`, the diagnostics follow their check's object, one line each:

```json
{"type":"check","name":"typecheck","status":"failed","exit_code":2,"elapsed_ms":1412,"log":"/.../typecheck.log","eta_ms":0,"overdue":false,"cached_from":null,"tail":["> app@1.0.0 typecheck","> tsc --noEmit","..."]}
{"type":"diagnostic","check":"typecheck","file":"src/a.ts","line":1,"col":14,"rule":"TS2322","message":"Type 'number' is not assignable to type 'string'."}
{"type":"diagnostic","check":"typecheck","file":"src/a.ts","line":2,"col":26,"rule":"TS2304","message":"Cannot find name 'missing'."}
```

`line`, `col`, and `rule` are `null` when the tool has none. When a check has more than 20 diagnostics, its object has `more_diagnostics`, the number left out.

### depug evidence and rerun

When the vitest run uses [depug](https://www.npmjs.com/package/@meganemura/depug)'s reporter, depug prints an evidence file and a rerun command for each failed test. firstlight attaches both to that test's diagnostic, as two lines under it:

```text
test failed (exit 1, 3.2s)
  test/names.test.ts:6:10 quotes a word with a space AssertionError: Expected values to be strictly equal: "'a b'" !== 'a b'
    evidence: /.../tmp/depug/run-20261012-101024-1110/001-quotes-a-word-with-a-space.json
    rerun: npx depug rerun -- npx vitest run "test/names.test.ts" -t "^quotes a word with a space$"
  log: /.../test.log
```

In `--json`, the diagnostic line gets `evidence` (the absolute path) and `rerun` (the command) as two more fields. A diagnostic without them has neither field.

firstlight matches by the test file and the full test name in depug's rerun command, against the file and the name in vitest's `FAIL` header. vitest joins the names with ` > ` and depug with a space, so two tests can look the same (`a > b c` and `a b > c`). When two failed tests, or two depug failures, have the same file and name, or when depug printed nothing for a test, firstlight attaches nothing to it. A log without depug lines gives the same diagnostics as before. This applies everywhere diagnostics show: `run`, `results`, `results --new`, and `follow`.

## Test results

firstlight records the result of each test that a check runs, and gives each failed test a command that runs only that test:

```text
test failed (exit 1, 3 tests, 1 failed, 0.4s)
  test/math.test.mjs:6 math > subtracts Expected values to be strictly equal: 2 !== 1
    rerun: node --test --test-name-pattern="^subtracts$" "test/math.test.mjs"
  tests: /.../test.tests.jsonl
  log: /.../test.log
```

A failed test is a diagnostic: its file and line, the test's full name as the rule, the first lines of its error as the message, and `rerun`. So `results --new` tells a new failed test from a known one, and a repeated failure that firstlight reuses keeps its failed tests. A test result takes the place of the vitest or node:test parser's diagnostic for the same test; the parser still reports what no recorder sees, such as a test file that failed to load. The status line counts the tests, and `tests:` names the file that holds every result, passed ones too, each with its duration.

Recorders write the results, one per test runner:

| Runner | How firstlight reaches it | `rerun` |
| --- | --- | --- |
| node:test | `--import` added to `NODE_OPTIONS`; it acts only in the process `node --test` starts for one test file | `node --test --test-name-pattern="^<name>$" "<file>"`. The pattern matches the test's own name, not its suites' names, so two tests with one name in one file both run. |
| vitest | the setup file `firstlight/node/vitest-setup` in `setupFiles`, the same file the [vitest selector](../selection/README.md#selecting-vitest-tests) uses. vitest has no environment variable for a setup file, so this one line is needed. | `npx vitest run "<file>" -t "^<suite> <test>$"`, or depug's rerun when [depug](#depug-evidence-and-rerun) matched the test |
| minitest 5 and 6 | `-r` added to `RUBYOPT` (Ruby 3.2 or later) | `ruby -Ilib -Itest <file> --name 'Class#test_name'`, or `bin/rails test <file>:<line>` in a Rails app |
| RSpec 3 | `--require` added to `SPEC_OPTS` | `rspec '<example id>'`, like `rspec './spec/a_spec.rb[1:2]'`, which names one example even when a loop defines several on one line |

Each recorder adds to the variable the check already has and changes no output: the log is what the test runner prints without firstlight. A Ruby rerun starts with `bundle exec` when the test ran under Bundler. A rerun runs from the repository root: when the test process ran in a subdirectory, as `cd web && npm test` does, the rerun starts with `cd web &&`. A test runner without a recorder, or a check that runs no test, gives no test results, and its log is read as before. A test that starts another test run in a child process passes `FIRSTLIGHT_TESTS` on, so the inner run's tests are recorded too; leave the variable out of that child's environment when they should not count.

In `--json`, the check line gains `tests`, the counts and the file, as soon as a test has finished, while the check still runs:

```json
{"type":"check","name":"test","status":"failed",...,"tests":{"passed":2,"failed":1,"skipped":0,"file":"/.../test.tests.jsonl"}}
{"type":"diagnostic","check":"test","file":"test/math.test.mjs","line":6,"col":null,"rule":"math > subtracts","message":"Expected values to be strictly equal: 2 !== 1","rerun":"node --test --test-name-pattern=\"^subtracts$\" \"test/math.test.mjs\""}
```

The tests file is JSON Lines, one object per finished test: `file`, `line` (the test's line; for node:test, the line in the test file where a failed test threw, and `null` for a passed one), `name`, `status` (`passed`, `failed`, or `skipped`), `duration_ms`, `message`, `rerun`, and `cwd`, the directory the test process ran in, where `file` and `rerun` start from. `jq -s 'sort_by(.duration_ms) | reverse | .[:5]' <file>` lists the five slowest tests. Another test runner can join by appending such lines to the file that `FIRSTLIGHT_TESTS` names, which firstlight sets for every check.

---

[Japanese](README.ja.md)
