---
name: improve-codebase-architecture
description: >-
  Surveys a codebase (or targeted subsystem) for shallow modules and coupling leaks,
  presents before/after deepening candidates visually, and grills through the chosen
  refactor. Use when the user asks to run improve-codebase-architecture, audit module
  depth, reduce coupling, or find high-leverage refactoring seams.
---

# Improve Codebase Architecture (Antigravity Edition)

Surface real architectural friction and propose **deepening opportunities**: refactors that collapse shallow pass-through layers and leaky coupling into **deep modules** with small, testable interfaces.

## Preparation

1. Read [`../codebase-design/SKILL.md`](../codebase-design/SKILL.md) and [`../codebase-design/DEEPENING.md`](../codebase-design/DEEPENING.md) via `read_file`. Use their exact vocabulary (**module**, **interface**, **implementation**, **depth**, **deep**, **shallow**, **seam**, **adapter**, **leverage**, **locality**).
2. Check for `GLOSSARY.md` and `docs/adr/` (or `docs/` architecture records) so domain vocabulary is respected and settled ADRs are not blindly re-litigated.

## Process

### 1. Scoped, Token-Smart Exploration (Graceful Fallback)

**Scope before scanning (YAGNI):** Deepening pays off most in code that changes frequently or hurts right now.

1. **Target selection:**
   - If the user named a module, directory, or pain point, focus strictly there.
   - Else if `PROJECT_MAP.md` exists at the workspace root, read `PROJECT_MAP.md` (and `PROJECT_TASKS.md` if present) first to identify core modules without blind full-tree scans, strictly skipping any prohibited/sensitive paths listed in workspace rules (`.env`, `.db`, session dirs, data dumps).
   - Otherwise, inspect recent commit hotspots (`git log -n 30 --stat --oneline`) to focus on active areas first.
2. **Friction analysis (single pass — avoid subagent fan-out):**
   Read the candidate modules surgically (or delegate **at most one** read-only `research` subagent via `invoke_subagent` if the codebase is large and you want your main context clean). Look for:
   - Where understanding one concept requires bouncing across many tiny files
   - **Shallow modules** whose interface is nearly as complex as their implementation
   - Pure helpers extracted solely for unit testing while real bugs hide in caller wiring (lost **locality**)
   - Tightly coupled modules leaking across seams
   - Apply the **deletion test**: would merging/deleting a thin wrapper concentrate complexity behind one cleaner interface?

### 2. Present Visual Candidates (Sandbox-Safe Artifact + HTML)

Do **not** dump files into OS `$TMPDIR` or call shell `xdg-open`/`start` (which fails in sandboxed environments). Instead:

1. **Standalone Visual HTML Report:** Write a self-contained HTML report following [`HTML-REPORT.md`](./HTML-REPORT.md) into the Antigravity conversation scratch folder (`<Artifact Directory Path>/scratch/architecture-review.html`) and give the user a clickable `[architecture-review.html](file:///...)` link.
2. **User-Facing Artifact Summary (or Inline Preview):** Also create a concise user-facing Antigravity Markdown artifact (`<Artifact Directory Path>/architecture_review.md`) containing Mermaid before/after diagrams, badges (`Strong`, `Worth exploring`, `Speculative`), dependency category (`in-process`, `local-substitutable`, `ports & adapters`, `mock`), and a **Top Recommendation** so the user can inspect everything directly inside Antigravity without leaving the IDE!

Do **not** write refactored code yet. Ask the user: *"Which candidate would you like to explore and stress-test?"*

### 3. Frontier Grilling & Optional Design-It-Twice

Once the user picks a candidate:

1. **Load domain modeling first:** Read [`../domain-modeling/SKILL.md`](../domain-modeling/SKILL.md) via `read_file` *before* starting the grilling rounds so domain vocabulary, `GLOSSARY.md` updates, and ADR criteria stay active throughout the interview.
2. **Walk the decision tree in rounds:** Grill through constraints, seam placement, what sits behind the interface, and which existing tests get replaced by interface-level tests — recommending a default answer for each question. Apply `domain-modeling` side effects inline as decisions crystallize (updating `GLOSSARY.md` when new module concepts emerge, and offering an ADR only for hard-to-reverse architectural trade-offs).
3. **Optional Design-It-Twice:** If multiple radically different interface shapes are worth comparing, read [`../codebase-design/DESIGN-IT-TWICE.md`](../codebase-design/DESIGN-IT-TWICE.md) and compare 2–3 distinct interface designs (inline by default to conserve tokens, or via `invoke_subagent` only if the user asks for deep multi-agent exploration).
