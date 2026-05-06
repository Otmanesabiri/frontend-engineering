---
id: rules-rendering
category: rules
difficulty: advanced
estimatedReadTime: 4
crossReferences:
  - 01-critical-rendering-path
  - 05-rendering-strategies
---

# Rendering rules (non-negociable)

- No render-blocking CSS in `<head>` unless critical and < 2KB inlined.
- Scripts in head must be `defer` or `async` or `type="module"`.
- Preload critical hero images and fonts when they contribute to LCP.
- Fonts must use `font-display: swap` or `optional` to avoid FOIT.
- Ensure HTML + Critical CSS compressed < 14KB for first TCP burst.
- Do not introduce synchronous XHR or long main-thread tasks during initial load.
- All images above-the-fold must have explicit width+height or aspect-ratio.
