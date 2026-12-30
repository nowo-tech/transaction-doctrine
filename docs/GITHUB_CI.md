# GitHub Actions CI — requirements and configuration

Operator guide for the CI of this repository and for **REQ-GIT-001** (no AI co-author trailers in commit messages).

## Table of contents

- [Workflows](#workflows)
- [CI jobs](#ci-jobs)
- [REQ-GIT-001: history without AI co-author trailers](#req-git-001-history-without-ai-co-author-trailers)
  - [Files](#files)
  - [Makefile targets](#makefile-targets)
  - [CI job](#ci-job)
- [Verify](#verify)
- [Clean already-published history](#clean-already-published-history)
- [Common pitfalls](#common-pitfalls)

## Workflows

| Workflow | Runs on | Purpose |
| --- | --- | --- |
| [`ci.yml`](../.github/workflows/ci.yml) | push and pull request to `main` / `master` | Tests, real databases, static analysis, code style, history check |
| [`forward-compat.yml`](../.github/workflows/forward-compat.yml) | push and pull request to `main` / `master` | Forward compatibility of PHP and Symfony versions |
| [`pr-lint.yml`](../.github/workflows/pr-lint.yml) | pull requests | Semantic pull request title |
| [`release.yml`](../.github/workflows/release.yml) | `v*` tags | Creates the GitHub Release |
| [`sync-releases.yml`](../.github/workflows/sync-releases.yml) | daily schedule and manual | Backfills GitHub Releases from `v*` tags |
| [`stale.yml`](../.github/workflows/stale.yml) | daily schedule | Marks and closes stale issues and pull requests |

## CI jobs

| Job | What it runs |
| --- | --- |
| Git history (no AI co-author trailers) | `.scripts/check-no-cursor-coauthor.sh HEAD` on the full history |
| PHP 8.2, 8.3, 8.4, 8.5 (plus DBAL 3 and Symfony 8 legs) | `composer validate --strict` and PHPUnit; on 8.2 with coverage (100% of lines and methods required) |
| Real databases (MySQL 8.4, MariaDB 11.4, PostgreSQL 16) | The `Database` test suite on DBAL 4 and DBAL 3, ORM 3 and ORM 2; no test may be skipped |
| Without symfony/messenger | A selection of unit tests with Messenger removed |
| PHPStan | PHPStan, Rector (dry run), `composer igor`, `composer audit` |
| Code style | PHP-CS-Fixer (dry run) |

The workflow sets `COMPOSER_ROOT_VERSION` to the branch alias; bump both together.

## REQ-GIT-001: history without AI co-author trailers

Commit messages **must not** contain `Co-authored-by` trailers that attribute AI tooling (Cursor, Claude or any
`anthropic.com` address). Commits list human authors only; tooling attribution belongs in pull request descriptions,
release notes or changelogs. Local hooks are not enough (a clone without `make setup-hooks` has none), so CI checks a
fresh clone with the full history.

### Files

| Path | Role |
| --- | --- |
| `.scripts/check-no-cursor-coauthor.sh` | Fails on Cursor trailers in any reachable commit; also runs the Claude check |
| `.scripts/check-no-claude-coauthor.sh` | Fails on Claude trailers; with `.scripts/claude-coauthor-baseline`, only after that commit (this repository has no baseline file, so the whole history is checked) |
| `.githooks/commit-msg` | Removes the trailers before the commit is created |
| `.cursor/rules/01-git-commits.mdc` | Rule for coding agents |

This repository has no script that rewrites history.

### Makefile targets

```bash
make setup-hooks                # once per clone: core.hooksPath = .githooks
make check-no-cursor-coauthor   # both checks on HEAD
```

`make release-check` runs `check-no-cursor-coauthor` as one of its first steps. The release commit is created after
that, so run `make check-no-cursor-coauthor` again **before** `git push` (see [RELEASE.md](RELEASE.md)).

### CI job

The `git-hygiene` job of `ci.yml` checks out with `fetch-depth: 0` and runs the check script. A shallow clone can hide
older commits and make the job pass by mistake.

## Verify

```bash
make check-no-cursor-coauthor
git replace -l                      # should print nothing
```

The scripts use `git --no-replace-objects`, so local `git replace` refs cannot hide what CI sees.

## Clean already-published history

1. Fix a commit that is not pushed yet with `git commit --amend` or an interactive rebase, then run the check again.
2. A commit that already reached `main` can only be changed by rewriting history. `main` is protected against force
   pushes, so agree that with the maintainers first.

## Common pitfalls

| Gap | Symptom | Fix |
| --- | --- | --- |
| `make setup-hooks` never run | A trailer reaches a pushed commit | Run it once per clone |
| Check run only before the release commit | The last commit on `main` carries a trailer | Run the check again after every release commit |
| Shallow CI checkout | Job passes while the history has trailers | `fetch-depth: 0` |
| Local `git replace` | Local check passes, CI fails | Delete the replace refs and rewrite the history |
