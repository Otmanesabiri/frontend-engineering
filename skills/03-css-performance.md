---
id: 03-css-performance
category: css
difficulty: intermediate
estimatedReadTime: 8
crossReferences:
  - 01-critical-rendering-path
  - 02-core-web-vitals
  - 09-performance-checklist
---

# 03 — CSS Performance & Windowing

Sources : Web Performance Fundamentals — Makarevich · Web Performance Engineering — Osmani

---

## Critical CSS

### Principe
Le CSS render-blocking est la principale cause de FCP tardif. La solution : inline le CSS minimal pour afficher le contenu above-the-fold, charger le reste de manière non bloquante.

### Qu'est-ce que le Critical CSS
Le CSS nécessaire uniquement pour rendre les éléments **visibles sans scroller** :
- Styles du `<body>`, `<html>`
- Navigation principale
- Hero section / H1
- Polices utilisées above-the-fold

Tout le reste (footer, modales, composants sous le fold) peut être chargé après.

### Implémentation manuelle

```html
<head>
  <!-- Critical CSS : inliné directement dans le HTML -->
  <style>
    /* Reset minimal */
    *, *::before, *::after { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, sans-serif; }

    /* Navigation -->
    .nav { display: flex; align-items: center; padding: 16px 24px; }
    .nav-logo { font-size: 1.25rem; font-weight: 700; }

    /* Hero */
    .hero { min-height: 60vh; display: flex; align-items: center; }
    .hero h1 { font-size: clamp(2rem, 5vw, 3.5rem); line-height: 1.2; }
  </style>

  <!-- CSS complet : non bloquant -->
  <link
    rel="stylesheet"
    href="full.css"
    media="print"
    onload="this.media='all'"
  >
  <noscript>
    <link rel="stylesheet" href="full.css">
  </noscript>
</head>
```

### Automatisation (Nuxt/Vue)

```javascript
// nuxt.config.ts — extraction automatique du Critical CSS
export default defineNuxtConfig({
  experimental: {
    inlineSSRStyles: true // inline les styles critiques en SSR
  },
  vite: {
    build: {
      cssCodeSplit: true // split CSS par chunk/route
    }
  }
})
```

### Outils d'extraction automatique
- **Critical** (npm) — extrait le CSS above-the-fold via Puppeteer
- **PurgeCSS** — supprime le CSS inutilisé du bundle final
- **Critters** (webpack/vite plugin) — inline automatiquement le Critical CSS

```javascript
// vite.config.ts avec Critters
import { critters } from 'vite-plugin-critters'

export default {
  plugins: [critters()]
}
```

---

## Contain et Content Visibility

### `content-visibility: auto`
Dit au navigateur de **sauter le rendu** des éléments hors du viewport. Gain de performance massif sur les longues pages.

```css
/* Chaque section gagne du skip rendering */
.page-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px; /* hauteur estimée pour éviter le CLS */
}
```

### `contain`
Isole un élément du reste du layout — les changements internes ne déclenchent pas de reflow global.

```css
.card {
  contain: layout style; /* reflow isolé à l'intérieur de .card */
}

.sidebar {
  contain: layout;  /* le sidebar ne peut pas affecter le layout du reste */
}
```

---

## List Virtualization (Windowing)

### Le problème
Rendre 10 000 éléments dans le DOM simultanément :
- Mémoire : ~150-300 MB de plus
- Layout : recalculé pour chaque élément
- Paint : toute la liste peinte, même l'invisible
- Résultat : scroll à 5-10 fps, INP catastrophique

### Le principe du windowing
Ne monter dans le DOM que les éléments **visibles dans le viewport + un buffer**.

```
Viewport visible : items 100-120
Buffer haut :      items 80-99  (pré-rendus, hors viewport)
Buffer bas :       items 121-140 (pré-rendus, hors viewport)
Total dans le DOM : 60 items au lieu de 10 000
```

Au scroll, les éléments sortant du buffer sont démontés, les nouveaux montés.

### Implémentation avec Intersection Observer

