---
id: toolchain/typescript-checks
lang: zh
version: 3
source-lang: en
status: active
digest: 345e7941
---

# TypeScript 检查

## 强制要求

新建的 JavaScript 和 TypeScript 项目统一使用 Bun 内置工具执行 Lint、格式化和类型检查。尚未迁移到 Bun 的项目保留既有检查方案（见 [TypeScript 工具链](../toolchain/typescript.md)）；部署到 Databricks 的应用则遵循[使用 TypeScript 开发 Databricks Apps](../toolchain/databricks-apps.md)。

| 检查 | 命令              | 修复             | 何时失败                                                  |
| ---- | ----------------- | ---------------- | --------------------------------------------------------- |
| Lint | `bun lint`        | `bun lint --fix` | 默认仅在报错时失败；设置 `maxWarnings = 0` 后警告也算失败 |
| 格式 | `bun fmt --check` | `bun fmt`        | 存在格式不一致的文件                                      |
| 类型 | `bun check`       | 无               | 根 `tsconfig.json` 覆盖的项目中存在类型错误               |

按[质量门禁](../toolchain/quality-gates.md)的要求，将这些检查封装为 mise 任务。

## 配置原则

默认配置就是标准。任何偏离默认值的设置都是 override，每条 override 都必须能用一句话说清理由。

- 起步时不额外添加规则、插件或规则分类。Bun 默认已启用 ESLint 与 typescript-eslint 的推荐规则；项目依赖包含 `react` 时，还会自动启用 React Hooks 规则。
- 起步时不修改任何格式化选项。代码风格偏好不能作为添加 override 的理由。
- 不要显式写出与默认值相同的配置项。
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

| 设置                | 理由                                          |
| ------------------- | --------------------------------------------- |
| `minimumReleaseAge` | 避开刚发布不久的新版本包                      |
| `typeAware`         | 必须借助类型信息才能检出未 `await` 的 Promise |
| `maxWarnings = 0`   | 让未使用变量等警告同样触发检查失败            |

`require-await` 属于类型感知规则，连仅为契合返回 Promise 的接口而声明为 `async` 的方法也会报错；项目中这类方法较多时，可单独关闭该规则。

## 决定是否保留 override

无论是现有的还是新提议的 override，都按以下步骤评估：

1. 删除该项配置，运行全部检查。
2. 不能只看检查变绿。部分配置影响的是构建产物或编辑器诊断，因此还需比对修改前后的生产构建产物，并用标准 `tsc` 运行一次。
3. 故意引入一处该配置原本防范的错误，确认仍有检查能够拦截。
4. 如果删掉后报错，但只需小幅修改代码且不影响代码质量即可解决，应修改代码而非保留配置。
5. 确需保留时，将作用范围收窄到最少的文件，并记录理由。

精简配置时须守住两条底线：

- 比默认规则更严格的选项，即使当前代码不报错也要保留；删掉只省一行配置，却少了一道检查。
- 绝不为了缩短配置文件而添加大范围忽略、降低严格程度或整类关闭规则。

`"type": "module"` 和 `noEmit` 说明了为什么单看命令行检查还不够：不比对生产构建产物或编辑器报错，这两项看上去都像多余配置。

## 记录 override

在 `DEVELOPMENT.md` 中列出每条 override，写明三项内容：配置项、保留理由、何时可以移除。配置文件本身保持零注释。按上述步骤评估后仍写不出理由的 override，直接删除。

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
rules = { "no-restricted-imports" = ["error", { paths = ["bun"], patterns = ["bun:*"] }] }
```

- `import/no-relative-packages` 禁止跨子包使用相对路径导入，防止绕过隔离安装的依赖边界。
- `no-restricted-imports` 禁止在与宿主无关的通用代码中导入 `"bun"` 和 `"bun:*"` 模块（注意：该规则无法拦截动态 `import()` 和 `require()`）。
- Bun 没有限制子包间依赖方向的内置选项；如需约束依赖流向，可编写简短脚本检查各包的 `package.json`。

## 运行检查

- `package.json` 中的脚本绝不命名为 `lint`、`fmt` 或 `check`，否则 `bun lint`、`bun fmt` 和 `bun check` 会执行同名脚本，而非内置工具。
- 已经存在同名脚本时，传入 `--no-script` 调用内置工具。
- 只要不影响代码生成工具，生成的文件也应纳入格式化而非忽略，以便用一条命令覆盖整个仓库。
- 在代码中只能针对单行关闭规则，并写明理由：`// eslint-disable-next-line <rule> -- <reason>`。
- Bun 不提供 Lint 与格式化的 language server，编辑器仍调用标准 TypeScript，因此 `tsconfig.json` 必须兼容标准 TypeScript。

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
