---
id: playbooks-design-state-flow
category: playbook
difficulty: intermediate
estimatedReadTime: 5
crossReferences:
	- 06-state-management
	- contracts/state-ux-mapping
---

# Playbook: Design State Flow

steps:
1. Identify UX interactions and required persisted state
2. Mark essential state vs derived data (Single Source of Truth)
3. Localize state to nearest component; elevate only when shared
4. Define actions and reducer shape (pure functions)
5. Add async state machine (idle/loading/success/error)
6. Add tests for reducer determinism and selectors

expected_output: state diagram + minimal store scaffold + tests
