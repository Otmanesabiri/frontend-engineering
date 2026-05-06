---
id: rules-network
category: rules
difficulty: advanced
estimatedReadTime: 4
crossReferences:
  - 07-network-performance
  - playbooks/cache-strategy
---

# Network rules (non-negociable)

- Always serve static assets via CDN with proper `Cache-Control` headers.
- Use HTTPS (TLS1.3) and prefer HTTP/3 when available.
- Preconnect/preload only to critical domains; avoid excessive preconnects.
- Keep critical HTML + CSS < 14KB compressed to fit first TCP bursts.
- Configure immutable caching for fingerprinted assets (max-age=31536000, immutable).
