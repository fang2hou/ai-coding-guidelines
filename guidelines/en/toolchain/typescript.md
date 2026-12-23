---
id: toolchain/typescript
lang: en
version: 10
source-lang: en
status: active
digest: 0e7df209
---

# TypeScript Toolchain

## Mandate

TypeScript and Python are the default languages for AI-assisted development because they have the strongest library and agent ecosystem support.

Language priority:

- Default to TypeScript for product and full-stack development.
- Use Python for the cases listed in [Python Toolchain](../toolchain/python.md).
- Reserve Go and Rust for performance-critical or systems work; both require a clear reason, user approval, and a project ADR. See [Go](../toolchain/go.md) and [Rust](../toolchain/rust.md).

For framework selection, see [Frontend Framework: Vite vs Next.js](../libraries/frontend-framework.md).

## Version Policy

- Use the latest stable Bun (1.5.0 as of 2026-12). Check it with `mise latest bun` and pin the exact version in `mise.toml`.
- The Bun version appears in up to three places (`mise.toml`, `@types/bun`, and the container image tag); update them together.
- `bun check` always uses Bun's bundled TypeScript version (7.1 in Bun 1.5), regardless of any installed `typescript` package.
- Where Node.js is still used, pin the Active LTS line through mise: as of 2026-12, Node.js 26 (EOL 2029-04), while Node.js 24 is in maintenance (EOL 2028-04). Never target the Current line.

Bun is a deliberate exception to the preference for tools that models already know well ([Core Engineering Principles](../principles/core-principles.md)). Because `bun lint`, `bun fmt`, and `bun check` are recent additions, check `bun <command> --help` or the official docs instead of relying on memory.

## Bun

Use Bun as the default runtime, package manager, linter, formatter, and type checker for new JavaScript and TypeScript projects, especially fast-moving ones. Use mise to pin the Bun version and run repository commands.

When external documentation gives npm, yarn, or pnpm commands, adapt them to Bun rather than introducing another package manager.

### When Bun is not enough

Pair Bun with dedicated tools, or use another toolchain, in these cases:

| Need                                                      | What to do                                                                                              |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Publishing `.d.ts` files                                  | `bun check` only type-checks; keep `tsc` to emit declarations                                           |
| Type checking `.vue`, `.svelte`, or `.astro` files        | Keep the framework's own checker; `bun check` requires content mappers and `--runExternalCode` for them |
| Web apps that rely on a bundler's dev server or plugins   | Keep the bundler and run it with `bun --bun <tool>` (verified with Vite 8)                              |
| Yarn Plug'n'Play                                          | Not supported by `bun check`                                                                            |
| Apps deployed to Databricks                               | Do not use Bun; follow [Databricks Apps with TypeScript](../toolchain/databricks-apps.md)               |
| Tool versions, commit message checks, secret scans, hooks | Keep mise, Cocogitto, gitleaks, and prek                                                                |

The setup in this document was verified with Bun 1.5.0 on macOS arm64 and in a Linux arm64 container (2026-12). Windows, Linux x64, private registries, publishing to npm, hosted CI, `bun compile`, and repositories with more than a few hundred source files were not tested; test those paths in your project before relying on them.

### Existing pnpm projects

Projects already using pnpm, oxlint, oxfmt, or `tsc` keep their existing conventions until migrated; this is not a violation.

- Unless the user signals interest in Bun, keep using the project's current tools and do not start a migration.
- If the user signals interest in Bun (for example, by invoking a related skill or mentioning Bun in a prompt), ask for confirmation before migrating.
- Once confirmed, follow [Migrating to Bun](../toolchain/bun-migration.md).

### Rejected Alternatives

Do not use these package managers in new projects:

- npm
- yarn
- pnpm

## Project Setup

A single-package project needs the files below plus the `bunfig.toml` settings in [TypeScript Checks](../toolchain/typescript-checks.md).

`package.json`:

```json
{
  "name": "acme-tool",
  "private": true,
  "type": "module",
  "devDependencies": {
    "@types/bun": "1.5.0"
  }
}
```

`tsconfig.json`:

```json
{
  "compilerOptions": {
    "lib": ["ESNext"],
    "types": ["bun"],
    "module": "Preserve",
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

`mise.toml`:

```toml
[tools]
bun = "1.5.0"

[tasks]
lint = "bun lint"
format = "bun fmt --check"
typecheck = "bun check"
fix = ["bun lint --fix", "bun fmt"]

[tasks.check]
depends = ["lint", "format", "typecheck"]

