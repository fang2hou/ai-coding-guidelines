---
id: toolchain/typescript
lang: ja
version: 10
source-lang: en
status: active
digest: 0117ae49
---

# TypeScript ツールチェーン

## 適用義務

TypeScript と Python は、ライブラリと AI エージェントのエコシステムが最も充実しているため、AI 支援開発のデフォルト言語とする。

言語の優先順位：

- プロダクト開発やフルスタック開発では TypeScript をデフォルトとする。
- Python は [Python ツールチェーン](../toolchain/python.md) に示すケースに限り使う。
- Go と Rust は、性能が重要な処理やシステム領域に限って使う。導入には明確な理由とユーザーの承認が必要であり、プロジェクトの ADR に記録する。[Go](../toolchain/go.md) と [Rust](../toolchain/rust.md) を参照。

フレームワークの選定については [フロントエンドフレームワーク：Vite vs Next.js](../libraries/frontend-framework.md) を参照。

## バージョン方針

- Bun は最新の安定版（2026-12 時点では 1.5.0）を使う。`mise latest bun` で確認し、`mise.toml` に正確なバージョンを固定する。
- Bun のバージョン指定は最大 3 か所（`mise.toml`、`@types/bun`、コンテナイメージのタグ）に散らばるため、変更時はまとめて更新する。
- `bun check` は、インストール済みの `typescript` パッケージに関係なく、Bun に内蔵された TypeScript（Bun 1.5 では 7.1）を使う。
- 引き続き Node.js を使う箇所では Active LTS ラインを mise で固定する。2026-12 時点の Active LTS は Node.js 26（EOL 2029-04）で、Node.js 24 はメンテナンス期（EOL 2028-04）に入っている。Current ラインは採用しない。

原則としてモデルが習熟しているツールを優先するが（[中核となるエンジニアリング原則](../principles/core-principles.md)）、Bun は意図的な例外である。`bun lint`、`bun fmt`、`bun check` は導入されて日が浅いため、記憶に頼らず `bun <command> --help` や公式ドキュメントで仕様を確認すること。

## Bun

新規の JavaScript / TypeScript プロジェクト（特にスピード重視の開発）では Bun をデフォルトのツールチェーンとし、ランタイム、パッケージマネージャー、リンター、フォーマッター、型チェッカーを Bun に一本化する。バージョンの固定とリポジトリのコマンド管理は mise で行う。

外部ドキュメントに npm、yarn、pnpm のコマンドが記載されている場合は、別のパッケージマネージャーを導入せず、Bun 用のコマンドに読み替える。

### Bun だけでは足りない場合

次のケースでは、Bun と併用して専用ツールを残すか、別のツールチェーンを選ぶ。

| 要件                                                                         | 対応                                                                                                          |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `.d.ts` ファイルの公開                                                       | `bun check` は型検査のみ行うため、型定義ファイルの出力には `tsc` を残す                                       |
| `.vue`、`.svelte`、`.astro` ファイルの型チェック                             | フレームワーク付属の型チェッカーを残す（`bun check` で扱うには content mapper と `--runExternalCode` が必要） |
| バンドラーの開発サーバーやプラグインに依存する Web アプリ                    | バンドラーを残し、`bun --bun <tool>` で実行する（Vite 8 で確認済み）                                          |
| Yarn Plug'n'Play                                                             | `bun check` は対応していない                                                                                  |
| Databricks にデプロイするアプリ                                              | Bun を使わず、[TypeScript による Databricks Apps 開発](../toolchain/databricks-apps.md)に従う                 |
| ツールのバージョン、コミットメッセージ検証、シークレットスキャニング、フック | mise、Cocogitto、gitleaks、prek を使い続ける                                                                  |

本文書の構成は Bun 1.5.0 を用い、macOS arm64 および Linux arm64 コンテナ環境で確認した（2026-12）。Windows、Linux x64、プライベートレジストリ、npm へのパッケージ公開、ホスト型 CI、`bun compile`、およびソースファイルが数百規模を超えるリポジトリは未検証のため、採用前にプロジェクトで動作を確かめること。

### 既存の pnpm プロジェクト

