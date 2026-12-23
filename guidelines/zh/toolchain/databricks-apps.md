---
id: toolchain/databricks-apps
lang: zh
version: 1
source-lang: en
status: active
digest: 99913db1
---

# 使用 TypeScript 开发 Databricks Apps

## 强制要求

部署到 Databricks Apps 的 TypeScript 应用遵循平台自己的工具链，即使它与本指南的其他部分不同。应用怎样安装、构建和启动由平台决定，平台的 CLI、SDK 和模板也都以同一套工具为前提。

本文只涵盖 TypeScript 应用。Apps 与 Jobs 的选择及权限见 [Databricks](../toolchain/databricks.md)，Python 服务见 [Python API 技术栈](../libraries/python-api-stack.md)。

## 工具链

| 方面               | 使用                                    | 理由                                                            |
| ------------------ | --------------------------------------- | --------------------------------------------------------------- |
| 脚手架             | `databricks apps init`                  | 生成当前官方的 AppKit 项目，包含 `app.yaml` 和 `databricks.yml` |
| 框架               | AppKit：React、Vite 和 Express 服务端   | 官方 SDK，负责认证和对平台资源的访问                            |
| 运行时             | Node.js 22                              | 平台只提供这一个 Node.js 版本                                   |
| 包管理器           | pnpm                                    | 模板的默认选择；平台安装时使用 `--frozen-lockfile`              |
| Lint、格式化、类型 | 模板自带的 oxlint、Prettier 和 `tsc -b` | 模板已针对 AppKit 配置好，Databricks CLI 也会调用这些包脚本     |
| 测试               | 模板自带的 Vitest                       | `databricks apps validate` 会运行 `test` 脚本                   |
| 工具版本           | mise                                    | 在本地和 CI 中统一固定 Node.js 22、pnpm 和 Databricks CLI       |

不要在这类项目中加入 Bun：

- 平台和 Databricks CLI 只支持 npm 和 pnpm。CLI 会给出警告并忽略 `bun.lock`。
- `bun.lock` 与 `pnpm-lock.yaml` 并存时，前者描述的是一组永远不会部署的版本。
- `bun lint` 实际运行的是模板的 `lint` 脚本；`bun check` 只是重复校验时本来就会执行的 `tsc -b`。

这里可以使用 Express，因为 AppKit 的服务端基于它构建。没有界面、也用不上 AppKit 的 API，在 Node.js 22 上通过 `@hono/node-server` 使用 Hono，见 [TypeScript 后端](../libraries/typescript-backend.md)。

## 项目结构

保留 `databricks apps init` 生成的结构：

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

- `app.yaml`、`package.json` 和 lockfile 放在应用的根目录。平台读取不到部署目录之外的文件。
- 仓库中还有其他项目时，为应用单独建一个目录，使用自己的 `pnpm-lock.yaml`，并且不要纳入 Bun workspace。
- `node_modules/`、`.env` 和构建产物写入 `.gitignore`。任何文件超过 10 MB 都会导致部署失败。

生成项目后先运行一次 `pnpm run format:fix`，因为生成的文件通不过模板自己的格式检查。用 `databricks aitools install` 安装官方的 agent skill。

## 可复现的安装

- 只提交一个 lockfile。两个并存时，平台使用 pnpm，而 CLI 在没有 `packageManager` 声明时使用 npm，校验和部署可能用到不同的版本。
- 保留 `packageManager` 字段，并在 `mise.toml` 中固定同一个 pnpm 版本。
- 在 `mise.toml` 中固定 Node.js 22，`@types/node` 也用 22。这里不跟随 Active LTS 版本线。
- 每次改动依赖后运行 `pnpm install`。lockfile 与 `package.json` 不一致会导致构建失败。
- 不要在 `app.yaml` 中设置 `NODE_ENV=production`。否则平台会跳过 `devDependencies`，而模板的构建工具就放在那里。模板的 `start` 脚本会为运行中的应用设置该变量。
- 使用 npm 时，平台执行的是 `npm install`，不是 `npm ci`。只有现有的 npm 应用才继续使用 npm。

AppKit 0.117.0 与 pnpm 11.0.8 搭配时有一个已知问题：从同一个 pnpm store 再次全新安装，可能缺少 AppKit 内部捆绑的包，构建随后以 `ERR_MODULE_NOT_FOUND` 失败。遇到时在 `pnpm-workspace.yaml` 中设置 `sideEffectsCache: false`，并作为 override 记录下来，直到新版本能够正常安装为止。

## 构建与启动

每次部署时，平台先安装依赖，再运行 `build` 脚本，最后执行 `app.yaml` 中的命令：

```yaml
command: ["pnpm", "run", "start"]
health_check:
  path: /health
```

