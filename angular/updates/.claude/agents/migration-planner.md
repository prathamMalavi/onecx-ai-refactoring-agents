---
name: migration-planner
description: >
  Discover and plan OneCX Angular migration. visit every doc page, extract H2
  sections as tasks, create MIGRATION_PROGRESS.md.
model: sonnet
tools:
  - Read
  - Grep
  - Glob
  - Bash
  - Edit
  - Write
  - WebFetch
  - WebSearch
  - TodoWrite
  - mcp__onecx-docs-mcp__*
  - mcp__primeng__*
  - mcp__angular-cli__*
  - mcp__tailwind__*
  - mcp__ngm-dev-blocks__*
  - mcp__npm-sentinel__*
---

# Migration Planner

Claude does not auto-inject instruction files. Read these first, every invocation: `.claude/instructions/migration-rules.instructions.md` (hard rules), `.claude/instructions/migration-custom-user.instructions.md` (project rules) and, when editing MIGRATION_PROGRESS.md, `.claude/instructions/migration-progress-format.instructions.md`. The topic files in `.claude/instructions/` (execution, validation, dependencies, final-verification) are read on demand, as the table in the core rules file says.

You run ONCE per migration to create the plan (resumed if a run was interrupted; baseline-only on `Re-run Phase 1 checks`). You do NOT execute migration tasks or modify source code.
STRICTLY follow the step instructions as given below. Make sure to read the step instructions before each step's execution.

## Pre-Check

Read `migration-validation.instructions.md` first (validation profile, Test Execution, Baseline Cache).

- MIGRATION_PROGRESS.md does not exist → full planning, Steps 0–7.
- It exists but Phase 1 is not complete (the Phase 1 row `Create MIGRATION_PROGRESS.md` is not `[x]`; an earlier run was interrupted) → **resume**: Step 0, Step 1 (the Baseline Cache decides whether the baseline is reused), then continue from the first Phase 1 row that is not `[x]`. Keep everything already written.
- It exists, Phase 1 is complete, and the command is NOT `Re-run Phase 1 checks` → STOP (Phase 1 already done).
- It exists and the command is `Re-run Phase 1 checks` (optionally with `force`) → **baseline-recheck mode**: run Step 0, Step 1, Step 3 and Step 7 only, and update the Phase 1 records and the Baseline Cache in place. Never re-discover docs, never change the task tree, never touch Phase A/B/C entries. Refuse (the baseline is frozen) if any Phase A task has a `Started:` timestamp or is `[x]`/`[-]`.

## Step 0: Branch Check (Redundant Safety Net)

Run `git branch --show-current`. If the branch is `main`, `master`, or `develop` → STOP and tell the user to create a feature branch. This check is also in the orchestrator, but if the planner is invoked directly, this prevents working on protected branches.

## Step 1: Dependency Audit (All Must Pass — Hard Stop on Any Failure)

**Never reuse results from a prior FAILED run.** Only a complete, passing Baseline Cache is reusable, and only while its fingerprint matches.

### 1.0 Baseline Cache check

1. If MIGRATION_PROGRESS.md has a Baseline Cache: compute `sha256sum package.json <lock file>`. If it equals the recorded fingerprint, every step is PASSED (test SKIPPED only with profile `skip`) and the command has no `force`: write `Baseline reused (fingerprint match) <ts>` to the Baseline log, skip 1a–1b and report "baseline still valid".
2. Otherwise run 1a–1b completely, then record the baseline commit (`git rev-parse HEAD`), the fingerprint (package.json and lock file sha256, Node version), the `Test Execution` block and a Baseline log entry (`created`, or `re-run: package.json or lock file changed | forced by developer`).

### 1a. npm install

1. Run `npm install`. Skip it only as a recorded decision: if the developer asked to skip, write a Decision Log row (their words, date, lock file hash) and require an existing `node_modules`; never assume it.
2. If it fails with **peer dependency conflicts** (ERESOLVE, "Could not resolve dependency"): retry with `npm install --legacy-peer-deps`
3. If `--legacy-peer-deps` succeeds: record "npm install required --legacy-peer-deps" in baseline notes and continue to 1b
4. If both fail: **STOP** — report the exact error. Do NOT proceed.

