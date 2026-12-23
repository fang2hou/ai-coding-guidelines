---
id: libraries/tailwindcss
lang: zh
version: 5
source-lang: en
status: active
digest: f6e3baad
---

# Tailwind CSS

## 结论

视情况采用——项目已在用 Tailwind，或组件套件依赖 Tailwind 时才使用。新的样式开发默认使用原生 CSS。

## 适用场景

- 项目已在使用 Tailwind CSS。
- 所选组件套件依赖 Tailwind（如 DaisyUI），或用户明确要求使用。

## 不适用场景

- 新的 UI 工作没有 Tailwind 需求——用原生 CSS 完成样式：自定义属性、嵌套、`:has()`、容器查询、`light-dark()`。
- 用户明确要求使用其他 CSS 框架或项目特有的样式架构——以用户要求为准。

## 优势

- 工具类（utility class）让样式直接写在标记旁，避免自定义样式表不断膨胀。
- 在 React 生态中应用广泛。
- 每个大版本都可以在一处配置主题和设计令牌。

## 代价

- 工具类写在标记里显得冗长，组件内部容易杂乱。
- 不同大版本的约定和配置模型彼此不兼容；混用会导致配置和实现逐渐偏离。

## 版本策略

- 新项目优先使用最新稳定版 Tailwind CSS。
- 不要因为旧教程、旧模板或旧代码片段使用旧版本，就自动降级 Tailwind。
- 用户明确要求使用其他 Tailwind 版本时，以用户要求为准。

## 使用规则

- 默认使用原生 CSS；没有明确需求时，不要在尚未使用 Tailwind 的项目中引入它。
- 遵循项目所用 Tailwind 大版本的约定与配置模型，切勿混用不同大版本的写法。

### 类名 Lint 与排序工具互操作

- `bun fmt` 支持按 Tailwind 官方顺序排列类名；启用该选项并将其指向声明 `@theme` 的 CSS 文件，写法见 [TypeScript 检查](../toolchain/typescript-checks.md)。
- 不要再添加检查同一顺序的 Lint 插件。
- 尚未迁移到 Bun 的项目保留现有的类名排序配置。

## 联动

- [圆角](../practices/corner-radius.md)——通用：使用 Tailwind 时，把圆角档位定义为 Tailwind 主题令牌。
