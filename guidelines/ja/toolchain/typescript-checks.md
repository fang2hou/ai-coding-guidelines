---
id: toolchain/typescript-checks
lang: ja
version: 2
source-lang: en
status: active
digest: ce2d5274
---

# TypeScript のチェック

## 適用義務

新規の JavaScript / TypeScript プロジェクトでは、リント、フォーマット、型チェックに Bun の内蔵ツールを使う。Bun に移行していないプロジェクトは独自のチェックを維持する。[TypeScript ツールチェーン](../toolchain/typescript.md)を参照。Databricks にデプロイするアプリでは、[TypeScript による Databricks Apps 開発](../toolchain/databricks-apps.md)のチェックを使う。

| チェック     | コマンド          | 修正             | 失敗する条件                                                      |
| ------------ | ----------------- | ---------------- | ----------------------------------------------------------------- |
| リント       | `bun lint`        | `bun lint --fix` | デフォルトではエラーのみ。`maxWarnings = 0` なら警告でも失敗する  |
| フォーマット | `bun fmt --check` | `bun fmt`        | フォーマットが異なるファイルがある                                |
| 型           | `bun check`       | なし             | ルートの `tsconfig.json` が対象とするプロジェクトに型エラーがある |

[品質ゲート](../toolchain/quality-gates.md)の説明に従い、mise タスクとして公開する。

## 設定の原則

デフォルトを標準とする。デフォルトと異なる設定はすべてオーバーライドであり、どのオーバーライドにも一文で説明できる理由が必要である。

- ルール、プラグイン、カテゴリーを何も追加しない状態から始める。デフォルトには ESLint と typescript-eslint の推奨ルールが含まれ、依存関係に `react` があれば React hooks のルールも加わる。
- フォーマットのオプションも設定しない状態から始める。スタイルの好みはオーバーライドの理由にならない。
- オプションにデフォルトと同じ値を設定しない。
- 古いプロジェクトやテンプレートの設定をコピーしない。

## 標準設定

すべての新規プロジェクトの `bunfig.toml`：

```toml
[install]
minimumReleaseAge = "1d"

[lint]
typeAware = true
maxWarnings = 0
```

| 設定                | 理由                                                        |
| ------------------- | ----------------------------------------------------------- |
| `minimumReleaseAge` | 公開直後のパッケージバージョンを避ける                      |
| `typeAware`         | `await` されていない Promise は型情報がなければ検出できない |
| `maxWarnings = 0`   | 設定しないと、未使用変数などの警告があってもチェックが通る  |

`require-await` は型情報を使うルールの一つで、Promise を返すインターフェースに合わせるためだけに `async` としたメソッドも報告する。該当するメソッドが多いプロジェクトでは、このルールだけを無効にしてよい。

## オーバーライドの要否を判断する

既存のものも新しく提案するものも、次の手順で判断する。

1. 削除して、すべてのチェックを実行する。
2. チェックが通っただけで終わりにしない。別の場所で効いている設定もあるため、本番ビルドを以前のものと比較し、エディターへの影響を確かめるために標準の `tsc` を一度実行する。
3. その設定が防ぐはずの誤りをわざと加え、いずれかのチェックが失敗することを確かめる。
4. 問題が起きた場合、修正が小さくコードが悪くならないなら、コードを直す。
5. それ以外の場合はオーバーライドを残し、対象ファイルを最小限に絞って理由を記録する。

削除には次の 2 つの制限がある。

- デフォルトより厳しいオプションは、現時点で何も失敗しなくても残す。削除しても 1 行減るだけで、チェックが 1 つ失われる。
- 設定を短くするために、広範囲の除外を加えたり、厳格さを下げたり、ルールのカテゴリーごと無効にしたりしてはならない。

チェックが通るだけでは不十分なことは、`"type": "module"` と `noEmit` の例から分かる。どちらも、本番ビルドやエディターで比較するまでは不要に見える。

## オーバーライドを記録する

