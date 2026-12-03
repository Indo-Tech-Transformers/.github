# Contributing to Indo Tech Transformers repositories

These repositories hold internal software for Indo Tech Transformers Limited (ITTL).
Contributions are made by ITTL employees and authorised partners only.

## Branches

| Branch | Use |
|---|---|
| `main` | Production. Always deployable. Changed only through pull requests. |
| `feature/<short-name>` | New features, e.g. `feature/gate-pass-print` |
| `fix/<short-name>` | Bug fixes, e.g. `fix/login-timeout` |
| `release/<version>` or `UAT-*` | Release candidates and user acceptance testing |
| `hotfix/<short-name>` | Urgent production fixes, branched from `main` |

Delete your branch after it is merged.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <summary in the imperative, max 72 chars>
```

Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.

Examples: `feat(work-orders): add MVA filter` · `fix(kiosk): keep lock screen on all desktops`

## Pull requests

1. Keep each PR focused on one change.
2. Fill in the pull request template: what changed, why, how it was tested.
3. Make sure the app builds and the tests pass.
4. A code owner from the Digitalization team must approve before merging.
5. Use **Squash and merge** so `main` keeps one commit per change.

## Never commit

- Passwords, API keys, tokens, `.env` files or database dumps with real data
- Customer, employee or commercial documents (drawings, price lists, payroll, HR records)
- Build output, `node_modules/`, virtual environments or large binaries

If something sensitive is committed by mistake, tell the Digitalization team at once.
Rotating the secret matters more than removing it from history.

## Versioning

Releases are tagged `vMAJOR.MINOR.PATCH` ([Semantic Versioning](https://semver.org/)), and each
release has notes on the repository's Releases page.
