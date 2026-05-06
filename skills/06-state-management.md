---
id: 06-state-management
category: architecture
difficulty: intermediate
estimatedReadTime: 8
crossReferences:
  - contracts/state-ux-mapping
  - playbooks/design-state-flow
  - 09-performance-checklist
---

# 06 — State Management & Architecture UI

Sources : Designing Data-Intensive Applications — Kleppmann · Advanced Front-End Development — Upadhyaya

---

## Essential State : la vision X-Ray

### Principe fondamental
Un ingénieur senior voit l'interface avec des "X-Ray glasses" : il identifie **l'état minimal** nécessaire pour construire toute l'UI. Le reste est dérivé.

> "Don't store things you can calculate." — principe de Single Source of Truth

### Identifier l'état essentiel

```javascript
// MAUVAIS — état redondant
const state = {
  items: [
    { id: 1, name: 'A', price: 10, quantity: 2 },
    { id: 2, name: 'B', price: 25, quantity: 1 }
  ],
  itemCount: 3,          // ← redondant (sum of quantities)
  subtotal: 45,          // ← redondant (calculé depuis items)
  discount: 9,           // ← redondant (10% de 45... mais d'où vient 10% ?)
  total: 36,             // ← redondant (subtotal - discount)
  discountText: '-10%',  // ← redondant (format du discountRate)
}

// BON — état minimal + dérivations
const state = {
  items: [
    { id: 1, name: 'A', price: 10, quantity: 2 },
    { id: 2, name: 'B', price: 25, quantity: 1 }
  ],
  discountRate: 0.10  // ← source unique, tout le reste est dérivé
}

// Dérivations (computed / selectors)
const itemCount = state.items.reduce((sum, i) => sum + i.quantity, 0)
const subtotal   = state.items.reduce((sum, i) => sum + i.price * i.quantity, 0)
const discount   = subtotal * state.discountRate
const total      = subtotal - discount
const discountText = `-${state.discountRate * 100}%`
```

### Bénéfices de l'état minimal
- **Déterministe** : pour le même état source, l'UI est toujours identique
- **Testable** : une seule valeur à changer pour tester tous les scénarios
- **Cohérent** : impossible d'avoir `subtotal = 45` et `total = 40` alors que `discount = 4`
- **Moins de bugs** : pas de synchronisation entre valeurs redondantes

---

## Localisation de l'état

### Règle de proximité
L'état doit vivre **aussi proche que possible** des composants qui l'utilisent.

```
État local (ref/useState)
    → utilisé par 1 composant uniquement

État de composant parent (props drilling jusqu'à 2-3 niveaux)
    → partagé entre composants frères

Provide/Inject (Vue) ou Context (React)
    → partagé dans un sous-arbre de composants

Store global (Pinia / Redux)
    → partagé par des composants non liés hiérarchiquement
    → persisté entre routes
    → accédé par des services (API, websocket)
```

### Ne pas globaliser par défaut

```javascript
// MAUVAIS — tout dans le store global
const useStore = defineStore('app', {
  state: () => ({
    modalOpen: false,          // état local → pas dans le store
    currentTab: 'overview',    // état local → pas dans le store
    formValues: { ... },       // état local → pas dans le store
    user: null,                // ✓ global
    notifications: [],         // ✓ global
    cart: []                   // ✓ global
  })
})

// BON — store uniquement pour l'état vraiment global
const useStore = defineStore('app', {
  state: () => ({
    user: null,
    notifications: [],
    cart: []
  })
})

// État local dans le composant
const modalOpen = ref(false)
const currentTab = ref('overview')
```

---

## Pattern Reducer

### Principe
Gérer les changements d'état via des **fonctions pures** qui prennent l'état actuel + une action → retournent le nouvel état.

```
(state, action) → newState
```

Avantages :
- Prévisible : pour le même state + action, toujours le même résultat
- Testable : fonctions pures, pas d'effets de bord
- Debuggable : chaque action est loggable / replayable

### Implémentation Vue 3 avec useReducer pattern

```javascript
// store/cart.js
const cartReducer = (state, action) => {
  switch (action.type) {
    case 'ADD_ITEM': {
      const existing = state.items.find(i => i.id === action.payload.id)
      if (existing) {
        return {
          ...state,
          items: state.items.map(i =>
            i.id === action.payload.id
              ? { ...i, quantity: i.quantity + 1 }
              : i
          )
        }
      }
      return {
        ...state,
        items: [...state.items, { ...action.payload, quantity: 1 }]
      }
    }

    case 'REMOVE_ITEM':
      return {
        ...state,
        items: state.items.filter(i => i.id !== action.payload.id)
      }

    case 'CLEAR_CART':
      return { ...state, items: [] }

    case 'SET_DISCOUNT':
      return { ...state, discountRate: action.payload }

    default:
      return state
  }
}

// Pinia avec reducer pattern
export const useCartStore = defineStore('cart', () => {
  const state = ref({
    items: [],
    discountRate: 0
  })

  function dispatch(action) {
    state.value = cartReducer(state.value, action)
  }

  // Computed (dérivations de l'état minimal)
  const itemCount = computed(() =>
    state.value.items.reduce((sum, i) => sum + i.quantity, 0)
  )
  const subtotal = computed(() =>
    state.value.items.reduce((sum, i) => sum + i.price * i.quantity, 0)
  )
  const total = computed(() =>
    subtotal.value * (1 - state.value.discountRate)
  )

  return { state, dispatch, itemCount, subtotal, total }
})

// Usage
const cart = useCartStore()
cart.dispatch({ type: 'ADD_ITEM', payload: { id: 1, name: 'A', price: 10 } })
cart.dispatch({ type: 'SET_DISCOUNT', payload: 0.15 })
```

