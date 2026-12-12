# firstlight

firstlight is a parallel check runner for coding agents. An agent runs lint, typecheck, and tests through it.

firstlight starts every check at the same time and returns as soon as the first one fails, so the agent can start to fix it. The other checks keep running in the background, and the agent reads their results later. When the agent runs `firstlight run` again, firstlight first stops the checks that are still running from the previous run, then starts over.

- [Choose checks and configure dependencies](https://github.com/meganemura/firstlight/blob/main/docs/configuration/README.md)
- [Follow runs, diagnose failures and rerun tests](https://github.com/meganemura/firstlight/blob/main/docs/results/README.md)
- [Reuse results and select affected tests](https://github.com/meganemura/firstlight/blob/main/docs/selection/README.md)
- [Concurrency, output, exit codes and state](https://github.com/meganemura/firstlight/blob/main/docs/runtime/README.md)
- [Development](https://github.com/meganemura/firstlight/blob/main/docs/development/README.md)

## Install

Requires Node.js 24 or newer.

```sh
npm i -D firstlight
npx firstlight --help
```

Or run it once without adding it:

```sh
npx firstlight run
```

Without `firstlight.json`, `firstlight run` runs the `package.json` scripts `lint`, `typecheck`, `test`, and `archstrict`. To choose the checks, let `firstlight init` propose a `firstlight.json`, read it, then write it:

```sh
npx firstlight init typecheck test check:architecture
npx firstlight init typecheck test check:architecture --write
```

See [Starting a config](https://github.com/meganemura/firstlight/blob/main/docs/configuration/README.md#starting-a-config).

## Agent flow

1. Start the checks:

   ```sh
   firstlight run lint typecheck test
   ```

   It returns at the first failed or timed-out check, with the last 40 lines of that check's log, the status of every other check, and the next command. When firstlight can read that tool's output, the check's [diagnostics](https://github.com/meganemura/firstlight/blob/main/docs/results/README.md#diagnostics) come first and the log tail is 10 lines. If every check passes, it prints one line and exits 0.

   While other checks are still running, the next command is `firstlight results --wait`.

2. Fix the failure. A failed test comes with a `rerun:` command that runs only that test ([test results](https://github.com/meganemura/firstlight/blob/main/docs/results/README.md#test-results)). Meanwhile, the other checks continue.

3. Read the rest:

   ```sh
   firstlight results --wait
   ```

   Or watch each check finish as it happens, with `firstlight follow`.

4. Run only what did not pass. Once every check is done and one failed, this is the next command that `results` and `follow` print. It cancels anything left from step 1:

   ```sh
   firstlight run --failed
   ```

   Or run every check again:

   ```sh
   firstlight run lint typecheck test
   ```

## Setting up with an agent

Give your agent the [setup-firstlight skill](https://github.com/meganemura/firstlight/blob/main/skills/setup-firstlight/SKILL.md) to derive checks from CI and verify which results can be reused.

## License

MIT

---

[Japanese](README.ja.md)
