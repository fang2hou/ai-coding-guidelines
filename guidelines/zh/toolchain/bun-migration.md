---
id: toolchain/bun-migration
lang: zh
version: 2
source-lang: en
status: active
digest: 841c27bf
---

# 迁移到 Bun

## 适用范围

本文说明如何把现有项目从 pnpm、oxlint、oxfmt 和 `tsc` 迁移到 Bun。项目逐步迁移，一次一个。尚未迁移的项目遵循自己的约定，不算违规。

AI Agent 只有在用户针对该项目确认之后才能开始迁移。用户透露出想用 Bun 的意思时（例如调用了相关 skill，或在提示中提到），先向用户确认；没有这种表示就沿用项目现有工具。

部署到 Databricks 的应用不迁移，遵循[使用 TypeScript 开发 Databricks Apps](../toolchain/databricks-apps.md)。

开始前先对照 [Bun 不够用的情况](../toolchain/typescript.md)。项目可以保留 `tsc` 或框架自带的检查工具，其余部分照常迁移。

## 原则

先换工具，再改配置。Bun 能读取现有的 oxlint 和 oxfmt 配置，因此可以在规则变化之前先比对结果。

更换包管理器不等于更换运行时。运行时从 Node.js 换成 Bun 是另一项决定，需要单独测试。

## 步骤

每一步单独提交，以便单独回退。除 `@types/bun` 外，最后一步之前不要新增或升级依赖，否则旧 lockfile 就与项目不符，无法再用来回退。

1. **建立基线。** 从旧检查和测试全部通过的干净状态开始，并保留一份生产构建。
2. **固定 Bun 版本**，写入 `mise.toml`。保留 `pnpm-lock.yaml`，并确认还没有 `bun.lock`。
3. **安装。** 先用 `bun pm migrate --dry-run` 预览，再运行 `bun install`。它会转换 lockfile，并把 workspace 设置移入根目录的 `package.json`。检查这部分 diff 和命令输出，再手动设置 `minimumReleaseAge`。
4. **确认安装结构。** `bun.lock` 中应有 `"configVersion": 1`，此时 workspace 使用隔离安装。在根目录添加 `@types/bun`。
5. **逐条切换命令**，旧配置文件保持不动：先 `bun lint`，再 `bun fmt`，最后 `bun check`。每切换一条，同步更新 mise 任务、CI 和钩子。格式化产生的改动单独提交。
6. **改用默认配置。** 只保留通过 [TypeScript 检查](../toolchain/typescript-checks.md)中 override 判断步骤的设置，然后删除旧配置文件。从这里开始采用 Bun 的默认规则，会出现新的问题。
7. **简化。** 把每个包一份的 tsconfig 改为每种环境一份，删除重复脚本，把共用版本移入 catalog。
8. **清理。** 删除 `pnpm-lock.yaml`、`pnpm-workspace.yaml`、`packageManager` 和 `pnpm` 字段，以及旧工具，并更新项目文档。
9. **证明检查有效。** 将生产构建与保留的那份比对。再依次加入一个类型错误、一个悬空 Promise、一处错误格式和一个被禁止的导入，确认每一个都会失败。

第 8 步之前，回退相应提交即可恢复可用的 pnpm 项目；第 8 步之后，要先回退清理提交。

## 命令对照

| 之前                                 | 之后                                                   |
| ------------------------------------ | ------------------------------------------------------ |
| `pnpm install --frozen-lockfile`     | `bun install --frozen-lockfile`                        |
| `pnpm add -D <package>`              | `bun add -d <package>`                                 |
| `pnpm dlx <package>`                 | `bunx <package>`                                       |
| `pnpm --filter <name> <script>`      | `bun --filter <name> <script>`                         |
| `pnpm-workspace.yaml` 的包与 catalog | 根 `package.json` 的 `workspaces`，安装时自动移入      |
| `onlyBuiltDependencies`              | `trustedDependencies`，安装时自动移入                  |
| 以分钟为单位的 `minimumReleaseAge`   | `bunfig.toml` 的 `install.minimumReleaseAge`，手动设置 |
| `oxlint`、`.oxlintrc.json`           | `bun lint`、`bunfig.toml` 的 `[lint]`                  |
| `oxlint-tsgolint`                    | `[lint]` 下的 `typeAware = true`                       |
| `oxfmt`、`.oxfmtrc.json`             | `bun fmt`、`bunfig.toml` 的 `[fmt]`                    |
| `tsc --noEmit`                       | `bun check`                                            |
| `tsc -b`                             | `bun check -b`；根配置只有 references 时用 `bun check` |
| `lint-staged`                        | `bun lint --staged --fix` 和 `bun fmt --staged`        |

## 常见陷阱

- lockfile 转换失败时，`bun install` 会打印原因，并根据 `package.json` 重新解析，已锁定的版本可能因此改变。
- 首次安装后，`packageManager` 和 `pnpm-workspace.yaml` 仍会留下，在清理步骤中删除。
- `package.json` 中名为 `lint`、`fmt` 或 `check` 的脚本会取代工具本身运行，因此实际执行的可能还是旧的 Lint 工具。重命名脚本，或传入 `--no-script`。
- 没有 oxlint 配置文件时，只有 `package.json` 仍列出 `oxlint`，才会沿用 oxlint 的默认规则。移除该包会改变规则。
- oxfmt 默认在 100 列换行，`bun fmt` 默认 80 列，因此去掉旧配置后，大部分文件都会重新格式化。
- 一旦定义了 `trustedDependencies`，就会取代 Bun 默认允许运行安装脚本的包列表。确认 `esbuild` 这类包仍在其中。
- `bun check` 的行为与 TypeScript 7.1 一致，可能报告旧版 `tsc` 没有报告的错误，也不接受 `baseUrl` 等已移除的选项。

## 停下并报告

遇到以下情况时，停下来询问用户，不要自行绕过：

- 旧检查一开始就没有通过
- lockfile 转换失败，或已锁定的版本发生变化
- 只有关闭规则、放宽 `tsconfig.json` 或跳过测试才能通过检查
- 生产构建出现无法解释的差异
- 项目依赖 [Bun 不够用的情况](../toolchain/typescript.md)中的某一项，而开始时并不知道

## 多个项目

先迁移一个小项目，总结经验后再继续。每个经用户确认的项目使用各自的分支和 pull request。第 1 至 5 步是机械操作，适合交给 AI Agent；第 6 步保留哪些 override，以及是否更换运行时，由人来评审。

## 联动

- [TypeScript 工具链](../toolchain/typescript.md)
- [TypeScript 检查](../toolchain/typescript-checks.md)
- [mise](../toolchain/mise.md)
- [变更纪律](../practices/change-discipline.md)
