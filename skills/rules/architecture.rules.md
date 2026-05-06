---
id: rules-architecture
category: rules
difficulty: advanced
estimatedReadTime: 4
crossReferences:
  - 08-micro-frontends
  - 06-state-management
---

# Architecture rules (non-negociable)

- Decompose by bounded contexts (business domains), not technical layers.
- Prefer small independent deployables (MFEs) only when team/complexity justifies it.
- Define clear contracts for design↔code and for inter-MFE communication (CustomEvents).
- Enforce dependency singletons for shared runtime libs (vue, react, pinia, etc.).
- Each MFE must have independent CI/CD and health/fallback UI on failure.
