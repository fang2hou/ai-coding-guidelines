---
id: toolchain/bun-migration
lang: en
version: 2
source-lang: en
status: active
digest: 945ffc60
---

# Migrating to Bun

## Scope

This document moves an existing project from pnpm, oxlint, oxfmt, and `tsc` to Bun. Projects migrate gradually, one at a time. An unmigrated project follows its own conventions and is not a violation.

An agent starts a migration only after the user confirms it for that project. When the user signals interest in Bun, for example by invoking a related skill or mentioning it in a prompt, ask first. Without such a signal, keep using the project's current tools.

Do not migrate an app deployed to Databricks; it follows [Databricks Apps with TypeScript](../toolchain/databricks-apps.md).

Check [When Bun is not enough](../toolchain/typescript.md) before starting. A project may keep `tsc` or a framework checker and still move everything else.

## Principle

Change the tool first and the configuration second. Bun reads the existing oxlint and oxfmt configuration, so the results can be compared before any rule changes.

Changing the package manager does not change the runtime. Treat the move from Node.js to Bun at run time as a separate decision with its own tests.

## Steps

Commit after each step so that each can be reverted alone. Apart from `@types/bun`, do not add or upgrade dependencies until the last step; otherwise the old lockfile no longer describes the project and stops being a way back.

1. **Baseline.** Start from a clean state in which the old checks and tests pass. Keep a copy of the production build.
2. **Pin Bun** in `mise.toml`. Keep `pnpm-lock.yaml`, and make sure there is no `bun.lock` yet.
3. **Install.** Preview with `bun pm migrate --dry-run`, then run `bun install`. It converts the lockfile and moves workspace settings into the root `package.json`. Read that diff and the command output, and set `minimumReleaseAge` by hand.
4. **Confirm the layout.** `bun.lock` should contain `"configVersion": 1`, which gives a workspace isolated installs. Add `@types/bun` at the root.
5. **Switch one command at a time**, with the old configuration files still in place: `bun lint`, then `bun fmt`, then `bun check`. Update mise tasks, CI, and hooks with each one. Commit formatting changes on their own.
6. **Move to the defaults.** Carry over only the settings that pass the override steps in [TypeScript Checks](../toolchain/typescript-checks.md), then delete the old configuration files. Bun's default rules apply from here, so expect new findings.
7. **Simplify.** Replace per-package tsconfig files with one per environment, remove duplicate scripts, and move shared versions to the catalog.
8. **Clean up.** Delete `pnpm-lock.yaml`, `pnpm-workspace.yaml`, the `packageManager` and `pnpm` fields, and the old tools. Update the project documentation.
9. **Prove it.** Compare the production build with the copy. Then add a type error, a floating promise, bad formatting, and a forbidden import, one at a time, and see each one fail.

Before step 8, reverting the commits restores a working pnpm project. After it, revert the cleanup commit first.

## Command Mapping

| Before                                  | After                                                        |
| --------------------------------------- | ------------------------------------------------------------ |
| `pnpm install --frozen-lockfile`        | `bun install --frozen-lockfile`                              |
| `pnpm add -D <package>`                 | `bun add -d <package>`                                       |
| `pnpm dlx <package>`                    | `bunx <package>`                                             |
| `pnpm --filter <name> <script>`         | `bun --filter <name> <script>`                               |
| `pnpm-workspace.yaml` packages, catalog | `workspaces` in the root `package.json`, moved on install    |
| `onlyBuiltDependencies`                 | `trustedDependencies`, moved on install                      |
| `minimumReleaseAge` in minutes          | `install.minimumReleaseAge` in `bunfig.toml`, moved by hand  |
| `oxlint`, `.oxlintrc.json`              | `bun lint`, `[lint]` in `bunfig.toml`                        |
| `oxlint-tsgolint`                       | `typeAware = true` under `[lint]`                            |
| `oxfmt`, `.oxfmtrc.json`                | `bun fmt`, `[fmt]` in `bunfig.toml`                          |
| `tsc --noEmit`                          | `bun check`                                                  |
| `tsc -b`                                | `bun check -b`, or `bun check` when the root only references |
| `lint-staged`                           | `bun lint --staged --fix` and `bun fmt --staged`             |

## Traps

- If the lockfile conversion fails, `bun install` prints why and resolves again from `package.json`. Locked versions may then change.
- `packageManager` and `pnpm-workspace.yaml` stay after the first install. Remove them in the cleanup step.
- A `package.json` script named `lint`, `fmt`, or `check` runs instead of the tool, so the old linter may still be running. Rename the script or pass `--no-script`.
- Without an oxlint configuration file, oxlint's defaults apply only while `package.json` lists `oxlint`. Removing the package changes the rules.
- oxfmt wraps lines at 100 columns by default and `bun fmt` at 80, so dropping the old configuration reformats most files.
- Defining `trustedDependencies` replaces Bun's default list of packages that may run install scripts. Check that packages such as `esbuild` are still covered.
- `bun check` behaves like TypeScript 7.1. It can report errors that an older `tsc` did not, and it rejects removed options such as `baseUrl`.

## Stop and Report

Stop and ask the user, instead of working around it, when:

- the old checks do not pass at the start
- the lockfile conversion fails or locked versions change
- a check passes only after disabling a rule, loosening `tsconfig.json`, or skipping a test
- the production build differs for a reason you cannot explain
- the project depends on something in [When Bun is not enough](../toolchain/typescript.md) that was not known at the start

## Several Projects

Migrate one small project first and learn from it before continuing. Give each confirmed project its own branch and pull request. Steps 1 to 5 are mechanical and suit an agent; have a person review which overrides survive step 6 and any change of runtime.

## Works with

- [TypeScript Toolchain](../toolchain/typescript.md)
- [TypeScript Checks](../toolchain/typescript-checks.md)
- [mise](../toolchain/mise.md)
- [Change Discipline](../practices/change-discipline.md)
