# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

**Last Updated:** 2026-02-26
**Repository:** `huntingnet1000/takashi`

---

## Repository Status

This repository is currently **empty** — no application code, dependencies, or configuration files exist yet. Only this CLAUDE.md exists as the initial commit.

**Current structure:**
```
takashi/
└── CLAUDE.md   ← only file; added in the first commit
```

When a stack is chosen, update the [Project Setup](#project-setup) section below and remove this notice.

---

## Git Workflow

### Branches
| Branch pattern | Purpose |
|---|---|
| `main` / `master` | Production-ready code — never commit directly |
| `claude/<session-id>` | AI-assisted sessions — one branch per session |
| `feature/<short-description>` | New features |
| `fix/<short-description>` | Bug fixes |

### Active session branch
The current Claude Code session develops on:
```
claude/claude-md-mm2qeknjk1hjmz3i-Sgwy8
```

### Commit Conventions
Use clear, imperative commit messages:
```
Add user authentication module
Fix null pointer in payment processor
Refactor database connection pooling
```

Prefix with a type as the project grows:
| Prefix | When to use |
|---|---|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation only |
| `refactor:` | Code restructuring without behavior change |
| `test:` | Adding or updating tests |
| `chore:` | Build process, tooling, dependency updates |

### Push Workflow
```bash
git push -u origin <branch-name>
```

Never push directly to `main` / `master` without explicit permission.

---

## Project Setup

> **TODO:** Fill in this section once a stack is chosen.

When a stack is chosen, document here:

```bash
# Install dependencies
<package-manager> install

# Run development server
<start-command>

# Run tests
<test-command>

# Lint and format
<lint-command>
```

Document:
- Language and runtime version
- Package manager and install command
- How to start the development server
- How to run the test suite
- How to run the linter/formatter

---

## Development Conventions

> **TODO:** Update this section as the codebase grows.

### Code Style
- Follow the language's idiomatic style guide
- Prefer explicit over implicit
- Keep functions small and focused (single responsibility)
- Write self-documenting names; add comments only when logic is non-obvious

### Testing
- Write tests alongside new features
- Aim for meaningful coverage, not 100% line coverage
- Test behavior, not implementation details
- Name tests descriptively: `it("returns 404 when user not found")`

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
2. **Minimal changes** — only change what is necessary for the task at hand
3. **No over-engineering** — avoid adding abstractions, helpers, or features beyond what was asked
4. **No guessing** — if requirements are unclear, ask before implementing
5. **Test awareness** — if a test suite exists, run it after making changes
6. **Branch discipline** — develop on the designated `claude/<session-id>` branch; never push to `main` without explicit permission
7. **Commit incrementally** — make small, focused commits with descriptive messages
8. **Update this file** — when new frameworks, tools, or conventions are adopted, update CLAUDE.md

### Git Operations
- Always use `git push -u origin <branch-name>` when pushing
- Branch names must start with `claude/` and end with the session ID suffix
- Retry push on network failure using exponential backoff (2s, 4s, 8s, 16s — max 4 retries)
- Fetch specific branches: `git fetch origin <branch-name>`

### What Not To Do
- Do not commit to `main` / `master` directly
- Do not add docstrings, comments, or type annotations to code you did not change
- Do not add features, refactoring, or "improvements" beyond what was asked
- Do not create helper utilities or abstractions for one-time operations
- Do not introduce backwards-compatibility shims for removed code
- Do not add error handling for scenarios that cannot happen

### Security Rules
- Never commit `.env` files, API keys, tokens, or credentials
- Do not introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities
- Fix insecure code immediately if discovered

---

## Updating This File

Whenever the project evolves significantly (new stack chosen, new tooling added, architecture decisions made), update the relevant sections above and bump the **Last Updated** date at the top. Keep this file accurate — it is the primary source of truth for AI assistants onboarding to this codebase.
