---
id: toolchain/bun-migration
lang: zh
version: 2
source-lang: en
status: active
digest: 029f2845
---

# 迁移到 Bun

## 适用范围

本文说明如何将现有项目从 pnpm、oxlint、oxfmt 和 `tsc` 迁移到 Bun。迁移应逐个项目稳步推进；尚未迁移的项目继续沿用既有约定，不算违规。

AI Agent 必须先征得用户针对当前项目的明确确认，才能启动迁移。如果用户表现出使用 Bun 的意向（如调用相关 skill 或在提示词中提及），应先询问确认；若无此类意向，继续使用项目现有工具。

部署到 Databricks 的应用不迁移，遵循[使用 TypeScript 开发 Databricks Apps](../toolchain/databricks-apps.md)。

动手前先核对 [Bun 无法独立覆盖的场景](../toolchain/typescript.md)。项目可以保留 `tsc` 或框架自带的类型检查器，同时将其余工具链迁移到 Bun。

## 原则

先换工具，再改配置。Bun 能直接读取现有的 oxlint 和 oxfmt 配置，因此可以在调整规则前先比对检查结果。

更换包管理器不等于更换运行时。将运行时从 Node.js 切换到 Bun 属于另一项独立决策，需要单独测试。

## 步骤

每完成一步都单独提交，确保可以逐步回退。除 `@types/bun` 外，迁移全部完成前不要新增或升级任何依赖，否则 `pnpm-lock.yaml` 会与实际依赖脱节，失去回退作用。

1. **建立基线。** 确保工作区干净且原有检查与测试全部通过，同时留存一份当前的生产构建产物作为对比基线。
2. **固定 Bun 版本。** 在 `mise.toml` 中写入版本号，保留 `pnpm-lock.yaml`，并确认仓库中尚无 `bun.lock`。
3. **安装依赖。** 先用 `bun pm migrate --dry-run` 预览，再运行 `bun install` 转换 lockfile 并将 workspace 配置移入根目录 `package.json`。核对生成的 diff 和命令输出，然后在 `bunfig.toml` 中手动配置 `minimumReleaseAge`。
4. **确认安装结构。** 检查 `bun.lock` 中是否包含 `"configVersion": 1`（代表 workspace 启用隔离安装），并在根目录添加 `@types/bun`。
5. **逐项切换检查命令。** 保留旧配置文件不动，按 `bun lint`、`bun fmt`、`bun check` 的顺序逐个切换；每切换一项，同步更新 mise 任务、CI 和钩子，并将格式化引发的改动单独提交。
6. **切回默认配置。** 按 [TypeScript 检查](../toolchain/typescript-checks.md)中的 override 评估步骤筛选，只迁移确需保留的配置项，随后删除旧配置文件。此时起 Bun 默认规则正式生效，可能会报出新的检查问题。
7. **精简配置。** 将按子包拆分的 `tsconfig` 合并为按运行环境各留一份，清理重复脚本，并将多包共用的依赖版本收归根目录 `catalog`。
8. **清理旧工具。** 删除 `pnpm-lock.yaml`、`pnpm-workspace.yaml`、`package.json` 中的 `packageManager` 与 `pnpm` 字段以及旧工具依赖，并同步更新项目文档。
9. **验证门禁生效。** 将新的生产构建产物与步骤 1 留存的基线比对；随后依次故意引入类型错误、悬空 Promise、格式错误和禁用导入，确认各项检查均能报错拦截。

在第 7 步及之前，回退对应提交即可恢复可用的 pnpm 环境；一旦提交了第 8 步，回退时须先撤销该清理提交。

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

- lockfile 转换失败时，`bun install` 会输出原因并按 `package.json` 重新解析依赖，原先锁定的版本可能因此改变。
- 首次安装后，`packageManager` 字段和 `pnpm-workspace.yaml` 仍会保留，需在清理步骤中删除。
- `package.json` 中若存在名为 `lint`、`fmt` 或 `check` 的脚本，会覆盖同名的 Bun 内置命令，导致旧工具继续在暗中运行。应重命名脚本或传入 `--no-script`。
- 项目没有 `.oxlintrc.json` 时，只有在 `package.json` 仍保留 `oxlint` 依赖期间才会沿用 oxlint 的默认规则；一旦移除该包，生效的规则集就会随之改变。
- oxfmt 默认在 100 列换行，`bun fmt` 默认 80 列，因此去掉旧配置后，大部分文件都会重新格式化。
- 显式配置 `trustedDependencies` 会覆盖 Bun 默认允许执行安装脚本的白名单，需确认 `esbuild` 等依赖仍包含在内。
- `bun check` 的行为与 TypeScript 7.1 一致，可能报出旧版 `tsc` 未报的错误，且不接受 `baseUrl` 等已移除的选项。

## 停下并报告

遇到以下情况时，停下来询问用户，不要自行绕过：

- 迁移前原有检查就未通过
- lockfile 转换失败，或已锁定的依赖版本发生变化
- 必须关闭规则、放宽 `tsconfig.json` 或跳过测试才能通过检查
- 生产构建产物出现无法解释的差异
- 迁移途中发现项目涉及 [Bun 无法独立覆盖的场景](../toolchain/typescript.md)，且事先未识别出来

## 多个项目

多项目迁移时，先挑一个小型项目试水，总结经验后再推进其余项目。每个经用户确认的项目单独开分支并提交 pull request。第 1 至 5 步属于机械操作，适合交给 AI Agent 执行；第 6 步保留哪些 override，以及是否切换运行时，应由人工评审决定。

## 联动

- [TypeScript 工具链](../toolchain/typescript.md)
- [TypeScript 检查](../toolchain/typescript-checks.md)
- [mise](../toolchain/mise.md)
- [变更纪律](../practices/change-discipline.md)
