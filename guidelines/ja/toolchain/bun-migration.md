---
id: toolchain/bun-migration
lang: ja
version: 2
source-lang: en
status: active
digest: d3b8d405
---

# Bun への移行

## 適用範囲

本文書では、既存プロジェクトを pnpm、oxlint、oxfmt、`tsc` から Bun へ移行する手順を定める。移行は 1 プロジェクトずつ段階的に進める。未移行のプロジェクトは既存の規約に従えばよく、違反にはならない。

AI エージェントは、対象プロジェクトごとにユーザーの明示的な確認を得てから移行を始めること。関連 skill の呼び出しやプロンプトでの言及など、Bun を使いたい意向が見られた場合でもまず確認を取り、意向が示されていなければ既存ツールをそのまま使い続ける。

Databricks にデプロイするアプリは移行せず、[TypeScript による Databricks Apps 開発](../toolchain/databricks-apps.md)に従う。

着手前に [Bun だけでは足りない場合](../toolchain/typescript.md)を確認する。`tsc` やフレームワーク付属の型チェッカーを残しつつ、残りのツールチェーンだけを移行してもよい。

## 原則

先にツールを切り替え、設定の変更は後に回す。Bun は既存の oxlint と oxfmt の設定をそのまま読み込めるため、ルールを変える前に結果を比較できる。

パッケージマネージャーを替えても、ランタイムは変わらない。実行環境を Node.js から Bun へ切り替えるかどうかは別の判断とし、個別にテストする。

## 手順

各手順の完了ごとにコミットし、段階的にロールバックできるようにしておく。`@types/bun` を除き、移行が完了するまで依存関係の追加や更新は行わない。途中で変更すると `pnpm-lock.yaml` が実態と乖離し、切り戻せなくなるためである。

1. **ベースラインを作る。** 既存のチェックとテストがすべて通るクリーンな状態から始め、比較用に現在の本番ビルド成果物を退避しておく。
2. **Bun のバージョンを固定する。** `mise.toml` にバージョンを記載する。`pnpm-lock.yaml` はそのまま残し、`bun.lock` がまだ存在しないことを確認する。
3. **依存関係をインストールする。** `bun pm migrate --dry-run` で事前確認したうえで `bun install` を実行し、ロックファイルの変換とルート `package.json` への workspace 設定の移行を行う。生成された diff とコマンド出力を確認し、`bunfig.toml` に `minimumReleaseAge` を手動で設定する。
4. **インストール構造を確認する。** `bun.lock` に `"configVersion": 1` が含まれていることを確認する（workspace が分離インストールになる）。あわせてルートに `@types/bun` を追加する。
5. **チェックコマンドを 1 つずつ切り替える。** 既存の設定ファイルを残したまま、`bun lint`、`bun fmt`、`bun check` の順に移行し、その都度 mise タスク、CI、フックを更新する。フォーマット差分は単独でコミットする。
6. **デフォルト設定へ移行する。** [TypeScript のチェック](../toolchain/typescript-checks.md)の判断手順を満たしたオーバーライドだけを引き継ぎ、旧設定ファイルを削除する。ここから Bun のデフォルトルールが有効になるため、新たな指摘が出ることがある。
7. **設定を簡素化する。** パッケージ単位の `tsconfig` を実行環境単位に統合し、重複スクリプトを削除して、共通の依存バージョンをルートの `catalog` に集約する。
8. **旧環境をクリーンアップする。** `pnpm-lock.yaml`、`pnpm-workspace.yaml`、`package.json` の `packageManager` および `pnpm` フィールド、旧ツール群を削除し、プロジェクトドキュメントを更新する。
9. **品質ゲートの動作を検証する。** 本番ビルドの成果物を手順 1 のベースラインと比較する。続いて、型エラー、未 `await` の Promise、フォーマット崩れ、禁止されたインポートを 1 つずつ試し、それぞれ検査で失敗することを確認する。

