# Contributing to OUGA Group

Thanks for taking the time to contribute to OUGA Group open-source projects. This guide applies to all repositories under the **OUGA Group** account unless a repository has its own `CONTRIBUTING.md`.

## Before you start

- **Open an issue first.** Describe the bug, feature or improvement and wait for a maintainer to confirm the direction before starting significant work.
- **Keep it focused.** One pull request should solve one problem. Small, clear changes are reviewed faster.
- **Be respectful.** Constructive, kind collaboration is expected in every issue, review and discussion.

## Development workflow

1. **Fork** the repository and clone your fork.
2. **Create a branch** from the default branch:
   - `feat/short-name` for new features
   - `fix/short-name` for bug fixes
   - `docs/short-name` for documentation
3. **Install dependencies** and follow the README for local setup and test commands.
4. **Make your change** — match the existing code style and patterns, and keep the diff minimal.
5. **Test your change** — run the test suite and linters where available; add tests for new behaviour.
6. **Update documentation** if you change behaviour, configuration or public APIs.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
feat: add dark mode toggle
fix: handle empty response in API client
docs: clarify local setup steps
chore: update dependencies
```

## Pull requests

- Fill in the pull-request template and describe **what changed and why**.
- Link related issues (`Closes #12`).
- Keep the branch up to date with the default branch.
- Make sure CI checks pass.
- A maintainer will review and may request changes. Please respond to feedback in the same pull request.

## Code style

- Follow the formatter and linter configuration in each repository.
- Prefer clear names and small functions over clever shortcuts.
- Do not commit secrets, API keys or personal data.

## Reporting security issues

Please **do not** open a public issue for security vulnerabilities. Email **ougagroup.official@gmail.com** with details and steps to reproduce — we will respond privately.

## Licensing

By contributing, you agree that your contributions will be licensed under the licence of the repository you contribute to. If a repository has no licence file, contact us before contributing.
