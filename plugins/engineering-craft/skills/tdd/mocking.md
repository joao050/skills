# When to Mock

Mock or fake at **true system boundaries** only:

- External third-party APIs (Spotify, Stripe, email providers, LLM gateways)
- Network / IPC boundaries across processes
- System clock / randomness (injectable clock or seed)
- Destructive OS / filesystem side effects when an in-memory or `tmp_path` fixture isn't appropriate

Do **not** mock:

- Your own domain modules, classes, or pure business logic
- Internal collaborators inside the same module
- Lightweight local state that can run directly in memory (e.g., SQLite `:memory:` or `pytest` `tmp_path`)

## Designing for Testability at Boundaries

1. **Use dependency injection (Ports & Adapters)**
   Pass external clients/gateways into the module or constructor rather than hardcoding network clients inside business logic:

   ```python
   # Easy to test with an in-memory fake adapter
   def sync_liked_tracks(user_id: str, music_gateway: MusicGateway) -> SyncReport:
       tracks = music_gateway.fetch_saved_tracks(user_id)
       ...
   ```

2. **Prefer explicit domain-shaped adapter methods over generic HTTP fetchers**
   Define specific operations (`fetch_saved_tracks`, `create_playlist`) rather than passing a raw `http_get(url, headers)` function that forces tests to branch on URL strings inside mocks.
