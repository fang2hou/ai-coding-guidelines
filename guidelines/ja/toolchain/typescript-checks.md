---
id: toolchain/typescript-checks
lang: ja
version: 3
source-lang: en
status: active
digest: acb4e39e
---

# TypeScript のチェック

## 適用義務

新規の JavaScript / TypeScript プロジェクトでは、リント、フォーマット、型チェックに Bun の内蔵ツールを使う。Bun 未移行のプロジェクトは既存のチェックを維持し（[TypeScript ツールチェーン](../toolchain/typescript.md)を参照）、Databricks にデプロイするアプリは [TypeScript による Databricks Apps 開発](../toolchain/databricks-apps.md)に従う。

| チェック     | コマンド          | 修正             | 失敗する条件                                                      |
| ------------ | ----------------- | ---------------- | ----------------------------------------------------------------- |
| リント       | `bun lint`        | `bun lint --fix` | デフォルトではエラーのみ。`maxWarnings = 0` なら警告でも失敗する  |
| フォーマット | `bun fmt --check` | `bun fmt`        | フォーマットが異なるファイルがある                                |
| 型           | `bun check`       | なし             | ルートの `tsconfig.json` が対象とするプロジェクトに型エラーがある |

[品質ゲート](../toolchain/quality-gates.md)に従い、これらを mise タスクとして公開する。

## 設定の原則

デフォルトを標準とする。デフォルトと異なる設定はすべてオーバーライドであり、どのオーバーライドにも一文で説明できる理由が必要である。

- 最初はカスタムのルール、プラグイン、カテゴリーを一切追加しない。デフォルトで ESLint と typescript-eslint の推奨ルールが含まれており、依存関係に `react` があれば React Hooks のルールも自動で有効になる。
- フォーマットのオプションも初期状態のまま使う。スタイルの好みはオーバーライドの理由にならない。
- デフォルトと同じ値を明示的に設定しない。
- 過去プロジェクトやテンプレートの設定を流用しない。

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

`require-await` は型情報を使うルールに含まれており、Promise を返すインターフェースを満たすためだけに `async` を付けたメソッドも警告対象になる。こうしたメソッドが多いプロジェクトでは、このルールに限って無効化してよい。

## オーバーライドの要否を判断する

既存のオーバーライドも新規に追加したいものも、次の手順で要否を検証する。

1. 該当の設定を削除し、すべてのチェックを実行する。
2. チェックの通過だけで判断しない。ビルド出力やエディターの診断にだけ効く設定もあるため、本番ビルドの成果物を変更前と比較し、標準の `tsc` も一度実行して確認する。
3. その設定が本来防ぐはずの誤りを意図的に入れ、チェックで検出されることを確認する。
4. 設定を外してエラーが出ても、小さな修正で済みコードの質も損なわないなら、設定ではなくコード側を直す。
5. どうしても必要な場合のみオーバーライドを残し、対象ファイルを最小限に絞ったうえで理由を記録する。

設定を削る際は、次の 2 点に注意する。

- デフォルトより厳しい設定は、現時点でエラーが出なくても残す。削っても設定が 1 行減るだけで、チェックが 1 つ失われる。
- 設定を短くするために、広範囲の除外を加えたり、厳格さを下げたり、ルールのカテゴリーごと無効にしたりしてはならない。

チェックの通過だけでは判断できない代表例が `"type": "module"` と `noEmit` である。どちらも本番ビルドの比較やエディター上の診断を確認するまでは不要に見えてしまう。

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
rules = { "no-restricted-imports" = ["error", { paths = ["bun"], patterns = ["bun:*"] }] }
```

- `import/no-relative-packages` は、別パッケージのファイルを相対パスで直接インポートすることを禁止する。相対パスによる参照は分離インストールの境界をすり抜けてしまう。
- `no-restricted-imports` は、実行環境に依存しない汎用コードでの `"bun"` および `"bun:*"` のインポートを禁止する（動的な `import()` と `require()` は検出対象外）。
- パッケージ間の依存方向を制限する組み込み設定はないため、短いスクリプトで各 `package.json` を検査する。

## チェックの実行

- `package.json` のスクリプトに `lint`、`fmt`、`check` という名前を付けない。`bun lint`、`bun fmt`、`bun check` が内蔵ツールではなく同名のスクリプトを実行してしまう。
- 同名のスクリプトがすでにある場合は、`--no-script` を付けて内蔵ツールを呼び出す。
- コード生成ツールの動作に支障がなければ、生成ファイルも除外せずフォーマット対象に含める。1 コマンドでリポジトリ全体を整えられる。
- コード内でルールを無効にするのは 1 行単位に限り、理由を書く：`// eslint-disable-next-line <rule> -- <reason>`。
- Bun にはリントやフォーマット用の language server がなく、エディターは標準の TypeScript を参照する。そのため `tsconfig.json` は標準の TypeScript でも有効な状態に保つこと。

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
