# GLOSSARY.md Format

## Single-Context Structure (Default)

```markdown
# {Project / Context Name}

{One or two sentences describing what this domain context covers.}

## Language

**Match**:
A scheduled or completed game between two **Players** governed by a time control and validation rule.
_Avoid_: Game, round, session

**Player**:
A registered participant eligible to enter a **Tournament** or record a **Match**.
_Avoid_: User, client, member
```

## Rules

- **Be opinionated:** Pick one canonical term per concept and list synonyms to avoid under `_Avoid_`.
- **Keep definitions tight:** 1–2 sentences defining *what it is* in the domain, never implementation details (no SQL table names, HTTP routes, or framework classes).
- **Cross-link in bold:** Bold other glossary terms (`**Match**`) when referenced inside a definition.
- **Domain-specific only:** Never add generic programming concepts (e.g., cache, timeout, middleware).

## Multi-Context Repositories (`GLOSSARY-MAP.md`)

When multiple bounded contexts exist, `GLOSSARY-MAP.md` at the repo root links each context's `GLOSSARY.md` and documents upstream/downstream relationships between them.
