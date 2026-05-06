---
id: 08-micro-frontends
category: architecture
difficulty: advanced
estimatedReadTime: 10
crossReferences:
  - rules/architecture.rules
  - 09-performance-checklist
---

# 08 — Micro Frontends

Sources : Building Micro-Frontends — Luca Mezzalira (AWS) · Mastering Web Development — Hermans

---

## Définition et motivation

### Qu'est-ce qu'un micro frontend ?

> "Diviser une application frontend en plusieurs applications indépendantes, déployables séparément, appartenant à des équipes différentes."

Analogie avec les microservices : les microservices découpent le backend, les micro frontends découpent le frontend.

### Quand adopter les micro frontends

**Adopter si :**
- L'équipe frontend dépasse 8-10 développeurs
- Plusieurs équipes travaillent sur la même base de code frontend
- Les déploiements sont freinés par les dépendances entre équipes
- Certaines parties de l'UI ont des cycles de release différents

**Ne pas adopter si :**
- Équipe < 5 développeurs
- Application simple ou de taille modeste
- Pas de problème de coordination réel entre équipes
- Startup en phase early-stage (overhead architectural injustifié)

---

## Architecture : les quatre piliers (Mezzalira)

### 1. Définir les domaines métier (Domain Decomposition)

Découper l'UI selon les **bounded contexts** métier, pas selon les composants techniques.

```
❌ Découpage technique (mauvais)
├── equipe-header
├── equipe-forms
├── equipe-tables
└── equipe-modals

✓ Découpage métier (bon)
├── equipe-catalogue     → navigation, recherche, fiche produit
├── equipe-checkout      → panier, paiement, confirmation
├── equipe-compte        → profil, commandes, adresses
└── equipe-support       → chat, FAQ, tickets
```

### 2. Définir la composition (Comment s'assemblent les MFEs)

```
Composition côté serveur (SSR)
→ Le serveur assemble les fragments HTML de chaque MFE
→ Meilleur pour le SEO et la performance initiale
→ Complexité : gestion des dépendances serveur-side

Composition côté client (SPA shell)
→ Une SPA "shell" charge et monte les MFEs en JavaScript
→ Plus flexible, transitions fluides entre MFEs
→ Complexité : gestion de l'état partagé, routing

Edge Composition
→ Assemblage au niveau CDN/Edge (ex: Cloudflare Workers)
→ TTFB minimal, pas de serveur origin à scale
→ Complexité : debugging difficile
```

### 3. Routing

```javascript
// Shell application — router principal
// Chaque MFE gère son propre sous-routing

// shell/router.js
const routes = [
  {
    path: '/catalogue/*',
    component: () => import('./MFELoader').then(m => m.loadMFE('catalogue'))
  },
  {
    path: '/checkout/*',
    component: () => import('./MFELoader').then(m => m.loadMFE('checkout'))
  },
  {
    path: '/compte/*',
    component: () => import('./MFELoader').then(m => m.loadMFE('compte'))
  }
]
```

### 4. Communication entre MFEs

```javascript
// Méthode recommandée : Custom Events (découplé, natif)
// MFE Catalogue → émet un événement
document.dispatchEvent(new CustomEvent('product:added-to-cart', {
  detail: { productId: 'ABC123', price: 29.99 }
}))

// MFE Checkout → écoute l'événement
document.addEventListener('product:added-to-cart', (event) => {
  addToCart(event.detail)
})

// NE PAS utiliser : appels directs entre MFEs
// import { cartStore } from '../checkout/store' // ← couplage fort !
```

---

## Module Federation (Webpack 5 / Vite)

### Principe
Partager du code JavaScript entre applications séparées **au runtime** — sans bundler les dépendances dans chaque MFE.

```javascript
// webpack.config.js du MFE "catalogue" (remote)
new ModuleFederationPlugin({
  name: 'catalogue',
  filename: 'remoteEntry.js',
  exposes: {
    './ProductCard': './src/components/ProductCard.vue',
    './SearchBar': './src/components/SearchBar.vue',
  },
  shared: {
    vue: { singleton: true, requiredVersion: '^3.0.0' },
    pinia: { singleton: true }
  }
})

// webpack.config.js du Shell (host)
new ModuleFederationPlugin({
  name: 'shell',
  remotes: {
    catalogue: 'catalogue@https://catalogue.example.com/remoteEntry.js',
    checkout: 'checkout@https://checkout.example.com/remoteEntry.js',
  },
  shared: {
    vue: { singleton: true },
    pinia: { singleton: true }
  }
})

// Shell — usage du composant remote
const ProductCard = defineAsyncComponent(() =>
  import('catalogue/ProductCard')
)
```

### Avec Vite (vite-plugin-federation)

```javascript
// vite.config.ts du MFE remote
import federation from '@originjs/vite-plugin-federation'

export default defineConfig({
  plugins: [
    federation({
      name: 'catalogue',
      filename: 'remoteEntry.js',
      exposes: {
        './ProductCard': './src/components/ProductCard.vue'
      },
      shared: ['vue', 'pinia']
    })
  ]
})
```

---

## Isolation CSS

