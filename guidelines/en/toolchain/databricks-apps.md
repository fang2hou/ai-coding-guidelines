---
id: toolchain/databricks-apps
lang: en
version: 1
source-lang: en
status: active
digest: 19046afc
---

# Databricks Apps with TypeScript

## Mandate

TypeScript apps deployed to Databricks Apps follow the platform's native toolchain, even where it differs from the rest of these guidelines. Databricks controls how apps are installed, built, and started, and its CLI, SDK, and templates all assume that standard setup.

This document covers TypeScript apps only. See [Databricks](../toolchain/databricks.md) for Apps vs Jobs and permissions, and [Python API Stack](../libraries/python-api-stack.md) for Python services.

## Toolchain

| Area                | Use                                           | Reason                                                                                   |
| ------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Scaffold            | `databricks apps init`                        | Generates the current official AppKit project, including `app.yaml` and `databricks.yml` |
| Framework           | AppKit: React, Vite, and an Express server    | The official SDK; it handles authentication and access to platform resources             |
| Runtime             | Node.js 22                                    | The only Node.js version the platform provides                                           |
| Package manager     | pnpm                                          | The template default; the platform installs with `--frozen-lockfile`                     |
| Lint, format, types | The template's oxlint, Prettier, and `tsc -b` | The template configures them for AppKit, and the Databricks CLI runs the package scripts |
| Tests               | The template's Vitest                         | `databricks apps validate` runs the `test` script                                        |
| Tool versions       | mise                                          | Pins Node.js 22, pnpm, and the Databricks CLI, locally and in CI                         |

Do not add Bun to these projects:

- The platform and the Databricks CLI support only npm and pnpm; the CLI warns and ignores `bun.lock`.
- Committing `bun.lock` alongside `pnpm-lock.yaml` records dependency versions that are never deployed.
- `bun lint` merely invokes the template's `lint` script, and `bun check` duplicates the `tsc -b` step that validation already runs.

Express is permitted here because AppKit's server is built on it. For a headless API that does not benefit from AppKit, run Hono via `@hono/node-server` on Node.js 22; see [TypeScript Backend](../libraries/typescript-backend.md).

## Project Layout

Keep the layout that `databricks apps init` generates:

```text
app.yaml               start command, environment, health check
databricks.yml         app resource, permissions, deployment targets
appkit.plugins.json    generated plugin manifest; commit it
package.json
pnpm-lock.yaml
client/                React app
server/                AppKit server
config/queries/        SQL files, when the app runs queries
```

- `app.yaml`, `package.json`, and the lockfile belong in the app's root directory. The platform cannot read files outside the deployed directory.
- In a multi-project repository, isolate the app in its own directory with its own `pnpm-lock.yaml`, excluded from any Bun workspace.
- Keep `node_modules/`, `.env`, and build output in `.gitignore`. Any file larger than 10 MB fails the deployment.

After scaffolding, run `pnpm run format:fix` once, because the generated files do not pass the template's own format check. Install the official agent skills with `databricks aitools install`.

## Reproducible Installs

- Commit only one lockfile. If both npm and pnpm lockfiles exist, the platform deploys with pnpm while the CLI defaults to npm unless `packageManager` specifies pnpm, so validation and deployment can run against different versions.
- Keep the `packageManager` field, and pin the same pnpm version in `mise.toml`.
- Pin Node.js 22 in `mise.toml`, and use `@types/node` 22. Do not follow the Active LTS line here.
- Run `pnpm install` after every dependency change. A lockfile out of sync with `package.json` fails the build.
- Do not set `NODE_ENV=production` in `app.yaml`: doing so causes the platform to skip `devDependencies`, where the template keeps its build tools. The template's `start` script sets it for the running app.
- With npm, the platform runs `npm install`, not `npm ci`. Use npm only for an existing npm app.

AppKit 0.117.0 has a known issue with pnpm 11.0.8: a second clean install from the same pnpm store can omit packages bundled inside AppKit, causing the build to fail with `ERR_MODULE_NOT_FOUND`. If that happens, set `sideEffectsCache: false` in `pnpm-workspace.yaml` and record it as an override until a newer version installs cleanly.

## Build and Start

On each deployment the platform installs dependencies, runs the `build` script, and then runs the command in `app.yaml`:

