---
id: 05-rendering-strategies
category: architecture
difficulty: intermediate
estimatedReadTime: 8
crossReferences:
  - 01-critical-rendering-path
  - 07-network-performance
  - 08-micro-frontends
---

# 05 — Stratégies de Rendu

Sources : Web Performance Fundamentals — Makarevich · Advanced Front-End Development — Upadhyaya · Web Performance Engineering — Osmani

---

## Vue d'ensemble des stratégies

| Stratégie | HTML généré où | JS envoyé | Interactive quand | Idéal pour |
|-----------|---------------|-----------|------------------|-----------|
| **CSR** | Client | Tout | Après hydration | Apps très interactives, dashboard |
| **SSR** | Serveur (par req) | Tout + hydration | Après hydration | Pages avec data fraîche |
| **SSG** | Build time | Tout + hydration | Après hydration | Contenu statique, blogs |
| **ISR** | Build + Revalidation | Tout + hydration | Après hydration | Contenu semi-dynamique |
| **RSC** | Serveur | Composants client seulement | Immédiat (composants client) | Apps data-heavy |
| **PPR** | Mix statique + dynamique | Partiel | Shell immédiat | Pages hybrides |

---

## CSR — Client-Side Rendering

### Ce qui se passe

```
1. Browser reçoit un HTML vide (<div id="app"></div>)
2. Browser télécharge le JS bundle (~500KB-2MB)
3. Browser parse + compile le JS
4. JS s'exécute → génère le HTML via le DOM
5. Page visible (FCP tardif)
6. Page interactive
```

### Problème du CSR

```
Timeline typique CSR sur mobile lent :
0ms    → Requête HTML
200ms  → HTML reçu (vide)
200ms  → Requête JS bundle
1500ms → JS reçu
2000ms → JS parsé + compilé
2500ms → JS exécuté → premier rendu visible (LCP = 2.5s)
```

### Quand utiliser le CSR
- Applications derrière authentification (SEO irrelevant)
- Dashboards très interactifs avec état complexe
- Apps type SaaS où le chargement initial est acceptable

```javascript
// Nuxt avec rendu client uniquement
export default defineNuxtConfig({
  ssr: false // désactive le SSR → CSR pur
})
```

---

## SSR — Server-Side Rendering

### Ce qui se passe

```
1. Browser envoie une requête
2. Serveur récupère les données (DB, API)
3. Serveur génère le HTML complet avec le contenu
4. Browser reçoit du HTML avec contenu (FCP rapide)
5. Browser télécharge le JS
6. JS s'exécute → "hydration" (attache les event listeners)
7. Page interactive
```

### Le coût de l'hydration (Makarevich)

L'hydration est coûteuse : le framework re-parcourt tout le DOM pour attacher les event listeners. Pendant ce temps, la page est visible mais non interactive (Uncanny Valley).

```
Timeline SSR :
0ms    → Requête
50ms   → Serveur génère HTML
250ms  → Browser reçoit HTML avec contenu
250ms  → FCP (premier contenu visible ✓)
250ms  → Requête JS bundle
800ms  → JS reçu + hydration commence
1200ms → Hydration terminée → Page interactive (TTI)
```

### Quand SSR peut DÉGRADER la performance (Makarevich)

```
Si le TTFB serveur est élevé (> 600ms) :
CSR : FCP à 1500ms (HTML vide + JS)
SSR : FCP à 2000ms (TTFB 800ms + rendu serveur 500ms + réseau)
→ SSR est plus lent !
```

**L'étape zéro avant SSR : un CDN.** La latence réseau est souvent plus impactante que la stratégie de rendu.

### Nuxt 3 — SSR natif

```vue
<!-- pages/products/[id].vue -->
<script setup>
// useFetch : données fetchées côté serveur en SSR
const { data: product } = await useFetch(`/api/products/${useRoute().params.id}`)
</script>

<template>
  <div>
    <h1>{{ product.name }}</h1>
    <p>{{ product.description }}</p>
  </div>
</template>
```

---

## SSG — Static Site Generation

### Ce qui se passe
Le HTML est généré **au moment du build**, pas à chaque requête. Le serveur sert des fichiers statiques depuis un CDN.

```
Build time :
→ Toutes les pages générées en HTML statique
→ HTML stocké sur CDN

Runtime :
Browser → CDN (géographiquement proche) → HTML statique
TTFB : ~50ms (CDN edge)
FCP : ~300ms
```

### Avantages
- TTFB minimal (fichiers servis depuis CDN)
- Pas de serveur à maintenir
- Scaling illimité (CDN)

