---
id: libraries/frontend-framework
lang: zh
version: 2
source-lang: en
status: active
digest: faeffb98
---

# 前端框架：Vite 与 Next.js

## 结论

首选——Vite 是默认前端框架；只有项目确实需要全栈 React 能力时才选择 Next.js。

决策规则：

- 默认使用 Vite。
- 只有项目确实需要全栈 React 应用时，才使用 Next.js。
- 禁止仅因为 Next.js 功能比 Vite 多而选择它。
- 只要 Next.js 带来的额外复杂度没有实际价值，就选 Vite。

## 适用场景

### Vite

- 构建纯前端或单页应用，无需全栈框架。
- 不需要服务端渲染（SSR）和框架托管的服务端路由。

### Next.js

- 项目需要具备服务端渲染、服务端路由或一体化数据获取的全栈 React 应用。

## 不适用场景

### Vite

- 项目确实需要服务端渲染或一体化全栈 React 能力。

### Next.js

- 唯一理由只是 Next.js 功能比 Vite 多。
- Next.js 的额外复杂度对项目没有价值——此时应使用 Vite。

## 优势

### Vite

- 配置极简，开发服务器速度快。
- 涉及的概念较少，框架强加的约束也少。

### Next.js

- 内置全栈 React 能力：服务端渲染、路由和数据获取。
- 当这些能力确实必要时，一个框架即可满足需求。

## 代价

### Vite

- 不是全栈框架；服务端能力需要另行添加。
- 升级 Vite 时必须检查插件兼容性。

### Next.js

- 在架构、约定和运维层面都比 Vite 更复杂。
- 大版本升级时需要审查相关插件与集成的兼容性。

## 版本策略

### Vite

- 新项目优先使用最新稳定版 Vite。
- Vite 插件优先使用最新兼容版本。
- 升级 Vite 时检查插件兼容性。
- 没有具体的兼容性理由，不要让项目停留在过时版本上。

### Next.js

- 新项目优先使用最新稳定版 Next.js。
- 相关插件与集成优先使用最新兼容版本。
- 大版本升级时审查兼容性。

## 使用规则

- 前端应用默认使用 Vite。
- 只有项目确实需要全栈 React 能力时才使用 Next.js；切勿因为它体量更大、功能更多就盲目选用。

## 联动

- [TypeScript 工具链](../toolchain/typescript.md)——搭配：无论选用哪种框架，均适用 Bun 工具链；保留框架自带的打包器并通过 `bun --bun` 运行。
