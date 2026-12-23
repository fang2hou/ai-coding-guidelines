---
id: toolchain/databricks-apps
lang: ja
version: 1
source-lang: en
status: active
digest: 5baa1d8a
---

# TypeScript による Databricks Apps 開発

## 適用義務

Databricks Apps にデプロイする TypeScript アプリは、本ガイドラインの他の規約と異なる点があっても、プラットフォーム標準のツールチェーンに従う。依存関係のインストール、ビルド、起動の手順はプラットフォーム側で規定されており、Databricks CLI、SDK、公式テンプレートもすべてその構成を前提としている。

この文書の対象は TypeScript アプリだけである。Apps と Jobs の使い分けと権限は [Databricks](../toolchain/databricks.md)、Python サービスは [Python API スタック](../libraries/python-api-stack.md)を参照。

## ツールチェーン

| 対象                     | 使うもの                                      | 理由                                                                                      |
| ------------------------ | --------------------------------------------- | ----------------------------------------------------------------------------------------- |
| スキャフォールド         | `databricks apps init`                        | `app.yaml` と `databricks.yml` を含む、最新の公式 AppKit プロジェクトを生成する           |
| フレームワーク           | AppKit（React、Vite、Express サーバー）       | 公式 SDK であり、認証とプラットフォームのリソースへのアクセスを担う                       |
| ランタイム               | Node.js 22                                    | プラットフォームが提供する唯一の Node.js バージョンである                                 |
| パッケージマネージャー   | pnpm                                          | テンプレートのデフォルトであり、プラットフォームは `--frozen-lockfile` でインストールする |
| リント、フォーマット、型 | テンプレート付属の oxlint、Prettier、`tsc -b` | AppKit 向けに設定済みで、Databricks CLI もこれらのパッケージスクリプトを呼び出す          |
| テスト                   | テンプレート付属の Vitest                     | `databricks apps validate` が `test` スクリプトを実行する                                 |
| ツールのバージョン       | mise                                          | Node.js 22、pnpm、Databricks CLI をローカルと CI で同じバージョンに固定する               |

これらのプロジェクトに Bun を導入しない。

- プラットフォームと Databricks CLI が対応するのは npm と pnpm のみであり、CLI は警告を出して `bun.lock` を無視する。
- `pnpm-lock.yaml` と別に `bun.lock` を置いても、実際のデプロイでは使われない依存バージョンを記録するだけになる。
- `bun lint` はテンプレートの `lint` スクリプトを呼び出すだけであり、`bun check` も検証フローで実行される `tsc -b` と重複する。

AppKit のサーバーは Express を基盤としているため、ここでは Express の使用を認める。UI を持たず AppKit の恩恵がない純粋な API サービスでは、Node.js 22 上で `@hono/node-server` 経由の Hono を使う（[TypeScript バックエンド](../libraries/typescript-backend.md)を参照）。

## プロジェクト構成

`databricks apps init` が生成する構成を維持する。

```text
app.yaml               start command, environment, health check
databricks.yml         app resource, permissions, deployment targets
appkit.plugins.json    generated plugin manifest; commit it
package.json
pnpm-lock.yaml
client/                React app
server/                AppKit server
config/queries/        SQL files, when the app runs queries
```

- `app.yaml`、`package.json`、ロックファイルはアプリのルートディレクトリに置く。プラットフォームは、デプロイ対象のディレクトリの外にあるファイルを読めない。
- 他のプロジェクトと同じリポジトリに置く場合は、アプリ専用のディレクトリと専用の `pnpm-lock.yaml` を用意し、Bun の workspace には含めない。
- `node_modules/`、`.env`、ビルド成果物は `.gitignore` に入れる。10 MB を超えるファイルが 1 つでもあると、デプロイは失敗する。

生成直後のファイルはテンプレート付属のフォーマットチェックに通らないため、スキャフォールド後に一度 `pnpm run format:fix` を実行する。公式のエージェントスキルは `databricks aitools install` で導入する。

## 再現可能なインストール

- コミットするロックファイルは 1 種類に絞る。npm と pnpm のロックファイルが共存すると、プラットフォームは pnpm を使う一方、CLI は `packageManager` の指定がない限り npm を使うため、検証時とデプロイ時で依存バージョンが食い違う恐れがある。
- `packageManager` フィールドを残し、`mise.toml` でも同じバージョンの pnpm を固定する。
- `mise.toml` で Node.js 22 を固定し、`@types/node` も 22 にする。ここでは Active LTS ラインに追従しない。
- 依存関係を変更したら必ず `pnpm install` を実行する。ロックファイルが `package.json` と一致しないと、ビルドは失敗する。
- `app.yaml` に `NODE_ENV=production` を設定しない。設定するとビルドツールを含む `devDependencies` のインストールがスキップされてしまう。実行時の `NODE_ENV` はテンプレートの `start` スクリプト側で設定される。
- npm を使う場合、プラットフォームが実行するのは `npm ci` ではなく `npm install` である。npm を使い続けるのは、既存の npm アプリに限る。

AppKit 0.117.0 と pnpm 11.0.8 の組み合わせには既知の問題がある。同じ pnpm ストアから改めてクリーンインストールすると、AppKit に同梱されたパッケージが欠け、ビルドが `ERR_MODULE_NOT_FOUND` で失敗することがある。発生した場合は `pnpm-workspace.yaml` に `sideEffectsCache: false` を設定し、新しいバージョンで正常にインストールできるようになるまでオーバーライドとして記録しておく。

## ビルドと起動

