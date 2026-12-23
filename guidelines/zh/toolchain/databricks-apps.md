---
id: toolchain/databricks-apps
lang: zh
version: 1
source-lang: en
status: active
digest: fa31fa09
---

# 使用 TypeScript 开发 Databricks Apps

## 强制要求

部署到 Databricks Apps 的 TypeScript 应用一律遵循平台原生工具链，即使与本指南的其他规范不同。应用的安装、构建与启动流程均由平台控制，Databricks CLI、SDK 和官方模板也全都围绕这套工具设计。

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

不要在这类项目中引入 Bun：

- 平台和 Databricks CLI 只支持 npm 和 pnpm；CLI 会发出警告并忽略 `bun.lock`。
- 若 `bun.lock` 与 `pnpm-lock.yaml` 并存，`bun.lock` 记录的依赖版本在实际部署中根本不会生效。
- `bun lint` 实际只是调用模板的 `lint` 脚本，而校验流程本来就会执行 `tsc -b`，再跑 `bun check` 纯属重复。

这里允许使用 Express，因为 AppKit 服务端正是基于 Express 构建的。若只是无界面的纯 API 服务、用不上 AppKit，则在 Node.js 22 上通过 `@hono/node-server` 运行 Hono，详见 [TypeScript 后端](../libraries/typescript-backend.md)。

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
- 与其他项目共处同一仓库时，应为该应用建立独立目录并维护专属的 `pnpm-lock.yaml`，不要纳入 Bun workspace。
- `node_modules/`、`.env` 和构建产物写入 `.gitignore`。单个文件超过 10 MB 会导致部署失败。

初始化生成的文件默认通不过模板自带的格式检查，因此脚手架生成后需先运行一次 `pnpm run format:fix`。同时用 `databricks aitools install` 安装官方的 Agent skill。

## 可复现的安装

- 只提交一份 lockfile。若 npm 与 pnpm 的 lockfile 同时存在，平台部署时会用 pnpm，而 CLI 在未声明 `packageManager` 时默认用 npm，导致校验与部署解析出不同的依赖版本。
- 保留 `packageManager` 字段，并在 `mise.toml` 中固定同一个 pnpm 版本。
- 在 `mise.toml` 中固定 Node.js 22，`@types/node` 也用 22。这里不跟随 Active LTS 版本线。
- 每次改动依赖后运行 `pnpm install`。lockfile 与 `package.json` 不一致会导致构建失败。
- 不要在 `app.yaml` 中设置 `NODE_ENV=production`，否则平台安装依赖时会跳过存放构建工具的 `devDependencies`；运行时的该变量由模板的 `start` 脚本负责设置。
- 使用 npm 时，平台执行的是 `npm install`，不是 `npm ci`。只有现有的 npm 应用才继续使用 npm。

AppKit 0.117.0 搭配 pnpm 11.0.8 存在已知问题：复用同一个 pnpm store 再次执行全新安装时，可能会漏掉 AppKit 内部打包的依赖，导致构建报 `ERR_MODULE_NOT_FOUND`。遇到此问题时，在 `pnpm-workspace.yaml` 中设置 `sideEffectsCache: false` 并作为 override 记录在案，待后续版本能正常安装后再移除。

## 构建与启动

每次部署时，平台先安装依赖，再运行 `build` 脚本，最后执行 `app.yaml` 中的命令：

```yaml
command: ["pnpm", "run", "start"]
health_check:
  path: /health
```

- 必须设置 `command`。pnpm 应用没有默认命令；它的值必须写成列表，不能写 shell 字符串。
- 保留健康检查配置；若不配置，进程启动满两秒平台就会直接判定部署成功。
- 监听 `0.0.0.0` 和 `DATABRICKS_APP_PORT` 指定的端口。不要在应用内处理 TLS。
- 收到 `SIGTERM` 后在 15 秒内退出。
- 不要在本地文件系统持久化状态，每次重新部署都会清空本地磁盘；应使用 Lakebase、Unity Catalog volume 或表。
- 日志写到 stdout 和 stderr。
- 重负载计算交由 SQL warehouse、Lakeflow Jobs 和 Model Serving 处理。

## 本地开发

1. 用 `databricks auth login` 登录（基于 OAuth），不要使用个人访问令牌。
2. 本地变量写在 `.env` 中，只提交 `.env.example`。
3. 运行 `pnpm run dev`。
4. 应用依赖平台注入的请求头时，使用 `databricks apps run-local`。

本地运行时，应用使用的是开发者个人账号的权限，而非应用专属 service principal 的权限；权限配置必须在已部署的开发环境应用中验证。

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

- `databricks apps validate` 会依次运行类型生成、AST 检查、类型检查、构建和测试；尽管它的帮助信息中提到了 lint，但实际并不会执行 `lint` 和 `format` 脚本。
- `databricks apps deploy` 执行同样的校验，但默认跳过测试。部署前先运行 `mise run check`。
- 将生成的查询类型文件提交入库，以便在 SQL warehouse 不可用时构建仍能回退复用这些类型。

## 授权与资源

- 默认使用应用专属的 service principal。凭据由平台自动注入，AppKit 和 Databricks SDK 无需额外配置即可读取。
- 只有返回结果必须受各用户自身权限约束时，才启用用户级授权。`user_api_scopes` 仅申请最少的 scope，且严禁将转发的 token 写入日志。
- 所有资源都在 `databricks.yml` 中声明，并在 `app.yaml` 中通过 `valueFrom` 按名称引用。不要硬编码 ID。
- 敏感凭据存放在 secret scope 中，通过 `valueFrom` 传入，绝不使用 `value`。
- 给用户授予 `CAN USE`；`CAN MANAGE` 只留给维护者。

## 部署与 CI

- 用 Declarative Automation Bundles 在 `databricks.yml` 中描述应用及其部署目标。开发和生产使用不同的 workspace。
- 开发期间，在项目目录中运行 `databricks apps deploy`。
- 生产环境通过 `git_repository` 和 `git_source` 从 Git 部署，让每个版本都对应一个 commit。回滚时重新部署较早的 commit 或 tag。
- 在 GitHub Actions 中，通过 workload identity federation（`DATABRICKS_AUTH_TYPE: github-oidc`）以 service principal 身份认证，不要存放静态敏感凭据。
- 执行 `databricks bundle deploy` 后必须接着运行 `databricks bundle run <app>`，并轮询 `databricks apps get` 直至状态变为 `RUNNING`；只执行 deploy 命令可能让线上继续运行旧代码。
- 部署前不需要测试或审批时，可以用平台的 Git 自动部署代替工作流。

## 验证范围

2026-12 已在本地基于 Databricks CLI 1.33.0、AppKit 0.117.0、Node.js 22 和 pnpm 11.0.8 实测验证了项目初始化、依赖安装、构建、校验及多 lockfile 下的 CLI 选择逻辑。由于未在真实 workspace 中执行部署，应用启动、授权与 CI 工作流部分仅依据官方文档整理；首次正式发布前，应先试部署一个应用跑通全流程。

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