[tasks.test]
depends = ["check"]
run = "bun test"
```

## tsconfig Baseline

- Keep `noUncheckedIndexedAccess`: indexed access yields `T | undefined`, so callers must handle `undefined`.
- Keep `verbatimModuleSyntax`: type-only imports must use `import type`, preventing accidental runtime imports.
- Keep `noEmit` alongside `allowImportingTsExtensions`. `bun check` passes without it, but stock TypeScript (and the editor) reports TS5096.
- Set `types: ["bun"]` only for code that runs on Bun, so `process`, `Buffer`, and `node:*` remain type errors everywhere else.
- Explicitly set `lib` in non-browser code, because TypeScript includes DOM types by default.
- Omit `strict`: TypeScript enables it by default since version 6. Never disable `strict` or any individual strictness flag without an ADR-level reason.
- ESM only: keep `"type": "module"` in every `package.json`, including each workspace package. Without it, checks still pass, but production builds can resolve CommonJS default exports differently.
- Libraries published for Node.js consumers must use `"module": "NodeNext"` and emit declarations with `tsc`.

## Dependencies

- Commit `bun.lock`, and install with `bun install --frozen-lockfile` in CI and container images.
- Set `minimumReleaseAge` in `bunfig.toml` (off by default) to block newly published package versions.
- Use `bun add` and `bun remove`; never edit `bun.lock` by hand.
- In a workspace, move a dependency version to the root `catalog` once two or more packages share it, and reference it with `catalog:`. Keep single-package dependencies pinned in that package.
- Refer to internal packages as `workspace:*` and keep them `"private": true`.

## Monorepos

Place shared libraries in `packages/<name>/` and runnable apps or services in `apps/<name>/`. Declare workspaces and the version catalog in the root `package.json`:

```json
{
  "name": "acme",
  "private": true,
  "type": "module",
  "workspaces": {
    "packages": ["apps/*", "packages/*"],
    "catalog": {
      "zod": "4.6.7"
    }
  },
  "devDependencies": {
    "@types/bun": "1.5.0"
  }
}
```

Write one `tsconfig` per runtime environment, not per package, and keep them all at the root:

```json
{
  "compilerOptions": {
    "module": "Preserve",
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "files": [],
  "references": [
    { "path": "tsconfig.core.json" },
    { "path": "tsconfig.bun.json" },
    { "path": "tsconfig.web.json" }
  ]
}
```

| File                 | Covers                      | Environment options                     |
| -------------------- | --------------------------- | --------------------------------------- |
| `tsconfig.core.json` | Runtime-agnostic code       | `"lib": ["ESNext", "WebWorker"]`        |
| `tsconfig.bun.json`  | Code that runs on Bun       | `"lib": ["ESNext"]`, `"types": ["bun"]` |
| `tsconfig.web.json`  | Code that runs in a browser | Default `lib`; `jsx` when needed        |

Each file extends `tsconfig.json` and defines its own `include`. Omit configs for environments the repository does not use; if everything runs on Bun, use the single-package `tsconfig.json`.

- Keep `"files": []` in the root `tsconfig.json`. If the root config matches files directly, plain `bun check` checks only those files and silently skips referenced projects.
- Expose source directly with `"exports": { "./*": "./src/*.ts" }` so internal packages need no build step.
- Do not override the install `linker` in new workspaces. Bun defaults to isolated installs for workspaces, preventing packages from importing undeclared dependencies.
- Keep tool-specific ambient types (such as `/// <reference types="vite/client" />`) inside the package that uses that tool.

## Production Images

- Install only what the app needs: `bun install --frozen-lockfile --production --filter ./apps/<name>`.
- Use the `oven/bun` image with the same version as `mise.toml`, run as the `bun` user, and set `NODE_ENV=production`.

## Language Usage Rules

- Prefer `unknown` over `any` when a value's type is not yet known, and narrow it before use. Reserve `any` for genuinely dynamic interop, with a comment justifying it.
- Do not use the non-null assertion operator (`!`) without a comment explaining why the value cannot be null or undefined at that point.
- Declare explicit return types on exported functions.
- Model state with discriminated unions instead of groups of booleans.
- Validate configuration objects with `satisfies`: errors surface at the definition while literal types are preserved.
- Apply `as const` to literal tables so element types stay narrow.
- Use union types or `const` objects instead of `enum`.
- Do not leave promises floating: `await` them, or discard deliberately with `void` plus a comment stating why the result is ignored.
- Throw `Error` subclasses; never throw strings or plain objects.

## Project Conventions

- Keep application source under `src/` and expose entry points through `package.json`.
- Name files in kebab-case (`user-profile-card.tsx`), values in camelCase, and types, components, and classes in PascalCase.
- Avoid barrel files (an `index.ts` re-exporting a whole directory); import directly from the defining module. Barrels hurt tree-shaking and invite import cycles.

## Works with

- [Frontend Framework: Vite vs Next.js](../libraries/frontend-framework.md)
- [TypeScript Backend](../libraries/typescript-backend.md)
- [TypeScript Checks](../toolchain/typescript-checks.md)
- [Migrating to Bun](../toolchain/bun-migration.md)
- [Quality Gates](../toolchain/quality-gates.md)
- [Testing Strategy](../practices/testing.md)
- [Coding Standards](../practices/coding-standards.md)
