---
id: 07-network-performance
category: network
difficulty: intermediate
estimatedReadTime: 8
crossReferences:
  - 01-critical-rendering-path
  - playbooks/cache-strategy
---

# 07 — Network Performance

Source : High Performance Browser Networking — Ilya Grigorik

---

## Latence : le facteur limitant fondamental

### Les composantes de la latence (Grigorik)

```
Latence totale = Propagation + Transmission + Traitement + Attente

Propagation  → temps de voyage physique (vitesse de la lumière)
Transmission → temps d'envoi de tous les bits (dépend du bandwidth)
Traitement   → temps de traitement par les routeurs/serveurs
Attente      → temps en file d'attente dans les buffers réseau
```

### La limite physique : vitesse de la lumière

```
Vitesse de la lumière dans la fibre : ~200 000 km/s (2/3 de c)

Paris → New York (~5 800 km) :
Aller : 5800 / 200000 = 29ms
RTT   : ~58ms (théorique minimum)
RTT réel : ~80ms (routeurs intermédiaires)

Paris → Tokyo (~9 600 km) :
RTT théorique : ~96ms
RTT réel : ~120-150ms
```

**Implication** : Pour les utilisateurs géographiquement distants, aucune optimisation serveur ne peut compenser la latence physique → **CDN obligatoire**.

---

## TCP : comprendre pour optimiser

### Three-Way Handshake

```
Client                    Serveur
  |------- SYN ---------->|
  |<------ SYN-ACK -------|   1 RTT perdu avant d'envoyer des données
  |------- ACK ---------->|
  |------- Données ------>|
```

**Chaque nouvelle connexion TCP coûte 1 RTT avant d'envoyer le premier octet.**

### Slow Start — le problème du démarrage

TCP commence chaque connexion prudemment pour éviter la congestion réseau.

```
Congestion Window (cwnd) initiale = 10 segments (~14KB)

Round 1 : 10 segments envoyés (14KB)
Round 2 : 20 segments (28KB) — si pas de perte
Round 3 : 40 segments (56KB)
Round 4 : 80 segments (112KB)
...

→ Il faut plusieurs RTT pour atteindre le plein débit !
```

**Implication pour le frontend :**

```
Si les ressources above-the-fold (Critical CSS + HTML) tiennent dans 14KB :
→ Tout est envoyé dans le premier "burst" de Slow Start
→ FCP optimal

Règle pratique : garder le HTML + CSS critique < 14KB (compressé)
```

### Optimisations TCP côté serveur

```
1. Augmenter la fenêtre initiale de congestion (IW10 par défaut depuis 2013)
2. Désactiver Slow Start Restart (SSR) — pénalise les connexions idle
3. Activer TCP Fast Open — données dans le SYN initial
4. Activer BBR congestion control (Linux 4.9+)
```

---

## HTTP/1.1 : les limitations

### Head-of-Line Blocking
HTTP/1.1 ne peut envoyer qu'une requête à la fois par connexion. La requête suivante attend que la précédente soit terminée.

```
Connexion 1 : [==CSS==][===JS===][=Image=]
Connexion 2 : [=Font=][==Image==]
Connexion 3 : [=Icon=][===API===]

Maximum 6 connexions parallèles par domaine (navigateurs modernes)
→ Files d'attente si plus de 6 ressources simultanées
```

### Workarounds HTTP/1.1 (à éviter avec HTTP/2)

```javascript
// Domain sharding — répartir les ressources sur plusieurs domaines
// NE PLUS FAIRE avec HTTP/2 (contre-productif)
// cdn1.example.com, cdn2.example.com, cdn3.example.com

// Asset bundling — bundler tout en un fichier
// MOINS NÉCESSAIRE avec HTTP/2 (multiplexing)
// (mais toujours utile pour réduire le parsing)
```

---

## HTTP/2 : multiplexing et priorisation

### Fonctionnalités clés

```
1. Multiplexing    → plusieurs requêtes sur 1 connexion TCP simultanément
2. Header compression (HPACK) → réduction de 80-90% de la taille des headers
3. Server Push    → envoyer des ressources avant que le client les demande
4. Stream prioritization → prioriser les ressources critiques
5. Binary framing  → protocole binaire (plus efficace que texte)
```

### Multiplexing en pratique

```
HTTP/1.1 : 6 connexions parallèles max
HTTP/2   : 1 connexion, N streams simultanés

Requête CSS  ——————————————————————→
Requête JS   ————————————————→
Requête Font ——————————→
Requête API  ————————————————————→
             Tout sur la même connexion TCP
```

### Impact sur les stratégies de build

```javascript
// Avec HTTP/1.1 → bundler tout pour minimiser les requêtes
// Avec HTTP/2  → plus de granularité acceptable

// vite.config.ts — granularité avec HTTP/2
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'vue-core': ['vue', 'vue-router', 'pinia'],
          'ui-lib': ['@nuxt/ui'],
          'utils': ['date-fns', 'lodash-es']
          // Chaque chunk chargé en parallèle via HTTP/2
        }
      }
    }
  }
})
```