すでに pnpm、oxlint、oxfmt、`tsc` で運用しているプロジェクトは、移行するまで既存の規約を維持してよい。規約違反にはあたらない。

- ユーザーが Bun への関心を示していない場合は既存ツールをそのまま使い、移行に着手しない。
- 関連 skill の呼び出しやプロンプトでの言及など、Bun を使いたい意向が見られた場合は、事前にユーザーへ確認し、合意を得てから移行する。
- 確認後は [Bun への移行](../toolchain/bun-migration.md)に従う。

### 採用しない代替案

新規プロジェクトでは、次のパッケージマネージャーを使わない。

- npm
- yarn
- pnpm

## プロジェクトの構成

単一パッケージのプロジェクトでは、以下のファイルに加えて [TypeScript のチェック](../toolchain/typescript-checks.md)に示す `bunfig.toml` の設定を用意する。

`package.json`：

```json
{
  "name": "acme-tool",
  "private": true,
  "type": "module",
  "devDependencies": {
    "@types/bun": "1.5.0"
  }
}
```

`tsconfig.json`：

```json
{
  "compilerOptions": {
    "lib": ["ESNext"],
    "types": ["bun"],
    "module": "Preserve",
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

`mise.toml`：

```toml
[tools]
bun = "1.5.0"

[tasks]
lint = "bun lint"
format = "bun fmt --check"
typecheck = "bun check"
fix = ["bun lint --fix", "bun fmt"]

[tasks.check]
depends = ["lint", "format", "typecheck"]

[tasks.test]
depends = ["check"]
run = "bun test"
```

## tsconfig のベースライン

- `noUncheckedIndexedAccess` を有効に保つ。インデックスアクセスの型が `T | undefined` となり、未定義時の処理を強制できる。
- `verbatimModuleSyntax` を有効に保つ。型のみのインポートに `import type` を必須とし、実行時インポートの誤混入を防ぐ。
- `allowImportingTsExtensions` と併せて `noEmit` を残す。外しても `bun check` は通るが、標準の TypeScript（およびそれを使うエディター）で TS5096 エラーが発生する。
- `types: ["bun"]` は Bun 上で動くコードに限定する。こうしておくと、それ以外のコードで `process`、`Buffer`、`node:*` を使った際に型エラーとして検出できる。
- ブラウザー以外の環境で動くコードでは `lib` を明示する。TypeScript のデフォルトには DOM の型定義が含まれるためである。
- `strict` は記述しない（TypeScript 6 以降はデフォルトで有効）。ADR レベルの理由がない限り、`strict` や個別の厳格化フラグを無効にしてはならない。
- ESM に統一し、workspace 内の各パッケージを含めすべての `package.json` に `"type": "module"` を記載する。省いてもチェック自体は通るが、本番ビルド時に CommonJS のデフォルトエクスポートの解釈が変わることがある。
- Node.js 向けに公開するライブラリでは `"module": "NodeNext"` を指定し、型定義ファイルを `tsc` で出力する。

## 依存関係の管理

- `bun.lock` をコミットし、CI とコンテナイメージでは `bun install --frozen-lockfile` でインストールする。
- `bunfig.toml` に `minimumReleaseAge` を設定し、公開直後のバージョンを避ける（デフォルトでは無効）。
- 依存関係の追加と削除には `bun add` と `bun remove` を使い、`bun.lock` を手で編集しない。
- workspace では、2 つ以上のパッケージで共有する依存バージョンをルートの `catalog` にまとめ、各パッケージから `catalog:` で参照する。単一パッケージでしか使わない依存関係はそのパッケージ側で指定する。
- 内部パッケージは `workspace:*` で参照し、`"private": true` を維持する。

## Monorepo

共有ライブラリは `packages/<name>/` に、実行可能なアプリやサービスは `apps/<name>/` に配置し、ルートの `package.json` で `workspaces` と `catalog` を管理する。

```json
{
  "name": "acme",
  "private": true,
  "type": "module",
  "workspaces": {
    "packages": ["apps/*", "packages/*"],
    "catalog": {
      "zod": "4.6.7"
    }
  },
  "devDependencies": {
    "@types/bun": "1.5.0"
  }
}
```

tsconfig はパッケージごとではなく実行環境ごとに用意し、すべてルートに置く。

```json
{
  "compilerOptions": {
    "module": "Preserve",
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "skipLibCheck": true
  },
  "files": [],
  "references": [
    { "path": "tsconfig.core.json" },
    { "path": "tsconfig.bun.json" },
    { "path": "tsconfig.web.json" }
  ]
}
```

| ファイル             | 対象                           | 環境ごとの設定                          |
| -------------------- | ------------------------------ | --------------------------------------- |
| `tsconfig.core.json` | 実行環境に依存しない汎用コード | `"lib": ["ESNext", "WebWorker"]`        |
| `tsconfig.bun.json`  | Bun 上で動くコード             | `"lib": ["ESNext"]`、`"types": ["bun"]` |
| `tsconfig.web.json`  | ブラウザーで動くコード         | `lib` はデフォルト。必要なら `jsx`      |

各設定ファイルはルートの `tsconfig.json` を継承し、それぞれの `include` を定義する。リポジトリ内に該当コードがない環境の設定は作らず、すべて Bun 上で動くなら単一パッケージ用の `tsconfig.json` を使う。

- ルートの `tsconfig.json` には `"files": []` を指定する。ルート設定自体が対象ファイルにマッチしてしまうと、引数なしの `bun check` はそのファイルだけを検査し、参照先のプロジェクトを黙ってスキップする。
- `"exports": { "./*": "./src/*.ts" }` でソースを直接公開し、内部パッケージのビルドを不要にする。
- 新規 workspace ではインストール時の `linker` を変更しない。workspace では分離インストールがデフォルトになっており、未宣言の依存関係のインポートを防止できる。
- ツール固有のアンビエント型宣言（`/// <reference types="vite/client" />` など）は、そのツールを使用するパッケージ側に記述する。

