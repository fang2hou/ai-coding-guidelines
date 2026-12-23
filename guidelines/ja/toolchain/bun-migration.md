---
id: toolchain/bun-migration
lang: ja
version: 2
source-lang: en
status: active
digest: af7333ef
---

# Bun への移行

## 適用範囲

この文書は、既存プロジェクトを pnpm、oxlint、oxfmt、`tsc` から Bun へ移行する手順を示す。移行は 1 プロジェクトずつ段階的に進める。未移行のプロジェクトは独自の規約に従い、違反とはみなさない。

AI エージェントは、対象プロジェクトの移行についてユーザーの確認を得てから作業を始める。ユーザーが Bun を使いたい意向を示した場合（関連する skill の呼び出しや、プロンプトでの言及など）は、まず確認する。そうした意向がなければ、プロジェクトの既存ツールを使い続ける。

Databricks にデプロイするアプリは移行せず、[TypeScript による Databricks Apps 開発](../toolchain/databricks-apps.md)に従う。

始める前に [Bun だけでは足りない場合](../toolchain/typescript.md)を確認する。`tsc` やフレームワーク付属のチェッカーを残したまま、それ以外を移行してもよい。

## 原則

先にツールを替え、設定は後で変える。Bun は既存の oxlint と oxfmt の設定を読み込めるため、ルールを変える前に結果を比較できる。

パッケージマネージャーを替えても、ランタイムは変わらない。実行時に Node.js から Bun へ切り替えるかどうかは別の判断とし、個別にテストする。

## 手順

手順ごとにコミットし、個別に戻せるようにする。`@types/bun` を除き、最後の手順までは依存関係の追加や更新をしない。古いロックファイルがプロジェクトの実態と合わなくなり、元に戻す手段として使えなくなるためである。

1. **基準を作る。** 従来のチェックとテストがすべて通る状態から始め、本番ビルドのコピーを残す。
2. **Bun のバージョンを固定する。** `mise.toml` に書く。`pnpm-lock.yaml` は残し、`bun.lock` がまだないことを確認する。
3. **インストールする。** `bun pm migrate --dry-run` で事前に確認してから `bun install` を実行する。ロックファイルが変換され、workspace の設定がルートの `package.json` に移る。その diff とコマンドの出力を読み、`minimumReleaseAge` は手動で設定する。
4. **インストール構造を確認する。** `bun.lock` に `"configVersion": 1` があれば、workspace では分離インストールになる。ルートに `@types/bun` を追加する。
5. **コマンドを 1 つずつ切り替える。** 古い設定ファイルは残したまま、`bun lint`、`bun fmt`、`bun check` の順に進める。切り替えるたびに mise タスク、CI、フックも更新する。フォーマットによる変更は単独でコミットする。
6. **デフォルト設定に移る。** [TypeScript のチェック](../toolchain/typescript-checks.md)にあるオーバーライドの判断手順を通った設定だけを引き継ぎ、古い設定ファイルを削除する。ここから Bun のデフォルトルールが適用されるため、新しい指摘が出る。
7. **簡素化する。** パッケージごとの tsconfig を環境ごとの 1 ファイルにまとめ、重複したスクリプトを削除し、共通のバージョンを catalog に移す。
8. **片付ける。** `pnpm-lock.yaml`、`pnpm-workspace.yaml`、`packageManager` と `pnpm` のフィールド、古いツールを削除し、プロジェクトの文書を更新する。
9. **チェックが効くことを確かめる。** 本番ビルドをコピーと比較する。続いて、型エラー、放置した Promise、崩れたフォーマット、禁止されたインポートを 1 つずつ加え、それぞれ失敗することを確認する。

手順 8 より前なら、該当するコミットを取り消せば pnpm で動く状態に戻る。手順 8 の後は、先に片付けのコミットを取り消す。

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

- ロックファイルの変換に失敗すると、`bun install` は理由を表示し、`package.json` から解決し直す。固定していたバージョンが変わることがある。
- 最初のインストール後も `packageManager` と `pnpm-workspace.yaml` は残る。片付けの手順で削除する。
- `package.json` に `lint`、`fmt`、`check` という名前のスクリプトがあると、ツールの代わりにそれが実行され、古いリンターが動き続けることがある。スクリプト名を変えるか、`--no-script` を付ける。
- oxlint の設定ファイルがない場合、oxlint のデフォルトが適用されるのは `package.json` に `oxlint` がある間だけである。パッケージを削除するとルールが変わる。
- デフォルトの折り返し幅は oxfmt が 100 桁、`bun fmt` が 80 桁である。古い設定をやめると、大半のファイルが再フォーマットされる。
- `trustedDependencies` を定義すると、インストールスクリプトの実行を許可する Bun のデフォルトリストが置き換わる。`esbuild` などのパッケージが漏れていないか確認する。
- `bun check` は TypeScript 7.1 と同じ動作をする。古い `tsc` では出なかったエラーが出ることがあり、`baseUrl` など廃止されたオプションは受け付けない。

## 停止して報告する

次の場合は、回避策で進めず、作業を止めてユーザーに尋ねる。

- 開始時点で従来のチェックが通らない
- ロックファイルの変換に失敗した、または固定していたバージョンが変わった
- ルールの無効化、`tsconfig.json` の緩和、テストのスキップをしなければチェックが通らない
- 本番ビルドに説明できない差分がある
- 開始時に把握していなかった [Bun だけでは足りない場合](../toolchain/typescript.md)に該当した

## 複数のプロジェクト

まず小さなプロジェクトを 1 つ移行し、そこで得た知見を踏まえて次に進む。確認が取れたプロジェクトごとに、ブランチとプルリクエストを分ける。手順 1 から 5 は機械的な作業なので AI エージェントに向いている。手順 6 で残すオーバーライドと、ランタイムの変更は人がレビューする。

## 連携

- [TypeScript ツールチェーン](../toolchain/typescript.md)
- [TypeScript のチェック](../toolchain/typescript-checks.md)
- [mise](../toolchain/mise.md)
- [変更の規律](../practices/change-discipline.md)