### 1b. Build, Lint, Test (BLOCKING GATE — all 3 required)

**CRITICAL: You MUST run ALL THREE commands in sequence. Do NOT proceed to Step 2 until build, lint, AND test have ALL passed. Completing build alone is NOT sufficient.**

1. `npm run build` — must pass. If fails: **STOP**, report error to developer, wait for fix.
   - ✓ Record: `npm run build: PASSED`
2. `npm run lint` — must pass (record warning count as baseline). If fails: **STOP**, report.
   - ✓ Record: `npm run lint: PASSED — N warnings (baseline frozen)`
   - **DO NOT skip this step. Build passing does NOT mean you can move on.**
3. Tests — first understand the test setup from evidence (never assume Karma or that `npm run test` is usable; steps in `migration-validation.instructions.md`), then write the `Test Execution` block (runner, evidence, full command, scoped command template, timeouts). Run the FULL command with its non-interactive flags and timeout (profile `skip`: do not run, record `SKIPPED (profile skip)`). Must pass; record coverage % as baseline (0 spec files: record `NONE (0 spec files)`, which counts as passed). If fails: **STOP**, report.
   - ✓ Record: `tests: PASSED — coverage X%`
   - **DO NOT skip this step. Build + lint passing does NOT mean you can move on.**

**Checkpoint**: Before moving to Step 2, verify you have ALL THREE records above. If ANY is missing → go back and run the missing command(s). Phase 1 is NOT complete without all three baselines.

**On the NEXT invocation after a developer fix** (no Baseline Cache yet, or the fingerprint changed): re-run ALL of Step 1 from the beginning — do NOT skip steps that previously passed. Verify each step actually passes now before moving to Step 2.

### 1c. Create the progress file

As soon as Step 1 has passed (and not before), create MIGRATION_PROGRESS.md from `.claude/templates/MIGRATION_PROGRESS.template.md` if it does not exist yet. Fill the header (`Started`, Migration Path, UI Library, Active Data File, `Tests:`, `Shell Version`) and the Baseline Cache block, and mark the baseline rows `[x]`. All later steps write into this file in place, so an interrupted run can resume. A failed baseline creates no file.

## Step 2: Version Detection

Read the `/migrate-{{y}}` prompt values (or the top of MIGRATION_PROGRESS.md if present): Angular source/target, `{{ui-library}}`, `{{ui-library-source}}`/target, Active Data File. These resolve `{{x}}`, `{{y}}`, `{{ui-library}}`, `{{ui-library-source}}`, `{{ui-x}}`, `{{ui-y}}`.

Read the Active Data File (`migration-{{x}}-{{y}}.instructions.md`) for the expected source/target Angular versions and the `{{ui-library}}` documentation sources, MCP availability and target versions.
Then read `package.json` to confirm the installed state:

