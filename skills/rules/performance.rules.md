---
id: rules-performance
category: rules
difficulty: advanced
estimatedReadTime: 4
crossReferences:
  - 02-core-web-vitals
  - 09-performance-checklist
---

# Performance rules (non-negociable)

- Target LCP <= 2.5s (P75) and INP <= 200ms.
- Avoid Long Tasks > 50ms on main thread during interactive periods.
- Restrict third-party scripts: defer, lazy-load, or run in worker (Partytown).
- Every production deploy must include RUM metrics (web-vitals) and a Lighthouse CI report.
- CDN + TLS1.3 + HTTP/2 or HTTP/3 must be enabled for assets.
