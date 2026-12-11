# Contributing to Centrim Life

Thanks for helping build Centrim Life. These guidelines apply to every repository in the organisation unless a repository has its own `CONTRIBUTING.md`.

## Before you start

1. Check for an existing issue, or open one using the bug report or feature request template.
2. Agree the approach on the issue before starting larger changes.
3. Never commit secrets, `.env` files, credentials or real customer data. Use fixtures and anonymised sample data only.

## Branches

Create branches from the default branch using a short, descriptive name:

| Type | Pattern | Example |
| --- | --- | --- |
| Feature | `feature/<ticket>-<summary>` | `feature/CL-123-resident-search` |
| Bug fix | `fix/<ticket>-<summary>` | `fix/CL-456-login-timeout` |
| Hotfix | `hotfix/<summary>` | `hotfix/api-rate-limit` |
| Chore | `chore/<summary>` | `chore/upgrade-laravel` |

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(residents): add search by room number
fix(api): handle expired tokens on refresh
chore(deps): bump laravel/framework to 11.x
```

Keep commits focused, and reference the ticket in the body where helpful.

## Pull request titles

PRs are squash-merged, so the PR title becomes the commit message on the default branch. Titles must follow the same Conventional Commits format:

```
<type>(<scope>): <short summary> [<ticket>]
```

| Part | Rules |
| --- | --- |
| `type` | One of `feat`, `fix`, `hotfix`, `refactor`, `perf`, `test`, `docs`, `chore`, `ci`, `build` |
| `scope` | Optional. The area of the app, e.g. `residents`, `api`, `auth`, `admin`, `deps` |
| `summary` | Imperative mood, lower case, no full stop, ideally under 72 characters |
| `ticket` | Optional. The ticket reference in square brackets, e.g. `[CL-123]` |

Examples:

```
feat(residents): add search by room number [CL-123]
fix(api): handle expired tokens on refresh [CL-456]
chore(deps): bump laravel/framework to 11.x
```

Add `!` after the type or scope for a breaking change, e.g. `feat(api)!: remove v1 endpoints`.

Repositories can enforce this with the **Centrim PR title check** workflow template (Actions → New workflow).

## Pull requests

- Keep PRs small and focused on one change.
- Fill in the pull request template, including how you tested the change.
- Add or update tests for any behaviour change.
- Make sure CI passes before requesting review.
- At least one approving review is required before merging.
- Prefer **squash and merge** so the default branch history stays readable.
- Delete your branch after merging.

## Code style

- **PHP / Laravel:** follow PSR-12; run `./vendor/bin/pint` (or the repository's configured formatter) before committing.
- **TypeScript / React:** run the repository's `lint` and `format` scripts; fix all type errors.
- Write clear names over clever code, and add comments only where intent isn't obvious.

## Testing

- Run the unit/feature tests locally before pushing.
- For user-facing changes, add or update coverage in [`Centrim-E2E-Automation`](https://github.com/Centrim-Life-Pty-Ltd/Centrim-E2E-Automation) where relevant.

## Security issues

Do **not** open a public issue for security vulnerabilities. Follow [SECURITY.md](SECURITY.md).

## Code of conduct

By contributing you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
