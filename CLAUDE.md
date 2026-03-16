# CLAUDE.md — AI Assistant Guide for Karma

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository. Keep this document up to date as the project evolves.

---

## Project Overview

**Repository:** SubhasishSahu/Karma
**Status:** Initial setup — no source code has been committed yet.

> When source code is added, update this section with: project purpose, tech stack, primary language(s), and key dependencies.

---

## Repository Structure

```
Karma/
├── CLAUDE.md          # This file — AI assistant guidance
└── (project files TBD)
```

Update this tree as directories and files are added.

---

## Getting Started

### Prerequisites

Document required tools here once the stack is decided. Common examples:

```bash
# Node.js projects
node --version   # >= 18.x recommended
npm --version

# Python projects
python --version  # >= 3.10 recommended
pip --version

# Other tooling (Docker, etc.)
```

### Setup

```bash
git clone http://local_proxy@127.0.0.1:39025/git/SubhasishSahu/Karma
cd Karma
# Install dependencies (update command once stack is defined)
```

---

## Development Workflow

### Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-generated branches: `claude/<description>-<session-id>`

### Making Changes

1. Create a branch from `main` (or the designated base branch).
2. Make focused, atomic commits.
3. Push and open a pull request for review.

### Commit Messages

Use clear, imperative commit messages:

```
Add user authentication module
Fix null pointer in payment handler
Update CLAUDE.md with new build instructions
```

---

## Testing

> Update this section with the actual test command(s) once the project has tests.

```bash
# Example — replace with actual commands
npm test          # Node.js
pytest            # Python
cargo test        # Rust
```

- Always run tests before pushing.
- All tests must pass before merging to `main`.
- Add tests for every new feature or bug fix.

---

## Build & Deployment

> Update with actual build/deploy steps when infrastructure is configured.

```bash
# Example build command
npm run build

# Example lint/format check
npm run lint
```

---

## Code Conventions

> Populate this section with the project's specific style guide. Common defaults:

- **Formatting:** Use the project's auto-formatter (Prettier, Black, rustfmt, etc.). Do not manually reformat unrelated code.
- **Linting:** Fix all linter warnings introduced by your changes.
- **Types:** Use strong typing where the language supports it (TypeScript, Python type hints, etc.).
- **Comments:** Write comments that explain *why*, not *what*. Self-documenting code is preferred.
- **Error handling:** Handle errors explicitly; avoid swallowing exceptions silently.

---

## AI Assistant Instructions

### What to Do

- Read existing code before modifying it — understand context first.
- Keep changes minimal and focused on the task at hand.
- Follow existing patterns and conventions in the codebase.
- Run tests after changes and confirm they pass.
- Update this `CLAUDE.md` whenever project structure or workflows change significantly.

### What to Avoid

- Do not refactor or "clean up" code outside the scope of the requested task.
- Do not add features, error handling, or abstractions not explicitly requested.
- Do not introduce new dependencies without discussion.
- Do not push directly to `main` — always use a feature branch.
- Do not commit secrets, credentials, or environment files (`.env`, API keys, etc.).

### Searching the Codebase

- Use `Glob` for file pattern searches.
- Use `Grep` for content searches (supports regex).
- Use `Read` to inspect specific files before editing them.

### Git Workflow for AI Branches

```bash
# Always develop on the designated claude/ branch
git checkout -b claude/<description>-<session-id>

# Push with upstream tracking
git push -u origin claude/<description>-<session-id>
```

---

## Security

- Never commit credentials, tokens, or private keys.
- Add sensitive files to `.gitignore` before creating them.
- Validate all user-supplied input at system boundaries.
- Avoid `eval`, dynamic SQL concatenation, and other injection vectors.

---

## Updating This File

Update `CLAUDE.md` whenever:

- A new major dependency is added.
- The build, test, or deploy process changes.
- New code conventions are adopted.
- The directory structure changes significantly.
- New environment variables are required.
