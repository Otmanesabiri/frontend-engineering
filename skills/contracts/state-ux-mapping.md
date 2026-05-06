---
id: contracts-state-ux-mapping
category: contract
difficulty: intermediate
estimatedReadTime: 4
crossReferences:
  - 06-state-management
  - playbooks/design-state-flow
---

# Contract: State ↔ UX mapping

Purpose: lier chaque état d'application aux attentes UX et aux métriques.

Template:
- `state_key`: e.g. `cart.items`
- `ux_impact`: what changes in UI when state changes
- `performance_constraints`: e.g. "update must be < 100ms perceived"
- `validation`: how to test (unit + e2e + RUM)

Example:
```
state_key: cart.items
ux_impact: updates badge count in header, cart drawer content
performance_constraints: update should not block main thread > 50ms
validation:
  - unit: reducer tests
  - e2e: add item & assert badge
  - rum: event timing on add-to-cart
```
