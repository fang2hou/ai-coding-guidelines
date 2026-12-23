---
id: libraries/typescript-backend
lang: zh
version: 5
source-lang: en
status: active
digest: db97d792
---

# TypeScript 后端技术栈

## 结论

首选——TypeScript 后端服务使用 Hono。默认运行时为 Bun；Web 标准 API 使服务可移植到 Cloudflare Workers、Node.js 等其他运行时。

## 适用场景

- 构建 TypeScript API 或后端服务。

## 不适用场景

- 服务达到采用 Python 的必要性标准——改用 [Python API 技术栈](../libraries/python-api-stack.md)。
- 交付物是纯前端——框架选型见 [前端框架：Vite 与 Next.js](../libraries/frontend-framework.md)。

## 优势

- Hono：支持多运行时——同一份代码可在 Bun、Node.js、Cloudflare Workers 和 Deno 上运行。这是核心优势：同一套框架和代码库即可兼顾默认的 Bun 运行时与边缘部署。
- Hono：基于 Web 标准的 `Request`/`Response`；核心精简，中间件集合实用。
- Hono：类型化 RPC 客户端（`hono/client`）使路由契约端到端保持类型安全。

## 代价

- Hono 的内置功能比大型框架少；开发完整应用时，需要自行组合更多组件。
- 一个服务只用一个框架：不要按运行时拆分后端模式，也不要在 Hono 服务中混用第二个后端框架。

## 版本策略

- 使用 Hono 最新的稳定主版本；没有具体的兼容性理由，不要让服务停留在旧主版本。
- 通过 mise 固定 Bun，并使用最新稳定版。

## 使用规则

### 边界处校验

- 在传输边界完成校验：挂载 Hono 的 validator 中间件，让 handler 接收的值都已通过校验并带有类型。
- 核心层不重复校验传输层关注的问题。

### handler 保持轻量，核心层框架无关

- handler 是轻量适配器：在边界处把框架请求转换为带类型的普通值，再调用核心层；核心模块不 import Hono。
- 这与 [Go API 技术栈](../libraries/go-api-stack.md) 的分层规则一致：核心层只依赖带类型的普通输入和 Web 标准 API，绝不依赖 Web 框架。

### Web 标准 API

- 优先使用 Web 标准 API（`Request`/`Response`、`fetch`、`URL`、streams），而不是各运行时专用的等价 API，这样核心层就能在 Bun、Node.js 与 Workers 之间移植。

### 路由端到端类型安全

- 让路由端到端保持类型安全，客户端推断使用 Hono 的 RPC 客户端（`hono/client`）。不要把路由契约降级为无类型的 fetch 封装。

### 中间件

- 中间件只存在于传输层；核心模块不依赖中间件。

### 部署默认值

- 个人项目部署到 Cloudflare Workers：Hono 对 Workers 提供一流支持，核心层只使用 Web 标准 API，因此同一服务也能在本地 Bun 上运行。
- 工作项目部署到 Databricks Apps，遵循[使用 TypeScript 开发 Databricks Apps](../toolchain/databricks-apps.md)，在 Node.js 22 上使用 AppKit。由于 AppKit 基于 Express 构建，禁用 Express 的规则不适用于 AppKit 应用。
- 在 Databricks 上，不需要 AppKit 的 API 服务可在 Node.js 22 上通过 `@hono/node-server` 运行 Hono。
- 数据与 AI 密集型的 Databricks 工作负载仍归 [Python API 技术栈](../libraries/python-api-stack.md)管辖；只有引入 TypeScript 服务确有明确收益时才额外添加。

## 联动

### 内部联动

- Hono + Bun——TypeScript 服务的默认组合；同一份 Hono 代码也可部署到个人项目的 Cloudflare Workers。

### 相关指南

- [TypeScript 工具链](../toolchain/typescript.md)——搭配：Bun 配置、检查和 tsconfig 基线对后端服务同样适用。
- [Databricks](../toolchain/databricks.md)——工作项目的部署目标：选择 Apps 还是 Jobs、工作时间窗与部署文件。
- [测试策略](../practices/testing.md)——框架无关的核心层使用普通单元测试；HTTP 关注点由轻量适配器测试覆盖。
- [质量门禁](../toolchain/quality-gates.md)——同一套检查：prek 与 CI 运行相同的 Lint 和格式化配置。

## 不采用的替代方案

- Express：回调时代的 API、薄弱的 TypeScript 类型推断和停滞的中间件模型。即使模板或托管平台默认使用它，也不要用它搭建新服务。
