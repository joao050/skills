# ADR Format

ADRs live in `docs/adr/` and use sequential numbering: `0001-slug.md`, `0002-slug.md`, etc. Create `docs/adr/` lazily only when the first ADR is needed.

## Template

```markdown
# {Short title of the decision}

{1–3 sentences: context, what was decided, and why.}
```

## Optional Sections (only when they add genuine value)

- **Considered Options:** Rejected alternatives worth remembering so future contributors do not re-propose them blindly.
- **Consequences:** Non-obvious downstream trade-offs or operational constraints.

## Lifecycle

Code remains the source of truth for *what* the system does; ADRs record *why*. When a decision is superseded, write a new ADR noting the retired approach under Considered Options and remove the obsolete ADR (Git history preserves it).
