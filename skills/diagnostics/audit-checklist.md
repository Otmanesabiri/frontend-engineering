---
id: diagnostics-audit-checklist
category: diagnostics
difficulty: intermediate
estimatedReadTime: 4
crossReferences:
  - 09-performance-checklist
  - 11-performance-testing
---

# Diagnostics: Audit Checklist

Use this as the final validation before shipping. Copy/adapt from `performance-checklist.md`.

Blocks to verify (sample):
- No critical render-blocking CSS in `<head>`
- Scripts use `defer`/`async` or are deferred to interaction
- LCP measured < 2.5s on mobile throttled test
- Images: LCP image preloaded, others lazy, dimensions set
- Fonts: `font-display: swap` and preloaded where needed
- CDN + TLS1.3 + HTTP/2/3 configured
- Bundle: tree-shaking verified, heavy deps replaced
