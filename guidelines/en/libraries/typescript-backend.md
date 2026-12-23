---
id: libraries/typescript-backend
lang: en
version: 5
source-lang: en
status: active
digest: 2e6ea33d
---

# TypeScript Backend

## Verdict

Preferred — Use Hono for TypeScript backend services. The default runtime is Bun; Web-standard APIs keep services portable to Cloudflare Workers, Node.js, and other runtimes.

## Use when

- Building a TypeScript API or backend service.

## Avoid when

- The service meets the Python justification bar — use [Python API Stack](../libraries/python-api-stack.md).
- The deliverable is a pure frontend — framework choice there is covered by [Frontend Framework: Vite vs Next.js](../libraries/frontend-framework.md).

## Strengths

- Hono: multi-runtime — the same code runs on Bun, Node.js, Cloudflare Workers, and Deno. This is the decisive strength: one framework covers the Bun default and edge deployment with the same codebase.
- Hono: built on Web-standard `Request`/`Response`; tiny core with a good middleware set.
- Hono: typed RPC client (`hono/client`) keeps route contracts typed end to end.

## Tradeoffs

- Hono includes fewer built-in features than larger frameworks, so developers must combine more components to build a complete application.
- Keep one framework per service: do not fork backend patterns by runtime, and do not mix a second backend framework into a Hono service.

## Version policy

- Use the latest stable major of Hono; do not hold services on old majors without a concrete compatibility reason.
- Pin Bun through mise and use the latest stable version.

## Usage rules

### Validation at the boundary

- Validate at the transport boundary: attach Hono's validator middleware so handlers receive already-valid, typed values.
- The core layer does not re-check transport concerns.

### Thin handlers, framework-agnostic core

- Handlers are thin adapters: convert the framework request into plain typed values at the boundary, then call the core layer. Core modules do not import Hono.
- This mirrors the Go layering rule in [Go API Stack](../libraries/go-api-stack.md): the core depends on plain typed inputs and Web-standard APIs, never on the web framework.

### Web-standard APIs

- Prefer Web-standard APIs (`Request`/`Response`, `fetch`, `URL`, streams) over runtime-specific equivalents; they keep the core portable across Bun, Node.js, and Workers.

### Typed routes end to end

- Keep routes typed end to end with Hono's RPC client (`hono/client`) for client-side inference. Do not degrade route contracts into untyped fetch wrappers.

### Middleware

- Middleware lives only in the transport layer; core modules do not depend on middleware.

### Deployment defaults

- Personal projects target Cloudflare Workers: Hono has first-class Workers support, and a core kept on Web-standard APIs runs the same service locally on Bun.
- Work projects target Databricks Apps and follow [Databricks Apps with TypeScript](../toolchain/databricks-apps.md), which uses AppKit on Node.js 22. AppKit is built on Express, so the Express rejection does not apply to AppKit apps.
- An API there that does not need AppKit uses Hono through `@hono/node-server` on Node.js 22.
- Data- and AI-heavy Databricks workloads remain Python territory per [Python API Stack](../libraries/python-api-stack.md); add a TypeScript service there only when it clearly earns its place.

## Works with

### Internal interplay

- Hono + Bun — the default pairing for TypeScript services; the same Hono code also deploys to Cloudflare Workers for personal projects.

### Related guidelines

- [TypeScript Toolchain](../toolchain/typescript.md) — pairs-with: the Bun setup, checks, and tsconfig baseline apply to backend services unchanged.
- [Databricks](../toolchain/databricks.md) — deployment target for work projects: Apps vs Jobs, the working window, and deployment files.
- [Testing Strategy](../practices/testing.md) — the framework-agnostic core gets plain unit tests; HTTP concerns get thin-adapter coverage.
- [Quality Gates](../toolchain/quality-gates.md) — same checks: prek and CI run the same lint and format configuration.

## Rejected alternatives

- Express: callback-era API, weak TypeScript inference, stagnant middleware model. Do not scaffold new services on it, even when a template or the hosting platform defaults to it.