デプロイ時、プラットフォームは依存関係をインストールして `build` スクリプトを実行した後、`app.yaml` に指定されたコマンドでアプリを起動する。

```yaml
command: ["pnpm", "run", "start"]
health_check:
  path: /health
```

- `command` は必ず明示する。pnpm アプリにはデフォルトの起動コマンドがなく、値はシェル文字列ではなく配列形式で記述する必要がある。
- ヘルスチェックは外さない。未設定の場合、プロセス起動から 2 秒後にデプロイ成功と判定されてしまう。
- `0.0.0.0` と `DATABRICKS_APP_PORT` のポートで待ち受ける。アプリ内で TLS を扱わない。
- `SIGTERM` を受けてから 15 秒以内に終了する。
- ローカルのファイルシステムに状態を保持しない。デプロイのたびに消去されるため、永続化には Lakebase、Unity Catalog の volume、またはテーブルを使う。
- ログは stdout と stderr に出力する。
- 重い処理は SQL warehouse、Lakeflow Jobs、Model Serving に任せる。

## ローカル開発

1. OAuth を使う `databricks auth login` でサインインする。個人用アクセストークンは使わない。
2. ローカル用の値は `.env` に書き、コミットするのは `.env.example` だけにする。
3. `pnpm run dev` を実行する。
4. プラットフォームが付与するヘッダーにアプリが依存する場合は、`databricks apps run-local` を使う。

ローカルでは、アプリは service principal ではなく開発者自身の権限で動く。権限の確認は、デプロイ済みの開発用アプリで行う。

## チェック

Databricks CLI はパッケージスクリプトを名前で呼び出すため、`package.json` に `typegen`、`lint:ast-grep`、`typecheck`、`build`、`test` を残す。mise タスクからこれらのスクリプトを呼び出す。

```toml
[tasks.check]
run = [
  "pnpm run lint",
  "pnpm run format",
  "databricks apps validate",
]
```

- `databricks apps validate` は、型の生成、AST チェック、型チェック、ビルド、テストを実行する。ヘルプにはリントの記載があるが、`lint` と `format` のスクリプトは実行しない。
- `databricks apps deploy` は同じ検証を行うが、デフォルトではテストを省略する。先に `mise run check` を実行する。
- 生成されたクエリの型定義ファイルはコミットしておく。SQL warehouse に接続できない環境でも、コミット済みの型定義へフォールバックしてビルドを通せる。

## 認可とリソース

- デフォルトではアプリ専用の service principal を使う。認証情報は自動で注入され、AppKit と Databricks SDK は設定なしで読み取る。
- ユーザー認可は、結果に各ユーザーの権限を反映しなければならない場合にだけ使う。`user_api_scopes` で要求する scope は最小限にし、転送されたトークンを決してログに残さない。
- すべてのリソースを `databricks.yml` で宣言し、`app.yaml` から `valueFrom` を使って名前で参照する。ID をハードコードしない。
- シークレットは secret scope に保存し、`value` ではなく必ず `valueFrom` で渡す。
- 利用者には `CAN USE` を付与し、`CAN MANAGE` は保守担当者に限る。

## デプロイと CI

- Declarative Automation Bundles を使い、アプリとデプロイ先を `databricks.yml` に記述する。開発と本番では別の workspace を使う。
- 開発中は、プロジェクトのディレクトリで `databricks apps deploy` を実行する。
- 本番は `git_repository` と `git_source` で Git からデプロイし、すべてのバージョンをコミットに対応させる。ロールバックでは以前のコミットかタグを再デプロイする。
- GitHub Actions では、シークレットを保存せず、workload identity federation（`DATABRICKS_AUTH_TYPE: github-oidc`）で service principal として認証する。
- `databricks bundle deploy` の後は必ず `databricks bundle run <app>` を実行し、状態が `RUNNING` になるまで `databricks apps get` で確認を繰り返す。deploy コマンドだけでは、古いコードが動き続けることがある。
- デプロイ前のテストや承認が不要なら、ワークフローの代わりにプラットフォームの Git 自動デプロイを使ってよい。

## 検証した範囲

2026-12 に Databricks CLI 1.33.0、AppKit 0.117.0、Node.js 22、pnpm 11.0.8 を用い、スキャフォールド、依存関係のインストール、ビルド、検証、および複数ロックファイル時の CLI の選択挙動をローカルで確認した。実 workspace へのデプロイは未実施のため、アプリの起動、認可、CI ワークフローの記述は公式ドキュメントのみに基づいている。最初の正式リリース前に試験デプロイで一連の動作を確認すること。

## 参照元

2026-12-23 時点の参照資料：

- [依存関係の管理](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/dependencies)、[実行環境](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/system-env)、[デプロイ](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/deploy)
- [ベストプラクティス](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/best-practices)、[app.yaml](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/app-runtime)、[認可](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/auth)
- [GitHub Actions による CI/CD](https://docs.databricks.com/aws/en/dev-tools/databricks-apps/cicd-github-actions)
- [アプリ開発](https://developers.databricks.com/docs/apps/development)、[AppKit](https://developers.databricks.com/docs/appkit/v0)
- [AppKit のソースとテンプレート](https://github.com/databricks/appkit)、[Databricks CLI のソース](https://github.com/databricks/cli)

## 連携

- [Databricks](../toolchain/databricks.md)
- [TypeScript ツールチェーン](../toolchain/typescript.md)
- [TypeScript バックエンド](../libraries/typescript-backend.md)
- [品質ゲート](../toolchain/quality-gates.md)
- [GitHub Actions](../toolchain/github-actions.md)
