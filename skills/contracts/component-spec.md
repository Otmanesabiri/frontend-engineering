---
id: contracts-component-spec
category: contract
difficulty: intermediate
estimatedReadTime: 4
crossReferences:
  - 10-accessibility-performance
  - 09-performance-checklist
---

# Contract: Component Spec

Template:
- `id`: component unique id
- `description`: short purpose
- `props`: list of props + types
- `states`: visual states + variants
- `a11y`: keyboard + roles + announcements
- `performance_budget`: size / load priority / whether LCP candidate
- `design_tokens`: spacing, colors, typography tokens

Example:
```
id: hero-banner
props:
  - title: string
  - image: srcset
performance_budget:
  lcp_candidate: true
  max_image_size_kb: 120
```