- 必须设置 `command`。pnpm 应用没有默认命令；它的值是列表，不是 shell 字符串。
- 保留健康检查。没有它时，进程启动两秒后部署就算成功。
- 监听 `0.0.0.0` 和 `DATABRICKS_APP_PORT` 指定的端口。不要在应用内处理 TLS。
- 收到 `SIGTERM` 后在 15 秒内退出。
- 不要在本地文件系统保存状态，每次部署都会清空。使用 Lakebase、Unity Catalog volume 或表。
- 日志写到 stdout 和 stderr。
- 繁重的处理交给 SQL warehouse、Lakeflow Jobs 和 Model Serving。

## 本地开发

1. 用 `databricks auth login` 登录，它使用 OAuth。不要使用个人访问令牌。
2. 本地变量写在 `.env` 中，只提交 `.env.example`。
3. 运行 `pnpm run dev`。
4. 应用依赖平台添加的请求头时，使用 `databricks apps run-local`。

在本地，应用使用的是你自己的权限，而不是它的 service principal 的权限。权限要在已部署的开发应用中测试。

## 检查

Databricks CLI 按名称调用包脚本，因此 `package.json` 中要保留 `typegen`、`lint:ast-grep`、`typecheck`、`build` 和 `test`。由 mise 任务调用这些脚本：

```toml
[tasks.check]
run = [
  "pnpm run lint",
  "pnpm run format",
  "databricks apps validate",
]
```

- `databricks apps validate` 会运行类型生成、AST 检查、类型检查、构建和测试。它不运行 `lint` 和 `format` 脚本，尽管帮助文本提到了 lint。
- `databricks apps deploy` 执行同样的校验，但默认跳过测试。部署前先运行 `mise run check`。
- 提交生成的查询类型，这样 SQL warehouse 不可用时，构建可以退回使用它们。

## 授权与资源

- 默认使用应用自己的 service principal。凭据由平台注入，AppKit 和 Databricks SDK 无需配置即可读取。
- 只有结果必须遵循每个用户的权限时，才使用用户授权。在 `user_api_scopes` 中只申请最少的 scope，绝不把转发的 token 写入日志。
- 所有资源都在 `databricks.yml` 中声明，并在 `app.yaml` 中通过 `valueFrom` 按名称引用。不要硬编码 ID。
- 敏感凭据存放在 secret scope 中，通过 `valueFrom` 传入，绝不使用 `value`。
- 给用户授予 `CAN USE`；`CAN MANAGE` 只留给维护者。

## 部署与 CI

- 用 Declarative Automation Bundles 在 `databricks.yml` 中描述应用及其部署目标。开发和生产使用不同的 workspace。
- 开发期间，在项目目录中运行 `databricks apps deploy`。
- 生产环境通过 `git_repository` 和 `git_source` 从 Git 部署，让每个版本都对应一个 commit。回滚时重新部署较早的 commit 或 tag。
- 在 GitHub Actions 中，通过 workload identity federation（`DATABRICKS_AUTH_TYPE: github-oidc`）以 service principal 身份认证，不要保存密钥。
- `databricks bundle deploy` 之后必须运行 `databricks bundle run <app>`，再轮询 `databricks apps get`，直到状态变为 `RUNNING`。只执行 deploy 命令，运行的可能仍是旧代码。
- 部署前不需要测试或审批时，可以用平台的 Git 自动部署代替工作流。

## 验证范围

2026-12 在本地用 Databricks CLI 1.33.0、AppKit 0.117.0、Node.js 22 和 pnpm 11.0.8 验证了：生成项目、安装、构建、校验，以及 CLI 如何在多个 lockfile 之间选择。没有部署到任何 workspace，因此应用启动、授权和 CI 工作流的内容只依据官方文档。首次正式发布前，先部署一个试验应用。

## 资料来源

查阅日期为 2026-12-23：

- [依赖管理](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/dependencies)、[运行环境](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/system-env)和[部署](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/deploy)
- [最佳实践](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/best-practices)、[app.yaml](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/app-runtime) 和[授权](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/auth)
- [使用 GitHub Actions 进行 CI/CD](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/cicd-github-actions)
- [应用开发](https://developers.databricks.com/docs/apps/development)和 [AppKit](https://developers.databricks.com/docs/appkit/v0)
- [AppKit 源码与模板](https://github.com/databricks/appkit)和 [Databricks CLI 源码](https://github.com/databricks/cli)

## 联动

- [Databricks](../toolchain/databricks.md)
- [TypeScript 工具链](../toolchain/typescript.md)
- [TypeScript 后端](../libraries/typescript-backend.md)
- [质量门禁](../toolchain/quality-gates.md)
- [GitHub Actions](../toolchain/github-actions.md)
