---
id: toolchain/typescript-checks
lang: zh
version: 2
source-lang: en
status: active
digest: 7d2e101e
---

# TypeScript 检查

## 强制要求

新的 JavaScript 和 TypeScript 项目使用 Bun 内置的工具做 Lint、格式化和类型检查。尚未迁移到 Bun 的项目保留自己的检查方式，见 [TypeScript 工具链](../toolchain/typescript.md)。部署到 Databricks 的应用使用[使用 TypeScript 开发 Databricks Apps](../toolchain/databricks-apps.md) 中的检查。

| 检查 | 命令              | 修复             | 何时失败                                           |
| ---- | ----------------- | ---------------- | -------------------------------------------------- |
| Lint | `bun lint`        | `bun lint --fix` | 默认只在有错误时失败；`maxWarnings = 0` 时警告也算 |
| 格式 | `bun fmt --check` | `bun fmt`        | 任何文件的格式不一致                               |
| 类型 | `bun check`       | 无               | 根 `tsconfig.json` 涉及的项目中有任何类型错误      |

按[质量门禁](../toolchain/quality-gates.md)的说明，把它们暴露为 mise 任务。

## 配置原则

默认配置就是标准。任何与默认值不同的设置都是 override，每条 override 都必须能用一句话说清理由。

- 从零规则、零插件、零分类开始。默认规则已经包含 ESLint 和 typescript-eslint 的推荐规则；依赖中有 `react` 时，还包含 React hooks 规则。
- 从零格式选项开始。个人风格偏好不是添加 override 的理由。
- 不要把选项设成它的默认值。
- 不要从旧项目或模板照搬配置。

## 标准配置

每个新项目的 `bunfig.toml`：

```toml
[install]
minimumReleaseAge = "1d"

[lint]
typeAware = true
maxWarnings = 0
```

| 设置                | 理由                                            |
| ------------------- | ----------------------------------------------- |
| `minimumReleaseAge` | 避免装到刚发布的包版本                          |
| `typeAware`         | 只有借助类型信息才能发现没有 `await` 的 Promise |
| `maxWarnings = 0`   | 否则未使用变量之类的警告不会让检查失败          |

`require-await` 属于类型感知规则，会报告那些仅为满足“返回 Promise”的接口而写成 `async` 的方法。项目里这类方法很多时，可以只关闭这一条规则。

## 决定是否保留 override

无论是现有的还是新提出的 override，都按以下步骤处理：

1. 先删掉它，再运行全部检查。
2. 只看检查通过还不够。有些设置在别处起作用，因此还要比对前后的生产构建，并用标准 `tsc` 跑一次，确认编辑器不受影响。
3. 故意写一个该设置本应拦住的错误，确认仍有检查会失败。
4. 如果出了问题，且修复很小、不会让代码变差，就修代码。
5. 否则保留这条 override，把范围缩到最少的文件，并记录理由。

删减时遵守两条限制：

- 比默认值更严格的选项，即使现在没有任何检查失败，也要保留。删掉它只省一行，却少了一道检查。
- 绝不为了缩短配置而添加大范围忽略、降低严格程度或关闭整类规则。

`"type": "module"` 和 `noEmit` 说明了为什么检查通过还不够：不比对生产构建或编辑器，两者看上去都像是多余的。

## 记录 override

在 `DEVELOPMENT.md` 中列出每条 override，写明三项内容：设置本身、理由、什么条件下可以删除。配置文件里不写注释。按上述步骤检查后仍写不出理由的 override，直接删除。

“标准配置”中的设置已在本文说明，项目里无需重复记录。

## 框架补充配置

只有项目用到对应框架时才添加。

### Tailwind CSS

类名排序由 `bun fmt` 负责，不要再为此添加 Lint 插件。排序默认关闭。开启时要指向声明了项目 `@theme` 令牌的 CSS 文件，否则基于自定义令牌的类名会被当作未知类名排序：

```toml
[fmt.sortTailwindcss]
stylesheet = "./src/styles.css"
```

### Playwright

只对 E2E 文件加载 `eslint-plugin-playwright`。等待网络空闲或固定时长是测试偶发失败的常见原因，而 Bun 没有对应的内置规则：

```toml
[lint]
typeAware = true
maxWarnings = 0
plugins = ["eslint-plugin-playwright"]

[[lint.overrides]]
files = ["e2e/**"]
rules = { "playwright/no-networkidle" = "error", "playwright/no-wait-for-timeout" = "error" }
```

该插件的规则以 JavaScript 运行，比内置规则慢。以上配置已用 2.12.3 版验证；使用其他 npm 插件前先自行测试。

### Vue、Svelte 与 Astro

`bun fmt` 可以格式化 `.vue` 和 `.svelte` 文件，但 `bun lint` 只检查 JavaScript 和 TypeScript 文件。类型检查保留框架自带的工具（例如 `svelte-check`），在 `typecheck` 任务中与 `bun check` 一起运行。

## Monorepo 边界

隔离安装已经能阻止包导入自己没有声明的依赖。再加两条规则补上剩余的漏洞：

```toml
[lint.rules]
"import/no-relative-packages" = "error"

[[lint.overrides]]
files = ["packages/**"]
rules = { "no-restricted-imports" = ["error", "bun"] }
```

- `import/no-relative-packages` 禁止用相对路径进入另一个包，这种写法会绕过安装结构。
- `no-restricted-imports` 禁止在不应依赖宿主环境的代码中写 `import "bun"`。它检查不到 `import()` 和 `require()`。
- 要限制包与包之间的依赖方向，用一个简短脚本检查各个 `package.json`。目前没有找到对应的内置设置。

## 运行检查

- `package.json` 中的脚本绝不命名为 `lint`、`fmt` 或 `check`。否则 `bun lint`、`bun fmt` 和 `bun check` 会运行同名脚本，而不是工具本身。
- 已经存在同名脚本时，传入 `--no-script` 来调用工具。
- 只要生成器不受影响，就格式化生成的文件，而不是忽略它们，这样一条命令就能覆盖整个仓库。
- 在代码中只能针对单行关闭规则，并写明理由：`// eslint-disable-next-line <rule> -- <reason>`。
- Bun 没有用于 Lint 和格式化的 language server。编辑器使用自己的 TypeScript，因此 `tsconfig.json` 必须对标准 TypeScript 同样有效。

### 不采用的替代方案

新项目禁止使用：

- ESLint 或 oxlint；使用 `bun lint`
- Prettier 或 oxfmt；使用 `bun fmt`
- Biome

不要仅因模板生成了它们就保留。

## 联动

- [TypeScript 工具链](../toolchain/typescript.md)
- [迁移到 Bun](../toolchain/bun-migration.md)
- [质量门禁](../toolchain/quality-gates.md)
- [测试策略](../practices/testing.md)
