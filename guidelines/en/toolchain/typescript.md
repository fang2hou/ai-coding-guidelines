---
id: toolchain/typescript
lang: en
version: 10
source-lang: en
status: active
digest: 7273a4a5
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

- Use the latest stable Bun. Check it with `mise latest bun` and pin the exact version in `mise.toml`. As of 2026-12 that is 1.5.0.
- The Bun version appears in up to three places: `mise.toml`, `@types/bun`, and the container image tag. Change them together.
- `bun check` uses the TypeScript version built into Bun (7.1 in Bun 1.5), whichever `typescript` package is installed.
- Where Node.js remains, use the Active LTS line, pinned through mise. As of 2026-12 that is Node.js 26 (EOL 2029-04); Node.js 24 is in maintenance (EOL 2028-04). Never target the Current line.

Bun is a deliberate exception to the preference for tools that models already know well ([Core Engineering Principles](../principles/core-principles.md)). `bun lint`, `bun fmt`, and `bun check` are recent, so read `bun <command> --help` or the official docs instead of relying on memory.

## Bun

Use Bun as the default toolchain for new JavaScript and TypeScript projects, especially those that need to move fast: runtime, package manager, linter, formatter, and type checker. mise pins the version and owns the repository commands.

When external documentation gives npm, yarn, or pnpm commands, adapt them to Bun rather than introducing another package manager.

### When Bun is not enough

Keep something next to Bun, or choose another toolchain, in these cases:

| Need                                                       | What to do                                                                                           |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Publishing `.d.ts` files                                   | `bun check` only checks; keep `tsc` to generate declarations                                         |
| Type checking `.vue`, `.svelte`, or `.astro` files         | Keep the framework's own checker; `bun check` needs content mappers and `--runExternalCode` for them |
| A web app that relies on a bundler's dev server or plugins | Keep the bundler and run it with `bun --bun <tool>`; verified with Vite 8                            |
| Yarn Plug'n'Play                                           | Not supported by `bun check`                                                                         |
| Apps deployed to Databricks                                | Do not use Bun; follow [Databricks Apps with TypeScript](../toolchain/databricks-apps.md)            |
| Tool versions, commit message checks, secret scans, hooks  | Keep mise, Cocogitto, gitleaks, and prek                                                             |

The setup in this document was verified with Bun 1.5.0 on macOS arm64 and in a Linux arm64 container (2026-12). Windows, Linux x64, private registries, publishing to npm, hosted CI, `bun compile`, and repositories with more than a few hundred source files were not tested. Try them in the project before relying on them.

### Existing pnpm projects

A project that already uses pnpm, oxlint, oxfmt, or `tsc` keeps its own conventions until it migrates. That is not a violation.

- When the user has shown no interest in Bun, use the project's current tools and do not start a migration.
- When the user signals that they want Bun, for example by invoking a related skill or hinting at it in a prompt, ask them to confirm first. Migrate only after they confirm.
- After confirmation, follow [Migrating to Bun](../toolchain/bun-migration.md).

### Rejected Alternatives

Do not use these package managers in new projects:

- npm
- yarn
- pnpm

## Project Setup

A single package needs these files plus the lint settings in [TypeScript Checks](../toolchain/typescript-checks.md).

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

- Keep `noUncheckedIndexedAccess`: indexed access yields `T | undefined`, forcing the undefined case to be handled.
- Keep `verbatimModuleSyntax`: type-only imports must use `import type`, preventing accidental runtime imports.
- Keep `noEmit` next to `allowImportingTsExtensions`. `bun check` passes without it, but TypeScript, and therefore the editor, reports TS5096.
- Set `types: ["bun"]` only for code that runs on Bun, so that `process`, `Buffer`, and `node:*` are type errors everywhere else.
- Set `lib` wherever the DOM must not exist, because the default includes it.
- Do not write `strict`: it is on by default since TypeScript 6. Never turn it or an individual strict flag off without an ADR-level reason.
- ESM only: keep `"type": "module"` in every `package.json`, including each workspace package. Without it the checks still pass, but a production build can read CommonJS default exports differently.
- A library that publishes to Node.js consumers uses `"module": "NodeNext"` and emits declarations with `tsc`.

## Dependencies

- Commit `bun.lock`, and install with `bun install --frozen-lockfile` in CI and images.
- Set `minimumReleaseAge` in `bunfig.toml`. It keeps just-published versions out and is off by default.
- Use `bun add` and `bun remove`; never edit `bun.lock` by hand.
- In a workspace, put a version in the root `catalog` once two packages use it, and refer to it as `catalog:`. Leave a version used by one package in that package.
- Refer to internal packages as `workspace:*` and keep them `"private": true`.

## Monorepos

Put libraries in `packages/<name>/` and things that run in `apps/<name>/`. The root `package.json` holds the workspaces and the catalog:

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

Write one tsconfig per environment, not per package, and keep them all at the root:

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

| File                 | Covers                          | Environment options                     |
| -------------------- | ------------------------------- | --------------------------------------- |
| `tsconfig.core.json` | Code that may not know its host | `"lib": ["ESNext", "WebWorker"]`        |
| `tsconfig.bun.json`  | Code that runs on Bun           | `"lib": ["ESNext"]`, `"types": ["bun"]` |
| `tsconfig.web.json`  | Code that runs in a browser     | Default `lib`; `jsx` when needed        |

Each one extends `tsconfig.json` and sets its own `include`. Leave out an environment the repository does not have; when everything runs on Bun, use the single-package tsconfig.

- Keep `"files": []` in the root tsconfig. If the root has files of its own, plain `bun check` checks only those and says nothing about the rest.
- Expose source with `"exports": { "./*": "./src/*.ts" }`, so internal packages need no build step.
- Do not set the install `linker` in a new workspace. Isolated installs are the default there and stop a package from importing what it does not declare.
- Put a tool's ambient types in the package that has the tool, for example `/// <reference types="vite/client" />`.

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