```javascript
class VirtualList {
  constructor(container, items, itemHeight, renderItem) {
    this.container = container;
    this.items = items;
    this.itemHeight = itemHeight;
    this.renderItem = renderItem;
    this.visibleStart = 0;
    this.visibleEnd = 0;
    this.buffer = 5; // items de buffer hors viewport

    this.init();
  }

  init() {
    // Container avec hauteur totale = all items
    this.totalHeight = this.items.length * this.itemHeight;
    this.container.style.position = 'relative';
    this.container.style.height = `${this.totalHeight}px`;

    this.render();
    this.container.addEventListener('scroll', () => this.render(), { passive: true });
  }

  render() {
    const scrollTop = this.container.scrollTop;
    const viewportHeight = this.container.clientHeight;

    const start = Math.max(0,
      Math.floor(scrollTop / this.itemHeight) - this.buffer
    );
    const end = Math.min(this.items.length,
      Math.ceil((scrollTop + viewportHeight) / this.itemHeight) + this.buffer
    );

    if (start === this.visibleStart && end === this.visibleEnd) return;

    this.visibleStart = start;
    this.visibleEnd = end;

    // Supprimer tous les éléments rendus
    this.container.querySelectorAll('[data-index]').forEach(el => el.remove());

    // Rendre uniquement les visibles
    const fragment = document.createDocumentFragment();
    for (let i = start; i < end; i++) {
      const el = this.renderItem(this.items[i], i);
      el.dataset.index = i;
      el.style.position = 'absolute';
      el.style.top = `${i * this.itemHeight}px`;
      el.style.width = '100%';
      fragment.appendChild(el);
    }
    this.container.appendChild(fragment);
  }
}
```

### En Vue 3 avec vue-virtual-scroller

```vue
<script setup>
import { RecycleScroller } from 'vue-virtual-scroller'
import 'vue-virtual-scroller/dist/vue-virtual-scroller.css'

defineProps({
  items: Array
})
</script>

<template>
  <RecycleScroller
    class="scroller"
    :items="items"
    :item-size="72"
    key-field="id"
    v-slot="{ item }"
  >
    <div class="item">
      {{ item.name }}
    </div>
  </RecycleScroller>
</template>

<style>
.scroller { height: 600px; }
.item { height: 72px; padding: 16px; }
</style>
```

### Quand virtualiser

| Nombre d'éléments | Action recommandée |
|-------------------|--------------------|
| < 100 | Pas de virtualisation nécessaire |
| 100–500 | Virtualisation optionnelle selon la complexité de chaque item |
| 500–1000 | Virtualisation recommandée |
| > 1000 | Virtualisation obligatoire |

---

## CSS Containment et Layout

### Éviter les sélecteurs CSS coûteux

```css
/* COÛTEUX — le navigateur doit vérifier tous les descendants */
.parent * { color: red; }
.parent > div > span > a { color: blue; }

/* EFFICACE — sélecteurs simples et spécifiques */
.link-item { color: blue; }
```

### Éviter les propriétés qui forcent un layout global

```css
/* Ces propriétés déclenchent un reflow global — à éviter en animation */
/* width, height, margin, padding, border, top, left, display, float */

/* Préférer transform pour les déplacements */
.moving-element {
  /* MAUVAIS */
  left: 100px;

  /* BON */
  transform: translateX(100px);
}
```

### will-change : utiliser avec parcimonie

```css
/* Seulement pour les éléments qui vont effectivement s'animer */
.will-animate {
  will-change: transform, opacity;
}

/* Supprimer après l'animation pour libérer la mémoire GPU */
```

---

## Image Performance

### Formats recommandés (2025)

| Format | Usage | Support |
|--------|-------|---------|
| **AVIF** | Photos, compression maximale | 95%+ navigateurs modernes |
| **WebP** | Photos, images avec transparence | 98%+ |
| **SVG** | Icônes, illustrations | 100% |
| **PNG** | Transparence haute qualité | 100% |
| JPEG | Fallback photos | 100% |

```html
<!-- Image optimisée avec fallbacks -->
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Description" width="800" height="600" loading="lazy">
</picture>
```

### Lazy loading natif

```html
<!-- Lazy load tout sauf le LCP element -->
<img src="hero.jpg" loading="eager" fetchpriority="high" alt="Hero">
<img src="photo1.jpg" loading="lazy" decoding="async" alt="Photo 1">
<img src="photo2.jpg" loading="lazy" decoding="async" alt="Photo 2">
```

### Calcul mémoire image (Grigorik)
```
Mémoire = largeur × hauteur × 4 octets (RGBA)

Image 800×600 = 800 × 600 × 4 = 1.92 MB en mémoire
Image 1920×1080 = 1920 × 1080 × 4 = 8.29 MB en mémoire
```

Les sprites CSS chargent l'image **entière** en mémoire, même si seulement 10% est affiché. Préférer des SVG individuels ou une icon font.
