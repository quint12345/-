# CLAUDE.md — Repository Constitution & LLM Wiki Schema

> This file is the **schema layer** of this repository's knowledge base. It defines structure,
> conventions, and workflows for AI assistants. It is a living document — update it on every
> meaningful ingest, refactor, or architectural decision. Do not let it go stale.
>
> Inspired by [Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):
> rather than re-deriving understanding from raw files on each session, this document is a
> *persistent, compounding artifact* — pre-built knowledge with cross-references, flagged
> contradictions, and synthesized context that accumulates over time.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Repository Structure](#2-repository-structure)
3. [Development Workflow](#3-development-workflow)
4. [Code Conventions](#4-code-conventions)
5. [Testing](#5-testing)
6. [Key Concepts & Architecture](#6-key-concepts--architecture)
7. [LLM Wiki Operations](#7-llm-wiki-operations)
8. [Known Issues & Contradictions](#8-known-issues--contradictions)
9. [Change Log](#9-change-log)

---

## 1. Project Overview

> **Status**: Repository initialized. No source code committed yet.
> Update this section immediately when the first code lands.

| Field | Value |
|---|---|
| **Purpose** | _TBD — describe what this project does in one sentence_ |
| **Language(s)** | _TBD_ |
| **Framework(s)** | _TBD_ |
| **Primary audience** | _TBD_ |
| **Deployment target** | _TBD (browser / server / CLI / library)_ |

### What this project does
_Replace this paragraph with a plain-English description of the core problem this codebase solves and how it solves it. Write it as if briefing a new engineer on day one._

### What this project does NOT do
_List explicit non-goals or out-of-scope concerns. This prevents scope creep and misdirected AI suggestions._

---

## 2. Repository Structure

> Update this map whenever directories are added, removed, or repurposed.

```
/
├── CLAUDE.md          ← you are here (schema layer)
├── README.md          ← human-facing introduction (create separately)
│
├── src/               ← application source code (to be created)
├── tests/             ← test suite (to be created)
├── docs/              ← additional documentation (to be created)
│
├── .github/
│   └── workflows/     ← CI/CD pipelines (to be created)
│
└── [config files]     ← e.g. tsconfig.json, pyproject.toml, etc.
```

### Entry points
| File | Purpose |
|---|---|
| _TBD_ | Main entry point |

### Critical files
_List files that are especially important to understand — unusual, load-bearing, or frequently edited._

---

## 3. Development Workflow

### Branch strategy
- **`main`** — production-ready, protected
- **`claude/*`** — AI-assisted feature branches (this convention is already in use)
- **`feat/*`** — human-authored feature branches
- **`fix/*`** — bug fixes
- **`chore/*`** — non-functional changes (deps, config, docs)

### Setup
```bash
# Clone and install (fill in once stack is decided)
git clone <repo>
cd <repo>
# e.g.: npm install / pip install -e . / cargo build
```

### Run locally
```bash
# Fill in once stack is decided
# e.g.: npm run dev / uvicorn main:app --reload / cargo run
```

### Before committing
```bash
# Run these checks before every commit (fill in once stack is decided):
# e.g.: npm run lint && npm test
# e.g.: ruff check . && pytest
# e.g.: cargo fmt --check && cargo test
```

### CI pipeline
> Describe CI steps once `.github/workflows/` files are added.
> At minimum, CI should run: lint → typecheck → test → build.

---

## 4. Code Conventions

> Populate these when the stack is confirmed. Stubs are provided for common choices.

### Style
- _Formatter_: TBD (e.g. Prettier / Black / rustfmt)
- _Linter_: TBD (e.g. ESLint / Ruff / Clippy)
- _Max line length_: TBD
- Run the formatter before committing; CI enforces it.

### Naming
- _Files_: TBD (e.g. kebab-case for TS, snake_case for Python)
- _Variables/functions_: TBD
- _Types/Classes_: TBD (PascalCase is standard across most languages)
- _Constants_: TBD (e.g. SCREAMING_SNAKE)

### Comments
- Write comments only when the **why** is non-obvious — a hidden constraint, a workaround, a subtle invariant.
- Do not explain *what* the code does (the code does that). Do not reference issue numbers or PR titles in comments.

### Commits
- Use [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): description`
- Types: `feat`, `fix`, `chore`, `docs`, `test`, `refactor`, `perf`
- Keep the subject line under 72 characters.
- Example: `feat(auth): add JWT refresh token rotation`

### Error handling
- Validate at system boundaries (user input, external APIs, environment variables). Trust internal code.
- Do not add defensive error handling for impossible states.

### Security
- Never commit secrets, tokens, or credentials. Use environment variables.
- Sanitize all user-supplied input before use in queries, commands, or rendering.
- Default to least privilege (narrow permissions, short-lived tokens).

---

## 5. Testing

> Fill in once test infrastructure is established.

### Test types
| Type | Location | Command | When to run |
|---|---|---|---|
| Unit | `tests/unit/` | _TBD_ | Always |
| Integration | `tests/integration/` | _TBD_ | Pre-push |
| E2E | `tests/e2e/` | _TBD_ | CI only |

### Test conventions
- Test behavior, not implementation. Don't test private internals.
- A test file lives next to (or mirrors the path of) the module it tests.
- Test names should read as sentences: `it("returns 401 when token is expired")`.
- Do not mock what you own; mock what you don't (external APIs, filesystem, clock).

### Coverage
- Target: _TBD_ (e.g. 80% line coverage minimum; CI blocks merges below threshold)

---

## 6. Key Concepts & Architecture

> This section is the heart of the LLM Wiki. Each time a non-trivial architectural decision is
> made, add a brief entry here. Cross-reference related entries. Flag tensions or trade-offs.

### Decisions log (ADR-style)
_Add entries in the format below as decisions are made._

```
#### [YYYY-MM-DD] Decision title
- **Context**: What problem were we solving?
- **Decision**: What did we choose?
- **Alternatives considered**: What else was on the table?
- **Consequences**: What does this make easier or harder?
- **Related**: Links to other concepts or files
```

### Domain glossary
_Define key domain terms here so that AI assistants and new contributors share the same vocabulary._

| Term | Definition |
|---|---|
| _TBD_ | _TBD_ |

---

## 7. LLM Wiki Operations

> These are operational protocols for AI assistants working in this repository.
> Adapted from Karpathy's LLM Wiki schema concept.

### Ingest (when new code or docs land)
When a significant new file, module, or document is added:
1. Read and understand the new content.
2. Update **Section 2** (Repository Structure) if paths changed.
3. Update **Section 6** (Key Concepts) with any new architectural decisions.
4. Add an entry to **Section 9** (Change Log).
5. Flag any contradictions with existing documentation in **Section 8**.
6. A typical ingest should touch 3–8 sections of this file.

### Query (when answering questions about the codebase)
1. Read this CLAUDE.md first — it is synthesized knowledge, faster than raw file traversal.
2. Use it to identify *where* to look (Section 2) and *why* things are the way they are (Section 6).
3. If an exploration surfaces new understanding not captured here, file it back into the wiki.

### Lint (periodic health check — run when the codebase changes significantly)
- [ ] Are all paths in Section 2 still accurate?
- [ ] Does Section 1 still describe what the project actually does?
- [ ] Are there orphaned concepts in Section 6 that no longer apply?
- [ ] Are there contradictions between Section 4 conventions and the actual code?
- [ ] Is the Change Log current?
- [ ] Are there undocumented major modules?

### AI assistant rules
1. **Always read this file first** at the start of a session involving this repository.
2. **Update this file** after any non-trivial change (new module, architectural shift, convention change).
3. **Do not over-engineer.** Solve the stated problem; do not add abstractions for hypothetical futures.
4. **Security first.** Never introduce command injection, SQL injection, XSS, or hard-coded secrets.
5. **Confirm before destructive actions**: force-push, branch deletion, production deployments, schema migrations.
6. **Commit on the right branch.** Current AI branch: `claude/create-claude-md-982Wp`.

---

## 8. Known Issues & Contradictions

> Keep this section honest. When two parts of the codebase conflict, or a known bug exists, log it
> here so AI assistants don't confidently give wrong answers.

| ID | Description | Status | Related |
|---|---|---|---|
| — | No issues logged yet | — | — |

---

## 9. Change Log

> Append-only. Format: `YYYY-MM-DD | actor | summary of changes`.
> This is the audit trail of how this wiki itself evolved.

| Date | Actor | Summary |
|---|---|---|
| 2026-05-19 | Claude (claude-sonnet-4-6) | Initial CLAUDE.md created. Repository is empty; all sections stubbed for population as code lands. LLM Wiki schema applied per Karpathy's framework. |
