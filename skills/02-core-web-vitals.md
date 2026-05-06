---
id: 02-core-web-vitals
category: performance
difficulty: intermediate
estimatedReadTime: 8
crossReferences:
  - 01-critical-rendering-path
  - 03-css-performance
  - 04-javascript-performance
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

/* 4. Éviter les background-image pour l'élément LCP */
/* Préférer <img> pour que le preload scanner le détecte */
```

```javascript
// 5. Mesurer le LCP en production
new PerformanceObserver((entryList) => {
  const entries = entryList.getEntries();
  const lastEntry = entries[entries.length - 1];
  console.log('LCP:', lastEntry.startTime, lastEntry.element);
}).observe({ type: 'largest-contentful-paint', buffered: true });
```

### LCP et SSR
Le SSR améliore mécaniquement le LCP car le HTML avec contenu est envoyé directement — le navigateur n'a pas à attendre l'exécution du JavaScript pour afficher le contenu.

---

## INP — Interaction to Next Paint

### Définition
Mesure la latence de **toutes les interactions** (clics, touches, clavier) tout au long de la session. INP = 98e percentile des latences d'interaction.

### Anatomie d'une interaction

```
Interaction utilisateur (clic)
    ↓
Input Delay          ← main thread occupé (Long Task en cours)
    ↓
Processing Time      ← exécution des event handlers
    ↓
Presentation Delay   ← paint + composite
    ↓
Next Frame visible
```

**INP = Input Delay + Processing Time + Presentation Delay**

### Causes fréquentes d'un mauvais INP

```
1. Long Tasks sur le main thread pendant le chargement
2. Trop de travail dans les event handlers
3. Re-renders massifs (React, Vue) déclenchés par chaque interaction
4. Scripts tiers (analytics, chat widgets) monopolisant le thread
5. Hydration qui bloque le thread au chargement
```

### Optimisations INP

```javascript
// 1. Yield to Main — céder le contrôle entre les tâches
async function handleClick() {
  // Travail urgent — visible immédiatement
  updateUIImmediately();

  // Céder le contrôle — le browser peut peindre le frame
  await scheduler.yield();

  // Travail non urgent — après le paint
  syncToServer();
  updateAnalytics();
}

// 2. Décomposer les Long Tasks
function processLargeArray(items) {
  return new Promise(resolve => {
    const CHUNK_SIZE = 50;
    let index = 0;

    function processChunk() {
      const end = Math.min(index + CHUNK_SIZE, items.length);
      for (; index < end; index++) {
        process(items[index]);
      }

      if (index < items.length) {
        setTimeout(processChunk, 0); // yield au browser
      } else {
        resolve();
      }
    }

    processChunk();
  });
}

// 3. Web Worker pour les calculs lourds
const worker = new Worker('compute.js');
worker.postMessage({ data: largeDataset });
worker.onmessage = (e) => updateUI(e.data.result);
```

```javascript
// 4. Mesurer l'INP
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.interactionId) {
      console.log('INP candidate:', {
        duration: entry.duration,
        inputDelay: entry.processingStart - entry.startTime,
        processingTime: entry.processingEnd - entry.processingStart,
        presentationDelay: entry.startTime + entry.duration - entry.processingEnd,
        element: entry.target
      });
    }
  }
}).observe({ type: 'event', durationThreshold: 16, buffered: true });
```

---

## CLS — Cumulative Layout Shift

### Définition
Mesure la **stabilité visuelle** — combien les éléments bougent de façon inattendue pendant et après le chargement.

### Formule
```
CLS = impact fraction × distance fraction

Impact fraction = zone affectée / zone viewport
Distance fraction = distance max parcourue / hauteur viewport
```

### Causes fréquentes de CLS

| Cause | Correction |
|-------|-----------|
| Images sans dimensions | Toujours spécifier `width` + `height` |
| Annonces/iframes sans espace réservé | Placeholder avec hauteur fixe |
| Fonts qui swappent avec des métriques différentes | `font-display: optional` ou `size-adjust` |
| Contenu injecté dynamiquement au-dessus | Injecter sous le contenu existant |
| Animations qui modifient le layout | Utiliser `transform` uniquement |

### Corrections CLS

```html
<!-- 1. Dimensions explicites sur toutes les images -->
<img
  src="photo.jpg"
  width="800"
  height="600"
  style="aspect-ratio: 800/600"
  alt="Description"
>

<!-- 2. Aspect-ratio pour les médias responsives -->
<div style="aspect-ratio: 16/9; background: #f0f0f0;">
  <img src="video-thumb.jpg" style="width: 100%; height: 100%; object-fit: cover;">
</div>

<!-- 3. Réserver l'espace pour les ads/embeds -->
<div class="ad-container" style="min-height: 250px; width: 300px;">
  <!-- Ad loads here -->
</div>
```

```css
/* 4. Font size-adjust — éviter le shift de police */
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: swap;
  size-adjust: 105%; /* ajuster pour matcher la police système */
}

/* 5. Skeleton screens — espace réservé pendant le chargement */
.skeleton {
  min-height: 200px; /* hauteur approximative du contenu à venir */
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}
```

---

## Outils de mesure

### Lab vs Field data

| Type | Outil | Usage |
|------|-------|-------|
| **Lab** (simulé) | Lighthouse, WebPageTest, DevTools | Développement, CI/CD |
| **Field** (réel) | CrUX, Search Console, RUM | Production, décisions SEO |

> Google utilise les données **field** (CrUX) pour le ranking, pas les données lab. Un score Lighthouse parfait n'implique pas un bon ranking si les vrais utilisateurs ont une mauvaise expérience.

### Mise en place du RUM (Real User Monitoring)

```javascript
import { onLCP, onINP, onCLS, onFCP, onTTFB } from 'web-vitals';

function sendToAnalytics({ name, value, rating, id }) {
  // Envoyer à votre service d'analytics
  fetch('/analytics', {
    method: 'POST',
    body: JSON.stringify({ metric: name, value, rating, id }),
    keepalive: true // survit à la fermeture de la page
  });
}

onLCP(sendToAnalytics);
onINP(sendToAnalytics);
onCLS(sendToAnalytics);
onFCP(sendToAnalytics);
onTTFB(sendToAnalytics);
```

### CrUX API — données terrain réelles

```javascript
// Interroger l'API CrUX pour n'importe quel domaine
const response = await fetch('https://chromeuxreport.googleapis.com/v1/records:queryRecord?key=API_KEY', {
  method: 'POST',
  body: JSON.stringify({
    url: 'https://example.com',
    metrics: ['largest_contentful_paint', 'interaction_to_next_paint', 'cumulative_layout_shift']
  })
});
const data = await response.json();
```

---

## Impact commercial (Osmani)

Données mesurées sur des projets réels :

| Amélioration | Impact mesuré |
|---|---|
| LCP : 4s → 2s | +15% conversions (e-commerce) |
| CLS éliminé | -8% taux d'abandon |
| INP : 500ms → 150ms | +20% engagement (médias) |
| 1s de chargement en moins | +7% conversions (Walmart) |
| 100ms de latence en moins | +1% revenus (Amazon, 2006) |

> "La performance n'est pas une métrique technique. C'est le fondement de l'expérience utilisateur et du succès commercial." — Addy Osmani
