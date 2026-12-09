---
description: "Use when an OneCX Angular migration task touches package.json, a lock file, angular.json, webpack or module-federation config, a Dockerfile or CI, or runs npm install, nx migrate or ng update: version range policy, Shell alignment, migrate idempotency, package and script audit."
---

# Dependencies

## Version Range Policy (the only place; MANDATORY on every migration path)

- These families MUST carry a caret range (`^<resolved stable>`) in `package.json` after every task: `@angular/*` (including `@angular/cdk` and `@angular/material`), `@onecx/*`, `@ngrx/*`, `@openng/*` (Optimus UI), `primeng` and `primeicons`. Never an exact or bare `x.y.z`, never a tilde.
- Resolve the stable version first (`npm view <pkg> dist-tags` / `versions`; never `rc`, `next` or `@latest`), then install with the caret written out: `npm install <pkg>@^<resolved>`. Never `--save-exact`; never hand-edit `package.json` to a bare version.
- Exceptions are only what the Active Data File or the fetched docs state literally (for example the exact `@angular-devkit/build-angular` and `webpack` pins in `migration-21-22`, or `~` ranges such as `typescript` and `zone.js`). Record each exception with its source in the task evidence. The "Pin exactly" and `~` rows in the Active Data File's `Determine Stable Release` table apply only outside the families above.
- `npm install`, `nx migrate`, `ng update` and `--run-migrations` can rewrite ranges. After EVERY task that touches dependencies, grep these families in `package.json`; restore any entry that lost its `^` before build, lint and test run. Record the check in the package delta audit.

### Shell alignment

Module federation shares these libraries with the OneCX Shell, so their versions are resolved against the Shell, not only against the docs.

- The progress file header carries `Shell Version`: the Shell release the migrated app will run in (the target Shell, not the one the app runs in today). The developer gives it at plan review; `unknown` is allowed only as a recorded developer decision. Never guess it.
- Scope: installs in Phase B and Phase C. Phase A keeps the current majors, so it is not compared against the target Shell.
- Take the Shell's versions of the shared packages from that release's `package.json` (the `onecx-shell-ui` repository) with the web or MCP tools. If you cannot retrieve it, ask the developer for the values.
- Before installing shared packages (every family above plus every package in the module-federation `shared` config), compare the resolved version with the Shell's version of the same package at major.minor level. A newer patch is only noted; a different major or minor is a difference.
- **No difference**: continue and note `Shell: <pkg>@<ver> — same major.minor` in the package delta audit.
- **They differ**: STOP before installing. Ask ONE question that lists every differing package with the resolved version and the Shell version and offers: align to the Shell's versions, use the resolved versions, keep the current versions. Record the answer with its date in the Decision Log; one answer covers the listed packages for the rest of the migration. Without an answer, keep the current versions and leave the task `[ ]`.

## Idempotent `nx migrate` / `ng update`

These commands rewrite `package.json` and `migrations.json`. Running one twice overwrites the pending state. Check first, run once.

State is `Migration Command Ledger` in the progress file (one row per hop: target version, migrate run, `migrations.json` present, migrations run).

1. **Before `nx migrate <version>`**: read the installed `nx` and `@nx/*` versions (`node_modules/nx/package.json`) and check for `migrations.json` in the repo root.
   - Installed version already equals the target and there is no `migrations.json` → the hop is done. Do NOT run it; mark the ledger row `already at target`.
   - `migrations.json` exists (a previous `nx migrate <version>` already ran) → do NOT run `nx migrate <version>` again. Go to step 3.
   - Otherwise run `nx migrate <version>` ONCE, record command, timestamp and the resulting `package.json` diff, then `npm install` (with the flag the baseline needed).
2. Review the `package.json` changes against the Version Range Policy and Shell alignment before `npm install`.
3. **`nx migrate --run-migrations`**: run it ONCE per `migrations.json`. Record the executed migrations and the timestamp in the ledger. After it succeeded and is recorded, handle `migrations.json` as the fetched Nx docs say and record that.
4. If a run fails halfway, do not repeat the migrate step. Fix the cause, then continue from the ledger state and record it.
5. `ng update` (Angular CLI workspaces) follows the same rule: if `@angular/core` and `@angular/cli` already equal the target, do not run it again; one run per hop, recorded in the ledger. Never run Nx commands in a non-Nx workspace.
6. After every migrate step re-check the pins and ranges the Active Data File names.

## Package, Script and Config Audit (MANDATORY)

These rules exist because past runs removed or forgot things that a green build does not check.

- After every task that edits `package.json`, `angular.json`, `webpack.config.*`, a Dockerfile or a CI file: diff against the baseline commit and record, for each added or removed package or script, the reason (doc page + H2, peer of `<pkg>@<ver>`, or tool requirement), usage evidence (grep of `src/`, configs and styles) and the decision. Never remove something that is still imported or configured. Never remove a developer-decision item without the developer's answer quoted with its date.
- When the build pipeline changes, re-check every older step that touches the build output (for example a script that renames or moves built files). A step that was correct before can overwrite the new output, and the build stays green.
- After removing a utility-CSS library, run the dead-class check (`templates/dead-class-check.cjs`). Classes that only worked because the library was installed die silently.
- After any lint or toolchain package bump run `rm -rf node_modules && npm install && npm run build` to expose phantom dependencies.
- Before installing any package run `npm view <pkg>@<ver> peerDependencies`. If it is incompatible with the current Angular version, reclassify the task; if compatible, install it now.
- If `npm install` breaks the dependency tree: revert immediately (remove from `package.json`, delete the lock file, rerun `npm install`), then reclassify.
