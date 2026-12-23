---
id: toolchain/typescript
lang: ja
version: 10
source-lang: en
status: active
digest: 6b5cac31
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

- 最新の安定版 Bun を使う。`mise latest bun` で確認し、`mise.toml` に正確なバージョンを固定する。2026-12 時点では 1.5.0 である。
- Bun のバージョンは最大 3 か所（`mise.toml`、`@types/bun`、コンテナイメージのタグ）に現れる。変更するときは同時に更新する。
- `bun check` は、インストール済みの `typescript` パッケージに関係なく、Bun に内蔵された TypeScript（Bun 1.5 では 7.1）を使う。
- Node.js が残る場所では Active LTS ラインを使い、mise で固定する。2026-12 時点では Node.js 26（EOL 2029-04）であり、Node.js 24 はメンテナンス期（EOL 2028-04）にある。Current ラインを対象にしてはならない。

モデルがよく知っているツールを優先するのが原則であり（[中核となるエンジニアリング原則](../principles/core-principles.md)）、Bun は意図的な例外である。`bun lint`、`bun fmt`、`bun check` は新しいため、記憶に頼らず `bun <command> --help` か公式ドキュメントを確認する。

## Bun

新規の JavaScript / TypeScript プロジェクト、特に素早い開発が求められるプロジェクトでは、Bun をデフォルトのツールチェーンとする。ランタイム、パッケージマネージャー、リンター、フォーマッター、型チェックを Bun が担う。バージョンの固定とリポジトリのコマンド管理は mise が担う。

外部ドキュメントに npm、yarn、pnpm のコマンドが記載されている場合は、別のパッケージマネージャーを導入せず、Bun 用のコマンドに読み替える。

### Bun だけでは足りない場合

次の場合は、Bun と併せて別のツールを残すか、別のツールチェーンを選ぶ。

| 要件                                                                         | 対応                                                                                                          |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `.d.ts` ファイルの公開                                                       | `bun check` は検査だけを行う。宣言ファイルの生成には `tsc` を残す                                             |
| `.vue`、`.svelte`、`.astro` ファイルの型チェック                             | フレームワーク付属のチェッカーを残す。`bun check` で検査するには content mapper と `--runExternalCode` が要る |
| バンドラーの開発サーバーやプラグインに依存する Web アプリ                    | バンドラーを残し、`bun --bun <tool>` で実行する。Vite 8 で確認済み                                            |
| Yarn Plug'n'Play                                                             | `bun check` は対応していない                                                                                  |
| Databricks にデプロイするアプリ                                              | Bun を使わず、[TypeScript による Databricks Apps 開発](../toolchain/databricks-apps.md)に従う                 |
| ツールのバージョン、コミットメッセージ検証、シークレットスキャニング、フック | mise、Cocogitto、gitleaks、prek を使い続ける                                                                  |

この文書の構成は、Bun 1.5.0 を使って macOS arm64 と Linux arm64 コンテナで確認した（2026-12）。Windows、Linux x64、プライベートレジストリ、npm への公開、ホスト型 CI、`bun compile`、ソースファイルが数百を超えるリポジトリは未検証である。採用する前にプロジェクト内で試すこと。

### 既存の pnpm プロジェクト

すでに pnpm、oxlint、oxfmt、`tsc` を使っているプロジェクトは、移行するまで独自の規約に従ってよい。これは違反ではない。

- ユーザーが Bun の利用に触れていない場合は、プロジェクトの既存ツールを使い、移行を始めない。
- ユーザーが Bun を使いたい意向を示した場合（関連する skill の呼び出しや、プロンプトでの示唆など）は、まずユーザーに確認し、確認が取れてから移行する。
- 確認後は [Bun への移行](../toolchain/bun-migration.md)に従う。

### 採用しない代替案

新規プロジェクトでは、次のパッケージマネージャーを使わない。

- npm
- yarn
- pnpm

## プロジェクトの構成

単一パッケージのプロジェクトには、次のファイルと、[TypeScript のチェック](../toolchain/typescript-checks.md)に示すリント設定が必要である。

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

- `noUncheckedIndexedAccess` を残す。インデックスアクセスが `T | undefined` になり、未定義ケースの処理を強制する。
- `verbatimModuleSyntax` を残す。型だけのインポートには `import type` を必須とし、誤ってランタイムのインポートが混入するのを防ぐ。
- `allowImportingTsExtensions` を使うときは `noEmit` も残す。外しても `bun check` は通るが、TypeScript、つまりエディターが TS5096 を報告する。
- `types: ["bun"]` は Bun 上で動くコードにだけ設定する。それ以外のコードでは `process`、`Buffer`、`node:*` が型エラーになる。
- DOM が存在してはならないコードでは `lib` を設定する。デフォルトには DOM が含まれるためである。
- `strict` は書かない。TypeScript 6 以降はデフォルトで有効である。ADR レベルの理由なく、`strict` や個別の strict フラグを無効化しない。
- ESM のみとする。workspace 内の各パッケージを含め、すべての `package.json` に `"type": "module"` を残す。外してもチェックは通るが、本番ビルドで CommonJS のデフォルトエクスポートの読み方が変わることがある。
- Node.js の利用者に公開するライブラリでは `"module": "NodeNext"` を使い、宣言ファイルを `tsc` で生成する。

## 依存関係の管理

- `bun.lock` をコミットし、CI とイメージでは `bun install --frozen-lockfile` でインストールする。
- `bunfig.toml` に `minimumReleaseAge` を設定し、公開直後のバージョンを避ける。この設定はデフォルトでは無効である。
- 依存関係の追加と削除には `bun add` と `bun remove` を使い、`bun.lock` を手で編集しない。
- workspace では、2 つのパッケージが使うバージョンをルートの `catalog` に置き、各パッケージから `catalog:` で参照する。1 つのパッケージだけが使うバージョンは、そのパッケージに置く。
- 内部パッケージは `workspace:*` で参照し、`"private": true` を残す。

## Monorepo

ライブラリは `packages/<name>/` に、実行するものは `apps/<name>/` に置く。ルートの `package.json` に workspaces と catalog を定義する。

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

| ファイル             | 対象                               | 環境ごとの設定                          |
| -------------------- | ---------------------------------- | --------------------------------------- |
| `tsconfig.core.json` | 実行環境に依存してはならないコード | `"lib": ["ESNext", "WebWorker"]`        |
| `tsconfig.bun.json`  | Bun 上で動くコード                 | `"lib": ["ESNext"]`、`"types": ["bun"]` |
| `tsconfig.web.json`  | ブラウザーで動くコード             | `lib` はデフォルト。必要なら `jsx`      |

各ファイルは `tsconfig.json` を継承し、それぞれの `include` を設定する。リポジトリに存在しない環境のファイルは作らない。すべてが Bun 上で動くなら、単一パッケージ用の tsconfig を使う。

- ルートの tsconfig には `"files": []` を残す。ルートが独自のファイルを含むと、`bun check` はそのファイルだけを検査し、残りを検査していないことを知らせない。
- `"exports": { "./*": "./src/*.ts" }` でソースを直接公開し、内部パッケージのビルドを不要にする。
- 新しい workspace ではインストール方式の `linker` を設定しない。分離インストールがデフォルトであり、宣言していない依存関係のインポートを防げる。
- ツールのグローバル型は、そのツールを持つパッケージに置く（例：`/// <reference types="vite/client" />`）。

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
