---
id: toolchain/typescript
lang: zh
version: 10
source-lang: en
status: active
digest: 7bf2db36
---

# TypeScript 工具链

## 强制要求

TypeScript 和 Python 是 AI 辅助开发的默认语言，因为它们的库生态和 AI Agent 生态最成熟。

语言优先级：

- 产品与全栈开发默认使用 TypeScript。
- Python 仅用于 [Python 工具链](../toolchain/python.md) 列出的适用场景。
- Go 与 Rust 仅用于性能关键或系统级场景；采用前必须说明理由、征得用户批准，并记录在项目 ADR 中。详见 [Go](../toolchain/go.md) 与 [Rust](../toolchain/rust.md)。

框架选型见 [前端框架：Vite 与 Next.js](../libraries/frontend-framework.md)。

## 版本策略

- 使用最新稳定版 Bun（截至 2026-12 为 1.5.0），通过 `mise latest bun` 查询并在 `mise.toml` 中固定精确版本号。
- Bun 版本号最多分布在三处：`mise.toml`、`@types/bun` 和容器镜像 tag，升级时须同步修改。
- `bun check` 使用 Bun 内置的 TypeScript 版本（Bun 1.5 对应 7.1），与项目安装的 `typescript` 包无关。
- 仍需使用 Node.js 的场景采用 Active LTS 版本线，并通过 mise 固定版本：截至 2026-12 为 Node.js 26（EOL 2029-04），Node.js 24 处于维护期（EOL 2028-04）。切勿选用 Current 版本线。

通用原则是优先选择模型熟悉的工具（[核心工程原则](../principles/core-principles.md)），Bun 是有意破例。由于 `bun lint`、`bun fmt` 和 `bun check` 推出不久，使用前应查阅 `bun <command> --help` 或官方文档，不要凭记忆编写。

## Bun

新建的 JavaScript 和 TypeScript 项目（尤其是追求快速迭代的项目）默认以 Bun 作为统一工具链，涵盖运行时、包管理器、Lint、格式化和类型检查；mise 负责固定版本并统一管理仓库命令。

外部文档给出 npm、yarn 或 pnpm 命令时，应换算为对应的 Bun 命令，不要引入其他包管理器。

### Bun 无法独立覆盖的场景

遇到以下场景时，应在 Bun 之外保留专用工具，或改用其他工具链：

| 需求                                          | 做法                                                                                                 |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| 发布 `.d.ts` 文件                             | `bun check` 只做类型检查；保留 `tsc` 生成声明文件                                                    |
| 检查 `.vue`、`.svelte` 或 `.astro` 文件的类型 | 保留框架自带的类型检查器；`bun check` 检查这类文件需要配置 content mapper 并传入 `--runExternalCode` |
| Web 应用依赖打包器的开发服务器或插件          | 保留打包器，通过 `bun --bun <tool>` 运行（已用 Vite 8 验证）                                         |
| Yarn Plug'n'Play                              | `bun check` 不支持                                                                                   |
| 部署到 Databricks 的应用                      | 不使用 Bun；遵循[使用 TypeScript 开发 Databricks Apps](../toolchain/databricks-apps.md)              |
| 工具版本、提交信息校验、凭据扫描、钩子管理    | 继续使用 mise、Cocogitto、gitleaks 和 prek                                                           |

本文配置已基于 Bun 1.5.0 在 macOS arm64 和 Linux arm64 容器中验证（2026-12）。Windows、Linux x64、私有 registry、发布 npm 包、托管 CI、`bun compile` 以及源文件超过数百个的仓库尚未测试，正式采用前应先在项目中实测。

### 现有 pnpm 项目

已在使用 pnpm、oxlint、oxfmt 或 `tsc` 的项目，迁移前沿用既有约定即可，不算违规。

- 用户未表达使用 Bun 的意愿时，继续使用项目现有工具，不要主动发起迁移。
- 用户表现出使用 Bun 的意向时（如调用相关 skill 或在提示词中提及），先征得确认，确认后再迁移。
- 确认后按[迁移到 Bun](../toolchain/bun-migration.md)执行。

### 不采用的替代方案

新项目禁止使用以下包管理器：

- npm
- yarn
- pnpm

## 项目配置

单包项目需要以下文件，并配合 [TypeScript 检查](../toolchain/typescript-checks.md)中的 `bunfig.toml` 配置。

`package.json`：

```json
{
  "name": "acme-tool",
  "private": true,
  "type": "module",
  "devDependencies": {
    "@types/bun": "1.5.0"
  }
}
```

`tsconfig.json`：

```json
{
  "compilerOptions": {
    "lib": ["ESNext"],
    "types": ["bun"],
    "module": "Preserve",
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

`mise.toml`：

```toml
[tools]
bun = "1.5.0"

[tasks]
lint = "bun lint"
format = "bun fmt --check"
typecheck = "bun check"
fix = ["bun lint --fix", "bun fmt"]

[tasks.check]
depends = ["lint", "format", "typecheck"]

