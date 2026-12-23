---
id: toolchain/databricks
lang: zh
version: 3
source-lang: en
status: active
digest: 67ba8d09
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

- `databricks.yml` 放在 bundle 的根目录，`app.yaml` 放在应用的根目录。Databricks CLI 和平台都在这些位置查找它们。
- 用 Declarative Automation Bundles 描述 Jobs、Apps 及其部署目标，不要在 workspace 中手动配置。

## Apps

Databricks 项目遵循平台自己的工具链和最佳实践，即使它们与本指南的其他部分不同。

- TypeScript 应用：遵循[使用 TypeScript 开发 Databricks Apps](../toolchain/databricks-apps.md)，使用 Node.js 22 和 pnpm，不使用 Bun。
- Python 应用：提交 `pyproject.toml` 和 `uv.lock`，不要添加 `requirements.txt`，否则它会优先生效。声明全部依赖；平台预装的库已弃用。

## 权限

在部署配置中可按需为同项目或同团队成员授予编辑权限，但不要把权限扩大到项目边界之外。

支撑 Databricks 工作负载的 Python 服务遵循 [Python API 技术栈](../libraries/python-api-stack.md)。