---

## Pinia — Bonnes pratiques

### Structure d'un store Pinia propre

```javascript
// stores/auth.js
export const useAuthStore = defineStore('auth', () => {
  // STATE — état minimal uniquement
  const user = ref(null)
  const token = ref(null)
  const isLoading = ref(false)
  const error = ref(null)

  // GETTERS — dérivations
  const isAuthenticated = computed(() => !!user.value && !!token.value)
  const userFullName = computed(() =>
    user.value ? `${user.value.firstName} ${user.value.lastName}` : ''
  )
  const userRole = computed(() => user.value?.role ?? 'guest')

  // ACTIONS — mutations + side effects
  async function login(credentials) {
    isLoading.value = true
    error.value = null

    try {
      const response = await authApi.login(credentials)
      token.value = response.token
      user.value = response.user
    } catch (err) {
      error.value = err.message
      throw err  // re-throw pour que le composant puisse réagir
    } finally {
      isLoading.value = false
    }
  }

  function logout() {
    user.value = null
    token.value = null
  }

  // Persistance
  function $reset() {
    user.value = null
    token.value = null
    isLoading.value = false
    error.value = null
  }

  return {
    // State exposé en readonly depuis l'extérieur
    user: readonly(user),
    isLoading: readonly(isLoading),
    error: readonly(error),
    // Getters
    isAuthenticated,
    userFullName,
    userRole,
    // Actions
    login,
    logout,
    $reset
  }
})
```

---

## Gestion des états asynchrones

### Les 4 états d'une requête

Toute opération asynchrone a exactement 4 états :

```javascript
const AsyncState = {
  IDLE: 'idle',       // pas encore lancée
  LOADING: 'loading', // en cours
  SUCCESS: 'success', // réussie
  ERROR: 'error'      // échouée
}
```

### Composable Vue 3 pour les requêtes

```javascript
// composables/useAsync.js
export function useAsync(asyncFn) {
  const status = ref('idle')
  const data = ref(null)
  const error = ref(null)

  const isIdle    = computed(() => status.value === 'idle')
  const isLoading = computed(() => status.value === 'loading')
  const isSuccess = computed(() => status.value === 'success')
  const isError   = computed(() => status.value === 'error')

  async function execute(...args) {
    status.value = 'loading'
    error.value = null

    try {
      data.value = await asyncFn(...args)
      status.value = 'success'
      return data.value
    } catch (err) {
      error.value = err
      status.value = 'error'
      throw err
    }
  }

  function reset() {
    status.value = 'idle'
    data.value = null
    error.value = null
  }

  return { status, data, error, isIdle, isLoading, isSuccess, isError, execute, reset }
}

// Usage
const { data: products, isLoading, isError, execute: fetchProducts }
  = useAsync(() => api.getProducts())

onMounted(() => fetchProducts())
```

---

## Principes Kleppmann appliqués au frontend

Bien que DDIA soit centré sur les systèmes distribués, ses principes s'appliquent à l'architecture UI.

### Fiabilité
> Le système continue à fonctionner correctement même quand des choses se passent mal.

```javascript
// Graceful degradation — l'UI reste utilisable même si une API échoue
const { data: recommendations, isError } = useAsync(fetchRecommendations)

// Template
// Si recommendations échoue → ne pas casser la page entière
<section v-if="!isError">
  <ProductRecommendations :items="recommendations" />
</section>
```

### Maintenabilité
> Faciliter le travail des ingénieurs au fil du temps.

```javascript
// Nommer les actions explicitement (pas de magic strings)
const CART_ACTIONS = {
  ADD_ITEM: 'cart/ADD_ITEM',
  REMOVE_ITEM: 'cart/REMOVE_ITEM',
  SET_DISCOUNT: 'cart/SET_DISCOUNT'
} as const

// TypeScript — état typé = erreurs détectées à la compilation
interface CartState {
  items: CartItem[]
  discountRate: number
}

type CartAction =
  | { type: 'cart/ADD_ITEM'; payload: Product }
  | { type: 'cart/REMOVE_ITEM'; payload: { id: string } }
  | { type: 'cart/SET_DISCOUNT'; payload: number }
```

### Scalabilité
> Gérer l'augmentation de la charge.

```javascript
// Pagination côté serveur — ne pas charger 10 000 items en une fois
const { data, fetchNextPage, hasNextPage } = useInfiniteQuery({
  queryKey: ['products'],
  queryFn: ({ pageParam = 1 }) => api.getProducts({ page: pageParam, limit: 20 }),
  getNextPageParam: (lastPage) => lastPage.nextPage ?? undefined
})
```
