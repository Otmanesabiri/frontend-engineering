---
id: 01-critical-rendering-path
category: performance
difficulty: intermediate
estimatedReadTime: 8
crossReferences:
  - 02-core-web-vitals
  - 07-network-performance
---

# 01 — Critical Rendering Path

Sources : High Performance Browser Networking — Grigorik · Web Performance Engineering in the Age of AI — Osmani

---

## Le pipeline complet : HTML → Pixels

Le navigateur transforme le code en pixels en 6 étapes séquentielles. Chaque étape bloque la suivante.

```
HTML reçu
    ↓
1. PARSE HTML → DOM Tree
    ↓
2. PARSE CSS → CSSOM Tree
    ↓
3. STYLE → Render Tree (DOM + CSSOM fusionnés)
    ↓
4. LAYOUT → calcul position et dimensions de chaque élément
    ↓
5. PAINT → remplissage des pixels par couche
    ↓
6. COMPOSITE → assemblage final des couches → écran
```

---

## Étape 1 & 2 : Parsing HTML et CSS

### Le HTML est parsé de manière incrémentale
Le navigateur commence à afficher dès qu'il reçoit les premiers octets de HTML. C'est pourquoi l'ordre du HTML dans le document importe.

### Le CSS est render-blocking
**Tout fichier CSS dans `<head>` bloque le rendu** jusqu'à ce qu'il soit téléchargé et parsé en CSSOM. Le navigateur ne peut pas construire le Render Tree sans le CSSOM complet.

```html
<!-- BLOQUANT — arrête le rendu jusqu'à chargement complet -->
<link rel="stylesheet" href="styles.css">

<!-- NON BLOQUANT — chargé après rendu -->
<link rel="stylesheet" href="print.css" media="print">
<link rel="stylesheet" href="large.css" media="(min-width: 1200px)">
```

### Le JavaScript est parser-blocking ET render-blocking
Un `<script>` sans attribut bloque le parser HTML ET attend que le CSSOM soit prêt.

```html
<!-- BLOQUANT — bloque HTML parser + attend CSSOM -->
<script src="app.js"></script>

<!-- async — téléchargement parallèle, exécution dès prêt (ordre non garanti) -->
<script src="analytics.js" async></script>

<!-- defer — téléchargement parallèle, exécution après HTML parsé (ordre garanti) -->
<script src="app.js" defer></script>

<!-- module — defer par défaut -->
<script type="module" src="app.js"></script>
```

---

## Étape 4 : Layout (Reflow)

Le layout calcule la position géométrique exacte de chaque élément. C'est une opération coûteuse.

### Ce qui déclenche un reflow
Modifier ces propriétés force un recalcul complet du layout :
```
width, height, margin, padding, border
top, left, right, bottom
font-size, line-height
display, position, float
```

### Lecture de propriétés qui forcent un reflow synchrone
```javascript
// MAUVAIS — forced synchronous layout (FSL)
element.style.width = '200px';
const height = element.offsetHeight; // déclenche un reflow immédiat !
element.style.height = height + 'px';

// BON — séparer les lectures des écritures
const height = element.offsetHeight; // lire d'abord
element.style.width = '200px';       // écrire ensuite
element.style.height = height + 'px';
```

---

## Étape 5 & 6 : Paint & Composite

### Propriétés qui restent sur le GPU (composite uniquement — 60fps garanti)
```css
transform: translate/scale/rotate
opacity
filter (GPU-accelerated)
will-change: transform  /* promotion de couche GPU */
```

### Propriétés qui déclenchent un repaint (coûteux)
```css
color, background-color, box-shadow
border-color, outline
visibility
```

### Promotion de couche GPU
```css
/* Forcer un élément sur sa propre couche GPU */
.animated-element {
  will-change: transform; /* avant l'animation */
  transform: translateZ(0); /* hack historique — préférer will-change */
}

/* Nettoyer après animation */
element.addEventListener('animationend', () => {
  element.style.willChange = 'auto';
});
```

---

