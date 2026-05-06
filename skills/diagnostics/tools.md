---
id: diagnostics-tools
category: diagnostics
difficulty: intermediate
estimatedReadTime: 4
crossReferences:
  - 09-performance-checklist
  - 11-performance-testing
---

# Diagnostics: Tools

Lab tools:
- Lighthouse, WebPageTest, DevTools Performance

Field tools:
- web-vitals (RUM), CrUX API, Google Search Console

Build tools:
- rollup-plugin-visualizer, npm-check, depcheck, bundle analyzers

Quick commands:
```
# Analyze bundle
npx vite-bundle-visualizer

# Check unused deps
npx depcheck

# Run Lighthouse CLI
npx lighthouse https://example.com --output=json
```