### Le problème
Sans isolation, les styles d'un MFE peuvent polluer les autres.

```css
/* MFE Catalogue */
.card { border-radius: 8px; }

/* MFE Checkout */
.card { border-radius: 0; }
/* → Lequel gagne ? Dépend de l'ordre de chargement → imprévisible */
```

### Solutions

**1. CSS Modules (recommandé)**
```vue
<!-- ProductCard.vue dans MFE Catalogue -->
<style module>
.card { border-radius: 8px; }       /* → .catalogue_card_a8f2d */
.title { font-size: 1.25rem; }      /* → .catalogue_title_3c1b2 */
</style>
```

**2. BEM avec namespace de MFE**
```css
/* Préfixer tous les sélecteurs avec le nom du MFE */
.catalogue__card { border-radius: 8px; }
.catalogue__card-title { font-size: 1.25rem; }
.checkout__summary { background: #f9f9f9; }
```

**3. Shadow DOM (Web Components)**
```javascript
class ProductCard extends HTMLElement {
  connectedCallback() {
    const shadow = this.attachShadow({ mode: 'open' })
    shadow.innerHTML = `
      <style>
        /* CSS complètement isolé — ne fuite jamais */
        .card { border-radius: 8px; }
      </style>
      <div class="card">...</div>
    `
  }
}
customElements.define('product-card', ProductCard)
```

---

## État partagé entre MFEs

### Règle fondamentale
**Minimiser l'état partagé.** Chaque MFE doit avoir son propre état local.

### Ce qui peut être partagé (légitimement)

```javascript
// 1. Identité utilisateur (authentification)
// Stocker dans un cookie httpOnly ou localStorage
// Chaque MFE lit indépendamment

// 2. Langue/locale
// Via un event ou localStorage
document.dispatchEvent(new CustomEvent('app:locale-changed', {
  detail: { locale: 'fr-MA' }
}))

// 3. Thème (dark/light)
document.documentElement.setAttribute('data-theme', 'dark')
// → chaque MFE lit l'attribut sur <html>

// 4. Cart count (badge dans le header)
document.dispatchEvent(new CustomEvent('cart:updated', {
  detail: { count: 3 }
}))
```

---

## Structure du Shell

```
shell/
├── src/
│   ├── layouts/
│   │   └── AppShell.vue       ← layout principal (nav, footer)
│   ├── components/
│   │   └── MFEContainer.vue   ← wrapper de chargement des MFEs
│   ├── router/
│   │   └── index.js           ← routing principal
│   ├── plugins/
│   │   ├── auth.js            ← authentification partagée
│   │   └── eventBus.js        ← bus d'événements inter-MFE
│   └── main.js
```

```vue
<!-- MFEContainer.vue -->
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  mfeName: String,
  mfeUrl: String
})

const container = ref(null)
let mfeInstance = null

onMounted(async () => {
  try {
    // Charger le script remoteEntry.js du MFE
    await loadScript(`${props.mfeUrl}/remoteEntry.js`)

    // Initialiser le MFE dans le container
    const mfeModule = await window[props.mfeName].get('./App')
    mfeInstance = mfeModule()
    mfeInstance.mount(container.value)
  } catch (err) {
    console.error(`Failed to load MFE ${props.mfeName}:`, err)
  }
})

onUnmounted(() => {
  mfeInstance?.unmount()
})
</script>

<template>
  <div ref="container" :data-mfe="mfeName" />
</template>
```

---

## Migration depuis un Monolithe

### Stratégie Strangler Fig (Martin Fowler)

Ne pas réécrire de zéro. Remplacer progressivement par des MFEs.

```
Phase 1 : Identifier les frontières de domaine
  → Analyser les équipes, les sous-domaines métier

Phase 2 : Extraire le premier MFE (le moins couplé)
  → Souvent : profil utilisateur, page d'aide, landing page

Phase 3 : Mettre en place le Shell
  → Le monolithe existant + le premier MFE cohabitent

Phase 4 : Extraire progressivement les autres domaines
  → Au rythme des features, pas en Big Bang

Phase 5 : Déprécier le monolithe
  → Quand tous les domaines sont extraits
```

---

## Checklist Micro Frontends

```
Architecture
[ ] Découpage par domaine métier (pas par composant technique)
[ ] Stratégie de composition définie (client / serveur / edge)
[ ] Communication via Custom Events uniquement (pas d'import direct)
[ ] Routing : shell gère le routing principal, MFE gère son sous-routing

Isolation
[ ] CSS isolé (CSS Modules ou BEM namespaced)
[ ] Pas de variables globales JavaScript entre MFEs
[ ] Dépendances partagées définies comme singletons (vue, pinia)

Performance
[ ] Chaque MFE lazy-chargé (pas de chargement upfront de tous les MFEs)
[ ] Bundle size de chaque MFE < 200KB (gzippé)
[ ] Dépendances partagées via Module Federation (éviter les doublons)

Déploiement
[ ] Chaque MFE déployable indépendamment
[ ] CI/CD indépendant par équipe
[ ] Version tagging pour les remoteEntry.js
[ ] Fallback si un MFE échoue à charger
```
