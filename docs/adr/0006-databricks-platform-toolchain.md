# ADR-0006: Databricks projects follow the platform's toolchain

- **Status**: accepted
- **Date**: 2026-12-23

## Context

ADR-0005 first applied Bun to Databricks projects as well. The official
documentation, the Databricks CLI, and the AppKit template support only npm and
pnpm on Node.js 22, and the CLI ignores Bun lockfiles. The user decided that
technical preferences give way to the platform's best practices on Databricks.

## Decision

- TypeScript apps on Databricks use the official AppKit scaffold with Node.js
  22, pnpm, and the template's own checks. Bun is not used in them.
- The rejection of Express does not apply to AppKit apps, because AppKit's
  server is built on it.
- `databricks.yml` and `app.yaml` stay where the platform expects them. This
  replaces the earlier rule to keep them under `/deploy`.
- The Bun default in ADR-0005 is unchanged for every other project.

## Alternatives Considered

### Use Bun on Databricks through its npm package

- Pros: one toolchain in every project.
- Cons: undocumented on the platform; `bun.lock` is not read, so deployed
  versions are not locked by it.

### Deploy with pnpm and run lint, format, and type checks with Bun

- Pros: keeps the Bun checks familiar.
- Cons: adds a second tool that repeats the template's checks, which the
  Databricks CLI runs anyway.

## Consequences

- Databricks projects differ from other TypeScript projects in runtime, package
  manager, server framework, and checks.
- AppKit is still at version 0, so upgrades need care.
- Nothing was deployed to a workspace while writing the guideline. A trial
  deployment is needed before the first release.

## Review Triggers

- Databricks documents Bun support or a newer Node.js version.
- AppKit changes its default package manager or server framework.
