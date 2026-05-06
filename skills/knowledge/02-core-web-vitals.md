---
id: knowledge-02-core-web-vitals
category: knowledge
difficulty: intermediate
estimatedReadTime: 10
crossReferences:
  - 02-core-web-vitals
  - 09-performance-checklist
---

# 02 — Core Web Vitals

Sources : Web Performance Engineering in the Age of AI — Osmani · Web Performance Fundamentals — Makarevich

---

## Vue d'ensemble

Les Core Web Vitals sont les métriques officielles Google pour mesurer l'expérience utilisateur réelle. Elles influencent directement le ranking SEO et les taux de conversion.

| Métrique | Mesure | Cible (Good) | À améliorer | Mauvais |
|----------|--------|-------------|-------------|---------|
| **LCP** | Vitesse de chargement | ≤ 2.5s | 2.5–4s | > 4s |
| **INP** | Réactivité aux interactions | ≤ 200ms | 200–500ms | > 500ms |
| **CLS** | Stabilité visuelle | ≤ 0.1 | 0.1–0.25 | > 0.25 |

> **INP a remplacé FID en mars 2024.** FID ne mesurait que la première interaction. INP mesure toutes les interactions tout au long de la session.

---

## LCP — Largest Contentful Paint

### Définition
Temps jusqu'à ce que l'**élément le plus grand above-the-fold** soit rendu. Généralement : image hero, H1, bloc de texte principal.

### Éléments pris en compte
- `<img>` (incluant `srcset`, `<picture>`)
- `<image>` dans SVG
- `<video>` (poster image)
- Éléments avec `background-image`
- Blocs de texte

### Causes fréquentes d'un mauvais LCP

```
1. Image hero non preloadée
2. TTFB serveur élevé (> 600ms)
3. JavaScript bloquant le render
4. Polices web bloquant l'affichage
5. Image non compressée ou mauvais format
```

### Optimisations LCP

```html
<!-- 1. Preload l'image hero avec fetchpriority="high" -->
<link
  rel="preload"
  as="image"
  href="hero.webp"
  fetchpriority="high"
  imagesrcset="hero-400.webp 400w, hero-800.webp 800w, hero-1200.webp 1200w"
  imagesizes="100vw"
>

<!-- 2. Image hero avec loading="eager" (jamais lazy) -->
<img
  src="hero.webp"
  srcset="hero-400.webp 400w, hero-800.webp 800w"
  sizes="100vw"
  fetchpriority="high"
  loading="eager"
  decoding="async"
  alt="Hero image"
  width="1200"
  height="600"
>
```

```css
/* 3. Font display swap — éviter le FOIT */
@font-face {
  font-family: 'Inter';
  src: url('inter.woff2') format('woff2');
  font-display: swap; /* afficher la font système en attendant */
}
```

```javascript
// 5. Mesurer le LCP en production
new PerformanceObserver((entryList) => {
  const entries = entryList.getEntries();
  const lastEntry = entries[entries.length - 1];
  console.log('LCP:', lastEntry.startTime, lastEntry.element);
}).observe({ type: 'largest-contentful-paint', buffered: true });
```

---

## INP — Interaction to Next Paint

... (see original file for details)
