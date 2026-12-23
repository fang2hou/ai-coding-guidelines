---
id: toolchain/databricks
lang: en
version: 3
source-lang: en
status: active
digest: 5cfdc957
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

- Keep `databricks.yml` at the root of the bundle and `app.yaml` at the root of the app. The Databricks CLI and the platform look for them there.
- Describe jobs, apps, and their targets with Declarative Automation Bundles instead of configuring them by hand in the workspace.

## Apps

Databricks projects follow the platform's own toolchain and best practices, even where they differ from the rest of these guidelines.

- TypeScript apps: follow [Databricks Apps with TypeScript](../toolchain/databricks-apps.md). They use Node.js 22 and pnpm, not Bun.
- Python apps: commit `pyproject.toml` with `uv.lock`, and do not add a `requirements.txt`, which would take precedence. Declare every dependency; the pre-installed libraries are deprecated.

## Permissions

Grant edit access to project or team members where appropriate, without widening permissions beyond the project boundary.

Python services that back a Databricks workload follow the [Python API Stack](../libraries/python-api-stack.md).
