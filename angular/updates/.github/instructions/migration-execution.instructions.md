---
description: "Use when planning or executing OneCX Angular migration tasks: task derivation, applicability, phase classification, no-defer, completion checklist, error handling, MCP usage, file scope."
---

# Task Execution Details

## Task Execution

- Executor handles exactly ONE `[ ]` task per spawn. Orchestrator decides whether to continue or stop based on stop conditions (see orchestrator agent).
- At the START of every executor invocation: STRICTLY read the version-specific active data file (e.g. `migration-{{x}}-{{y}}.instructions.md`) — it contains URLs, version targets, and migration-path-specific rules that are NOT auto-injected
- Fetch and read the FULL source documentation page for every task before executing
- Never assume page content from its title — read the actual content
- Every H2 heading on a documentation page = one separate task (never combine)
- All bullet sub-items within an H2 = sub-steps of ONE task (execute all in sequence)
- Check repository evidence (grep/search) for EVERY item before deciding applicability
- **Search scope**: ALWAYS search the ENTIRE repository (all directories, all file types: `.ts`, `.html`, `.scss`, `.json`, `.js`, etc.) — NEVER limit searches to a single folder like `src/templates`. Use `grep -r` across the whole project root or equivalent full-repo search.
- Mark `[-]` not applicable ONLY when ALL items confirmed absent from **entire codebase** (not just one folder)
- If ANY item in a task applies → execute the task (do applicable parts, note the rest)
- Each sub-step in a doc section must be independently checked — a package not being installed does NOT mean template tags or code patterns from that task are absent. Check EVERY sub-step separately.
- When in doubt about applicability, default to must-have (safer than skipping)
- Tasks come from two sources only: the fetched documentation (one task per H2) and the Active Data File (`migration-{{x}}-{{y}}.instructions.md`). The Active Data File adds task-specific instructions to documented tasks and can define extra tasks (for example a cleanup task, `Final Verification and Validation`, or a mandatory pattern from `Common Real-World Patterns` that the repo contains and no documented task covers). An extra task names its Active Data File section as its source. Never generate tasks from general "best practices" or memory
- Search local workspace for code patterns before using MCP
- Component replacement must be doc-driven: NEVER use hardcoded "never replace" lists — always fetch CURRENT docs and defer to what they say
- If docs are silent or contradictory about replacing a component → stop and ask, do not guess based on memory or previous runs

## Task Classification (Phase A vs Phase C)

- The migration index page clearly separates "Migration Steps before upgrading" (Phase A) and "Migration Steps after upgrading" (Phase C)
- Tasks listed under the PRE-upgrade section go to Phase A ONLY
- Tasks listed under the POST-upgrade section go to Phase C ONLY
- NEVER place a post-upgrade task in Phase A or a pre-upgrade task in Phase C
- If the index page structure is ambiguous, fetch the full page and look for section headings like "before upgrading" / "after upgrading" to determine classification
- **MANDATORY**: Create the `{{ui-library}}` migration tasks in Phase C to implement the `{{ui-library}}` breaking changes from the Active Data File: one task per major version hop, or the steps the Active Data File defines when the library is replaced. A `{{ui-library}}` step the migration index places elsewhere (under "before upgrading" → Phase A, or inside a documented task) stays where the index puts it and gets no duplicate task.
- **MANDATORY**: Create a separate `Error Recovery Loop` task as the LAST task of Phase C to resolve any build, lint, or test failures.
- **Phase C order**: documented tasks (index order) → `{{ui-library}}` tasks the index does not place → extra tasks from the Active Data File → its cleanup task, if it defines one → `Final Verification and Validation` → `Error Recovery Loop`.

## No-Defer Rule

- You CANNOT defer any sub-step to a later phase or future invocation
- If a task requires a package incompatible with the current Angular version: leave task `[ ]`, reclassify entire task to the correct phase (e.g., Phase C) — do NOT partially execute with workarounds like `CUSTOM_ELEMENTS_SCHEMA`
- Package install checks (peer check before install, reverting a broken install): `migration-dependencies.instructions.md`

## Verification Checklist (Before Marking [x])

- Before marking ANY task `[x]`, verify ALL sub-steps are complete
- For component migration: old import removed (grep proof), new import added, template updated, API matches, CSS updated if needed, no duplicates in bootstrap
- After migration, run `grep -r` for the OLD import/tag across the entire codebase — if any remain, the task is NOT complete
- Provider deduplication: if a provider (e.g. `REMOTE_COMPONENT_CONFIG`) exists in both `bootstrap.ts` and `component.ts`, keep it ONLY in `bootstrap.ts` — remove from `component.ts`
- If ANY sub-step is unchecked → task stays `[ ]` not started — note which parts are incomplete
- Compare changes against a working example in repo if one exists
- ONLY mark `[x]` when ALL sub-steps verified AND validation passed (profile and commands: `migration-validation.instructions.md`; the only exception is a transitional Phase B/C error, see `Transitional errors` there)

## Error Handling

- Errors during execution are YOUR job to fix in the SAME invocation — never defer
- Error retry limit: attempt up to 3 different approaches per error — after 3 failures, escalate to developer with full attempt log
- Log-based debugging: capture the **last 20 lines** of error output — never summarize failures, copy the actual output
- Before declaring an import/API unresolvable:
  1. `grep -r "Name" node_modules/@onecx/ --include="*.ts" -l`
  2. Search a local checkout of the `@onecx` libs source if the workspace has one (for example `v5-libs/libs/`, `v6-libs/libs/`; use the one matching the target `@onecx` major)
  3. Read `<lib>/src/public-api.ts` or `<lib>/src/index.ts`
  4. Check `package.json` exports field
     Only after all 4 return nothing → escalate to user with full evidence
- Complex tasks: NEVER skip a task because it's complex — break it into sub-steps and execute methodically
- node_modules CHANGELOGs: Check `node_modules/<package>/CHANGELOG.md` as a secondary documentation source when MCP and fallback URLs lack detail

## MCP Tool Usage

- Use only the MCP servers the Active Data File marks available: `onecx-docs-mcp`, `{{ui-library}}` MCP (e.g. `primeng`), `angular-cli`, `tailwind`, `ngm-dev-blocks` (Angular Material only), `npm-sentinel`
- When an MCP tool returns code examples, ALWAYS verify the returned code is relevant to your SPECIFIC query before applying it
- If the MCP response appears unrelated to the query (e.g. querying a component replacement but getting unrelated code), DISCARD the response and search local workspace or docs instead
- NEVER blindly apply code fragments from MCP responses without checking they match the component/service you are migrating
- Prefer local workspace searches and official migration docs over MCP for component-level code patterns

## CSS and File Scope

- NEVER modify files in other repositories (e.g. shell-ui, workspace-ui) or node_modules to fix issues in YOUR application
- CSS fixes must be in YOUR application's component styles or global styles — not in library files or other microfrontends
- If a CSS issue seems to require library changes, document it and escalate to the developer
