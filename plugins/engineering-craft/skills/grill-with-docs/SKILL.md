---
name: grill-with-docs
description: >-
  Conducts a structured frontier design-tree interview that simultaneously builds
  and sharpens the project's domain model, updating GLOSSARY.md and ADRs inline.
  Use when the user explicitly asks for grill-with-docs, or wants a design interview
  that captures domain vocabulary and Architecture Decision Records as decisions settle.
---

# Grill With Docs (Antigravity Edition)

Run a structured, multi-round **design-tree interview** while actively sharpening the project's **domain model** (`GLOSSARY.md` and `docs/adr/`).

> **Note vs. `/grill-me`:** Unlike a plain interview, `grill-with-docs` treats terminology and irreversible architectural trade-offs as first-class deliverables, updating `GLOSSARY.md` and ADRs inline as branches of the design tree settle.

## Step 0: Context-Aware Preflight (Graceful Fallback)

Before asking the user anything, gather facts silently and token-efficiently:

1. **Check workspace orientation files first (if present):**
   - If `PROJECT_MAP.md` or `PROJECT_TASKS.md` exists at the repository root, read them first to locate relevant modules without blind directory scans, and strictly respect any sensitive/excluded paths declared in `GEMINI.md`, `AGENTS.md`, or `.agent/rules/`.
   - Read `GLOSSARY.md` (or `GLOSSARY-MAP.md`) and relevant files in `docs/adr/` (or `docs/`) if they exist.
   - If none of these files exist, perform a lightweight, targeted check of the relevant directory or files mentioned by the user.
2. **Read sibling discipline:** Read [`../domain-modeling/SKILL.md`](../domain-modeling/SKILL.md) with `read_file` so you apply the exact glossary and ADR criteria throughout the session.

## Step 1: Frontier Design-Tree Interview Loop

Map the problem as a **design tree**: every decision branches into downstream decisions that depend on it.

1. **Compute the current frontier:** Identify every open decision whose prerequisites are already settled — questions you can ask *right now* without guessing at upstream answers.
2. **Find facts yourself:** Never ask the user a factual question about the codebase or environment that you can verify via `read_file` (using surgical `StartLine`/`EndLine` ranges when files are large) or a read-only `research` subagent (`invoke_subagent`). Reserve questions strictly for **design decisions and domain trade-offs**.
3. **Ask one frontier round at a time:** Format each question clearly with your recommended default so a simple "yes" accepts the recommendation:

```markdown
❓ **Q1** - **<Question Title>**: <Concise context, trade-offs, and options>

➡️ **Recommended:** <Your concrete recommendation and why>

---

❓ **Q2** - **<Question Title>**: <Concise context, trade-offs, and options>

➡️ **Recommended:** <Your concrete recommendation and why>
```

4. **Wait for the user's answers**, then recompute the frontier for the next round. Never ask downstream questions whose answers depend on an unsettled question in the current round.

## Step 2: Inline Domain Modeling Side-Effects

As each round resolves decisions, apply [`../domain-modeling/SKILL.md`](../domain-modeling/SKILL.md) immediately:

- **Challenge fuzzy or conflicting terms:** Call out mismatches against `GLOSSARY.md` or overloaded terms right inside the round.
- **Update `GLOSSARY.md` inline:** When a canonical domain term crystallizes, create or update `GLOSSARY.md` immediately following [`../domain-modeling/GLOSSARY-FORMAT.md`](../domain-modeling/GLOSSARY-FORMAT.md).
- **Offer ADRs sparingly:** When a settled decision is (1) hard to reverse, (2) surprising without context, and (3) the result of a genuine trade-off, offer to record it in `docs/adr/` using [`../domain-modeling/ADR-FORMAT.md`](../domain-modeling/ADR-FORMAT.md).

## Completion Condition

The session ends when the frontier is empty — every branch of the design tree is resolved, every fact is looked up, and nothing is silently assumed. Summarize the settled design, list any `GLOSSARY.md` or ADR updates made, and wait for explicit user confirmation before writing implementation code or running `to-spec`.
