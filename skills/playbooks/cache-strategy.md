---
id: playbooks-cache-strategy
category: playbook
difficulty: intermediate
estimatedReadTime: 5
crossReferences:
	- 07-network-performance
	- 09-performance-checklist
---

# Playbook: Cache Strategy

steps:
1. Identify assets that are immutable (hashed filenames) → set `Cache-Control: public, max-age=31536000, immutable`.
2. Identify HTML/entry points → `Cache-Control: no-cache` with ETag revalidation.
3. APIs with frequently changing data → `max-age=60, stale-while-revalidate=300`.
4. Configure CDN rules and purge strategy per env (staging/prod).
5. Add Service Worker for offline fallback if applicable.

expected_output: CDN + Cache-Control policy matrix and deployment steps.
