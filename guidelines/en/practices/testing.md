---
id: practices/testing
lang: en
version: 3
source-lang: en
status: active
digest: bd566672
---

# Testing Strategy

Write tests to verify real behavior, not to pad coverage numbers.

Before adding a test, know what failure it is meant to catch.

Prioritize:

- Core business logic
- Important user behavior
- Known failure-prone paths
- Boundary conditions
- Error handling
- Exceptional conditions
- Integration boundaries

Coverage numbers are a useful signal, not the goal; the goal is confidence that important behavior works.

## Frontend E2E tests

Frontend projects should include E2E tests where practical.

E2E tests should focus on:

- Main user flows
- Critical product behavior
- Important integration behavior

Use realistic test data. When production-like data helps, anonymize or sanitize it first — never put real production secrets or personal data in test fixtures.

Keep E2E suites fast. Add tests only when the confidence they provide justifies the extra time spent running [Quality Gates](../toolchain/quality-gates.md).

For projects using Playwright, lint the E2E files for unreliable waits; the setup is in [TypeScript Checks](../toolchain/typescript-checks.md).

## Frontend unit tests

Frontend projects should include unit tests for important components and logic where practical, using realistic sanitized data when it improves the test.

Prioritize:

- Important component behavior
- Business logic
- State transitions
- Data transformations
- Edge cases
- Error conditions

Keep unit tests fast.

Avoid tests that merely duplicate implementation details.
