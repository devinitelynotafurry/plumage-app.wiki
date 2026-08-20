# Contributing

## Before opening a PR

- Run `./gradlew check` locally. CI runs detekt, lint, and CodeQL on every PR; failures block merge.
- Keep commits separated by concern (a fix and its docs update are two commits, not one).
- Match existing patterns: repository-layer rate limiting, client-side format filtering, Hilt for DI, no new architectural layers without discussion first.

## Scope

Plumage is a browsing/discovery client. Anything that requires authenticated e926 access (favorites, uploads, comments) is a bigger scope change. Open an issue first.

## Reporting a security issue

Do not open a public issue. See [SECURITY.md](https://github.com/devinitelynotafurry/plumage-app/blob/main/SECURITY.md) in the repo root.

## Code style

Kotlin official style, enforced by detekt's ktlint-formatting ruleset in CI. Run `./gradlew detekt --auto-correct` to fix formatting issues before pushing.