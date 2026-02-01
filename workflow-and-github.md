# Workflow & GitHub Conventions

## Core Principles
- Ship in **small batches**
- Prefer clarity over cleverness
- Optimize for reviewability
- Assume someone else will maintain your code

If a change is hard to review, it is too big.

---

## Branching Strategy

### Branch naming
 <initials>/<scope-or-ticket>-short-description

PR description explains the change and includes screenshots if UI


Examples:
- `cd/login`
- `cs/appointments-list`
- `cd/NILO-123-patient-search`

Rules:
- Use kebab-case
- Keep names short and meaningful
- One branch = one purpose

---

## Main Branch Rules
- `main` is protected
- No direct pushes
- All changes go through Pull Requests
- `main` must always be deployable

---

## Commits
Recommended format:


Types:
- `feat:` new functionality
- `fix:` bug fix
- `refactor:` behavior-preserving refactor
- `chore:` tooling / deps
- `test:` tests only
- `docs:` documentation only

Examples:
- `feat: add patient search`
- `fix: prevent double form submit`
