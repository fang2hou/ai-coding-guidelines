---
id: toolchain/bun-migration
lang: en
version: 2
source-lang: en
status: active
digest: f3132660
---

# Migrating to Bun

## Scope

This guide covers migrating an existing project from pnpm, oxlint, oxfmt, and `tsc` to Bun. Migrate projects gradually, one at a time; unmigrated projects keep their current conventions and are not in violation.

Start a migration only after the user confirms it for that specific project. If the user signals interest in Bun (for example, by invoking a related skill or mentioning Bun in a prompt), ask before starting; otherwise keep using the project's current tools.

Do not migrate an app deployed to Databricks; it follows [Databricks Apps with TypeScript](../toolchain/databricks-apps.md).

Review [When Bun is not enough](../toolchain/typescript.md) before starting. A project can keep `tsc` or a framework type checker while migrating the rest of its toolchain.

## Principle

Switch the tool first and change configuration second. Because Bun reads existing oxlint and oxfmt configs, you can compare check output before changing any rules.

Changing the package manager does not change the runtime. Treat switching the runtime from Node.js to Bun as a separate decision with its own tests.

## Steps

Commit after each step so any step can be reverted independently. Aside from `@types/bun`, do not add or upgrade dependencies until the migration is complete; otherwise `pnpm-lock.yaml` drifts out of sync and can no longer serve as a rollback target.

1. **Baseline.** Start from a clean working tree where all existing checks and tests pass, and save a copy of the production build.
2. **Pin Bun** in `mise.toml`. Keep `pnpm-lock.yaml`, and make sure there is no `bun.lock` yet.
3. **Install.** Preview with `bun pm migrate --dry-run`, then run `bun install` to convert the lockfile and move workspace settings into the root `package.json`. Review the diff and command output, then configure `minimumReleaseAge` manually in `bunfig.toml`.
4. **Confirm the install layout.** Verify that `bun.lock` contains `"configVersion": 1` (which enables isolated installs in workspaces), and add `@types/bun` at the root.
5. **Switch one check at a time** while keeping the old config files: `bun lint`, then `bun fmt`, then `bun check`. Update mise tasks, CI, and hooks as you switch each command, and commit formatting diffs separately.
6. **Adopt Bun's defaults.** Carry over only settings that survive the override steps in [TypeScript Checks](../toolchain/typescript-checks.md), then delete the old config files. Bun's default rules take effect at this point, so expect new findings.
7. **Simplify.** Consolidate per-package `tsconfig.json` files into one config per runtime environment, remove duplicate scripts, and move shared dependency versions to the root `catalog`.
8. **Clean up.** Remove `pnpm-lock.yaml`, `pnpm-workspace.yaml`, the `packageManager` and `pnpm` fields in `package.json`, and the old tool packages, then update project documentation.
9. **Verify the gates.** Compare the new production build against the saved baseline. Then introduce a type error, a floating promise, bad formatting, and a forbidden import one at a time, confirming that each check fails.

Through step 7, reverting the migration commits restores a working pnpm setup. Once step 8 is committed, revert that cleanup commit first.

## Command Mapping

| Before                                  | After                                                                       |
| --------------------------------------- | --------------------------------------------------------------------------- |
| `pnpm install --frozen-lockfile`        | `bun install --frozen-lockfile`                                             |
| `pnpm add -D <package>`                 | `bun add -d <package>`                                                      |
| `pnpm dlx <package>`                    | `bunx <package>`                                                            |
| `pnpm --filter <name> <script>`         | `bun --filter <name> <script>`                                              |
| `pnpm-workspace.yaml` packages, catalog | `workspaces` in the root `package.json`, moved on install                   |
| `onlyBuiltDependencies`                 | `trustedDependencies`, moved on install                                     |
| `minimumReleaseAge` in minutes          | `install.minimumReleaseAge` in `bunfig.toml`, moved by hand                 |
| `oxlint`, `.oxlintrc.json`              | `bun lint`, `[lint]` in `bunfig.toml`                                       |
| `oxlint-tsgolint`                       | `typeAware = true` under `[lint]`                                           |
| `oxfmt`, `.oxfmtrc.json`                | `bun fmt`, `[fmt]` in `bunfig.toml`                                         |
| `tsc --noEmit`                          | `bun check`                                                                 |
| `tsc -b`                                | `bun check -b`, or `bun check` when the root tsconfig has only `references` |
| `lint-staged`                           | `bun lint --staged --fix` and `bun fmt --staged`                            |

## Traps

- If lockfile conversion fails, `bun install` logs the reason and re-resolves from `package.json`, which can change locked dependency versions.
- `packageManager` and `pnpm-workspace.yaml` remain after the first install; delete them in the cleanup step.
- A `package.json` script named `lint`, `fmt`, or `check` shadows the built-in Bun command of the same name, which can leave the old tool running silently. Rename the script or pass `--no-script`.
- Without an oxlint config file, oxlint's defaults apply only while `oxlint` remains in `package.json`; removing the package switches the active rule set.
- oxfmt wraps lines at 100 columns by default and `bun fmt` at 80, so dropping the old configuration reformats most files.
- Defining `trustedDependencies` replaces Bun's default allowlist for install scripts. Verify that packages such as `esbuild` are still included.
- `bun check` matches TypeScript 7.1 behavior: it can report errors that an older `tsc` did not, and it rejects removed options such as `baseUrl`.

## Stop and Report

Stop and ask the user, instead of working around the problem, when:

- the existing checks do not pass before starting
- lockfile conversion fails or locked versions change
- a check passes only after disabling a rule, loosening `tsconfig.json`, or skipping a test
- the production build differs for a reason you cannot explain
- you uncover a requirement listed in [When Bun is not enough](../toolchain/typescript.md) that was not identified up front

## Several Projects

Migrate one small project first and apply what you learn before moving on. Use a separate branch and pull request for each confirmed project. Steps 1–5 are mechanical and well suited to an agent; a human should review which overrides survive step 6 and any runtime switch from Node.js to Bun.

## Works with

- [TypeScript Toolchain](../toolchain/typescript.md)
- [TypeScript Checks](../toolchain/typescript-checks.md)
- [mise](../toolchain/mise.md)
- [Change Discipline](../practices/change-discipline.md)
