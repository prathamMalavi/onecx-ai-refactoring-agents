---
description: "Use for every build, lint or test run in an OneCX Angular migration: validation profile (Tests: full | scoped | skip), test execution, baseline cache, failure handling."
---

# Validation (single definition)

Planner, executor and validator follow this file for build, lint and test. No other file redefines it.

## Validation Profile (developer-controlled)

The progress file header carries `Tests: full | scoped | skip`. Only the developer sets or changes it. If none was given, the planner writes `scoped` and shows it at plan review (Gate 1c). Re-read it before every validation; never change it yourself.

| Moment                     | `full`   | `scoped`                                          | `skip`                                      |
| -------------------------- | -------- | ------------------------------------------------- | ------------------------------------------- |
| Baseline (Phase 1)         | full run | full run                                          | build + lint; test `SKIPPED (profile skip)` |
| After every task (A, B, C) | full run | build + lint + sibling specs of the changed files | build + lint                                |
| Phase gates (A→B, B→C)     | full run | full run                                          | build + lint                                |
| Final verification         | full run | full run                                          | build + lint                                |

- Order is always build → lint → test.
- **Scoped**: for each changed `.ts`, `.html` or `.scss` file, run the spec next to it (`foo.component.html` → `foo.component.spec.ts`) with the scoped command of the recorded Test Execution block; a changed `.spec.ts` is run itself. A changed file without a spec is recorded as `no spec file for <path>`; never widen to the full suite mid-task. Files that have no spec by nature (`package.json`, `angular.json`, tsconfig, webpack config, `bootstrap.ts`) get build + lint only. A scoped run does not see breakage in consumers of a changed file; the gate runs do.
- **Skip**: no test is run anywhere. Record `test: SKIPPED (profile skip)`. Final status can then be at most `PARTIAL (tests skipped by developer profile)`.
- Record in every task's Validation evidence the profile and the exact command: `tests: scoped — <spec paths> — pass`, `tests: full — pass`, or `tests: skipped (profile skip)`.

## Test Execution (defined once)

The planner first UNDERSTANDS the test setup, then records one `Test Execution` block in the progress file (runner, evidence, full command, scoped command template, timeouts). Never assume Karma, never assume `npm run test` works or is non-interactive. Everyone else uses the recorded block verbatim and never improvises flags.

**Understand the setup (evidence, in this order):**

1. `scripts.test` in `package.json` (read what it actually runs; it may wrap `ng`, `nx`, `jest`, `vitest` or be a no-op `echo`).
2. The `test` target and its builder in `angular.json` / `project.json` (for example `@angular-devkit/build-angular:karma`, `@angular/build:karma`, `@angular/build:unit-test` with a `runner`, `@nx/jest:jest`, `@angular-builders/jest`, `@nx/vite:test`) and `nx.json` target defaults.
3. Config files (`karma.conf.*`, `jest.config.*`, `vitest.config.*`, `web-test-runner.config.*`, `setup-jest.ts`, `test-setup.ts`) and the test dependencies in `package.json`.
4. The spec files themselves (`find src -name '*.spec.ts' | head`). Zero specs: record runner `none — 0 spec files` and the test result `NONE (0 spec files)` everywhere a test result is asked for. `NONE` counts as passed at the baseline, the gates and the final check, and coverage is not compared. Never run a no-op `scripts.test` (for example `echo "No tests" && exit 0`) as evidence.
5. Confirm the flags exist with `<runner> --help` before you rely on them. An unsupported flag is a failed run, not a reason to drop `--watch=false`.

A workspace can have several projects or runners: record one block per project and run the block of the project that owns the changed file.

The table lists KNOWN setups, not all possible ones:

| Runner                             | Full command                                                                    | Scoped command (per spec)                                                             |
| ---------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Angular CLI + Karma                | `npx ng test --watch=false --browsers=ChromeHeadless --code-coverage`           | `npx ng test --watch=false --browsers=ChromeHeadless --include=<spec path>`           |
| Nx + Karma                         | `npx nx test <project> --watch=false --browsers=ChromeHeadless --code-coverage` | `npx nx test <project> --watch=false --browsers=ChromeHeadless --include=<spec path>` |
| Angular unit-test builder (Vitest) | `npx ng test --watch=false --coverage`                                          | `npx ng test --watch=false --include=<spec path>`                                     |
| Jest (Angular CLI)                 | `npx jest --ci --watchAll=false --coverage`                                     | `npx jest --ci --watchAll=false <spec path>`                                          |
| Nx + Jest                          | `npx nx test <project> --ci --coverage`                                         | `npx nx test <project> --ci --testFile=<spec path>`                                   |