手順 7 までであれば、移行コミットを取り消すだけで pnpm 環境に復旧できる。手順 8 のコミット後は、先にクリーンアップのコミットを取り消すこと。

## コマンドの対応

| 移行前                                       | 移行後                                                          |
| -------------------------------------------- | --------------------------------------------------------------- |
| `pnpm install --frozen-lockfile`             | `bun install --frozen-lockfile`                                 |
| `pnpm add -D <package>`                      | `bun add -d <package>`                                          |
| `pnpm dlx <package>`                         | `bunx <package>`                                                |
| `pnpm --filter <name> <script>`              | `bun --filter <name> <script>`                                  |
| `pnpm-workspace.yaml` のパッケージと catalog | ルートの `package.json` の `workspaces`（インストール時に移動） |
| `onlyBuiltDependencies`                      | `trustedDependencies`（インストール時に移動）                   |
| 分単位の `minimumReleaseAge`                 | `bunfig.toml` の `install.minimumReleaseAge`（手動で設定）      |
| `oxlint`、`.oxlintrc.json`                   | `bun lint`、`bunfig.toml` の `[lint]`                           |
| `oxlint-tsgolint`                            | `[lint]` の `typeAware = true`                                  |
| `oxfmt`、`.oxfmtrc.json`                     | `bun fmt`、`bunfig.toml` の `[fmt]`                             |
| `tsc --noEmit`                               | `bun check`                                                     |
| `tsc -b`                                     | `bun check -b`。ルートが references だけなら `bun check`        |
| `lint-staged`                                | `bun lint --staged --fix` と `bun fmt --staged`                 |

## 注意点

- ロックファイルの変換に失敗すると、`bun install` は理由を表示して `package.json` から再解決するため、固定していたバージョンが変わることがある。
- 初回インストール後も `packageManager` フィールドと `pnpm-workspace.yaml` は残るため、クリーンアップ手順で削除する。
- `package.json` に `lint`、`fmt`、`check` という名前のスクリプトが残っていると、Bun の内蔵ツールではなくそのスクリプトが呼ばれ、旧ツールが動き続けてしまう。スクリプト名を変更するか、`--no-script` を指定する。
- `.oxlintrc.json` がないプロジェクトでは、`package.json` に `oxlint` が残っている間だけ oxlint のデフォルトルールが適用され、パッケージを削除した時点で有効なルールセットが切り替わる。
- デフォルトの折り返し幅は oxfmt が 100 桁、`bun fmt` が 80 桁である。旧設定を削除すると、大半のファイルが再フォーマットされる。
- `trustedDependencies` を定義すると、インストールスクリプトの実行を許可する Bun のデフォルトリストが上書きされる。`esbuild` などのパッケージが漏れていないか確認する。
- `bun check` は TypeScript 7.1 相当の動作となるため、古い `tsc` では出なかったエラーが報告されることがあり、`baseUrl` など廃止されたオプションも受け付けない。

## 停止して報告する

次の場合は、回避策で進めず作業を止めてユーザーに確認する。

- 移行開始前の時点で既存のチェックが通らない
- ロックファイルの変換に失敗した、または固定していたバージョンが変わった
- ルールの無効化、`tsconfig.json` の緩和、テストのスキップをしなければチェックが通らない
- 本番ビルドに説明できない差分がある
- 事前に想定していなかった [Bun だけでは足りない場合](../toolchain/typescript.md)のケースに該当することが判明した

## 複数のプロジェクト

まず小さなプロジェクトを 1 つ移行し、そこで得た知見を踏まえて次に進む。確認が取れたプロジェクトごとに、ブランチとプルリクエストを分ける。手順 1〜5 は機械的な作業なので AI エージェントに向いているが、手順 6 で残すオーバーライドとランタイムの切り替えは人間がレビューする。

## 連携

- [TypeScript ツールチェーン](../toolchain/typescript.md)
- [TypeScript のチェック](../toolchain/typescript-checks.md)
- [mise](../toolchain/mise.md)
- [変更の規律](../practices/change-discipline.md)
