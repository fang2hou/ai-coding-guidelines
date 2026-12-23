---
id: toolchain/databricks
lang: ja
version: 2
source-lang: en
status: active
digest: 9f9efdbb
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

Databricks のデプロイ YAML と関連するデプロイ設定は、次のディレクトリ以下に置く。

```text
/deploy
```

デプロイ設定は、現行の Databricks Apps デプロイモデルとプロジェクトの環境要件に合わせて保つこと。

## TypeScript アプリ

Databricks 上の TypeScript アプリでも、他のプロジェクトと同じく、パッケージ管理、ランタイム、チェックのすべてに Bun を使う。[TypeScript ツールチェーン](../toolchain/typescript.md)に従う。

- デプロイする `package.json` の `dependencies` に `bun` を加え、`mise.toml` と同じバージョンに固定する。プラットフォームが挙げるプリインストール済みツールに Bun は含まれていない。
- `build` と `start` のスクリプトから `bun` を呼び出す。プラットフォームはデプロイ時に `build` を実行し、`app.yaml` に `command` がなければ `start` を実行する。
- これらのスクリプトに必要なパッケージは、すべて `dependencies` に入れる。`NODE_ENV=production` を設定すると、プラットフォームは `devDependencies` を省略する。
- デプロイする `package.json` では正確なバージョンを固定し、`catalog:` と `workspace:` を使わない。プラットフォームのインストール処理は `bun.lock` を読まないため、間接的な依存関係のバージョンはデプロイごとに変わりうる。

Databricks Apps のドキュメント（2026-12）に Bun への言及はなく、この構成はローカルでしか検証していない。最初の正式リリースの前に試験用アプリをデプロイし、インストール、ビルド、起動を確認する。Bun で動かない段階があれば、別のツールに切り替えず、作業を止めてユーザーに確認する。

## 権限

必要に応じて同じプロジェクトやチームのメンバーに編集権限を付与してよいが、プロジェクトの範囲外へ権限を広げないこと。

Databricks のワークロードを支える Python サービスは、[Python API スタック](../libraries/python-api-stack.md) に従う。
