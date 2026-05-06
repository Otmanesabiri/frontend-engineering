<div align="center">
  <img src="img/cover1.png" alt="Frontend Engineering Skills Cover" width="400px">

  <h1>Frontend Engineering Skills</h1>

  <p><strong>A practical knowledge base for performance, rendering, state, network, and micro-frontends</strong></p>
</div>

<br />

This repository is dedicated to frontend skills: the rules, playbooks, contracts, and diagnostics used to reason about modern web applications.

It is designed to help an AI assistant or a developer pick the right frontend strategy quickly, with a focus on measurable outcomes like Core Web Vitals, rendering behavior, bundle cost, and maintainability.

---

## What This Repo Contains

- **Rules** - Hard constraints for frontend architecture and performance in [skills/rules](skills/rules).
- **Playbooks** - Step-by-step guidance for common optimization and design decisions in [skills/playbooks](skills/playbooks).
- **Contracts** - Component specs, design-to-code mapping, and state UX mapping in [skills/contracts](skills/contracts).
- **Diagnostics** - Audit checklists, metrics, and validation tools in [skills/diagnostics](skills/diagnostics).
- **Knowledge** - Reference notes and supporting material in [skills/knowledge](skills/knowledge).
- **Skill entry point** - The router and index live in [skills/SKILL.md](skills/SKILL.md).

---

## Quickstart

Install the skill repository into your agent workspace:

```bash
npx skills@latest add otmanesabiri/frontend-engineering
```

Then point your agent or editor to [skills/SKILL.md](skills/SKILL.md) so it can route to the right frontend guidance.

Useful project scripts:

```bash
npm run build:index
npm run check:frontmatter
```

---

## Main Topics

- Critical rendering path and loading strategy
- Core Web Vitals optimization
- CSS and layout performance
- JavaScript and bundle size reduction
- Rendering choices: SSR, CSR, and hybrid patterns
- State management and data flow
- Network performance and caching strategy
- Micro-frontend architecture
- Accessibility and performance tradeoffs
- Performance testing and validation

---

## How To Use

Start from the most specific document for the problem you are solving:

- Performance issue? Read [skills/01-critical-rendering-path.md](skills/01-critical-rendering-path.md) or [skills/02-core-web-vitals.md](skills/02-core-web-vitals.md).
- Rendering decision? Read [skills/05-rendering-strategies.md](skills/05-rendering-strategies.md).
- State design? Read [skills/06-state-management.md](skills/06-state-management.md).
- Network bottleneck? Read [skills/07-network-performance.md](skills/07-network-performance.md).
- Large application structure? Read [skills/08-micro-frontends.md](skills/08-micro-frontends.md).

For a quick overview before shipping, use [skills/09-performance-checklist.md](skills/09-performance-checklist.md).

---

## Philosophy

1. Measure before optimizing.
2. Prefer explicit constraints over vague guidance.
3. Minimize JavaScript wherever possible.
4. Design for real loading states, not idealized demos.
5. Make the architecture understandable before making it clever.

<div align="center">
  <p><em>Frontend quality is a systems problem, not just a visual one.</em></p>
</div>
