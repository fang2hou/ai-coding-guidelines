---
id: toolchain/databricks
lang: ja
version: 3
source-lang: en
status: active
digest: df05fca5
---

# Databricks

## Apps と Jobs

データおよび AI ワークロードでは Databricks を優先する。アプリケーションのホスティングと管理には Databricks Apps、スケジュール実行や自動実行には Databricks Jobs を使う。

## デフォルトの稼働時間帯

アプリケーションを勤務時間内だけ稼働させるプロジェクトでは、デフォルトの稼働時間帯を次のとおりとする。

```text
09:00 - 22:00 GMT+9
```

プロジェクトに別の明示的な要件がある場合を除く。

## デプロイファイル

- `databricks.yml` は bundle のルートに、`app.yaml` はアプリのルートに置く。Databricks CLI とプラットフォームは、この場所にあるファイルを読み込む。
- Jobs、Apps とそのデプロイ先は、workspace で手動設定せず、Declarative Automation Bundles で記述する。

## Apps

Databricks のプロジェクトは、本ガイドラインの他の規約と異なる点があっても、プラットフォーム標準のツールチェーンとベストプラクティスに従う。

- TypeScript アプリ：[TypeScript による Databricks Apps 開発](../toolchain/databricks-apps.md)に従う。Bun ではなく Node.js 22 と pnpm を使う。
- Python アプリ：`pyproject.toml` と `uv.lock` をコミットし、優先して使われてしまう `requirements.txt` は追加しない。依存関係はすべて宣言する。プリインストール済みのライブラリは非推奨である。

## 権限

必要に応じて同じプロジェクトやチームのメンバーに編集権限を付与してよいが、プロジェクトの範囲外へ権限を広げないこと。

Databricks のワークロードを支える Python サービスは、[Python API スタック](../libraries/python-api-stack.md) に従う。