## 本番イメージ

- アプリに必要な依存関係だけをインストールする：`bun install --frozen-lockfile --production --filter ./apps/<name>`。
- `mise.toml` と同じバージョンの `oven/bun` イメージを使い、`bun` ユーザーで実行し、`NODE_ENV=production` を設定する。

## 言語の利用ルール

- 値の型がまだ不明な場合は `any` ではなく `unknown` を使い、使用前に型を絞り込む。`any` は本当に動的な相互運用が必要な場合に限り、理由をコメントで示す。
- 非 null アサーション演算子（`!`）を使う場合は、その時点で値が null や undefined になり得ない理由をコメントで示す。
- エクスポートする関数には戻り値の型を明示する。
- 状態はブール値のグループではなく、判別可能なユニオン（discriminated union）でモデル化する。
- 設定オブジェクトは `satisfies` で検証する。定義時にエラーが表面化し、リテラル型も保持される。
- リテラルテーブルには `as const` を適用し、要素型を狭く保つ。
- `enum` の代わりにユニオン型または `const` オブジェクトを使う。
- Promise を放置しない。`await` するか、結果を意図的に破棄する場合は `void` と、その理由を示すコメントを付ける。
- 例外には `Error` のサブクラスだけを使い、文字列やプレーンオブジェクトを送出してはならない。

## プロジェクト規約

- アプリケーションのソースは `src/` に置き、エントリーポイントを `package.json` 経由で公開する。
- ファイル名は kebab-case（`user-profile-card.tsx`）、値は camelCase、型、コンポーネント、クラスは PascalCase とする。
- バレルファイル（`index.ts` でディレクトリ全体を再エクスポートするファイル）は避け、定義元のモジュールから直接インポートする。バレルファイルは tree-shaking を阻害し、循環インポートを招きやすい。

## 連携

- [フロントエンドフレームワーク：Vite vs Next.js](../libraries/frontend-framework.md)
- [TypeScript バックエンド](../libraries/typescript-backend.md)
- [TypeScript のチェック](../toolchain/typescript-checks.md)
- [Bun への移行](../toolchain/bun-migration.md)
- [品質ゲート](../toolchain/quality-gates.md)
- [テスト戦略](../practices/testing.md)
- [コーディング規約](../practices/coding-standards.md)
