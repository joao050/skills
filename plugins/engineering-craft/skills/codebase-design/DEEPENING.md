# Deepening

How to deepen a cluster of shallow modules safely according to its dependency profile. Uses the vocabulary in [`SKILL.md`](./SKILL.md).

## Dependency Categories

1. **In-process:** Pure computation or in-memory state with no I/O. Merge shallow wrappers directly behind one clean interface and test through that interface. No adapter needed.
2. **Local-substitutable:** Dependencies with faithful local test stand-ins (e.g., SQLite `:memory:`, temporary directories, local embedded DBs). Keep the seam internal and test the deepened module using the local stand-in.
3. **Remote / Cross-Process Owned (Ports & Adapters):** Services or engines across an IPC, WASM, or network seam (e.g., a UCI chess engine or microservice). Define a clean port interface at the seam with a production adapter and a fast in-memory test adapter.
4. **True External (Mock / Fake Gateway):** Third-party APIs you do not control (Spotify, Stripe, external LLM providers). Inject a domain-shaped gateway port and test with a deterministic fake/mock adapter.

## Testing Strategy: Replace, Don't Layer

- Once behavioral tests exist at the deepened module's public interface, delete brittle unit tests coupled to retired shallow wrappers.
- Assert on observable outcomes across the interface so internal refactors never break tests.
