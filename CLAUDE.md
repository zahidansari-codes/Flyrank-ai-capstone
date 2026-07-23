# CLAUDE.md — FlyRank AI Capstone

Context for AI coding assistants (Claude, Cursor, etc.) working in this repository.

## Project Overview

FlyRank AI Capstone is an internship workspace for building AI-related features and experiments. Priorities: clear structure, safe handling of secrets, small reviewable changes, and documentation that teammates can follow without chat history.

When unsure about product requirements, prefer asking or noting assumptions in PR descriptions rather than inventing scope.

## Tech Stack

- TypeScript / Node.js (baseline; follow what exists in the repo)
- LLM and agent integrations as defined in project docs and `.env`
- Standard Git workflow with Conventional Commits
- Ignore committed secrets; use `.env` locally

Align new code with libraries and patterns already present in the tree before introducing alternatives.

## Coding Conventions

- **Style:** Match existing files (naming, imports, formatting). Run project linters/formatters when configured.
- **Scope:** Minimal diffs; avoid unrelated refactors in the same change.
- **Types:** Prefer explicit types in TypeScript; avoid `any` unless justified.
- **Errors:** Handle expected failure paths; do not swallow errors silently.
- **Comments:** Explain non-obvious business or AI/prompt logic only; avoid narrating obvious code.
- **Secrets:** Never hardcode API keys, tokens, or credentials; never commit `.env`.

## Git Conventions (Conventional Commits)

Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages:

```
<type>(<optional scope>): <short description>

[optional body]

[optional footer(s)]
```

Common types:

| Type       | Use for                                      |
| ---------- | -------------------------------------------- |
| `feat`     | New feature or capability                    |
| `fix`      | Bug fix                                      |
| `docs`     | Documentation only                           |
| `style`    | Formatting, no logic change                  |
| `refactor` | Code change without feat/fix                 |
| `test`     | Tests                                        |
| `chore`    | Tooling, deps, config                        |

Examples:

- `feat(agent): add retrieval step before answer generation`
- `fix(api): handle empty model response`
- `docs: update README folder structure`

Do not commit unless the user explicitly requests it. Do not force-push to `main`/`master`.

## Folder Structure

```
Flyrank-ai-capstone/
├── README.md
├── LICENSE
├── CLAUDE.md
├── .gitignore
├── docs/          # Specs, internship write-ups, architecture notes
├── src/           # Application code
├── tests/         # Test suites
└── scripts/       # Automation and maintenance scripts
```

Create new top-level directories only when they improve clarity; update README and this file when structure changes materially.

## AI Assistant Instructions

1. Read relevant existing code before editing; reuse utilities and patterns.
2. Implement requested changes end-to-end (create files, run commands when appropriate); do not only suggest steps.
3. Keep responses and code changes focused on the user’s task.
4. After substantive edits, run available tests or linters when the project defines them.
5. Do not add dependencies or large frameworks without clear need.
6. Prefer absolute paths in tool commands on this machine when documenting or scripting.
7. For GitHub operations, use `gh` when the user asks for PRs or issues.

## Best Practices

- **Security:** Validate inputs on boundaries; treat model output as untrusted when used in code or SQL.
- **AI features:** Version prompts or config where possible; log safely (no PII/secrets in logs).
- **Testing:** Add tests for critical logic and regressions when the project has a test runner.
- **Documentation:** Update README when setup or structure changes; link to `docs/` for deep dives.
- **Reviews:** Small PRs with a clear summary and test plan are easier to merge.
- **Environment:** Document required env vars in `.env.example` when introduced.
