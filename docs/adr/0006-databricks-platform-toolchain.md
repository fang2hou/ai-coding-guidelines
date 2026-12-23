# ADR-0006: Databricks projects follow the platform's toolchain

- **Status**: accepted
- **Date**: 2026-12-23

## Context

ADR-0005 initially included Databricks projects in the Bun default. However,
Databricks' official documentation, CLI, and AppKit template support only npm
and pnpm on Node.js 22, and the CLI ignores `bun.lock`. On Databricks, platform
conventions take precedence over general toolchain preferences.

## Decision

- TypeScript apps on Databricks use the official AppKit scaffold with Node.js
  22, pnpm, and the template's built-in checks rather than Bun.
- The ban on Express does not apply to AppKit apps, because AppKit's server is
  built on Express.
- Keep `databricks.yml` and `app.yaml` at the root paths the platform expects,
  superseding the earlier rule to place deployment files under `/deploy`.
- The Bun default in ADR-0005 remains unchanged for all other projects.

## Alternatives Considered

### Use Bun on Databricks through its npm package

- Pros: one toolchain across every project.
- Cons: undocumented on Databricks, and the platform ignores `bun.lock`,
  leaving deployed dependency versions unlocked.

### Deploy with pnpm and run lint, format, and type checks with Bun

- Pros: keeps the Bun check commands consistent across projects.
- Cons: duplicates the template checks that the Databricks CLI already runs.

## Consequences

- Databricks projects differ from other TypeScript projects in runtime, package
  manager, server framework, and check tooling.
- AppKit is still on major version 0 (`0.x`), so upgrades require extra care.
- Because the guideline was drafted without deploying to a live workspace, a
  trial deployment is required before the first release.

## Review Triggers

- Databricks documents Bun support or a newer Node.js version.
- AppKit changes its default package manager or server framework.
