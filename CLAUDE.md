# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

**hello-word** is a starter repository currently at the scaffolding stage. As of now it contains only a README and this file — no source code, dependencies, tests, or build infrastructure.

## Current State

| Item | Status |
|---|---|
| Language / framework | Not yet determined |
| Package manager | None |
| Tests | None |
| CI/CD | None |
| Linter / formatter | None |

## Repository Structure

```
hello-word/
├── README.md       # One-line project description
└── CLAUDE.md       # This file
```

## Git Workflow

- The default branch is `master`.
- Feature work is done on branches named `claude/<description>-<id>` or similar.
- Always develop on the designated feature branch; never push directly to `master` without explicit user permission.
- Commit messages should be short, imperative, and descriptive (e.g. `add user authentication`, `fix null pointer in parser`).

## Development Conventions (to adopt when code is added)

Because no language or framework has been chosen yet, these are placeholder conventions. Update this section once a stack is decided.

- **Code style:** Follow the idiomatic style of whatever language is introduced (e.g. `gofmt` for Go, `black` for Python, `prettier` for JS/TS).
- **Testing:** Add tests alongside every new feature. Keep them in a `tests/` or `__tests__/` directory at the project root unless the framework dictates otherwise.
- **Dependencies:** Pin versions in lock files (`package-lock.json`, `poetry.lock`, `go.sum`, etc.) and commit those files.
- **Environment variables:** Never hard-code secrets. Use a `.env` file locally (add to `.gitignore`) and document required variables here or in a `.env.example`.

## Updating This File

When the project gains real content, update the following sections:

1. **Repository Overview** — describe what the project does.
2. **Current State** table — fill in language, framework, package manager, CI provider, etc.
3. **Repository Structure** — reflect the real directory layout.
4. **Build & Run** — add commands to install dependencies, run the dev server, and build for production.
5. **Testing** — add commands to run the test suite and any coverage requirements.
6. **Development Conventions** — replace placeholders with the actual linter/formatter commands and style rules.
