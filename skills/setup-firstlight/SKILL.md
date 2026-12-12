---
name: setup-firstlight
description: Configure firstlight for a project using its CI commands and verify check selection and result reuse. Use when adopting firstlight or auditing firstlight.json.
---

# Set up firstlight

Preserve existing checks and user edits. See the [configuration guide](https://github.com/meganemura/firstlight/blob/main/docs/configuration/README.md) for the schema.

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
     and the selector from the [selection guide](https://github.com/meganemura/firstlight/blob/main/docs/selection/README.md)
     when its requirements hold.
4. Run `npx firstlight run`, fix the configuration until every check
   passes or fails for a real reason, and run it again to see the
   reused results. Then use a scoped change already in the worktree when available,
   and confirm unaffected checks say "not run: ... matches its paths".
5. Add to AGENTS.md (or CLAUDE.md): run checks with `npx firstlight run`,
   follow the "next:" line it prints, use `npx firstlight run --failed`
   after a fix, and `npx firstlight run --full` before a merge.
6. Report the checks, their paths, and the output of the runs in step 4.
