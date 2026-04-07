# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**Name:** hello-word
**Description:** Just another repository
**Status:** Early-stage / empty starter repository

This repository currently contains only a `README.md`. No technology stack, build system, test framework, or source code has been established yet.

## Repository Structure

```
hello-word/
├── README.md      # Project description
└── CLAUDE.md      # This file
```

## Git Conventions

- **Default branch:** `master`
- **Active development branch:** `claude/add-claude-documentation-pXyNt`
- **Remote:** `adampegram/hello-word`

### Branch Naming

When creating feature branches, use descriptive names with a prefix indicating the type of work:

- `feature/<short-description>` — new features
- `fix/<short-description>` — bug fixes
- `docs/<short-description>` — documentation only
- `claude/<short-description>` — AI-assisted changes

### Commit Style

Use concise, imperative commit messages:

```
Add initial project structure
Fix typo in README
Update CLAUDE.md with development workflow
```

## Development Workflow

Since no stack is defined yet, follow these steps when initializing the project:

1. Choose and document the technology stack in this file
2. Add a `.gitignore` appropriate for the chosen stack
3. Set up a package manager / dependency file (e.g., `package.json`, `pyproject.toml`)
4. Add linting and formatting configuration
5. Add a test framework and write initial tests
6. Update this `CLAUDE.md` to reflect the actual stack and workflows

## AI Assistant Guidelines

### General

- Read existing files before modifying them
- Do not create files unless necessary for the task
- Keep changes minimal and focused on what was asked
- Do not add speculative abstractions or future-proofing

### When Adding a Tech Stack

If you are asked to bootstrap this project with a specific language or framework:

1. Confirm the stack choice with the user if ambiguous
2. Initialize the package manager and install only required dependencies
3. Add a `.gitignore` for the stack
4. Set up linting and formatting with sane defaults
5. Update this `CLAUDE.md` with the actual commands, structure, and conventions

### Common Commands (to be filled in once stack is chosen)

| Task         | Command |
|--------------|---------|
| Install deps | _TBD_   |
| Run dev      | _TBD_   |
| Build        | _TBD_   |
| Test         | _TBD_   |
| Lint         | _TBD_   |
| Format       | _TBD_   |

## Notes

- This `CLAUDE.md` should be updated whenever a meaningful change to the project structure, stack, or workflow is made
- Keep this file accurate — outdated guidance is worse than no guidance
