---
id: toolchain/typescript-checks
lang: en
version: 2
source-lang: en
status: active
digest: 9f7c1028
---

# TypeScript Checks

## Mandate

New JavaScript and TypeScript projects lint, format, and type check with the tools built into Bun. A project that has not moved to Bun keeps its own checks; see [TypeScript Toolchain](../toolchain/typescript.md). An app deployed to Databricks uses the checks in [Databricks Apps with TypeScript](../toolchain/databricks-apps.md).

| Check  | Command           | Fix              | Fails on                                                      |
| ------ | ----------------- | ---------------- | ------------------------------------------------------------- |
| Lint   | `bun lint`        | `bun lint --fix` | Errors by default; warnings too with `maxWarnings = 0`        |
| Format | `bun fmt --check` | `bun fmt`        | Any file whose formatting differs                             |
| Types  | `bun check`       | None             | Any type error in the projects the root `tsconfig.json` names |

Expose them as mise tasks, as described in [Quality Gates](../toolchain/quality-gates.md).

## Configuration Principle

The defaults are the standard. Every setting that differs from them is an override, and every override needs a reason that fits in one sentence.

- Start with no rules, plugins, or categories. The defaults already include the ESLint and typescript-eslint recommended rules, and the React hooks rules when `react` is a dependency.
- Start with no format options. Style preferences are not a reason for an override.
- Do not set an option to its default value.
- Do not copy configuration from an old project or a template.

## Standard Configuration

`bunfig.toml` for every new project:

```toml
[install]
minimumReleaseAge = "1d"

[lint]
typeAware = true
maxWarnings = 0
```

| Setting             | Reason                                                       |
| ------------------- | ------------------------------------------------------------ |
| `minimumReleaseAge` | Keeps just-published package versions out                    |
| `typeAware`         | Unawaited promises can only be found with type information   |
| `maxWarnings = 0`   | Warnings, such as unused variables, otherwise pass the check |

`require-await` belongs to the type-aware set and reports `async` methods that exist only to satisfy a Promise-returning interface. Turning off that one rule is reasonable when a project has many of them.

## Deciding on an Override

Follow these steps for every existing or proposed override:

1. Delete it and run every check.
2. Do not stop at green checks. Some settings act elsewhere, so compare the production build with the previous one and run stock `tsc` once for the editor.
3. Add a deliberate mistake that the setting should catch, and confirm that a check still fails.
4. If something breaks, fix the code when the fix is small and makes the code no worse.
5. Otherwise keep the override, for the fewest files possible, and record its reason.

Two rules limit the removal:

- Keep an option that is stricter than the default even when nothing fails today. Removing it saves a line and loses a check.
- Never add a broad ignore, lower strictness, or turn off a rule category to make the configuration shorter.

`"type": "module"` and `noEmit` show why green checks are not enough: both look unused until the production build or the editor is compared.

## Recording Overrides

List every override in `DEVELOPMENT.md` with three facts: the setting, its reason, and the condition under which it can be removed. Keep the configuration files themselves comment-free. Delete an override that has no recorded reason after the steps above.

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

`bun fmt` formats `.vue` and `.svelte` files, but `bun lint` covers only JavaScript and TypeScript files. Keep the framework's own checker for types, for example `svelte-check`, and run it in the `typecheck` task next to `bun check`.

## Monorepo Boundaries

Isolated installs already stop a package from importing a dependency it does not declare. Two rules close the remaining gaps:

```toml
[lint.rules]
"import/no-relative-packages" = "error"

[[lint.overrides]]
files = ["packages/**"]
rules = { "no-restricted-imports" = ["error", "bun"] }
```

- `import/no-relative-packages` refuses a relative path into another package, which bypasses the install layout.
- `no-restricted-imports` refuses `import "bun"` in code that must not know its host. It does not see `import()` or `require()`.
- To restrict which packages may depend on which, check the `package.json` files with a short script. No built-in setting was found for it.

## Running the Checks

- Never name a `package.json` script `lint`, `fmt`, or `check`. `bun lint`, `bun fmt`, and `bun check` run a script of that name instead of the tool.
- Where a script of that name already exists, pass `--no-script` to reach the tool.
- Format generated files instead of ignoring them when the generator tolerates it, so one command covers the repository.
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
