---
description: "Use for the Final Verification and Validation of an OneCX Angular migration: order of checks, smoke step (npm ls unmet peers, console error rule), route comparison and the Complete / PARTIAL status rule."
---

# Final Verification

## Who runs what

- **Executor, in the `Final Verification and Validation` task**: runs everything below in order. It may change code, so it fixes `npm ls` findings and console errors (3 attempts per error, `migration-execution.instructions.md`) and records only what stays unfixed. With every browser check it records a snapshot: `git rev-parse HEAD` and `git status --porcelain | sha256sum`.
- **Error Recovery Loop**: re-runs build, lint and the full tests; re-runs the browser check and the smoke step only if the snapshot changed since the recorded run.
- **Validator, Mode 3**: changes no code. It re-runs build, lint, the full tests and `npm ls`, checks the records, and re-runs the browser check only when nothing was recorded or the snapshot differs. It reports findings; it never fixes them.

## Order

1. Full build → lint → test per the validation profile (`migration-validation.instructions.md`). Compare coverage and lint warnings with the Baseline Cache.
2. Browser check: `migration-browser-check.instructions.md`. Mandatory, never skipped, always the latest release.
3. Smoke step (below), which also applies the console rule to the browser check output.
4. Package, script and output audits (`migration-dependencies.instructions.md` and the validator's Mode 3 list).
5. Status.

## Smoke step (MANDATORY)

Build, lint and test can be green while a peer dependency is missing or the built app logs errors. Record every result in the `Smoke Check` section of the progress file. The app is NOT started in its own dev mode: errors that need the original environment cannot be reproduced or judged from the migration alone, so the browser check is the only runtime evidence.

1. **Dependency tree.** Run `npm ls --all --legacy-peer-deps=false` (the flag stops a repo-level `legacy-peer-deps=true` from hiding unmet peers). Every `missing:`, `invalid:` or `UNMET PEER DEPENDENCY` line is a finding (for example a `keycloak-js` peer that no install reported); `UNMET OPTIONAL DEPENDENCY` lines are not.
   - Caused by an exact pin or range the Active Data File or the fetched docs require (for example `webpack@5.111.0` while a plugin wants `^5.112.0`): record it with that source; no fix and no question.
   - Otherwise fix it: `npm view <pkg>@<ver> peerDependencies`, install the required version under the Version Range Policy, rerun `npm ls`.
   - Or record it in the Decision Log with the developer's answer quoted with its date. Never silence it with `--force` or `--legacy-peer-deps`.
2. **Console rule: no console error is ignored unless it is recorded.** The console is the `PROBLEMS`, console errors, page errors and HTTP 4xx/5xx that the browser check (`check` and `browser-probe.cjs`) prints. Every error line is either fixed or recorded as a `Smoke Check` row: source, first line verbatim, cause with evidence (file, log line, or proof that it is not caused by the migration), decision (`fixed in <file>` or `accepted`). An `accepted` row is listed in the final report to the developer. "Known", "harmless" or "Shell-only" without a cause and evidence is not a record.
3. Result: `PASSED` when every `npm ls` finding is fixed, explained by a documented pin, or decided, and no unrecorded console error remains. Otherwise `FAILED: <reason>`; a denied command is `BLOCKED: <reason>` (never PASSED, see the browser check's strict rule 3).

## Routes and pages

Compare the route list and the pages or sections with the baseline. A missing route or section is a feature removal and needs the developer's approval.

## Status

- `Status: Complete` only when build, lint, test, the smoke step AND the browser check PASSED, and the audits are clean.
- Browser check BLOCKED → `PARTIAL (browser check BLOCKED: <reason>)`.
- Smoke FAILED or BLOCKED → `PARTIAL (smoke <FAILED|BLOCKED>: <reason>)`.
- Tests profile `skip` → `PARTIAL (tests skipped by developer profile)`.
- Set `Completed` and `Duration` from `date -Iseconds` for both Complete and PARTIAL, and report the status with the browser-check URLs to the developer.
