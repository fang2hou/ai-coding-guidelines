---
id: toolchain/typescript-checks
lang: en
version: 3
source-lang: en
status: active
digest: 5599b4e1
---

# TypeScript Checks

## Mandate

New JavaScript and TypeScript projects use Bun's built-in linter, formatter, and type checker. Projects that have not migrated to Bun keep their existing checks ([TypeScript Toolchain](../toolchain/typescript.md)), and apps deployed to Databricks follow [Databricks Apps with TypeScript](../toolchain/databricks-apps.md).

| Check  | Command           | Fix              | Fails on                                                       |
| ------ | ----------------- | ---------------- | -------------------------------------------------------------- |
| Lint   | `bun lint`        | `bun lint --fix` | Errors by default; warnings too with `maxWarnings = 0`         |
| Format | `bun fmt --check` | `bun fmt`        | Any file whose formatting differs                              |
| Types  | `bun check`       | None             | Any type error in projects covered by the root `tsconfig.json` |

Expose them as mise tasks, as described in [Quality Gates](../toolchain/quality-gates.md).

## Configuration Principle

The defaults are the standard. Every setting that differs from them is an override, and every override needs a reason that fits in one sentence.

- Start without custom rules, plugins, or rule categories. Bun's defaults already cover the recommended ESLint and typescript-eslint rules, plus React Hooks rules when `react` is installed.
- Start without custom formatter options. Style preferences do not justify an override.
- Do not set an option to its default value.
- Do not copy configs over from older projects or starter templates.

## Standard Configuration

`bunfig.toml` for every new project:

```toml
[install]
minimumReleaseAge = "1d"

[lint]
typeAware = true
maxWarnings = 0
```

| Setting             | Reason                                               |
| ------------------- | ---------------------------------------------------- |
| `minimumReleaseAge` | Blocks newly published package versions              |
| `typeAware`         | Required to detect unawaited promises                |
| `maxWarnings = 0`   | Fails the check on warnings such as unused variables |

`require-await` is part of the type-aware rule set and flags `async` functions without `await`, including methods that are `async` only to satisfy a Promise-returning interface. Disabling that single rule is reasonable when a project has many such methods.

## Deciding on an Override

Follow these steps for every existing or proposed override:

1. Delete it and run every check.
2. Do not stop at green checks. Because some settings affect builds or editor diagnostics rather than CLI checks, compare the production build against the baseline and run stock `tsc` once.
3. Introduce a deliberate error the setting is meant to catch and confirm that a check still fails.
4. If removing the setting causes failures that have a small, clean code fix, fix the code instead of keeping the setting.
5. Otherwise keep the override, scope it to the fewest files possible, and record the reason.

Two guardrails apply when pruning overrides:

- Keep an option that is stricter than the default even when nothing fails today. Removing it saves a line and loses a check.
- Never add a broad ignore, lower strictness, or turn off a rule category to make the configuration shorter.

`"type": "module"` and `noEmit` illustrate why green CLI checks are not enough: both look redundant until you inspect the production build or editor diagnostics.

## Recording Overrides

List every override in `DEVELOPMENT.md` with three facts: the setting, its reason, and the condition under which it can be removed. Keep configuration files themselves comment-free. Delete any override that still lacks a clear reason after the steps above.

The settings under Standard Configuration are documented here and need no entry in the project.

## Framework Additions

Add these only when the project uses the framework.

### Tailwind CSS

`bun fmt` sorts class names; do not add a lint plugin for the same job. Sorting is off by default. Point it at the CSS file that declares the project's `@theme` tokens, because classes built on custom tokens are otherwise sorted as unknown:

```toml
[fmt.sortTailwindcss]
stylesheet = "./src/styles.css"
```

### Playwright

Load `eslint-plugin-playwright` for the E2E files only. Waiting for network idle or a fixed time is a common cause of flaky tests, and Bun has no built-in rule for it:

```toml
[lint]
typeAware = true
maxWarnings = 0
plugins = ["eslint-plugin-playwright"]

[[lint.overrides]]
files = ["e2e/**"]
rules = { "playwright/no-networkidle" = "error", "playwright/no-wait-for-timeout" = "error" }
```

The plugin's rules run in JavaScript and are slower than built-in ones. This setup was verified with version 2.12.3; test any other npm plugin before relying on it.

### Vue, Svelte, and Astro

`bun fmt` formats `.vue` and `.svelte` files, but `bun lint` covers only JavaScript and TypeScript files. Keep the framework's own type checker (such as `svelte-check`) and run it alongside `bun check` in the `typecheck` task.

## Monorepo Boundaries

Isolated installs already stop a package from importing a dependency it does not declare. Two rules close the remaining gaps:

```toml
[lint.rules]
"import/no-relative-packages" = "error"

[[lint.overrides]]
files = ["packages/**"]
rules = { "no-restricted-imports" = ["error", { paths = ["bun"], patterns = ["bun:*"] }] }
```

- `import/no-relative-packages` blocks relative imports across workspace packages, which would otherwise bypass isolated installs.
- `no-restricted-imports` blocks `"bun"` and `"bun:*"` imports in runtime-agnostic packages (note that it does not catch dynamic `import()` or `require()`).
- Bun has no built-in setting for package dependency direction; enforce cross-package dependency rules by checking `package.json` manifests with a short script.

## Running the Checks

- Never name a `package.json` script `lint`, `fmt`, or `check`. `bun lint`, `bun fmt`, and `bun check` run a script of that name instead of the built-in tool.
- Where a script of that name already exists, pass `--no-script` to invoke the built-in tool.
- Format generated files whenever the generator tolerates it, so a single command covers the whole repository.
- Disable a rule in code only for a single line, with the reason: `// eslint-disable-next-line <rule> -- <reason>`.
- Bun has no language server for linting or formatting. The editor uses its own TypeScript, so keep `tsconfig.json` valid for stock TypeScript.

### Rejected Alternatives

Do not use these in new projects:

- ESLint or oxlint; use `bun lint`
- Prettier or oxfmt; use `bun fmt`
- Biome

Do not keep one of them merely because a template generated it.

## Works with

- [TypeScript Toolchain](../toolchain/typescript.md)
- [Migrating to Bun](../toolchain/bun-migration.md)
- [Quality Gates](../toolchain/quality-gates.md)
- [Testing Strategy](../practices/testing.md)
