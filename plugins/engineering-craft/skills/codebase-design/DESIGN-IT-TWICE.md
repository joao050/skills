# Design It Twice (Antigravity Edition)

Based on John Ousterhout's *"Design It Twice"* principle: your first interface design is rarely the best. Use this pattern when exploring alternative interfaces for an important or deepened module.

## Token-Smart Execution Modes

- **Default Mode (Inline Synthesis — Token-Friendly):** Formulate 3 genuinely distinct interface designs directly in your turn, contrasting radical constraints:
  1. *Minimal Surface:* 1–3 entry points maximum; maximize leverage per call.
  2. *Caller Ergonomics:* Optimize for the 90% common caller path so default usage is trivial.
  3. *Ports & Adapters / Extensibility:* Explicit seam isolation for swappable engines, storage, or gateways.
- **Deep Mode (Parallel Subagents — On User Request):** Only when the user explicitly asks for multi-agent exploration, invoke `research` subagents via `invoke_subagent` with isolated briefs for each design constraint.

## Comparison Criteria

For each candidate design, show:
1. Public interface (types/signatures, invariants, error modes)
2. Short caller usage snippet
3. What complexity stays hidden behind the seam
4. Adapter & testing strategy (per [`DEEPENING.md`](./DEEPENING.md))

Contrast all candidates by **depth** (leverage), **locality** (where change concentrates), and **seam placement**, then give an opinionated recommendation (or hybrid) with clear rationale.
