---
id: practices/change-discipline
lang: en
version: 4
source-lang: en
status: active
digest: b09624ba
---

# Change Discipline

Apply this checklist to every non-trivial change before handing it over for review, in addition to the [operating protocol](agent-protocol.md).

## Completion Checklist

Before considering a change complete:

- Confirm that the requested behavior is actually implemented.
- Run relevant formatting checks.
- Run linting.
- Run type checking where applicable.
- Run relevant tests.
- Run the appropriate [prek checks](../toolchain/quality-gates.md).
- Validate [Conventional Commits](../toolchain/git.md) when working with commits.
- Review the diff.
- Confirm that edits fit the surrounding logic and conventions instead of introducing ad-hoc workarounds ([Coding Standards](coding-standards.md)).
- Audit every added comment: delete any comment that only explains confusing control flow, an ad-hoc workaround, or what the code does, and fix the code through clearer naming or function decomposition instead. Reserve comments for genuinely non-obvious why ([Coding Standards](coding-standards.md)).
- Check for unintended changes.
- Check for unnecessary new dependencies.
- Check for unnecessary new files.
- Check architecture compatibility.
- Check code-language compliance ([Language Policy](language-policy.md)).
- Check product-language compliance ([Language Policy](language-policy.md)).
- Check for sensitive information ([Security](security.md)).

## Worked Example: Fixed a Flaky Login Test

The change under review: `tests/e2e/login.spec.ts` fails intermittently in CI, and the fix replaces a fixed three-second sleep with a wait for the session cookie.

Confirm the behavior first. A flaky test must pass repeatedly, not once:

```bash
mise run test e2e/login.spec.ts   # 20 consecutive runs, 20/20 green
```

Run the static checks:

```text
$ mise run check
bun fmt    ok
bun lint   FAIL tests/e2e/login.spec.ts:4:3  no-unused-vars  'expect' is defined but never used
bun check  not reached
```

Remove the leftover import and re-run. Passing looks like this:

```text
$ mise run check
bun fmt    ok
bun lint   ok
bun check  ok
```

Review the diff:

```text
$ git diff --stat
 tests/e2e/login.spec.ts | 8 +++++---
 1 file changed
```

Only one file changed: no new dependencies, no new files, and no architecture changes. The single added comment explains a non-obvious timing constraint in English ([Coding Standards](coding-standards.md), [Language Policy](language-policy.md)), no UI text changed, and test credentials stay in the fixture rather than the diff ([Security](security.md)).

Commit. prek runs the same checks over the staged tree, and the message follows [Conventional Commits](../toolchain/git.md):

```text
$ git commit -m "test(e2e): wait for session cookie instead of fixed sleep"
prek  ok  format check, lint, secret scanning
```

Before committing, every check must pass, you must review the diff line by line, and you must be able to explain every change.

## Green CI Is Not Proof

Passing CI is necessary but does not by itself prove that the implementation is correct.

Do not treat a green pipeline as a substitute for reviewing the diff and understanding whether the change is correct.