```yaml
command: ["pnpm", "run", "start"]
health_check:
  path: /health
```

- Always set `command`. pnpm apps have no default command, and the value must be a YAML list, not a shell string.
- Keep the health check. Without it, Databricks marks a deployment successful two seconds after the process starts.
- Listen on `0.0.0.0` and the port in `DATABRICKS_APP_PORT`. Do not handle TLS in the app.
- Exit within 15 seconds of `SIGTERM`.
- Do not persist state on the local filesystem; every deployment wipes it. Use Lakebase, Unity Catalog volumes, or tables.
- Write logs to stdout and stderr.
- Offload heavy compute to SQL warehouses, Lakeflow Jobs, and Model Serving.

## Local Development

1. Sign in with `databricks auth login`, which uses OAuth. Do not use personal access tokens.
2. Put local values in `.env` and commit only `.env.example`.
3. Run `pnpm run dev`.
4. Use `databricks apps run-local` when the app relies on headers injected by the platform.

Locally, the app runs with your own user permissions rather than its service principal's; verify permissions in a deployed development app.

## Checks

The Databricks CLI calls package scripts by name, so keep `typegen`, `lint:ast-grep`, `typecheck`, `build`, and `test` in `package.json`. Let mise tasks call the scripts:

```toml
[tasks.check]
run = [
  "pnpm run lint",
  "pnpm run format",
  "databricks apps validate",
]
```

- `databricks apps validate` runs type generation, AST checks, type checking, the build, and tests. Despite mentioning lint in its help text, it does not run the `lint` or `format` scripts.
- `databricks apps deploy` runs the same validation but skips tests by default. Run `mise run check` first.
- Commit generated query types so builds can fall back to them when the SQL warehouse is unavailable.

## Authorization and Resources

- Use the app's own service principal by default. Its credentials are injected; the AppKit and Databricks SDKs find them without configuration.
- Use user authorization only when results must respect each user's permissions. Request the fewest scopes in `user_api_scopes`, and never log the forwarded token.
- Declare every resource in `databricks.yml` and refer to it by name with `valueFrom` in `app.yaml`. Do not hard-code IDs.
- Store secrets in a secret scope and pass them through `valueFrom`, never `value`.
- Grant users `CAN USE`; keep `CAN MANAGE` for the maintainers.

## Deployment and CI

- Describe the app and its targets in `databricks.yml` with Declarative Automation Bundles. Use separate workspaces for development and production.
- During development, run `databricks apps deploy` from the project directory.
- Deploy production from Git with `git_repository` and `git_source`, so that every version maps to a commit. Roll back by redeploying an earlier commit or tag.
- In GitHub Actions, authenticate as a service principal through workload identity federation (`DATABRICKS_AUTH_TYPE: github-oidc`) instead of a stored secret.
- After `databricks bundle deploy`, always run `databricks bundle run <app>`, then poll `databricks apps get` until the state is `RUNNING`. The deploy command alone can leave the old code running.
- When no test or approval is needed before a deployment, the platform's automatic Git deployment can replace the workflow.

## What Was Verified

Verified locally in 2026-12 with Databricks CLI 1.33.0, AppKit 0.117.0, Node.js 22, and pnpm 11.0.8: project scaffolding, dependency installation, builds, validation, and CLI lockfile precedence. Because no live workspace deployment was run, the app startup, authorization, and CI guidance relies on official documentation alone. Deploy a trial app before the first real release.

## Sources

Consulted on 2026-12-23:

- [Manage dependencies](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/dependencies), [environment](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/system-env), and [deployment](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/deploy)
- [Best practices](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/best-practices), [app.yaml](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/app-runtime), and [authorization](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/auth)
- [CI/CD with GitHub Actions](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/cicd-github-actions)
- [App development](https://developers.databricks.com/docs/apps/development) and [AppKit](https://developers.databricks.com/docs/appkit/v0)
- [AppKit source and template](https://github.com/databricks/appkit) and [Databricks CLI source](https://github.com/databricks/cli)

## Works with

- [Databricks](../toolchain/databricks.md)
- [TypeScript Toolchain](../toolchain/typescript.md)
- [TypeScript Backend](../libraries/typescript-backend.md)
- [Quality Gates](../toolchain/quality-gates.md)
- [GitHub Actions](../toolchain/github-actions.md)
