---
id: toolchain/databricks
lang: zh
version: 2
source-lang: en
status: active
digest: 90d061d2
---

# Databricks

## Apps 与 Jobs 的选择

对于数据和 AI 工作负载，优先选用 Databricks：用 Databricks Apps 托管和管理应用，用 Databricks Jobs 执行定时或自动任务。

## 默认工作时段

若项目要求应用只在工作时间运行，默认工作时段为：

```text
09:00 - 22:00 GMT+9
```

项目另有明确要求的除外。

## 部署文件

Databricks 部署 YAML 和相关部署配置统一放在：

```text
/deploy
```

部署配置应匹配当前支持的 Databricks Apps 部署模型，并与项目的环境要求保持一致。

## TypeScript 应用

Databricks 上的 TypeScript 应用与其他项目一样使用 Bun：包管理、运行时和检查都是如此。遵循 [TypeScript 工具链](../toolchain/typescript.md)。

- 在部署用的 `package.json` 中把 `bun` 列入 `dependencies`，版本与 `mise.toml` 保持一致。平台列出的预装工具中没有 Bun。
- 让 `build` 和 `start` 脚本调用 `bun`。平台在部署时运行 `build`；`app.yaml` 没有设置 `command` 时运行 `start`。
- 这两个脚本需要的包都放在 `dependencies` 中。设置了 `NODE_ENV=production` 时，平台会跳过 `devDependencies`。
- 部署用的 `package.json` 要固定精确版本，不要使用 `catalog:` 或 `workspace:`。平台的安装步骤不读取 `bun.lock`，间接依赖的版本在两次部署之间仍可能变化。

Databricks Apps 的文档（2026-12）没有提到 Bun，以上做法只在本地验证过。首次正式发布前，先部署一个试验应用，确认安装、构建和启动都正常。如果某个环节无法使用 Bun，应停下来询问用户，不要自行换用其他工具。

## 权限

在部署配置中可按需为同项目或同团队成员授予编辑权限，但不要把权限扩大到项目边界之外。

支撑 Databricks 工作负载的 Python 服务遵循 [Python API 技术栈](../libraries/python-api-stack.md)。