すべてのオーバーライドを `DEVELOPMENT.md` に列挙し、設定、理由、削除できる条件の 3 点を書く。設定ファイルにはコメントを書かない。上記の手順を経ても理由を書けないオーバーライドは削除する。

「標準設定」に挙げた設定は本文書で説明しているため、プロジェクト側での記録は不要である。

## フレームワークごとの追加設定

該当するフレームワークを使うプロジェクトでだけ追加する。

### Tailwind CSS

クラス名の並べ替えは `bun fmt` に任せ、同じ目的のリントプラグインを追加しない。並べ替えはデフォルトでは無効である。プロジェクトの `@theme` トークンを宣言した CSS ファイルを指定する。指定しないと、独自トークンに基づくクラスが未知のクラスとして並べ替えられる。

```toml
[fmt.sortTailwindcss]
stylesheet = "./src/styles.css"
```

### Playwright

`eslint-plugin-playwright` は E2E のファイルにだけ適用する。ネットワークのアイドル待ちや固定時間の待機は、テストが不安定になるよくある原因だが、Bun には対応する内蔵ルールがない。

```toml
[lint]
typeAware = true
maxWarnings = 0
plugins = ["eslint-plugin-playwright"]

[[lint.overrides]]
files = ["e2e/**"]
rules = { "playwright/no-networkidle" = "error", "playwright/no-wait-for-timeout" = "error" }
```

このプラグインのルールは JavaScript で実行されるため、内蔵ルールより遅い。上記の設定はバージョン 2.12.3 で確認した。ほかの npm プラグインは、採用する前にテストすること。

### Vue、Svelte、Astro

`bun fmt` は `.vue` と `.svelte` をフォーマットできるが、`bun lint` の対象は JavaScript と TypeScript のファイルだけである。型チェックには `svelte-check` などフレームワーク付属のチェッカーを残し、`typecheck` タスクで `bun check` と併せて実行する。

## Monorepo の境界

分離インストールにより、宣言していない依存関係のインポートはすでに防がれている。残る抜け道は次の 2 つのルールで塞ぐ。

```toml
[lint.rules]
"import/no-relative-packages" = "error"

[[lint.overrides]]
files = ["packages/**"]
rules = { "no-restricted-imports" = ["error", "bun"] }
```

- `import/no-relative-packages` は、相対パスで別のパッケージに入ることを禁止する。この書き方はインストール構造による制限をすり抜ける。
- `no-restricted-imports` は、実行環境に依存してはならないコードでの `import "bun"` を禁止する。`import()` と `require()` は検出できない。
- パッケージ間の依存方向を制限するには、短いスクリプトで各 `package.json` を検査する。対応する内蔵設定は見つかっていない。

## チェックの実行

- `package.json` のスクリプトに `lint`、`fmt`、`check` という名前を付けない。`bun lint`、`bun fmt`、`bun check` がツールではなく同名のスクリプトを実行してしまう。
- 同名のスクリプトがすでにある場合は、`--no-script` を付けてツールを呼び出す。
- 生成ツールに支障がなければ、生成ファイルも除外せずにフォーマットする。1 つのコマンドでリポジトリ全体を扱える。
- コード内でルールを無効にするのは 1 行単位に限り、理由を書く：`// eslint-disable-next-line <rule> -- <reason>`。
- Bun にはリントとフォーマット用の language server がない。エディターは独自の TypeScript を使うため、`tsconfig.json` は標準の TypeScript でも有効な状態に保つ。

### 採用しない代替案

新規プロジェクトでは次のツールを使わない。

- ESLint と oxlint。`bun lint` を使う
- Prettier と oxfmt。`bun fmt` を使う
- Biome

テンプレートが生成したというだけの理由で残してはならない。

## 連携

- [TypeScript ツールチェーン](../toolchain/typescript.md)
- [Bun への移行](../toolchain/bun-migration.md)
- [品質ゲート](../toolchain/quality-gates.md)
- [テスト戦略](../practices/testing.md)
