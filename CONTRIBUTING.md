# Contributing Guidelines

Thank you for your interest in contributing to **Not-Abad**'s public projects.

> **Note:** If a specific repository includes its own local guide (`CONTRIBUTING.md` or `workflow.md`), always follow that repository's instructions first.

## How to Contribute

1. **Check existing Issues** before starting to avoid duplicate work and confirm your change fits the project's scope.
2. **Fork the repository or create a branch** from `develop` (or from `main` if the repository does not use `develop`):
   - `feature/short-name` — new features.
   - `fix/short-name` — bug fixes.
   - `docs/short-name` — documentation updates.
   - `refactor/short-name` — internal improvements without changing behavior.
3. **Keep changes focused and small**, avoiding unrelated modifications within the same Pull Request.
4. **Write clear commit messages** following *Conventional Commits*:
   - `feat: add input validation to module X`
   - `fix: handle paths containing spaces in parser`
   - `docs: update installation guide in README`
   - `refactor: extract shared logic into helper`
   - `chore: update dependencies or configuration`
5. **Verify locally** that the project builds and runs without new errors before opening a Pull Request.
6. **Open a Pull Request** filling out the template and briefly explaining *what* changed and *why*.

## What Must Not Be Committed
- `.env` files, passwords, API keys, or access tokens.
- Compiled binaries, dependency folders, or untracked local cache files.
- Sensitive personal information (private email addresses, phone numbers).
- Unexplained code or large auto-generated changes that have not been reviewed and tested.
