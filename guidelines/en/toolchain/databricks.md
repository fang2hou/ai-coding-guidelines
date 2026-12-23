---
id: toolchain/databricks
lang: en
version: 2
source-lang: en
status: active
digest: 324f09a6
---

# Databricks

## Apps vs Jobs

Databricks is the preferred platform for data and AI workloads: use Databricks Apps to host applications, and Databricks Jobs for scheduled or automated runs.

## Default Working Window

For projects where the application should only operate during working hours, the default working window is:

```text
09:00 - 22:00 GMT+9
```

unless the project has another explicit requirement.

## Deployment Files

Keep Databricks deployment YAML and related deployment configuration under:

```text
/deploy
```

Keep deployment configuration aligned with the current Databricks Apps deployment model and the project's environment requirements.

## TypeScript Apps

TypeScript apps on Databricks use Bun like any other project: package manager, runtime, and checks. Follow the [TypeScript Toolchain](../toolchain/typescript.md).

- List `bun` in the `dependencies` of the deployed `package.json`, pinned to the version in `mise.toml`. The platform does not list Bun among its preinstalled tools.
- Let the `build` and `start` scripts call `bun`. The platform runs `build` during deployment and runs `start` when `app.yaml` sets no `command`.
- Keep everything those scripts need in `dependencies`. With `NODE_ENV=production` the platform skips `devDependencies`.
- Pin exact versions in the deployed `package.json`, and do not use `catalog:` or `workspace:` there. The platform's install step does not read `bun.lock`, so transitive versions can still change between deployments.

The Databricks Apps documentation (2026-12) does not mention Bun, and this setup has been verified only locally. Deploy a trial app and confirm install, build, and start before the first real release. If a stage does not work with Bun, stop and ask the user instead of switching tools.

## Permissions

Grant edit access to project or team members where appropriate, without widening permissions beyond the project boundary.

Python services that back a Databricks workload follow the [Python API Stack](../libraries/python-api-stack.md).