## First Contentful Paint (FCP)

Le FCP marque le moment où le navigateur affiche le **premier élément visible** (texte, image, SVG). C'est la fin du "blank screen".

### Ce qui bloque le FCP
1. CSS render-blocking non optimisé
2. JavaScript parser-blocking en haut du `<head>`
3. Fonts bloquant l'affichage du texte (FOIT)
4. Serveur lent (TTFB > 800ms)

### Optimiser le FCP

```html
<!-- 1. Preconnect aux domaines critiques -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://api.example.com" crossorigin>

<!-- 2. Preload les ressources critiques above-the-fold -->
<link rel="preload" href="hero.jpg" as="image" fetchpriority="high">
<link rel="preload" href="critical.css" as="style">
<link rel="preload" href="main.js" as="script">

<!-- 3. Inliner le CSS critique -->
<style>
  /* Critical CSS — uniquement above-the-fold */
  body { margin: 0; font-family: system-ui; }
  .hero { ... }
  .nav { ... }
</style>

<!-- 4. Charger le reste du CSS de manière non-bloquante -->
<link rel="stylesheet" href="full.css" media="print" onload="this.media='all'">
```

---

## Identifier les ressources bloquantes avec Chrome DevTools

### Waterfall chart — signaux d'alerte
```
Ressource bloquante → barre grise avant le début (attente)
Long TTFB → barre verte longue (serveur lent)
Render-blocking → ligne verticale "Start Render" tardive
```

### Flame Graph — lire les Long Tasks
```
Bloc > 50ms sur le Main Thread = Long Task
Long Task pendant le chargement = retard FCP/LCP
Long Task après chargement = mauvais INP
```

### Commandes DevTools utiles
```javascript
// Mesurer les timings de navigation
performance.getEntriesByType('navigation')[0]

// Observer les Long Tasks
const observer = new PerformanceObserver(list => {
  list.getEntries().forEach(entry => {
    if (entry.duration > 50) {
      console.warn('Long Task:', entry.duration, 'ms', entry);
    }
  });
});
observer.observe({ entryTypes: ['longtask'] });
```

---

## Optimisations browser natives (Grigorik)

Le navigateur est proactif. Il effectue ces optimisations automatiquement :

### Preload Scanner
Le navigateur scanne le HTML en avance pendant que le parser principal est bloqué. Il pré-télécharge les ressources découvertes (`<img>`, `<script>`, `<link>`).

**Implication** : les ressources cachées dans du CSS ou du JS ne bénéficient pas du preload scanner → les déclarer avec `<link rel="preload">`.

### Connection Coalescing (HTTP/2)
HTTP/2 peut multiplexer plusieurs requêtes sur une seule connexion TCP. Le navigateur regroupe automatiquement les requêtes vers le même domaine.

### DNS Prefetch
```html
<!-- Résoudre le DNS à l'avance pour les domaines tiers -->
<link rel="dns-prefetch" href="https://cdn.example.com">
```

---

## Modèle RAIL (Osmani)

Framework centré utilisateur pour évaluer la performance :

| Lettre | Signification | Cible |
|--------|--------------|-------|
| **R**esponse | Réponse à une interaction | < 100ms |
| **A**nimation | Fluidité des animations | 60fps (16ms/frame) |
| **I**dle | Utiliser les moments d'inactivité | Tâches < 50ms |
| **L**oad | Chargement initial | < 1s (interactif) |

### Implication pour le code

```javascript
// Idle — utiliser requestIdleCallback pour les tâches non urgentes
requestIdleCallback((deadline) => {
  while (deadline.timeRemaining() > 0 && tasks.length > 0) {
    processTask(tasks.shift());
  }
}, { timeout: 2000 });

// Response — garder le main thread libre
// Décomposer les Long Tasks avec scheduler.yield()
async function processLargeDataset(data) {
  for (let i = 0; i < data.length; i++) {
    process(data[i]);
    if (i % 100 === 0) {
      await scheduler.yield(); // céder le contrôle au browser
    }
  }
}
```
