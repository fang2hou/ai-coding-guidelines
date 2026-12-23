---
id: libraries/tailwindcss
lang: en
version: 5
source-lang: en
status: active
digest: 1d8bcbed
---

# Tailwind CSS

## Verdict

Situational — Tailwind CSS is used when the project already runs Tailwind or its component kit requires it. Native CSS is the default for new styling work.

## Use when

- The project already uses Tailwind CSS.
- The chosen component kit requires it (such as DaisyUI), or the user explicitly requests it.

## Avoid when

- New UI work with no Tailwind requirement — style with native CSS: custom properties, nesting, `:has()`, container queries, `light-dark()`.
- The user explicitly requests another CSS framework or a project-specific styling architecture — follow the user's requirement.

## Strengths

- Utility classes keep styling next to markup and avoid growing custom stylesheets.
- Broad adoption across the React ecosystem.
- Theming and design tokens configurable in one place per major version.

## Tradeoffs

- Utility-class markup is verbose and can be noisy inside components.
- Major versions have incompatible conventions and configuration models; mixing them causes drift.

## Version policy

- Prefer the latest stable Tailwind CSS version for new projects.
- Do not automatically downgrade Tailwind because an old tutorial, template, or code snippet uses an earlier version.
- If the user explicitly requests another Tailwind version, follow the user's requirement.

## Usage rules

- Default to native CSS; do not add Tailwind to a project that does not already use it unless explicitly requested.
- Follow the conventions and configuration model of the project's Tailwind major version, and never mix patterns across major versions.

### Class linting and sort interop

- `bun fmt` sorts classes in the official Tailwind order. Turn it on and point it at the CSS file that declares `@theme`, as shown in [TypeScript Checks](../toolchain/typescript-checks.md).
- Do not add a lint plugin that checks the same order.
- Projects that have not migrated to Bun keep their existing class-sorting setup.

## Works with

- [Corner Radius](../practices/corner-radius.md) — applies regardless: express the radius token scale as Tailwind theme tokens when Tailwind is in use.