### Limites
- Données périmées si le contenu change fréquemment
- Rebuild nécessaire pour mettre à jour le contenu
- Build time long pour des milliers de pages

```javascript
// Nuxt 3 — génération statique
export default defineNuxtConfig({
  nitro: {
    prerender: {
      routes: ['/about', '/contact']  // pages à pré-générer
    }
  }
})

// Ou générer toutes les routes dynamiques
export default defineNuxtConfig({
  hooks: {
    async 'nitro:config'(nitroConfig) {
      const products = await fetch('/api/products').then(r => r.json())
      nitroConfig.prerender.routes = products.map(p => `/products/${p.id}`)
    }
  }
})
```

---

## React Server Components (RSC)

### Le problème que RSC résout
En SSR classique, **tout le JavaScript** (y compris les composants d'affichage pur) est envoyé au client pour l'hydration. Les composants qui n'ont pas d'interactivité n'ont pas besoin d'être hydratés.

### Principe RSC

```
Composant Serveur (Server Component) :
- S'exécute uniquement sur le serveur
- Accès direct à la DB, aux fichiers système
- Envoie du HTML sérialisé au client
- Aucun JavaScript envoyé au client
- Ne peut pas avoir d'état (useState), d'effets (useEffect), de handlers

Composant Client (Client Component) :
- Marqué avec "use client" en haut du fichier
- Hydraté côté client
- Peut avoir état, effets, event handlers
- JavaScript inclus dans le bundle client
```

```javascript
// ProductList.server.jsx — Composant Serveur
// Accès direct à la DB, aucun JS envoyé au client
import { db } from './database'

export default async function ProductList() {
  const products = await db.query('SELECT * FROM products LIMIT 20')
  return (
    <ul>
      {products.map(p => <li key={p.id}>{p.name}</li>)}
    </ul>
  )
}

// AddToCartButton.client.jsx — Composant Client
'use client'
import { useState } from 'react'

export default function AddToCartButton({ productId }) {
  const [added, setAdded] = useState(false)
  return (
    <button onClick={() => setAdded(true)}>
      {added ? '✓ Ajouté' : 'Ajouter au panier'}
    </button>
  )
}
```

### Équivalent en Nuxt (Server Components expérimentaux)

```vue
<!-- components/HeavyDataList.server.vue -->
<script setup>
// Ce composant ne génère pas de JS client
const { data } = await useFetch('/api/heavy-data')
</script>

<template>
  <ul>
    <li v-for="item in data" :key="item.id">{{ item.name }}</li>
  </ul>
</template>
```

---

## Streaming SSR

### Principe
Au lieu d'attendre que tout le HTML soit prêt avant de l'envoyer, le serveur **envoie le HTML progressivement** — d'abord le shell (nav, layout), puis le contenu au fur et à mesure qu'il est disponible.

```
Sans streaming :
Server → [attente 800ms pour toutes les données] → HTML complet → Browser

Avec streaming :
Server → HTML shell (nav, layout) → Browser (FCP rapide)
Server → [fetche données produit 300ms] → chunk HTML produit → Browser
Server → [fetche recommandations 600ms] → chunk HTML reco → Browser
```

```javascript
// React avec Suspense Streaming
export default function Page() {
  return (
    <div>
      <Nav />  {/* Envoyé immédiatement */}

      <Suspense fallback={<ProductSkeleton />}>
        <AsyncProductData />  {/* Envoyé quand prêt */}
      </Suspense>

      <Suspense fallback={<RecommendationsSkeleton />}>
        <AsyncRecommendations />  {/* Envoyé quand prêt */}
      </Suspense>
    </div>
  )
}
```

---

## Partial Pre-rendering (PPR)

### Principe (Next.js 14+ concept)
Combiner SSG et SSR sur la **même page** : la coquille statique est servie immédiatement depuis le CDN, les parties dynamiques sont streamées depuis le serveur.

```
[Nav statique]           ← CDN, TTFB ~50ms
[Hero statique]          ← CDN
[Panier dynamique]       ← Serveur, streaming
[Recommandations IA]     ← Serveur, streaming
[Footer statique]        ← CDN
```

---

## Arbre de décision : quelle stratégie choisir ?

```
Le contenu change-t-il à chaque requête ?
├── Non → SSG (+ ISR si changements occasionnels)
└── Oui → Le contenu est-il derrière authentification ?
    ├── Oui → CSR ou SSR avec cache court
    └── Non → Le SEO est-il important ?
        ├── Non → CSR
        └── Oui → SSR ou RSC
              └── Beaucoup de composants non-interactifs ?
                  ├── Oui → RSC
                  └── Non → SSR classique
```
