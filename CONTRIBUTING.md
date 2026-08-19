# Contributing

Thanks for taking the time to contribute. These are the defaults across my
repositories; if a repository ships its own `CONTRIBUTING.md`, that one wins.

## Before you open a pull request

**Open an issue first for anything non-trivial.** A short discussion up front
saves you writing code that gets rejected on approach rather than quality. Typo
fixes, doc corrections and obvious one-line bugs don't need this.

## Ground rules

- **Keep pull requests focused.** One concern per PR. A bug fix and a refactor
  in the same diff is two PRs.
- **Match the surrounding code.** Naming, structure and comment density should
  look like what's already there, not like a different codebase.
- **Tests are part of the change**, not a follow-up. A bug fix should come with
  a test that fails without it.
- **CI must be green.** Every repository runs lint, type checks and tests on
  push. If CI is red, the PR isn't ready.

## Running things locally

Each repository documents its own setup in its README — build, test and lint
commands vary by stack (Go, Python, TypeScript, PHP, C#). Run the full test
suite and the linter before pushing; that's exactly what CI will do.

## Commit messages

Conventional Commits, in the imperative mood:

```
fix: reject empty probe snapshots in the AI authority rule
feat: add dosage ceiling checks for paediatric weights
docs: document the baseline regression gate exit codes
```

Explain **why** in the body when the reason isn't obvious from the diff. Assume
the reader is you, in a year, with no memory of this week.

## Reporting bugs

Use the issue templates. The single most useful thing you can provide is a
**minimal reproduction** — the smallest input and steps that trigger the
behaviour, plus what you expected instead.

## Security issues

**Do not open a public issue for a security vulnerability.** See
[SECURITY.md](SECURITY.md) for private reporting.

## Licence

By contributing, you agree that your contributions are licensed under the same
licence as the repository you're contributing to.
