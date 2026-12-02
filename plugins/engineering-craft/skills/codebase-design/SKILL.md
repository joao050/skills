---
name: codebase-design
description: >-
  Shared architecture vocabulary and principles for designing deep modules with
  small, testable interfaces at clean seams. Use when designing or reviewing module
  interfaces, deciding seam placement and adapters, or supporting architecture
  reviews, specs, and TDD.
---

# Codebase Design (Antigravity Edition)

Design **deep modules**: substantial behavior hidden behind a small, clear interface placed at a clean seam and tested through that interface. Aim for **leverage** for callers, **locality** for maintainers, and natural **testability**.

## Canonical Vocabulary

Use these exact terms consistently (avoid drifting into vague words like "component", "service", "API", or "boundary"):

- **Module:** Any unit with an interface and an implementation (function, class, package, or subsystem slice).
- **Interface:** Everything a caller must know to use the module correctly — signature, invariants, ordering rules, error modes, and required configuration.
- **Implementation:** The internal code hidden behind the module's interface.
- **Depth:** Leverage at the interface — how much meaningful capability callers and tests get per unit of interface complexity they must learn (**deep** = small interface + rich implementation; **shallow** = wide pass-through interface + thin implementation).
- **Seam:** The location where a module's interface sits and where behavior can vary or be tested without editing internals.
- **Adapter:** A concrete implementation satisfying an interface at a seam (e.g., HTTP/Postgres in production vs. in-memory fake in tests).
- **Leverage:** Capability gained per unit of interface learned.
- **Locality:** Concentration of knowledge, change, and bug fixes inside one module rather than scattered across callers.

## Core Principles

1. **Depth is a property of the interface, not line count.** Padding internals does not make a module deep; hiding complexity behind a simpler contract does.
2. **The Deletion Test.** Imagine deleting the module: if complexity vanishes, it was a shallow pass-through wrapper; if complexity leaks out across `N` callers, the module is earning its keep.
3. **The interface is the test surface.** Callers and tests cross the exact same seam. Wanting to reach past the interface to test private helpers signals a misshapen module.
4. **One adapter = hypothetical seam; two adapters = real seam.** Do not add ports/indirection unless at least two concrete adapters are justified (e.g., production gateway + in-memory test fake, or two interchangeable engines).
5. **Accept dependencies; return results.** Inject external boundaries rather than instantiating clients deep inside logic, and prefer explicit return values over hidden mutation.

## Going Deeper

- **Deepening shallow clusters by dependency type:** Read [`DEEPENING.md`](./DEEPENING.md).
- **Comparing radically different interface shapes:** Read [`DESIGN-IT-TWICE.md`](./DESIGN-IT-TWICE.md).
