---
name: to-spec
description: >-
  Synthesizes the current conversation and codebase context into a structured,
  seam-oriented specification without re-interviewing the user. Use when the user
  asks to run to-spec, turn a settled plan/grilling discussion into a formal spec,
  or prepare a feature specification with test seams and implementation decisions.
---

# To Spec (Antigravity Edition)

Turn the current conversation context and codebase understanding into a clear, durable specification focused on **deep modules** and **test seams**. Do **not** run another interview loop; synthesize what has already been discussed and only verify the proposed test seams.

## Process

### 1. Context-Aware Grounding (Graceful Fallback)

If you haven't already grounded against the repository in this session:

- **Workspace Map First:** Check whether `PROJECT_MAP.md`, `PROJECT_TASKS.md`, `GLOSSARY.md`, and `docs/adr/` exist at the workspace root.
  - **If `PROJECT_MAP.md` exists:** Use it to locate relevant modules surgically (`read_file` with `StartLine`/`EndLine` where appropriate) without broad recursive scans, respecting any sensitive-file exclusions in `GEMINI.md` / `AGENTS.md` / `.agent/rules/`.
  - **If `PROJECT_MAP.md` does not exist:** Explore only the relevant modules directly.
- Consult [`../codebase-design/SKILL.md`](../codebase-design/SKILL.md) via `read_file` so module, interface, depth, seam, and adapter terminology is exact.
- Use `GLOSSARY.md` domain terms consistently (if present) and respect existing ADRs.

### 2. Confirm Test Seams

Sketch out the **seams** (public interfaces) at which the feature will be tested:

- Prefer existing seams over introducing new ones.
- Test at the highest meaningful seam possible — the fewer seams across the codebase, the better (ideal is one).
- Briefly confirm with the user that these proposed seams match expectations before finalizing the spec destination if uncertain.

### 3. Write & Persist the Spec (Universal Destination Rules)

Choose the output target gracefully based on the project's workflow (no mandatory tracker setup required):

1. **Explicit User Target:** If the user asked for a specific tracker or file path (e.g., GitHub Issue via `gh` or a custom `docs/` file), write it there.
2. **`PROJECT_TASKS.md` Workspace Convention:** If `PROJECT_TASKS.md` exists at the workspace root (and no external tracker was requested):
   - Write the full specification to `docs/specs/<slug>.md` (creating `docs/specs/` if needed).
   - Register or update the corresponding `#TASK-XX` item(s) in `PROJECT_TASKS.md`'s backlog referencing `docs/specs/<slug>.md`, preserving the file's exact numbering and formatting rules.
3. **Standard Repository Fallback:** Otherwise, write the specification to `docs/specs/<slug>.md` (or as a user-facing Markdown artifact if no workspace is active) and provide a clickable `file://` link.

## Specification Template

```markdown
# <Feature / Module Title>

## Problem Statement

The problem being solved from the user's or caller's perspective.

## Solution

The solution from the user's or caller's perspective.

## User Stories

Comprehensive numbered list covering normal flows and edge cases:

1. As a <actor>, I want <capability>, so that <benefit>.

## Implementation Decisions

- Modules to be built or deepened (and their public interfaces, invariants, and error modes)
- Seam placement and adapters (if external or cross-boundary dependencies vary)
- Architectural decisions, schema changes, and data contracts

*(Avoid brittle line numbers or full implementation dumps; inline short state-machine/schema shapes only when prose would be ambiguous.)*

## Testing Decisions

- Agreed test seam(s): what observable behavior is verified through the public interface
- What is mocked/faked at true system boundaries vs. exercised directly
- Existing test conventions in the repository (`pytest`, `vitest`, `jest`, `go test`, etc.)

## Out of Scope

Explicit boundaries of what this spec does NOT include.

## Further Notes

Optional constraints, rollout notes, or open follow-ups.
```
