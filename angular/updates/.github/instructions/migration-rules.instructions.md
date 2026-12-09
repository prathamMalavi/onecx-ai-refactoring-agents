---
name: Migration Rules
description: Core rules for OneCX Angular migration agents — auto-injected into every agent; topic files load on demand
applyTo: "**"
---

# Migration Hard Rules (core)

## State Management

- MIGRATION_PROGRESS.md is the ONLY source of truth — read it before every action
- **Time log** (real clock): take every timestamp from the shell with `date -Iseconds`; never write a time from memory. The file header carries `Started` (set once at creation, never changed; on resume add a `Resumed: <ts>` line below it), `Last Updated` (refresh on every write), `Completed` and `Duration` (set when Status becomes Complete or PARTIAL). Each task entry gets `Started: <ts>` when the executor begins it and `Completed: <ts>` when it is marked `[x]` or `[-]` (not an evidence field). Gates, phase boundaries and the final verification get a timestamp too. A file that only has `Date Started` keeps it and gains the four fields.
- Use only 3 markers: `[ ]` not started, `[x]` completed, `[-]` not applicable
- Update in-place (find exact task entry, replace that section) — never append to end
- Read the ENTIRE file before writing to it
- Task numbering must be contiguous (A.1, A.2, A.3 — no gaps)
- Parent tasks stay `[ ]` while any child task is `[ ]` — mark parent `[x]` ONLY when ALL children complete
- If target version conflicts with repo state (e.g. target Angular 19 but package.json says Angular 17) → STOP, ask user which state is correct — never guess
- The header lines `Tests:` (validation profile) and `Shell Version:` are developer-controlled. Honor `Tests:` in every validation; only the developer changes either one (you may record the developer's answer).

## Initialization Gates

- Migration requires a feature branch — never work on main, master, or develop
- Target version must be explicitly specified by the user
- The `{{ui-library}}` (name, `{{ui-library-source}}` and target version) must be recorded at the top of MIGRATION_PROGRESS.md together with the Angular versions; take it from the `/migrate-{{y}}` prompt, never guess it
- Baseline: `npm install`, `npm run build`, `npm run lint` and the test run (per `Tests:`) must ALL pass before proceeding, or be reused from the Baseline Cache when `package.json` and the lock file are unchanged. Rules in `migration-validation.instructions.md`.
- If any baseline check fails, stop and report to developer — do not attempt fixes yourself

## Phase Boundaries

- Phase 1 → A: After the planning phase is complete, adapt if the developer suggests changes in the MIGRATION_PROGRESS.md file, and then start Phase A → Continue execution.
- Phase A → B: requires explicit developer approval (mandatory gate). An answer that is not a clear Yes or No is asked again, never taken as Yes.
- Phase B → C: requires developer confirmation after the Phase B gate: lint passes, and build/test pass or every remaining error is a mapped transitional error (`migration-validation.instructions.md`)
- Phase 1 (planner) never changes application code — discovery and planning only (it writes only MIGRATION_PROGRESS.md, `.vscode/tasks.json` and the `copilot-instructions.md` tags). It runs once; it runs again only on the explicit `Re-run Phase 1 checks` command, and only for the baseline checks.

## Decision Protocol

- ASK the user for: branch issues, doc conflicts, version conflicts, phase gates, risky adaptations
- DO NOT ask for: routine searches, applicability checks, next task routing, whether to read docs
- If docs are ambiguous: stop, document the ambiguity, ask ONE concise question
- Only the orchestrator routes to other agents — agents never call each other directly
- Planner, executor and validator cannot talk to the developer. Every "ask" in these files means: stop and return ONE question to the orchestrator. The orchestrator asks it, writes the answer quoted with its date into the Decision Log, and passes it on the next route.

## Topic files (all in `.github/instructions/`; read them when the trigger applies; they are NOT auto-injected)

| File                                           | Read when                                                                                                                                                     | Who                               |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| `migration-execution.instructions.md`          | deriving tasks from docs, deciding applicability, marking `[x]`, handling errors, using MCP                                                                   | planner, executor                 |
| `migration-validation.instructions.md`         | ANY build, lint or test run, the baseline, the `Tests:` profile                                                                                               | planner, executor, validator      |
| `migration-dependencies.instructions.md`       | a task edits `package.json`, a lock file, `angular.json`, webpack/module-federation config, Docker or CI, or runs install, `nx migrate`, `ng update`; Phase B | executor, validator               |
| `migration-final-verification.instructions.md` | the `Final Verification and Validation` task, Phase C completion, validator Mode 3 (smoke step, status rule)                                                  | executor, validator, orchestrator |
| `migration-browser-check.instructions.md`      | the browser check, called from the final verification                                                                                                         | executor, validator               |
