---
id: playbooks-reduce-js-bundle
category: playbook
difficulty: intermediate
estimatedReadTime: 5
crossReferences:
	- 04-javascript-performance
	- 09-performance-checklist
---

# Playbook: Reduce JS bundle

entry_conditions:
- bundle size (gzipped) > 200KB OR initial load has Long Tasks > 200ms

steps:
1. Run bundle analyzer (visualizer) to identify heavy deps
2. Replace heavy libs with lighter alternatives or named imports
3. Introduce dynamic imports for rarely used features
4. Enable tree-shaking and ensure ESM imports
5. Move non-critical third-party scripts to `defer` or worker (Partytown)
6. Rebuild, measure gzipped sizes and main thread tasks

expected_output: main bundle gzipped < target (project-specific), no Long Tasks > 200ms at load