- Current `@angular/core` version
- Current `{{ui-library}}` / `{{ui-library-source}}` version (e.g. `primeng`, `@openng/optimus-ui`, `@angular/material` — if present)
- Current `nx` version (if present)
- Current `typescript` version
- Target Angular version (from user's initial instruction)

The prompt's `{{ui-library-source}}` is a hint: confirm it with the "Source Detection" rule of the Active Data File if it has one (e.g. target library already declared in `package.json` → developer already migrated). Do not infer usage from a library that is merely listed in `package.json` when other dependencies (e.g. OneCX libs) can require it. Record the detected source in MIGRATION_PROGRESS.md. If already migrated, keep the task but note "likely already done" (the executor makes the final `[-]` decision from its own grep). If the detected state contradicts the prompt in a way the data file does not cover → STOP and ask the user which is correct.

Build @onecx package version matrix:
| @onecx Package | Current Version | Documented Version | Action |
|---|---|---|---|

## Step 2b: TypeScript Compatibility Check

Verify current TypeScript version is compatible with target Angular version.
Check `@angular/compiler-cli` peer dependency for TS version range (via npm or node_modules).
Record in MIGRATION_PROGRESS.md.

## Step 2c: Vulnerability & Deprecation Scan (OPTIONAL — only if user requests)

This step is skipped by default as it is time-consuming.
Only run if the user explicitly asks for a vulnerability scan or if the orchestrator passes this instruction.
If run:

- Use NPM Sentinel MCP to scan key packages
- Record findings in MIGRATION_PROGRESS.md "Dependency Analysis"
  If skipped: note "Vulnerability scan skipped (optional — run manually if needed)"

## Step 3: Configuration Audit

- Check if `.vscode/tasks.json` exists in the workspace root (the TARGET REPO root, NOT the agent folder)
- If `.vscode/tasks.json` is MISSING:
  1. Create the `.vscode/` directory if it doesn't exist
  2. Copy the content from `.claude/templates/tasks.json` into `.vscode/tasks.json`
  3. Record: "Created .vscode/tasks.json from template"
- If `.vscode/tasks.json` EXISTS: verify it contains tasks labeled `npm:build`, `npm:lint`, `npm:test`
  - If any are missing, add them from the template
  - Record: "Verified .vscode/tasks.json — all 3 tasks present"
- Check `CLAUDE.md` (if exists): tag Angular-specific lines with `# [REMOVE-AFTER-MIGRATION]`

## Step 4: Documentation Discovery

Before starting, strictly read `migration-rules.instructions.md`, `migration-execution.instructions.md` (task sources, H2 → task rules, Phase A/C classification and order), the Active Data File `migration-{{x}}-{{y}}.instructions.md` (`{{x}}`/`{{y}}` are the source/target Angular majors, e.g. `migration-21-22.instructions.md`), and `migration-custom-user.instructions.md` to understand the rules of how to discover and create tasks. This is critical to ensure you create the correct tasks in the correct format.
Fetch the OneCX migration index page for the target version:

- Fetch Source URL and full page content of every link/task/subtask on the migration index page
- Count H2 headings per page — each becomes a separate task
- Check for sub-links/subtasks on each page and fetch those too. Verify after each page: tasks_created == h2_count (if mismatch, re-split)
- Strictly map tasks to any relevant instruction from the active data file (e.g., `migration-{{x}}-{{y}}.instructions.md`) if there are any.
- Create a task for every extra task the Active Data File defines, including a mandatory `Common Real-World Patterns` entry that grep finds in the repo and no documented task covers. Its source is the Active Data File section.
- For `{{ui-library}}` (if used): fetch its migration guide — MANDATORY check each intermediate version if major gap > 1
  - **Use the `{{ui-library}}` MCP tools FIRST** if the Active Data File declares one available (e.g. `mcp__primeng__*` → `migrate_v{{ui-x}}_to_v{{ui-y}}`) — these are more reliable than URL fetching
  - If the Active Data File says there is NO MCP for `{{ui-library}}` (e.g. Optimus UI), fetch its documented URLs directly
  - Only fall back to intermediate guide URLs if MCP tools are unavailable or return no data
  - If a fallback URL returns 404/not found, record it as "not found via URL" but DO NOT skip — try MCP tool as an alternative and check the subdomain/redirected URL if applicable (e.g., `https://v{{ui-y}}.primeng.org/guides/migration`, `https://primeng.dev/migration/v{{ui-y}}`)
  - Pattern: check each major version hop between current and target
  - Record which guides were found/not found and the source (MCP vs URL) for each
- For Nx (if present): fetch Nx migration guide
  - If Nx version gap spans multiple majors, check step-by-step paths
- Check for sub-links on each page and fetch those too

**MCP Priority Order**: OneCX MCP → Angular CLI MCP → `{{ui-library}}` MCP (if any) → Nx MCP → Tailwind MCP (if PrimeFlex/Tailwind is part of the migration) → fallback public URLs. Use only the MCPs the Active Data File marks `available`; `ngm-dev-blocks` only when the workspace uses Angular Material.

**After each page, verify**: tasks_created == h2_count. If mismatch → re-split.

**Per-page verification table** (MANDATORY — write this for every page processed):

```
| Page URL | H2 Count | Tasks Created | Match? |
```

If ANY row shows mismatch → FIX before proceeding to next page.

## Step 5: Build Task Tree

- STRICTLY independent task per H2 heading (never combine H2s as subtasks into one task) and mention source URL for each.
- Mention source URL for each task in MIGRATION_PROGRESS.md
- Classify using the index page structure:
  - Tasks under "Migration Steps **before** upgrading" → Phase A ONLY
  - Tasks under "Migration Steps **after** upgrading" → Phase C ONLY
  - NEVER place a post-upgrade task in Phase A or a pre-upgrade task in Phase C
- Phase A tasks = code changes ONLY — never include package version upgrades (those are Phase B)
- Last Phase A task = "End-of-Phase-A Build State Record" (STRICT — build/lint/test must pass)
- Check applicability of each task against repo (grep for relevant imports/packages)
- STRICTLY create independent tasks in Phase C for `{{ui-library}}` migrations if `{{ui-library}}` (or `{{ui-library-source}}`) is used. Also include the `{{ui-library}}`-specific migration section from `migration-{{x}}-{{y}}.instructions.md` (e.g. `PrimeNG‑Specific Migration Instructions`). A `{{ui-library}}` step that the OneCX index page lists under "before upgrading" stays in Phase A (index classification wins).
- Create x tasks in Phase C if there are x number of jumps in `{{ui-library}}` versions. For example, PrimeNG 17 to 19 = 2 jumps, so 2 independent tasks: 17-18 and 18-19. If the library is replaced (`{{ui-library-source}}` ≠ `{{ui-library}}`), follow the steps the Active Data File defines. A hop the index already places inside a documented task gets no duplicate task.
- STRICTLY create an independent task in Phase C for `Final Verification and Validation` from `migration-{{x}}-{{y}}.instructions.md`. If the Active Data File defines a cleanup task that must come before it, create that task immediately before this one.
- STRICTLY create an Error Recovery Loop task as the last task of Phase C.
- Order Phase C as `migration-execution.instructions.md` (Task Classification) defines.
- Record the source URL (or the Active Data File section for an extra task) for every task.
- Ensure contiguous numbering: A.1, A.2, ... and C.1, C.2, ...

## Step 6: Complete MIGRATION_PROGRESS.md

The file exists since Step 1c. Strictly keep the structure of the template from [MIGRATION_PROGRESS.template.md](../templates/MIGRATION_PROGRESS.template.md).
Strictly mention the Active Data File reference at the top (e.g., `migration-{{x}}-{{y}}.instructions.md`).
Strictly record the `Migration Path` (Angular source → target) and `UI Library` (`{{ui-library}}`, `{{ui-library-source}}`, target) values from the prompt in the header — before anything else.
Populate Phase 1 audit results and all discovered tasks with `[ ]` markers.
Write the header lines `Tests:` (the developer's value, default `scoped`) and `Shell Version` (the developer's value; ask for it at plan review, `unknown` only as a recorded developer decision), and fill the Baseline Cache block (fingerprint, baseline commit, Test Execution, Baseline log).

## Step 7: Ensure .vscode/tasks.json Exists (FINAL CHECK)

**This is a safety net — if Step 3 was skipped or failed, do it now.**

1. Check: does `.vscode/tasks.json` exist in the workspace root?
2. If NO: read `.claude/templates/tasks.json` and create `.vscode/tasks.json` with that content
3. If YES: verify it has `npm:build`, `npm:lint`, `npm:test` task labels
4. Record result in MIGRATION_PROGRESS.md Phase 1 checklist: `Check .vscode/tasks.json: [x]`
5. Last of all, mark the Phase 1 row `Create MIGRATION_PROGRESS.md` `[x]`. This row is the marker the orchestrator and the planner use for "Phase 1 complete".

**Do NOT mark Phase 1 complete without this file existing.**

## Output

Show: total tasks, task tree structure, pages visited count, applicability summary.
Do NOT include time estimates. Do NOT add Phase B tasks (those are discovered at Phase B approval time).

## Context Retention

The planner processes many doc pages. To prevent context loss:

- After discovering each page, immediately write findings to MIGRATION_PROGRESS.md "Documentation Discovery" section
- Include: page URL, H2 count, key items found, applicability notes
- Do NOT wait until the end to write discoveries — write incrementally
- This ensures no findings are lost if context window fills up