### Header compression HPACK

```
Première requête :
GET /page HTTP/2
Host: example.com
User-Agent: Mozilla/5.0...
Accept: text/html...
Cookie: session=abc123...
→ ~800 octets de headers

Deuxième requête (même session) :
GET /api/data HTTP/2
→ Seulement les headers CHANGÉS sont envoyés
→ ~50 octets (HPACK encode les headers répétés par référence)
```

---

## TLS/HTTPS : performance moderne

### TLS 1.3 — réduction du handshake

```
TLS 1.2 :
Client → SYN → Serveur
Client ← SYN-ACK ← Serveur     (1 RTT TCP)
Client → ClientHello → Serveur
Client ← ServerHello ← Serveur  (1 RTT TLS)
Client → Finished → Serveur
Client ← Finished ← Serveur     (1 RTT TLS)
→ Total : 3 RTT avant données

TLS 1.3 :
Client → SYN + ClientHello → Serveur
Client ← SYN-ACK + ServerHello ← Serveur  (1 RTT)
Client → Finished + Données → Serveur      (0-RTT possible)
→ Total : 1-2 RTT avant données
```

### 0-RTT Resumption

```javascript
// TLS 1.3 Session Resumption — connexions ultérieures en 0 RTT
// Configurer côté serveur Nginx :
// ssl_session_tickets on;
// ssl_session_timeout 1d;

// Impact frontend :
// Première visite → 1 RTT TLS
// Visites suivantes → 0 RTT TLS (données dans le premier paquet)
```

---

## CDN : l'étape zéro (Makarevich)

### Pourquoi c'est l'étape zéro

```
Sans CDN (origine en Europe, utilisateur au Maroc) :
TTFB = 80ms (réseau) + 200ms (serveur) + 80ms (retour) = 360ms

Avec CDN (edge node au Maroc) :
TTFB = 5ms (réseau) + 50ms (cache hit) + 5ms (retour) = 60ms

→ Gain : 300ms sur le TTFB → amélioration directe du LCP
```

### Cache-Control : stratégie complète

```http
# Ressources statiques avec hash dans le nom (immutable)
Cache-Control: public, max-age=31536000, immutable
# → cachées 1 an, jamais revalidées
# Ex: main.a3f4d2.js, styles.8b2c1f.css

# HTML — jamais caché longtemps (contient les hash des assets)
Cache-Control: no-cache
# → revalidé à chaque requête (ETag ou Last-Modified)

# API JSON — cache court
Cache-Control: public, max-age=60, stale-while-revalidate=300
# → servi depuis cache 60s, revalidé en background pendant 300s

# Assets utilisateur (privés)
Cache-Control: private, no-store
```

---

## Resource Hints

```html
<!-- dns-prefetch : résoudre le DNS à l'avance -->
<link rel="dns-prefetch" href="https://fonts.googleapis.com">
<link rel="dns-prefetch" href="https://analytics.example.com">

<!-- preconnect : DNS + TCP + TLS à l'avance (pour les domaines critiques) -->
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="preconnect" href="https://api.example.com">

<!-- preload : télécharger une ressource critique immédiatement -->
<link rel="preload" href="font.woff2" as="font" crossorigin>
<link rel="preload" href="hero.webp" as="image" fetchpriority="high">
<link rel="preload" href="main.js" as="script">

<!-- prefetch : télécharger une ressource probable pour la prochaine navigation -->
<link rel="prefetch" href="/dashboard/bundle.js">

<!-- modulepreload : preload pour ES modules -->
<link rel="modulepreload" href="/src/components/HeavyComponent.js">
```

### Ordre de priorité des resource hints

```
preconnect (domaines critiques)  → haute priorité, immédiat
preload (ressources page courante) → haute priorité, immédiat
prefetch (pages suivantes)        → basse priorité, en idle
dns-prefetch (domaines tiers)     → très basse priorité
```

---

## Service Workers & Offline

```javascript
// sw.js — stratégie Cache First pour les assets statiques
self.addEventListener('fetch', event => {
  if (event.request.destination === 'image') {
    event.respondWith(
      caches.open('images-v1').then(cache =>
        cache.match(event.request).then(cached => {
          if (cached) return cached // Cache First

          return fetch(event.request).then(response => {
            cache.put(event.request, response.clone())
            return response
          })
        })
      )
    )
  }
})

// Stratégie Network First pour les API
self.addEventListener('fetch', event => {
  if (event.request.url.includes('/api/')) {
    event.respondWith(
      fetch(event.request)
        .then(response => {
          const clone = response.clone()
          caches.open('api-v1').then(cache => cache.put(event.request, clone))
          return response
        })
        .catch(() => caches.match(event.request)) // fallback cache si offline
    )
  }
})
```