- Prefer `npm run test -- <flags>` when `scripts.test` wraps the same runner. If `scripts.test` is missing or a no-op (`echo`), use the direct command.
- **Unknown or unlisted runner** (for example web-test-runner, Playwright component tests, a custom script): derive the non-interactive full command and a per-spec command from that runner's own documentation or `--help`, record them with the evidence, and run them. If you cannot derive a non-interactive command, or the runner cannot run a single spec, ask the developer ONE question (give the evidence you found) and offer `full` or `skip`. Never guess a command and never fall back to the Karma flags.
- If `karma.conf.*` defines a custom headless launcher (for example `ChromeHeadlessCI`), use its name instead of `ChromeHeadless`. If no headless browser can start, report it as a blocker; do not edit the test config on your own.
- **Non-interactive, always**: never start a watcher, never open a browser window. A run without the flags above is not allowed.
- **Timeout, always**: wrap the command in `timeout <seconds>`. Defaults: scoped 900, full 1800; the Test Execution block may override them. Exit code 124 is a failed run: capture the last 20 lines, check that no `ng`, `karma`, `jest` or `chrome` process that you started is left, then try one different approach before you escalate. Never retry a timeout in a loop.
- Tests run in a terminal (a VS Code `npm:test` task can neither scope nor time out). Build and lint may use the VS Code tasks `npm:build` and `npm:lint` first; fall back to the terminal and always log which method was used.
- Record the exact command that ran.
- **Block missing**: if the profile needs tests but no `Test Execution` block exists (the profile was `skip` at the baseline and the developer changed it later), the executor works out the test setup as described above and records the block before its first test run. Coverage then has no baseline; say so in the evidence.
- **No `timeout` command** (macOS without coreutils): use `gtimeout`; if neither exists, return one question to the orchestrator instead of running without a limit.

## Baseline Cache

The Phase 1 baseline is stored once in the progress file (`Phase 1 Baseline Records`).

- **Fingerprint**: `sha256sum package.json <lock file>` (`package-lock.json`, `yarn.lock` or `pnpm-lock.yaml`), plus Node version and `git rev-parse HEAD` as the baseline commit.
- **Reuse**: if the record has install, build, lint and test all `PASSED` (test `SKIPPED` only with profile `skip`) and the current sha256 of `package.json` and the lock file equal the recorded ones, do NOT run them again. Write `Baseline reused (fingerprint match) <ts>`.
- **Re-run**: if `package.json` or the lock file changed, if the record is absent or incomplete, or if the developer runs `Re-run Phase 1 checks force`, run ALL baseline steps again from the beginning (a fix for one step can change an earlier one) and replace the fingerprint. Only a complete passing baseline is cached; a failing step stops the run and is reported.
- **Frozen**: once the first Phase A task starts, the baseline is frozen. Later comparisons (lint warnings, coverage, routes) use the cached numbers, and package changes after that do not invalidate it.
- **Skipping `npm install`** is allowed only as a recorded decision: a Decision Log row with the developer's words, the date and the lock file hash, and `node_modules` present. Never assume it.
- If `npm install` fails with peer conflicts, retry with `--legacy-peer-deps`, record the flag in the baseline notes, and stop if both fail.

## Validation Rules

- ALL phases (A, B, C): build → lint → test after every task, as the profile above says. Phase A changes are made against the CURRENT Angular version, so the build must pass.
- Read the COMPLETE terminal output; return codes alone are insufficient.
- If build fails: capture the error, fix it in the same invocation, rerun before lint.
- If lint fails: capture, fix, rerun before test: 0 errors, 0 NEW warnings vs the baseline.
- If a test fails: capture, fix, rerun until passing.
- Every fix loop is limited to 3 different approaches per error (`migration-execution.instructions.md`, Error Handling); then escalate with the attempt log.
- Never mark `[x]` without all evidence fields filled and validation passed, except for transitional errors (next rule).
- **Transitional errors (Phase B and Phase C only)**: a build or test error that a later, not yet executed migration task resolves may stay open. The task is then marked `[x]` with `Final outcome: error-recorded-for-recovery`, but only when every sub-step is done, lint passes, and the error (last 20 lines) is in the Error Log mapped to the Phase C task or the Error Recovery Loop that resolves it. An error without such a mapping is fixed in the same invocation. Phase A has no transitional errors.
- Lint must ALWAYS pass, even in Phase B and Phase C.

## Build Failure Discipline

- If a build fails after a valid migration step, DO NOT undo the migration change. Diagnose whether a LATER migration step that is not applied yet causes it.
- Phase A changes build with the CURRENT Angular version; if they do not, fix the error without reverting the migration.
- Phase C changes may cause transitional failures: record the error and check whether a later Phase C task resolves it.

## Test Strategy

- During component migration, get the component working first, then fix its tests. Do not let test failures block the component work: record them, finish the migration, then fix the tests in the same invocation.
- After ALL migration tasks complete, the final verification runs the full suite (profile `skip` excepted) and fixes the remaining failures.
