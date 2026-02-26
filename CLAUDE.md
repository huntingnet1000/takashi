# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

---

## Repository Status

**Last updated:** 2026-02-26

This repository is in its **initial state** — only this CLAUDE.md exists. No application code, dependencies, configuration files, or framework has been chosen yet.

### Observed Structure

```
takashi/
└── CLAUDE.md          # This file — sole file in the repo
```

### Git History

- One commit on `master`: `Add CLAUDE.md with initial conventions and AI assistant guidance`
- Active branch convention confirmed: `claude/<session-id>` (e.g. `claude/claude-md-mm2rkfdoxp5aera7-ojDiD`)

---

## Git Workflow

### Branch Naming

| Branch pattern | Purpose |
|---|---|
| `master` | Production-ready code — never commit directly |
| `claude/<session-id>` | Created per AI-assisted session |
| `feature/<short-description>` | New features |
| `fix/<short-description>` | Bug fixes |

### Session Branch Convention

AI assistants (Claude Code) always develop on a dedicated session branch:

```
claude/<session-id>
```

The session ID is provided in the task description at the start of each session. Always confirm the target branch before committing.

### Commit Conventions

Use imperative mood, present tense:

```
Add user authentication module
Fix null pointer in payment processor
Refactor database connection pooling
```

Type prefixes (use as the project matures):

| Prefix | When to use |
|---|---|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation only |
| `refactor:` | Restructuring without behavior change |
| `test:` | Adding or updating tests |
| `chore:` | Tooling, build, dependency updates |

### Push Workflow

```bash
# Always use -u to set upstream tracking
git push -u origin <branch-name>
```

**Important:** The branch name must match the session branch (starts with `claude/`). Push to any other branch requires explicit user permission.

If push fails due to network errors, retry with exponential backoff: 2s → 4s → 8s → 16s (max 4 retries).

---

## Project Setup

> This section must be updated once a stack is chosen.

When initialized, document here:

```bash
# Install dependencies
<package-manager> install

# Start development server
<start-command>

# Run tests
<test-command>

# Lint and format
<lint-command>
```

---

## Development Conventions

> Update as the codebase grows.

### Code Style
- Follow the language's idiomatic style guide
- Prefer explicit over implicit
- Keep functions small and focused (single responsibility)
- Write self-documenting names; add comments only when logic is non-obvious
- Do not add docstrings or type annotations to code you did not change

### Testing
- Write tests alongside new features
- Test behavior, not implementation details
- Aim for meaningful coverage, not 100% line coverage
- Name tests descriptively: `it("returns 404 when user not found")`
- Run the test suite after every change

### Error Handling
- Validate at system boundaries (user input, external APIs)
- Do not add defensive validation for internal invariants
- Surface errors early; fail fast

### Security
- Never commit secrets, API keys, or credentials
- Use environment variables for configuration
- Sanitize all external input before use
- Follow OWASP Top 10 practices

---

## AI Assistant Instructions

### Core Rules

1. **Read before editing** — always read existing files before modifying them
2. **Minimal changes** — only change what is necessary for the task
3. **No over-engineering** — no abstractions, helpers, or features beyond what was explicitly asked
4. **No guessing** — if requirements are unclear, ask before implementing
5. **Test awareness** — run the test suite after making changes if one exists
6. **Branch discipline** — develop on the designated `claude/<session-id>` branch; never push to `master` without explicit permission
7. **Commit incrementally** — small, focused commits with descriptive messages
8. **Update this file** — when new frameworks, tools, or conventions are adopted, keep CLAUDE.md accurate

### Workflow Checklist

Before starting any task:
- [ ] Confirm the target branch from the task description
- [ ] Check out or create the correct `claude/<session-id>` branch
- [ ] Read all files relevant to the task

During the task:
- [ ] Make the minimum necessary change
- [ ] Do not refactor surrounding code unless asked
- [ ] Do not add comments, docstrings, or type hints to unchanged code

After completing the task:
- [ ] Run tests if a test suite exists
- [ ] Commit with a clear message
- [ ] Push with `git push -u origin <branch-name>`

### What AI Assistants Must Not Do

- Push to `master` or `main` without explicit user instruction
- Create files that were not asked for
- Add error handling for scenarios that cannot occur
- Add backwards-compatibility shims for removed code
- Introduce security vulnerabilities (injection, XSS, hardcoded secrets)
- Retry a tool call the user has denied — adjust the approach instead

---

## Updating This File

When the project evolves significantly — stack chosen, tooling added, architecture decisions made — update the relevant sections above. This file is the primary source of truth for AI assistants onboarding to the codebase.
