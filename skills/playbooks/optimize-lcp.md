---
id: playbooks-optimize-lcp
category: playbook
difficulty: intermediate
estimatedReadTime: 5
crossReferences:
   - 02-core-web-vitals
   - 01-critical-rendering-path
---

# Playbook: Optimize LCP

entry_conditions:
- LCP > 2.5s (P75) OR user complaint "page loads slowly"

steps:
1. Measure baseline LCP (Lighthouse + RUM sample)
2. Identify the LCP element (PerformanceObserver `largest-contentful-paint`)
3. If LCP is image:
   - Preload image (`<link rel=preload as=image fetchpriority=high>`)
   - Ensure `width`/`height` or `aspect-ratio` set
   - Use AVIF/WebP and responsive `srcset`/`sizes`
4. If LCP is text/block:
   - Inline critical CSS for above-the-fold
   - Ensure font-display: swap or preload font with fallback
5. Remove or defer render-blocking JS; audit long tasks
6. Re-run Lighthouse & RUM; validate `LCP < 2.5s (P75)`

expected_output: LCP < 2.5s (P75)
rejection_conditions:
- Changes would add blocking JS or increase main bundle > 10KB
