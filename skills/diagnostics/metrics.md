---
id: diagnostics-metrics
category: diagnostics
difficulty: intermediate
estimatedReadTime: 4
crossReferences:
  - 02-core-web-vitals
  - 11-performance-testing
---

# Diagnostics: Metrics

Essential metrics to collect and validate:
- LCP (Largest Contentful Paint) — target <= 2.5s P75
- INP (Interaction to Next Paint) — target <= 200ms
- CLS (Cumulative Layout Shift) — target <= 0.1
- TTFB, FCP, TBT, Long Tasks distribution

Sources: RUM (`web-vitals`), Lighthouse (lab), CrUX (field)
