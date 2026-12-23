# ADR-0005: Bun as the default JavaScript and TypeScript toolchain

- **Status**: accepted
- **Date**: 2026-12-23

## Context

The corpus standardized on Node.js Active LTS with pnpm, oxlint, and oxfmt.
That choice was never recorded in an ADR. Bun 1.5 includes a runtime, package
manager, linter, formatter, and type checker, so one pinned tool can replace
several packages and their configuration. The user decided to make it the
default for new and fast-moving projects.

Bun was listed in `principles/core-principles` as an example of a niche runtime
that needs approval. This decision is that approval.

## Decision

- New JavaScript and TypeScript projects use Bun as runtime, package manager,
  linter, formatter, and type checker. mise still pins versions and owns the
  repository commands.
- Databricks projects use Bun too, with no Node.js or pnpm exception.
- Existing pnpm projects migrate gradually. An unmigrated project is not a
  violation. An agent migrates a project only after the user confirms it.
- Tool defaults are the standard configuration. Every override needs a recorded
  reason and is tested by removing it.
- This repository stays on Node.js, pnpm, oxlint, and oxfmt for now.

## Alternatives Considered

### Keep pnpm, oxlint, and oxfmt as the default

- Pros: proven in existing projects; better covered by model training data.
- Cons: more tools, versions, and configuration files to keep aligned.

### Require every project to migrate

- Pros: one toolchain everywhere.
- Cons: forces risk onto working projects without a benefit they asked for.

## Consequences

- Two toolchains exist side by side, so audits need a status for choices an
  existing project may keep.
- The lint, format, and type check commands are recent. Agents must read the
  current help or documentation instead of relying on memory.
- Declaration output and framework file types still need their own tools.
- The Databricks Apps documentation does not mention Bun, and the setup has not
  been tested there. A trial deployment is needed before the first release.

## Review Triggers

- A trial deployment shows that a Databricks Apps stage cannot work with Bun.
- A Bun release breaks the published configuration or drops a built-in check.
- This repository is ready to migrate its own toolchain.