[tasks.test]
depends = ["check"]
run = "bun test"
```

## tsconfig 基线

- 保留 `noUncheckedIndexedAccess`：索引访问返回 `T | undefined`，强制调用方处理 `undefined`。
- 保留 `verbatimModuleSyntax`：仅用于类型的导入必须使用 `import type`，避免意外产生运行时导入。
- 启用 `allowImportingTsExtensions` 时一并保留 `noEmit`。省掉它虽然不影响 `bun check` 通过，但标准 TypeScript（及编辑器）会报 TS5096。
- 只为运行在 Bun 上的代码设置 `types: ["bun"]`，这样在其他代码里使用 `process`、`Buffer` 和 `node:*` 会报类型错误。
- 非浏览器环境的代码必须显式设置 `lib`，因为 TypeScript 默认包含 DOM 类型。
- 不必显式声明 `strict`：TypeScript 6 起已默认开启。除非有 ADR 级别的理由，否则不得关闭 `strict` 或任何单项严格检查标志。
- 仅使用 ESM：每个 `package.json`（包括 workspace 下的所有子包）都保留 `"type": "module"`。缺少该字段时检查虽能通过，但生产构建解析 CommonJS 默认导出的行为可能不一致。
- 面向 Node.js 用户发布的库应设置 `"module": "NodeNext"`，并用 `tsc` 生成类型声明文件。

## 依赖管理

- 提交 `bun.lock`；在 CI 和容器镜像中使用 `bun install --frozen-lockfile` 安装。
- 在 `bunfig.toml` 中设置 `minimumReleaseAge`（默认关闭），避免安装刚发布不久的新版本。
- 使用 `bun add` 和 `bun remove` 增删依赖，绝不手动编辑 `bun.lock`。
- 在 workspace 中，一旦有两个及以上子包共用某个依赖，就将版本号收入根目录的 `catalog`，各包通过 `catalog:` 引用；仅单个包使用的依赖仍留在该包内。
- 用 `workspace:*` 引用内部包，并保留 `"private": true`。

## Monorepo

共享库放在 `packages/<name>/`，可运行的应用或服务放在 `apps/<name>/`；在根目录 `package.json` 中统一声明 `workspaces` 和 `catalog`：

```json
{
  "name": "acme",
  "private": true,
  "type": "module",
  "workspaces": {
    "packages": ["apps/*", "packages/*"],
    "catalog": {
      "zod": "4.6.7"
    }
  },
  "devDependencies": {
    "@types/bun": "1.5.0"
  }
}
```

按运行环境而非按子包拆分 `tsconfig`，所有配置文件统一放在仓库根目录：

```json
{
  "compilerOptions": {
    "module": "Preserve",
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "files": [],
  "references": [
    { "path": "tsconfig.core.json" },
    { "path": "tsconfig.bun.json" },
    { "path": "tsconfig.web.json" }
  ]
}
```

| 文件                 | 适用代码                 | 环境选项                                |
| -------------------- | ------------------------ | --------------------------------------- |
| `tsconfig.core.json` | 与宿主环境无关的通用代码 | `"lib": ["ESNext", "WebWorker"]`        |
| `tsconfig.bun.json`  | 运行在 Bun 上的代码      | `"lib": ["ESNext"]`、`"types": ["bun"]` |
| `tsconfig.web.json`  | 运行在浏览器中的代码     | 默认 `lib`；需要时设置 `jsx`            |

各文件继承根 `tsconfig.json` 并各自指定 `include`。仓库未涉及的运行环境无需创建对应文件；若全部代码都运行在 Bun 上，直接使用单包项目的 `tsconfig.json` 即可。

- 根 `tsconfig.json` 必须保留 `"files": []`。一旦根配置自身匹配了源文件，直接运行 `bun check` 就只会检查这些文件，并静默跳过 `references` 中的子配置。
- 用 `"exports": { "./*": "./src/*.ts" }` 直接暴露源码，内部包无需构建。
- 新建 workspace 不要覆盖安装器的 `linker` 配置。Bun 在 workspace 中默认采用隔离安装，能防止子包导入未声明的依赖。
- 工具专属的环境类型声明（如 `/// <reference types="vite/client" />`）应放在实际使用该工具的子包内。

## 生产镜像

- 只安装该应用需要的依赖：`bun install --frozen-lockfile --production --filter ./apps/<name>`。
- 使用与 `mise.toml` 版本一致的 `oven/bun` 镜像，以 `bun` 用户运行，并设置 `NODE_ENV=production`。

## 语言使用规则

- 值的类型未知时使用 `unknown` 而不是 `any`，先收窄类型再使用。仅在确实需要动态互操作时使用 `any`，并附注释说明理由。
- 非空断言（`!`）必须附注释，说明为什么该值在此处不可能为 null 或 undefined。
- 导出函数显式声明返回类型。
- 使用可辨识联合（discriminated union）为状态建模，不要堆叠一组布尔标志。
- 用 `satisfies` 校验配置对象：错误会在定义处暴露，同时保留字面量类型。
- 字面量表加上 `as const`，使元素类型保持精确。
- 用联合类型或 `const` 对象代替 `enum`。
- 不留悬空 promise：要么 `await`，要么有意用 `void` 丢弃，并附注释说明为何忽略结果。
- 只能抛出 Error 子类；禁止抛出字符串或普通对象。

## 项目约定

- 应用源码放在 `src/` 下，入口通过 `package.json` 暴露。
- 文件名使用 kebab-case（`user-profile-card.tsx`），值使用 camelCase，类型、组件和类使用 PascalCase。
- 避免桶文件（barrel file，即用 `index.ts` 转发整个目录），直接从定义模块导入。桶文件会损害 tree-shaking，还容易造成循环导入。

## 联动

- [前端框架：Vite 与 Next.js](../libraries/frontend-framework.md)
- [TypeScript 后端](../libraries/typescript-backend.md)
- [TypeScript 检查](../toolchain/typescript-checks.md)
- [迁移到 Bun](../toolchain/bun-migration.md)
- [质量门禁](../toolchain/quality-gates.md)
- [测试策略](../practices/testing.md)
- [编码标准](../practices/coding-standards.md)
