---
id: 04-javascript-performance
category: javascript
difficulty: intermediate
estimatedReadTime: 9
crossReferences:
  - 02-core-web-vitals
  - 09-performance-checklist
  - 11-performance-testing
---

# 04 — JavaScript Performance

Sources : Web Performance Engineering — Osmani · Web Performance Fundamentals — Makarevich · Advanced Front-End Development — Upadhyaya

---

## Le coût réel du JavaScript (Osmani)

Le JavaScript a un **coût quadruple** que les autres ressources n'ont pas :

```
1. RÉSEAU     → téléchargement (dépend de la taille + connexion)
2. PARSING    → le navigateur lit et comprend le code
3. COMPILATION → le code est compilé en bytecode/machine code
4. EXÉCUTION  → le code s'exécute sur le main thread
```

Une image de 200KB coûte uniquement son téléchargement.
Un JS de 200KB coûte téléchargement + parsing + compilation + exécution.

**Sur un appareil d'entrée de gamme (Moto G4, CPU ×4 slowdown) :**
- 200KB de JS compressé → ~2-5s de blocage total
- La même quantité d'images → ~0.5s de téléchargement

### Implication directe
> Chaque KB de JavaScript ajouté doit être justifié par la valeur qu'il apporte.

---

## Bundle Analysis

### Identifier les problèmes

```bash
# Analyser le bundle avec rollup-plugin-visualizer (Vite/Nuxt)
npm install --save-dev rollup-plugin-visualizer
```

```javascript
// vite.config.ts
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    visualizer({
      open: true,       // ouvre le rapport automatiquement
      gzipSize: true,   // taille après compression
      brotliSize: true  // taille après brotli
    })
  ]
})
```

### Questions à poser face au bundle
1. Quelle librairie occupe le plus de place ?
2. Y a-t-il des doublons (même librairie en plusieurs versions) ?
3. Y a-t-il du code importé mais jamais utilisé ?
4. Y a-t-il des librairies remplaçables par du code natif ?

---

## Code Splitting

### Principe
Diviser le bundle en chunks chargés à la demande, au lieu d'un bundle monolithique chargé au démarrage.

### Route-based splitting (Nuxt/Vue Router — automatique)

```javascript
// Nuxt 3 — code splitting automatique par page
// pages/dashboard.vue → chunk séparé chargé uniquement sur /dashboard
// pages/settings.vue  → chunk séparé chargé uniquement sur /settings
```

### Dynamic import — splitting manuel

```javascript
// Charger une librairie lourde uniquement quand nécessaire
async function exportToPDF() {
  // jsPDF (~500KB) chargé uniquement au clic "Exporter"
  const { jsPDF } = await import('jspdf');
  const doc = new jsPDF();
  doc.text('Hello', 10, 10);
  doc.save('export.pdf');
}

// Composant Vue chargé à la demande
const HeavyChart = defineAsyncComponent(() =>
  import('./components/HeavyChart.vue')
);
```

### Lazy loading avec Suspense (Vue 3)

```vue
<script setup>
import { defineAsyncComponent } from 'vue'

const DataTable = defineAsyncComponent({
  loader: () => import('./DataTable.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorMessage,
  delay: 200,    // délai avant affichage du spinner
  timeout: 3000  // timeout avant erreur
})
</script>

<template>
  <Suspense>
    <DataTable :data="tableData" />
    <template #fallback>
      <LoadingSpinner />
    </template>
  </Suspense>
</template>
```

---

## Tree Shaking

### Principe
Éliminer le code exporté mais jamais importé. Fonctionne uniquement avec les **ES modules** (`import/export`).

```javascript
// utils.js — 3 fonctions exportées
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
export const multiply = (a, b) => a * b;

// main.js — seulement add importé
import { add } from './utils.js';
// → subtract et multiply sont tree-shakés (absents du bundle final)
```

### Ce qui casse le tree shaking

```javascript
// MAUVAIS — import complet (rien n'est tree-shaké)
import _ from 'lodash';                        // 70KB
import moment from 'moment';                   // 67KB

// BON — import nommé ou par chemin
import { debounce } from 'lodash-es';          // ~2KB
import { format } from 'date-fns';             // ~2KB

// MAUVAIS — effets de bord empêchent le tree shaking
import './setup';   // si ce fichier modifie des globals
```

### Alternatives légères

| Librairie lourde | Alternative légère | Économie |
|-----------------|-------------------|----------|
| moment.js (67KB) | date-fns (2-5KB) | ~62KB |
| lodash (70KB) | lodash-es tree-shaké (2-10KB) | ~60KB |
| axios (13KB) | fetch natif (0KB) | 13KB |
| jQuery (88KB) | Vanilla JS | 88KB |

---

## Long Tasks & Yield to Main

### Définition d'une Long Task
Toute tâche sur le main thread qui dure **plus de 50ms**. Pendant ce temps, le navigateur ne peut pas répondre aux interactions → mauvais INP.

### Détecter les Long Tasks

```javascript
const observer = new PerformanceObserver((list) => {
  list.getEntries().forEach(entry => {
    console.warn('Long Task détecté:', {
      duration: `${entry.duration.toFixed(0)}ms`,
      startTime: entry.startTime,
      // entry.attribution donne la source (script, callback...)
    });
  });
});
observer.observe({ type: 'longtask', buffered: true });
```

