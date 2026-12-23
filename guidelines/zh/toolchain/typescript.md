---
id: toolchain/typescript
lang: zh
version: 10
source-lang: en
status: active
digest: 9925dd9e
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

- 使用最新稳定版 Bun。用 `mise latest bun` 查询，并在 `mise.toml` 中固定精确版本。截至 2026-12 为 1.5.0。
- Bun 的版本号最多出现在三处：`mise.toml`、`@types/bun` 和容器镜像 tag。三处要一起改。
- `bun check` 使用 Bun 内置的 TypeScript 版本（Bun 1.5 对应 7.1），与项目安装的 `typescript` 包无关。
- 仍需使用 Node.js 的地方，采用 Active LTS 版本线并通过 mise 固定。截至 2026-12 为 Node.js 26（EOL 2029-04）；Node.js 24 处于维护期（EOL 2028-04）。绝不以 Current 线为目标。

优先选择模型熟悉的工具是通用原则（[核心工程原则](../principles/core-principles.md)），Bun 是有意为之的例外。`bun lint`、`bun fmt` 和 `bun check` 都比较新，使用前先看 `bun <command> --help` 或官方文档，不要凭记忆写。

## Bun

新的 JavaScript 和 TypeScript 项目默认使用 Bun 作为工具链，需要快速开发的项目尤其如此：运行时、包管理器、Lint、格式化和类型检查都由它负责。mise 负责固定版本，并统一管理仓库命令。

外部文档给出 npm、yarn 或 pnpm 命令时，改写为 Bun 的等价命令，不要引入其他包管理器。

### Bun 不够用的情况

遇到以下情况时，在 Bun 之外保留其他工具，或改用别的工具链：

| 需求                                          | 做法                                                                                    |
| --------------------------------------------- | --------------------------------------------------------------------------------------- |
| 发布 `.d.ts` 文件                             | `bun check` 只做检查；保留 `tsc` 生成声明文件                                           |
| 检查 `.vue`、`.svelte` 或 `.astro` 文件的类型 | 保留框架自带的检查工具；`bun check` 需要配置 content mapper 并传入 `--runExternalCode`  |
| Web 应用依赖打包器的开发服务器或插件          | 保留打包器，用 `bun --bun <tool>` 运行；已用 Vite 8 验证                                |
| Yarn Plug'n'Play                              | `bun check` 不支持                                                                      |
| 部署到 Databricks 的应用                      | 不使用 Bun；遵循[使用 TypeScript 开发 Databricks Apps](../toolchain/databricks-apps.md) |
| 工具版本、提交信息校验、凭据扫描、钩子管理    | 继续使用 mise、Cocogitto、gitleaks 和 prek                                              |

本文的配置已用 Bun 1.5.0 在 macOS arm64 和 Linux arm64 容器中验证（2026-12）。Windows、Linux x64、私有 registry、发布到 npm、托管 CI、`bun compile`，以及源文件超过几百个的仓库都没有测试过，采用前先在项目里试一遍。

### 现有 pnpm 项目

已经在用 pnpm、oxlint、oxfmt 或 `tsc` 的项目，在迁移之前继续遵循自己的约定，不算违规。

- 用户没有表示想用 Bun 时，沿用项目现有工具，不要发起迁移。
- 用户透露出想用 Bun 的意思时（例如调用了相关 skill，或在提示中提到），先向用户确认，得到确认后才迁移。
- 确认之后，按[迁移到 Bun](../toolchain/bun-migration.md) 执行。

### 不采用的替代方案

新项目禁止使用以下包管理器：

- npm
- yarn
- pnpm

## 项目配置

单包项目需要以下文件，以及 [TypeScript 检查](../toolchain/typescript-checks.md)中的 Lint 配置。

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

- 保留 `noUncheckedIndexedAccess`：索引访问结果为 `T | undefined`，必须处理 `undefined` 情况。
- 保留 `verbatimModuleSyntax`：仅用于类型的导入必须使用 `import type`，避免意外产生运行时导入。
- 使用 `allowImportingTsExtensions` 时保留 `noEmit`。去掉它 `bun check` 仍会通过，但 TypeScript（也就是编辑器）会报 TS5096。
- 只为运行在 Bun 上的代码设置 `types: ["bun"]`，这样在其他代码里使用 `process`、`Buffer` 和 `node:*` 会报类型错误。
- 不应出现 DOM 的代码要设置 `lib`，因为默认值包含 DOM。
- 不要写 `strict`：TypeScript 6 起默认开启。除非有 ADR 级别的理由，否则不得关闭它或任何单独的严格性标志。
- 只用 ESM：每个 `package.json` 都保留 `"type": "module"`，包括 workspace 中的每个包。去掉后检查仍会通过，但生产构建读取 CommonJS 默认导出的方式可能不同。
- 面向 Node.js 使用者发布的库使用 `"module": "NodeNext"`，并用 `tsc` 生成声明文件。

## 依赖管理

- 提交 `bun.lock`；在 CI 和镜像中使用 `bun install --frozen-lockfile` 安装。
- 在 `bunfig.toml` 中设置 `minimumReleaseAge`，避免装到刚发布的版本；该选项默认关闭。
- 使用 `bun add` 和 `bun remove` 增删依赖，绝不手动编辑 `bun.lock`。
- 在 workspace 中，同一版本被两个包使用时放进根目录的 `catalog`，各包用 `catalog:` 引用；只有一个包使用的版本留在该包内。
- 用 `workspace:*` 引用内部包，并保留 `"private": true`。

## Monorepo

库放在 `packages/<name>/`，可运行的程序放在 `apps/<name>/`。根目录的 `package.json` 声明 workspaces 和 catalog：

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

tsconfig 按运行环境划分，而不是每个包一份，并全部放在根目录：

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

| 文件                 | 适用代码               | 环境选项                                |
| -------------------- | ---------------------- | --------------------------------------- |
| `tsconfig.core.json` | 不应依赖宿主环境的代码 | `"lib": ["ESNext", "WebWorker"]`        |
| `tsconfig.bun.json`  | 运行在 Bun 上的代码    | `"lib": ["ESNext"]`、`"types": ["bun"]` |
| `tsconfig.web.json`  | 运行在浏览器中的代码   | 默认 `lib`；需要时设置 `jsx`            |

每份配置都继承 `tsconfig.json`，并设置自己的 `include`。仓库里没有的环境就不要建；如果所有代码都运行在 Bun 上，直接用单包项目的 tsconfig。

- 根 tsconfig 保留 `"files": []`。如果根配置自己包含文件，直接运行 `bun check` 就只检查这些文件，而且不会提示其余文件被跳过。
- 用 `"exports": { "./*": "./src/*.ts" }` 直接暴露源码，内部包无需构建。
- 新 workspace 不要设置安装方式 `linker`。这里默认采用隔离安装，包无法导入自己没有声明的依赖。
- 工具的全局类型放在安装了该工具的包里，例如 `/// <reference types="vite/client" />`。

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
