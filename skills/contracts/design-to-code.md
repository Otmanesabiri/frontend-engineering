---
id: contracts-design-to-code
category: contract
difficulty: intermediate
estimatedReadTime: 4
crossReferences:
	- contracts/component-spec
	- 10-accessibility-performance
---

# Contract: Design → Code

Purpose: formaliser la transmission de décisions design vers les implémentations frontend.

Fields:
- `component_id`: identifiant unique du composant
- `layout`: largeur, hauteur, spacing, responsive rules
- `states`: visual states (default, hover, focus, loading, empty)
- `accessibility`: required aria roles, keyboard interactions
- `performance`: critical? LCP candidate? images? fonts?

Usage: chaque design entregue doit produire un `component-spec` placé en `contracts/`.
