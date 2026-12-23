# ADR-0005: Bun as the default JavaScript and TypeScript toolchain

- **Status**: accepted
- **Date**: 2026-12-23

## Context

These guidelines previously standardized on Node.js Active LTS with pnpm,
oxlint, and oxfmt without recording that choice in an ADR. Bun 1.5 bundles a
runtime, package manager, linter, formatter, and type checker into one binary,
so a single pinned tool can replace several separate packages and configuration
files in new and fast-moving projects.

`principles/core-principles` previously listed Bun as an example of a niche
runtime requiring explicit approval; this ADR records that approval.

## Decision

- New JavaScript and TypeScript projects use Bun as their runtime, package
  manager, linter, formatter, and type checker. mise continues to pin tool
  versions and own repository commands.
- Apps deployed to Databricks are excluded; see
  [ADR-0006](./0006-databricks-platform-toolchain.md).
- Existing pnpm projects migrate gradually and are not in violation while
  unmigrated. Agents migrate a project only after explicit user confirmation.
- Tool defaults are the standard configuration; every override requires a
  recorded reason and must be verified by testing without it.
- This repository stays on Node.js, pnpm, oxlint, and oxfmt for now.

## Alternatives Considered

### Keep pnpm, oxlint, and oxfmt as the default

- Pros: proven in existing projects; better covered by model training data.
- Cons: more tools, versions, and configuration files to keep aligned.

### Require every project to migrate

- Pros: one toolchain everywhere.
- Cons: imposes migration risk on working projects that did not ask for it.

## Consequences

- Two toolchains coexist, so project audits need an explicit status for
  choices that existing projects are allowed to keep.
- Because `bun lint`, `bun fmt`, and `bun check` are recent additions, agents
  must consult current `--help` output or official docs rather than memory.
- Emitting `.d.ts` declarations and checking framework component files still
  require dedicated tools.

## Review Triggers

- A Bun release breaks the published configuration or drops a built-in check.
- This repository is ready to migrate its own toolchain.
