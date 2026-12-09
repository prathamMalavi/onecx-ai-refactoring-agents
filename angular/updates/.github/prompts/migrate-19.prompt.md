---
name: migrate-19
description: Start or continue an OneCX Angular migration
agent: migration-orchestrator
tools:
  [
    "agent",
    "read",
    "search",
    "execute",
    "web",
    "edit",
    "vscode",
    "todo",
    "browser",
    "onecx-docs-mcp/*",
    "primeng/*",
    "angular-cli/*",
    "tailwind/*",
    "ngm-dev-blocks/*",
    "npm-sentinel/*",
    "search/changes",
    "search/codebase",
    "search/fileSearch",
    "search/usages",
    "search/listDirectory",
    "search/searchResults",
    "search/textSearch",
  ]
---

## Migration Path

- **Source Angular version**: 18
- **Target Angular version**: 19
- **Migration identifier**: angular-18-to-19

## UI Library

- **ui-library**: PrimeNG
- **ui-library source**: PrimeNG (version detected by the planner from package.json — 17 or 18 expected)
- **ui-library target**: PrimeNG 19

## Validation Profile (developer-controlled)

- **Tests**: `scoped` (default). Set `full` or `skip` here, or edit `Tests:` at the top of MIGRATION_PROGRESS.md at any time.
- **Shell Version**: the OneCX Shell release the migrated app will run in (the target Shell). Leave it empty and the plan review asks for it.

## Version-Specific Data File

- **Active data file**: `migration-18-19.instructions.md`

The planner records **Migration Path**, **UI Library**, **Validation Profile** and **Active data file** above at the top of MIGRATION_PROGRESS.md when it creates the file (right after the baseline passes). They resolve the placeholders `{{x}}`, `{{y}}`, `{{ui-library}}`, `{{ui-library-source}}`, `{{ui-x}}`, `{{ui-y}}` used by all agents.

Check if MIGRATION_PROGRESS.md exists in the workspace root.

- If it does NOT exist, or its Phase 1 row `Create MIGRATION_PROGRESS.md` is not `[x]`: run "Start Phase 1" (the planner creates or resumes the plan).
- If it exists: read it, show current status (phase, completed/pending task counts), and ask what to do next.

Available commands: "Continue execution", "Re-run Phase 1 checks", "Skip~N", "Status", "Validate", "Help"
