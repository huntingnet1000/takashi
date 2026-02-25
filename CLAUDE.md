# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

---

## Repository Status

This repository is currently **empty** — no application code, dependencies, or configuration files exist yet. This CLAUDE.md was created as the initial commit to establish conventions for future development.

---

## Git Workflow

### Branches
- `main` / `master` — production-ready code; never commit directly
- `claude/<session-id>` — branches created by AI-assisted sessions
- Feature branches should follow: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`

### Commit Conventions
Use clear, imperative commit messages:
```
Add user authentication module
Fix null pointer in payment processor
Refactor database connection pooling
```

Prefix with a type when the project grows:
- `feat:` — new feature
- `fix:` — bug fix
- `docs:` — documentation only
- `refactor:` — code restructuring without behavior change
- `test:` — adding or updating tests
- `chore:` — build process, tooling, dependency updates

### Push Workflow
```bash
git push -u origin <branch-name>
```

---

## Project Setup

> This section should be updated once the project is initialized.

When a stack is chosen, document here:
- Language and runtime version
- Package manager and install command
- How to start the development server
- How to run the test suite
- How to run the linter/formatter

Example template (fill in when applicable):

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

---

## Development Conventions

> Update this section as the codebase grows.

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

When working in this repository as an AI assistant:

1. **Read before editing** — always read existing files before modifying them
2. **Minimal changes** — only change what is necessary for the task at hand
3. **No over-engineering** — avoid adding abstractions, helpers, or features beyond what was asked
4. **No guessing** — if requirements are unclear, ask before implementing
5. **Test awareness** — if a test suite exists, run it after making changes
6. **Branch discipline** — develop on the designated `claude/<session-id>` branch; never push to `main` without explicit permission
7. **Commit incrementally** — make small, focused commits with descriptive messages
8. **Update this file** — when new frameworks, tools, or conventions are adopted, update CLAUDE.md to reflect them

---

## Updating This File

Whenever the project evolves significantly (new stack chosen, new tooling added, architecture decisions made), update the relevant sections above. Keep this file accurate — it is the primary source of truth for AI assistants onboarding to this codebase.
