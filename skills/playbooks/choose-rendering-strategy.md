---
id: playbooks-choose-rendering-strategy
category: playbook
difficulty: intermediate
estimatedReadTime: 5
crossReferences:
	- 05-rendering-strategies
	- 01-critical-rendering-path
---

# Playbook: Choose Rendering Strategy

entry_conditions: new page / undefined rendering strategy

decision_tree: see `decision_tree` in playbook

steps:
1. Does content change per-request? → Yes: consider SSR/CSR; No: SSG/ISR
2. Is SEO important? → Yes: prefer SSR/SSG/RSC; No: CSR possible
3. Is the data behind auth? → Yes: CSR or SSR with short cache
4. Many non-interactive components? → Use RSC for server-only components
5. If server TTFB > 600ms, prefer CSR or CDN edge composition

expected_output: recommended strategy (CSR/SSR/SSG/ISR/RSC/PPR) with rationale
