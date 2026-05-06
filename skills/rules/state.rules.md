---
id: rules-state
category: rules
difficulty: advanced
estimatedReadTime: 4
crossReferences:
  - 06-state-management
  - playbooks/design-state-flow
---

# State rules (non-negociable)

- Store only essential state; derive everything else.
- Localize state to the nearest component; global store only for truly shared state.
- Async states must use the 4-state model: `idle` / `loading` / `success` / `error`.
- All mutations to global state must be done via explicit actions (no direct mutations).
- Persist only identifiers in storage (no large payloads); rehydrate via API.
