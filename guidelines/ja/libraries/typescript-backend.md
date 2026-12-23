---
id: libraries/typescript-backend
lang: ja
version: 5
source-lang: en
status: active
digest: e1189921
---

# TypeScript バックエンド

## 判定

推奨 — TypeScript のバックエンドサービスには Hono を使う。既定のランタイムは Bun である。Web 標準 API によって、サービスを Cloudflare Workers や Node.js など他のランタイムへ移植できる。

## 使用する場面

- TypeScript で API またはバックエンドサービスを構築する場合。

## 避けるべき場面

- Python の採用基準を満たすサービスでは、[Python API スタック](../libraries/python-api-stack.md)を使う。
- 成果物がフロントエンドだけの場合は、フレームワークの選定について [フロントエンドフレームワーク：Vite vs Next.js](../libraries/frontend-framework.md)を参照する。

## 長所

- Hono：マルチランタイム。同じコードを Bun、Node.js、Cloudflare Workers、Deno で動かせる。既定の Bun での運用とエッジへのデプロイを、1 つのフレームワークとコードベースで扱える点が決定的な長所である。
- Hono：Web 標準の `Request`/`Response` を基盤とし、コアが小さく、実用的なミドルウェアも備える。
- Hono：型付き RPC クライアント（`hono/client`）により、ルートのコントラクトをエンドツーエンドで型付きのまま維持できる。

## トレードオフ

- Hono の組み込み機能は大規模なフレームワークより少ないため、開発者はアプリケーション全体を作る際に、より多くの構成要素を組み合わせる必要がある。
- 1 サービスにつき 1 つのフレームワークとする。ランタイムごとにバックエンドの実装パターンを分岐させず、Hono のサービスに別のバックエンドフレームワークを混在させない。

## バージョン方針

- Hono は最新の安定メジャーバージョンを使う。具体的な互換性の理由がない限り、サービスを古いメジャーバージョンに留めない。
- Bun を mise で固定し、最新の安定版を使う。

## 利用ルール

### 境界での検証

- トランスポート境界で検証する。Hono の validator ミドルウェアを組み込み、ハンドラが検証済みの型付き値を受け取るようにする。
- コア層では、トランスポートに関する検証を再度行わない。

### 薄いハンドラとフレームワーク非依存のコア

- ハンドラは薄いアダプタである。境界でフレームワークのリクエストをフレームワークに依存しない型付き値へ変換し、その後コア層を呼び出す。コアモジュールは Hono を import しない。
- これは [Go API スタック](../libraries/go-api-stack.md)のレイヤー構成規則と同じ方針である。コア層が依存するのは素の型付き入力と Web 標準 API だけで、Web フレームワークには決して依存しない。

### Web 標準 API

- ランタイム固有の API ではなく、Web 標準 API（`Request`/`Response`、`fetch`、`URL`、streams）を優先する。これにより、コア層を Bun、Node.js、Workers の間で移植可能に保てる。

### エンドツーエンドの型付きルート

- Hono の RPC クライアント（`hono/client`）でクライアント側の型推論を行い、ルートの型をエンドツーエンドで保つ。ルートのコントラクトを型のない fetch ラッパーに変えてはならない。

### ミドルウェア

- ミドルウェアはトランスポート層にだけ置く。コアモジュールはミドルウェアに依存しない。

### デプロイ先の既定値

- 個人プロジェクトのデプロイ先は Cloudflare Workers とする。Hono は Workers に標準で対応しており、コアを Web 標準 API に保てば、同じサービスをローカルの Bun でも動かせる。
- 仕事のプロジェクトのデプロイ先は Databricks Apps とし、[TypeScript による Databricks Apps 開発](../toolchain/databricks-apps.md)に従って Node.js 22 上で AppKit を使う。AppKit は Express を基盤としているため、Express を採用しない方針は AppKit アプリには適用しない。
- Databricks 上で AppKit を必要としない API サービスでは、Node.js 22 上で `@hono/node-server` 経由の Hono を使う。
- データと AI を中心とする Databricks のワークロードは、[Python API スタック](../libraries/python-api-stack.md)に従い、引き続き Python で扱う。TypeScript サービスは、明確に導入価値がある場合に限って追加する。

## 連携

### 内部の相互関係

- Hono + Bun — TypeScript サービスの既定の組み合わせである。個人プロジェクトでは、同じ Hono のコードを Cloudflare Workers にもデプロイできる。

### 関連ガイドライン

- [TypeScript ツールチェーン](../toolchain/typescript.md) — Bun の構成、チェック、tsconfig ベースラインは、バックエンドサービスにもそのまま適用される。
- [Databricks](../toolchain/databricks.md) — 仕事のプロジェクトのデプロイ先、Apps と Jobs の選択、稼働時間帯、デプロイファイルに関する指針。
- [テスト戦略](../practices/testing.md) — フレームワーク非依存のコア層には通常のユニットテストを行い、HTTP に関する部分は薄いアダプタのテストでカバーする。
- [品質ゲート](../toolchain/quality-gates.md) — 同じチェック。prek と CI は同じリンターおよびフォーマッター設定でチェックを実行する。

## 採用しない代替案

- Express：コールバック時代の API、弱い TypeScript の型推論、更新が停滞したミドルウェアモデル。テンプレートやホスティングプラットフォームの既定であっても、新しいサービスに Express を採用してはならない。
