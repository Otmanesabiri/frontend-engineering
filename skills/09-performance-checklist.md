---
id: 09-performance-checklist
category: diagnostics
difficulty: intermediate
estimatedReadTime: 7
crossReferences:
  - 02-core-web-vitals
  - 11-performance-testing
  - diagnostics/audit-checklist
---

# 09 — Checklists Performance

Sources : tous les livres de la collection · RAIL Model (Osmani) · Core Web Vitals (Google)

---

## Checklist pré-livraison complète

### 🔴 Bloquant — ne pas livrer sans corriger

```
Critical Rendering Path
[ ] Pas de CSS render-blocking non critique dans <head>
[ ] Scripts avec defer ou async (ou type="module")
[ ] Critical CSS inliné pour le contenu above-the-fold
[ ] HTML + Critical CSS < 14KB (pour tenir dans le premier paquet TCP)

Core Web Vitals
[ ] LCP mesuré < 2.5s sur mobile (3G simulé)
[ ] CLS < 0.1 (toutes les images ont width + height)
[ ] INP < 200ms (testé avec interaction réelle sur DevTools)

Images
[ ] Image LCP avec fetchpriority="high" et loading="eager"
[ ] Toutes les autres images avec loading="lazy"
[ ] Dimensions width + height sur toutes les <img>
[ ] Format WebP ou AVIF avec fallback JPEG/PNG

JavaScript
[ ] Pas de librairie entière importée (tree shaking vérifié)
[ ] Code splitting par route activé
[ ] Bundle analysé (rollup-plugin-visualizer) — pas de doublon

Réseau
[ ] HTTPS activé avec TLS 1.3
[ ] HTTP/2 ou HTTP/3 activé côté serveur
[ ] CDN configuré pour tous les assets statiques
[ ] Cache-Control correct : assets statiques max-age=31536000, HTML no-cache
```

### 🟡 Majeur — corriger dans le sprint

```
Performance
[ ] Lighthouse Score Performance > 80 (mobile)
[ ] TTFB < 600ms (avec CDN)
[ ] Total Blocking Time < 300ms
[ ] Pas de Long Tasks > 200ms au chargement initial

JavaScript
[ ] Dépendances inutilisées supprimées (npm-check)
[ ] Moment.js → date-fns | Lodash → lodash-es | Axios → fetch natif
[ ] Web Workers pour les calculs > 50ms
[ ] Pas de forEach avec DOM manipulation dans la boucle

CSS
[ ] PurgeCSS configuré (CSS inutilisé supprimé)
[ ] will-change utilisé uniquement sur les éléments animés
[ ] Pas de propriétés layout (width/height) animées — utiliser transform
[ ] content-visibility: auto sur les sections longues

Fonts
[ ] font-display: swap ou optional sur toutes les @font-face
[ ] Polices preloadées avec <link rel="preload">
[ ] Maximum 2 familles de polices
[ ] Format woff2 uniquement (support universel 2025)

Listes / Tableaux
[ ] Virtualisation si > 500 items
[ ] Pagination côté serveur si > 1000 items
[ ] tabular-nums sur les colonnes numériques
```

### ⚪ Mineur — à améliorer progressivement

```
[ ] Prefetch des routes probables (next page)
[ ] Service Worker pour les assets statiques (cache offline)
[ ] dns-prefetch sur les domaines tiers
[ ] Compression Brotli activée (meilleure que gzip)
[ ] Resource hints optimisés (preconnect aux CDN de fonts)
[ ] Rapport CrUX vérifié en production (pas seulement Lighthouse)
```

---

## Checklist par composant

### Formulaires
```
[ ] Validation au blur (pas au keystroke)
[ ] autocomplete correct sur tous les champs (email, tel, given-name...)
[ ] inputmode adapté au clavier mobile (numeric, decimal, email)
[ ] Soumission : désactiver le bouton + état loading pendant l'envoi
[ ] Erreurs : inline, pas seulement en haut du formulaire
[ ] Formulaires longs : multi-étapes avec indication de progression
```

### Images et médias
```
[ ] srcset + sizes sur toutes les images responsives
[ ] <picture> avec sources AVIF, WebP, JPEG
[ ] Ratio d'aspect réservé (aspect-ratio ou width+height)
[ ] Videos : preload="none" ou preload="metadata" (jamais preload="auto")
[ ] Lazy loading natif sur tout sauf le LCP
```

### Listes dynamiques
```
[ ] Virtualisation si > 500 éléments (vue-virtual-scroller)
[ ] key unique et stable (jamais l'index du tableau)
[ ] Skeleton screens pendant le chargement
[ ] État vide conçu explicitement
[ ] Pagination ou infinite scroll selon le cas d'usage
```

### API et data fetching
```
[ ] État loading / success / error géré pour chaque requête
[ ] Optimistic UI pour les actions courantes (like, follow, save)
[ ] Timeout défini sur toutes les requêtes
[ ] Retry avec exponential backoff sur les erreurs réseau
[ ] Données paginées côté serveur (jamais toutes les données d'un coup)
[ ] Cache des requêtes fréquentes (TanStack Query, useFetch Nuxt)
```

---

## Checklist Micro Frontends

```
[ ] Découpage par domaine métier (pas technique)
[ ] CSS isolé (CSS Modules ou BEM namespaced)
[ ] Communication uniquement via Custom Events
[ ] Chaque MFE lazy-chargé par le shell
[ ] Dépendances partagées en singleton (Module Federation)
[ ] Bundle de chaque MFE < 200KB gzippé
[ ] Fallback si un MFE échoue (ErrorBoundary)
[ ] CI/CD indépendant par MFE
```

---

## Checklist State Management

```
[ ] État minimal identifié (pas de valeurs dérivées stockées)
[ ] État localisé au composant si utilisé par 1 seul composant
[ ] Store global uniquement pour l'état partagé entre routes
[ ] 4 états async gérés : idle / loading / success / error
[ ] Pas de mutations directes de state dans les composants (passer par les actions)
[ ] TypeScript — state et actions typés
[ ] $reset() implémenté pour les stores qui doivent pouvoir être réinitialisés
```

---

## Outils de mesure

| Outil | Type | Usage |
|-------|------|-------|
| **Lighthouse** (DevTools) | Lab | Audit pendant développement |
| **WebPageTest** | Lab | Test depuis différentes localisations |
| **Chrome DevTools Performance** | Lab | Profiling détaillé, Flame Graphs |
| **Google Search Console** | Field | CWV réels de Google |
| **CrUX API** | Field | Données terrain par URL/domaine |
| **web-vitals.js** | Field | RUM maison en production |
| **Rollup Visualizer** | Build | Analyse du bundle |
| **npm-check-updates** | Build | Dépendances obsolètes |
| **PurgeCSS** | Build | CSS inutilisé |

---

## Commandes de diagnostic rapide

```bash
# Analyser le bundle
npx vite-bundle-visualizer

# Vérifier les dépendances inutilisées
npx depcheck

# Vérifier les dépendances avec vulnérabilités
npm audit

# Taille des assets avant/après compression
ls -lh dist/assets/*.js | sort -k5 -h

# Taille gzippée réelle
gzip -c dist/assets/main.js | wc -c
```

```javascript
// Mesurer toutes les Core Web Vitals en une ligne (production)
import { onCLS, onINP, onLCP } from 'web-vitals/attribution'

const report = (metric) => {
  console.log(metric.name, metric.value, metric.rating, metric.attribution)
}

onCLS(report)
onINP(report)
onLCP(report)
```
