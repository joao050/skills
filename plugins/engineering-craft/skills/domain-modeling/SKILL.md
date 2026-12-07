---
name: domain-modeling
description: >-
  Builds and sharpens a project's ubiquitous domain language, challenging fuzzy
  terms against GLOSSARY.md and recording high-stakes Architecture Decision Records
  (ADRs) inline. Use when modeling domain concepts, editing GLOSSARY.md, or deciding
  whether to record an ADR.
---

# Domain Modeling (Antigravity Edition)

Actively build and sharpen the project's domain model as design decisions happen: challenge overloaded terms, probe boundaries with concrete scenarios, and update `GLOSSARY.md` and ADRs inline as terms crystallize.

## File Structure & Graceful Discovery

1. Check existing workspace layout before creating new directories:
   - **Single vs. multi-context repos:** Most repos have a single [bounded context](https://martinfowler.com/bliki/BoundedContext.html) (in the DDD sense) with one root `GLOSSARY.md`. If `GLOSSARY-MAP.md` exists at the repository root, read it to locate per-context glossaries and ADR folders.
   - **Existing project docs convention:** If the project already stores architecture documents in `docs/adr/` (or consolidates architecture decisions in an existing file referenced by `PROJECT_MAP.md`), follow that convention cleanly.
   - **Default lazy creation:** Create `GLOSSARY.md` at the repo root only when the first domain term settles, and `docs/adr/` only when an ADR meets all three bar criteria below.

## Active Discipline During Design

- **Challenge against `GLOSSARY.md`:** When a term contradicts an existing definition in `GLOSSARY.md`, surface the mismatch immediately and ask which meaning is canonical.
- **Sharpen fuzzy terms:** Replace vague placeholders ("item", "account", "handler", "session") with precise domain nouns and list rejected synonyms under `_Avoid_`.
- **Stress-test with concrete edge scenarios:** Invent concrete boundary cases to clarify relationships between domain concepts.
- **Cross-check against source code:** Verify claims against actual code (`read_file`, guided by `PROJECT_MAP.md` when available) and flag discrepancies between mental model and implementation.
- **Update `GLOSSARY.md` inline:** Capture settled domain terms immediately using [`GLOSSARY-FORMAT.md`](./GLOSSARY-FORMAT.md). Keep `GLOSSARY.md` free of implementation details.

## Offer ADRs Sparingly

Only offer to write an ADR (using [`ADR-FORMAT.md`](./ADR-FORMAT.md)) when **all three** hold:

1. **Hard to reverse:** Changing course later carries meaningful cost.
2. **Surprising without context:** A future reader or reviewer would ask *"Why did they build it this way?"*
3. **Result of a real trade-off:** Genuine alternatives existed and one was chosen for load-bearing reasons.