### Yield to Main — céder le contrôle

```javascript
// Fonction utilitaire pour yielder
function yieldToMain() {
  return new Promise(resolve => setTimeout(resolve, 0));
}

// Avec scheduler API (moderne)
async function yieldToMain() {
  await scheduler.yield();
}

// Usage : traitement d'un grand dataset
async function processTasks(tasks) {
  for (const task of tasks) {
    await executeTask(task);

    // Céder après chaque tâche
    await yieldToMain();
    // → le browser peut répondre aux interactions entre chaque tâche
  }
}
```

### Optimiser les event handlers

```javascript
// MAUVAIS — trop de travail dans le handler = mauvais INP
button.addEventListener('click', async () => {
  const data = await fetchHeavyData();    // 500ms
  const processed = processData(data);    // 200ms
  renderChart(processed);                  // 100ms
  updateSidebar(processed);               // 100ms
  sendAnalytics(processed);              // 50ms
  // Total : ~950ms → INP catastrophique
});

// BON — séparer urgent / non urgent
button.addEventListener('click', async () => {
  // Urgent : feedback immédiat à l'utilisateur
  showLoadingState();

  // Yield pour que le browser peigne le loading state
  await yieldToMain();

  // Moins urgent : données et rendu
  const data = await fetchHeavyData();
  const processed = processData(data);
  renderChart(processed);

  // Yield avant les tâches non urgentes
  await yieldToMain();

  // Non urgent : analytique, sidebar
  updateSidebar(processed);
  sendAnalytics(processed);
});
```

---

## Mémorisation (Memoization) — Vue 3

### Quand mémoriser

| Situation | Solution |
|-----------|----------|
| Calcul coûteux basé sur des props | `computed()` |
| Composant enfant qui re-render trop | Aucune solution native en Vue — restructurer |
| Filtrage/tri d'une grande liste | `computed()` avec le tableau source en réactif |

```vue
<script setup>
import { ref, computed } from 'vue'

const items = ref(largeArray)
const filter = ref('')

// computed — recalculé uniquement si items ou filter change
const filteredItems = computed(() =>
  items.value.filter(item =>
    item.name.toLowerCase().includes(filter.value.toLowerCase())
  )
)
</script>
```

### React — mémorisation (référence pour comparaison)

```javascript
// React.memo — évite le re-render si les props n'ont pas changé
const ExpensiveComponent = React.memo(({ data }) => {
  return <div>{/* rendu coûteux */}</div>;
});

// useMemo — mémorise un calcul coûteux
const processedData = useMemo(() =>
  heavyComputation(rawData),
  [rawData]  // recalcule uniquement si rawData change
);

// useCallback — mémorise une fonction (référence stable)
const handleClick = useCallback(() => {
  doSomething(id);
}, [id]);
```

---

## Scripts tiers (Osmani)

Les scripts tiers (analytics, chat widgets, publicités) sont les **tueurs de performance invisibles**.

### Audit des scripts tiers

```javascript
// Identifier les scripts tiers qui impactent l'INP
new PerformanceObserver((list) => {
  list.getEntries().forEach(entry => {
    const thirdParty = entry.scripts?.filter(script =>
      !script.sourceURL.includes(window.location.hostname)
    );
    if (thirdParty?.length > 0) {
      console.warn('Long Task causé par script tiers:', thirdParty);
    }
  });
}).observe({ type: 'longtask', buffered: true });
```

### Stratégies de chargement des scripts tiers

```html
<!-- 1. Defer — charger après HTML parsé -->
<script defer src="https://analytics.com/script.js"></script>

<!-- 2. Facade Pattern — remplacer par un placeholder jusqu'à l'interaction -->
<!-- Ex: widget de chat qui charge 200KB → afficher une image jusqu'au clic -->
<div class="chat-facade" onclick="loadRealChat()">
  <img src="chat-placeholder.png" alt="Ouvrir le chat">
</div>

<!-- 3. Charger uniquement si l'utilisateur a donné son consentement -->
<script>
if (userConsent.analytics) {
  const script = document.createElement('script');
  script.src = 'https://analytics.com/script.js';
  script.defer = true;
  document.head.appendChild(script);
}
</script>
```

### Web Workers pour les scripts lourds

```javascript
// Partytown — déplacer les scripts tiers vers un Web Worker
// (analytics, tag managers, etc.)
import { partytownSnippet } from '@builder.io/partytown/integration';

// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@nuxtjs/partytown'],
  partytown: {
    forward: ['dataLayer.push'] // Google Analytics events
  }
})
```

---

## Le paradoxe de l'IA et la performance (Osmani)

> "L'IA peut générer du code en quelques secondes, mais elle optimise pour la correction fonctionnelle, pas pour la performance."

### Patterns problématiques générés par les LLMs

```javascript
// LLM génère souvent ceci — fonctionnel mais pas optimal
items.forEach(item => {
  document.getElementById('list').innerHTML += `<li>${item}</li>`;
  // → N reflows pour N items !
});

// Ce qu'il faut faire
const fragment = document.createDocumentFragment();
items.forEach(item => {
  const li = document.createElement('li');
  li.textContent = item;
  fragment.appendChild(li);
});
document.getElementById('list').appendChild(fragment);
// → 1 seul reflow
```

**Règle : toujours profiler le code généré par IA avant de le considérer comme prêt.**
