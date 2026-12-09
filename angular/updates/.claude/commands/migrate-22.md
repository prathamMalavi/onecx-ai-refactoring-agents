---
description: Start or continue an OneCX Angular migration
argument-hint: "Continue execution" | "Skip~N" | "Status" | "Validate" | "Help"
model: sonnet
disable-model-invocation: true
allowed-tools: Agent(migration-orchestrator) Read Grep Glob
---

## Migration Path

- **Source Angular version**: 21
- **Target Angular version**: 22
- **Migration identifier**: angular-21-to-22

## UI Library

- **ui-library**: Optimus UI
- **ui-library source**: PrimeNG 21 unless `@openng/optimus-ui` is declared in the app's package.json, in which case the developer already migrated to Optimus UI 1 (ignore `primeng` in package.json: OneCX v8 keeps it installed until v9)
- **ui-library target**: Optimus UI 2
- **How to get there**: follow `Source Detection` and the `Optimus UI-Specific Migration Notes` in the active data file; task order and phases come from the OneCX migration index page

## Utility CSS

- **Source**: PrimeFlex unless `tailwindcss` is declared in the app's package.json, in which case the developer already migrated to Tailwind (ignore `primeflex` in package.json: OneCX v8 keeps it installed until v9)
- **Target**: Tailwind CSS v4, wired per `Source Detection` in the active data file

## Validation Profile (developer-controlled)

- **Tests**: `scoped` (default). Set `full` or `skip` here, or edit `Tests:` at the top of MIGRATION_PROGRESS.md at any time.
- **Shell Version**: the OneCX Shell release the migrated app will run in (the target Shell). Leave it empty and the plan review asks for it.

## Version-Specific Data File

- **Active data file**: `migration-21-22.instructions.md`

The planner records **Migration Path**, **UI Library**, **Validation Profile** and **Active data file** above at the top of MIGRATION_PROGRESS.md when it creates the file (right after the baseline passes). They resolve the placeholders `{{x}}`, `{{y}}`, `{{ui-library}}`, `{{ui-library-source}}`, `{{ui-x}}`, `{{ui-y}}` used by all agents.

Check if MIGRATION_PROGRESS.md exists in the workspace root.

- If it does NOT exist, or its Phase 1 row `Create MIGRATION_PROGRESS.md` is not `[x]`: run "Start Phase 1" (the planner creates or resumes the plan).
- If it exists: read it, show current status (phase, completed/pending task counts), and ask what to do next.

Available commands: "Continue execution", "Re-run Phase 1 checks", "Skip~N", "Status", "Validate", "Help"

If `$ARGUMENTS` is given, pass it to the orchestrator as the command.

Route via the Agent tool with `subagent_type: migration-orchestrator`, passing the Migration Path, UI Library, Validation Profile and Active data file values above and the full MIGRATION_PROGRESS.md content (if it exists).
