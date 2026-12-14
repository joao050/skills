---
name: tdd
description: >-
  Drives disciplined Test-Driven Development (Red-Green-Refactor) one vertical
  slice at a time at pre-agreed public seams. Use when the user asks for TDD,
  mentions red-green-refactor, or wants to build features or fix bugs test-first.
---

# Test-Driven Development (Antigravity Edition)

TDD is the disciplined **Red -> Green -> Refactor** feedback loop executed one vertical slice at a time. Consult every section below before and during each slice.

## Step 0: Context & Workspace Rules Check

1. Check `PROJECT_MAP.md`, `GLOSSARY.md`, `docs/adr/`, and workspace rules (`GEMINI.md`, `AGENTS.md`, `.agent/rules/`) if they exist:
   - Match domain terminology from `GLOSSARY.md` in test names and public interfaces.
   - Detect the repository's native test runner (`pytest`, `vitest`, `jest`, `cargo test`, `go test`, `node --test`, etc.).
   - **Guided / Pedagogical Workspaces:** If workspace rules enforce incremental learning or "Zero-Blackbox" checkpoints, pause cleanly after each vertical slice so the developer can inspect and verify every step.
2. Read [`tests.md`](./tests.md) for good vs. bad test patterns and [`mocking.md`](./mocking.md) for boundary mocking rules. When designing or reshaping an interface, read [`../codebase-design/SKILL.md`](../codebase-design/SKILL.md).

## What a Good Test Is

Tests verify observable behavior through **public interfaces**, never internal implementation details. Internal structure can be refactored completely without breaking tests. A good test reads like a behavioral specification (e.g., `test_player_cannot_move_out_of_turn` or `"user can checkout with valid cart"`).

## Seams: Where Tests Live

A **seam** is the public interface where behavior is observed without reaching into private internals.

- **Test only at pre-agreed seams.** Before writing the first test, state the proposed public interface and seam(s) — with a one-line note on what each seam catches and what it leaves out — and confirm with the user.
- Never write tests against unconfirmed internal helpers when the public module interface can exercise the behavior directly.

## Anti-Patterns to Reject

- **Implementation-coupled tests:** Mocking internal collaborators, calling private helpers, or asserting on internal call counts/DB rows when a public retrieval interface exists.
- **Tautological tests:** Recomputing expected output using the exact same formula as production code (`assert calc(a, b) == a + b`). Expected values must come from independent concrete literals or worked examples.
- **Mock drift:** A boundary mock or fake returns, raises, or writes something the real external dependency never would, so tests pass against behavior that doesn't exist. Anchor every boundary mock to an independent source of truth: a recorded response/fixture, the dependency's official docs or types, or a contract test.
- **Horizontal slicing (bulk test dumps):** Never write 15 failing tests upfront and then dump the entire module at once. Work in **vertical tracer-bullet slices**: 1 failing test -> 1 minimal green implementation -> repeat.

## Rules of the Loop

1. **Red first (verified):** Write *one* failing test for the current vertical slice and run the test suite via `run_command` to confirm it fails for the expected reason (not a syntax or import error).
2. **Minimal Green:** Write only enough production code to make that test (and all prior tests) pass. Do not add speculative features for future slices. Run the test command to confirm green.
3. **Refactor safely:** Only when green, clean up duplication or sharpen internal structure while keeping all tests green.
4. **Sync task state (if applicable):** Once all slices pass the full test suite, update `PROJECT_TASKS.md` / `PROJECT_MAP.md` if the workspace uses them.
