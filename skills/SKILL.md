---
name: frontend-engineering-skill
description: >
  Use this skill whenever working on frontend performance, rendering architecture,
  state management, network optimization, or micro-frontend design. Triggers include:
  "optimize this page", "improve LCP/CLS/INP", "which rendering strategy should I use",
  "how do I reduce bundle size", "structure this large frontend application", "my page
  is slow", "critical rendering path", "SSR vs CSR vs RSC", "state architecture",
  or any Core Web Vitals question. Based on High Performance Browser Networking
  (Grigorik), Web Performance Engineering in the Age of AI (Osmani), Web Performance
  Fundamentals (Makarevich), Designing Data-Intensive Applications (Kleppmann),
  Advanced Front-End Development (Upadhyaya), and Building Micro-Frontends (Mezzalira).
tags:
  - frontend
  - performance
  - routing
---

# Frontend Engineering Skill — Index

Sources :
- **High Performance Browser Networking** — Ilya Grigorik (Google/Shopify)
- **Web Performance Engineering in the Age of AI** — Addy Osmani (Google Chrome)
- **Web Performance Fundamentals** — Nadia Makarevich
- **Designing Data-Intensive Applications** — Martin Kleppmann
- **Advanced Front-End Development** — Nitesh Upadhyaya
- **Building Micro-Frontends** — Luca Mezzalira (AWS)

---

## Architecture des fichiers

| Fichier | Quand le lire |
|---------|--------------|
| `rules/` | Contraintes exécutables et priorisées (règles non-négociables)
| `playbooks/` | Procédures concrètes et reproductibles pour actions d'optimisation
| `contracts/` | Contrats design→code, spécifications de composants, mapping UX→state
| `diagnostics/` | Mesure, outils et checklists d'audit (validation finale)
| `knowledge/` | Notes de référence et contenus pédagogiques (fallback)


---

## Schéma minimal obligatoire (pour le router / agent)

Chaque skill/action doit exposer les champs suivants pour un comportement déterministe :

- `entry_conditions`: conditions d'entrée (ex: `LCP > 2.5s`, `bundle > 200KB`)
- `decision_tree`: règles permettant de sélectionner le playbook / règles à appliquer
- `execution_path`: liste d'étapes exécutable (seedable par un agent)
- `expected_output`: objectif mesurable (ex: `LCP < 2.5s (P75)`) et métriques à valider
- `rejection_conditions`: conditions qui annulent l'exécution (ex: ajoute du JS bloquant)

Exemple minimal :

```
entry_conditions: LCP > 2.5s
decision_tree: performance.rules -> optimize-lcp
execution_path:
  - measure LCP
  - identify LCP element
  - preload hero image
  - inline critical css
  - audit with Lighthouse
expected_output: LCP < 2.5s (P75)
rejection_conditions:
  - adds blocking JS
  - increases total bundle > 10KB
```

---

## Règles non-négociables

1. **Mesurer avant d'optimiser** — profiler d'abord, optimiser ensuite. Jamais l'inverse.
2. **LCP cible < 2.5s** — au-delà, Google pénalise et l'utilisateur abandonne.
3. **INP cible < 200ms** — toute interaction doit produire un feedback visible sous 200ms.
4. **CLS cible < 0.1** — réserver l'espace pour tout élément chargé asynchronement.
5. **Le JavaScript a un coût quadruple** — réseau + parsing + compilation + exécution.
6. **L'IA génère du code correct, pas du code optimal** — toujours profiler le code généré.
7. **CDN est l'étape zéro** — aucune optimisation de code ne compense une mauvaise latence réseau.
8. **L'état minimal est toujours préférable** — stocker les sources, dériver le reste.

---

## Routing rapide

**"Ma page est lente au chargement"** → `01-critical-rendering-path` + `07-network-performance`
**"Mon LCP est mauvais"** → `02-core-web-vitals` + `04-javascript-performance`
**"Mon INP est élevé"** → `02-core-web-vitals` + `04-javascript-performance`
**"Trop de layout shift"** → `02-core-web-vitals` + `03-css-performance`
**"SSR ou CSR pour ce composant ?"** → `05-rendering-strategies`
**"Réduire la taille du bundle"** → `04-javascript-performance`
**"Longue liste de 10 000 items"** → `03-css-performance`
**"Gérer l'état global proprement"** → `06-state-management`
**"Optimiser le réseau / HTTP"** → `07-network-performance`
**"Découper l'app en équipes indépendantes"** → `08-micro-frontends`
**"Checklist avant livraison"** → `09-performance-checklist`
**"Comment intégrer accessibilité et performance?"** → `10-accessibility-performance`
**"Stratégies de test de performance?"** → `11-performance-testing`
**"Améliorations de performance pour applications héritées?"** → `playbooks/legacy-performance-improvements`

```
