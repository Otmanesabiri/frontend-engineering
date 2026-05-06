---
id: 10-accessibility-performance
category: a11y
difficulty: intermediate
estimatedReadTime: 8
crossReferences:
  - 09-performance-checklist
  - 11-performance-testing
  - diagnostics/tools
---

# 10 — Accessibility and Performance Intersection

Sources: Inclusive Components — Heydon Pickering · WebAIM · A11Y Project · Web Performance Engineering in the Age of AI — Osmani

---

## Why Accessibility and Performance Are Connected

Accessibility and performance are deeply interconnected. An inaccessible website often performs poorly, and a slow website is inaccessible to users who need responsive interactions.

### Key Connection Points
- Fast-loading pages help users with cognitive disabilities navigate efficiently
- Proper semantic markup improves both accessibility and rendering performance
- Keyboard navigation requires performant event handling
- Screen readers depend on fast, consistent DOM updates

---

## Performance Impact of Accessibility Features

### Positive Impacts
- Semantic HTML renders faster than complex scripted components
- Proper heading hierarchy improves parsing speed
- Well-structured DOM enables efficient screen reader navigation

### Potential Performance Costs
- Complex ARIA implementations can cause performance overhead
- Overuse of live regions causing excessive updates
- Heavy focus management systems blocking the main thread

---

## Optimizing Accessible Components for Performance

### Focus Management Systems

#### Efficient Focus Traps
```javascript
// Good: Efficient focus trap with minimal performance impact
class FocusTrap {
  constructor(element) {
    this.element = element;
    this.focusableElements = [
      ...element.querySelectorAll('a[href], button:not([disabled]), input:not([disabled]), [tabindex]:not([tabindex="-1"])')
    ];
    this.firstElement = this.focusableElements[0];
    this.lastElement = this.focusableElements[this.focusableElements.length - 1];
    
    this.boundHandler = this.handleFocusInOut.bind(this);
    this.element.addEventListener('keydown', this.handleFocusInOut);
  }

  handleFocusInOut(e) {
    // Skip if not Tab key
    if (e.key !== 'Tab') return;
    
    if (e.shiftKey && document.activeElement === this.firstElement) {
      e.preventDefault();
      this.lastElement.focus();
    } else if (!e.shiftKey && document.activeElement === this.lastElement) {
      e.preventDefault();
      this.firstElement.focus();
    }
  }

  destroy() {
    this.element.removeEventListener('keydown', this.boundHandler);
  }
}
```

#### Poor: Complex focus management causing performance issues
```javascript
// Avoid: Complex focus management with many DOM queries
function manageFocusPoorly() {
  // This runs frequently and causes performance issues
  const allElements = document.querySelectorAll('*'); // Expensive query
  const focusable = Array.from(allElements).filter(el => isFocusable(el)); // Even more expensive
  // Complex logic that blocks main thread
}
```

### Efficient Live Regions

#### Optimized Live Region Implementation
```javascript
// Efficient live region that minimizes updates
class LiveRegion {
  constructor() {
    this.region = document.createElement('div');
    this.region.setAttribute('aria-live', 'polite');
    this.region.setAttribute('aria-atomic', 'true');
    this.region.className = 'sr-only';
    document.body.appendChild(this.region);
    
    // Debounce updates to prevent spam
    this.update = this.debounce(this._update.bind(this), 300);
  }
  
  _update(message) {
    this.region.textContent = '';
    // Small delay to ensure screen readers catch the update
    setTimeout(() => {
      this.region.textContent = message;
    }, 100);
  }
  
  debounce(func, wait) {
    let timeout;
    return function executedFunction(...args) {
      const later = () => {
        clearTimeout(timeout);
        func(...args);
      };
      clearTimeout(timeout);
      timeout = setTimeout(later, wait);
    };
  }
}
```

---

## Semantic HTML for Performance and Accessibility

### Benefits of Semantic HTML
- Faster parsing by browsers and assistive technologies
- Reduced need for ARIA attributes (which require extra processing)
- Better progressive enhancement foundation
- Natural heading structure aids parsing performance

```html
<!-- Good: Semantic HTML that performs well and is accessible -->
<header>
  <nav aria-label="Main navigation">
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/about">About</a></li>
    </ul>
  </nav>
</header>

<main>
  <article>
    <header>
      <h1>Article Title</h1>
    </header>
    <section>
      <h2>Section Heading</h2>
      <p>Content...</p>
    </section>
  </article>
</main>
```

### ARIA Usage Considerations

#### When ARIA Helps Performance
```html
<!-- Good: ARIA attributes that improve semantic meaning without performance cost -->
<button aria-expanded="false" aria-controls="dropdown-menu">Menu</button>
<div id="dropdown-menu" role="region" aria-labelledby="menu-button" hidden>
  <ul role="menu">
    <li role="menuitem"><a href="#">Option 1</a></li>
    <li role="menuitem"><a href="#">Option 2</a></li>
  </ul>
</div>
```

#### When ARIA Can Hurt Performance
- Overusing `role` attributes unnecessarily
- Complex `aria-*` relationships that require constant updates
- Live regions with `aria-live="assertive"` causing interruptive updates

---

## Accessible Animations and Performance

### Reducing Motion for Performance and Accessibility
```css
/* Respect user's motion reduction preferences and potentially improve performance */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* Use transform and opacity for animations to stay on GPU */
.animate-move {
  transform: translateX(0);
  transition: transform 0.3s ease;
}

/* Avoid animating properties that trigger layout or paint */
.avoid-layout-animation {
  /* Don't animate these - they cause reflows */
  /* width, height, top, left, margin, padding, border */
}
```

### Efficient Animation Techniques
```javascript
// Good: Use requestAnimationFrame for smooth, efficient animations
function animateElement(element, targetValue, duration) {
  const startValue = parseFloat(getComputedStyle(element).transform.replace('none', '1'));
  const startTime = performance.now();
  
  function tick(currentTime) {
    const elapsed = currentTime - startTime;
    const progress = Math.min(elapsed / duration, 1);
    
    // Calculate new value based on timing function
    const currentValue = startValue + (targetValue - startValue) * easeInOutQuad(progress);
    element.style.transform = `scale(${currentValue})`;
    
    if (progress < 1) {
      requestAnimationFrame(tick);
    }
  }
  
  requestAnimationFrame(tick);
}

function easeInOutQuad(t) {
  return t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t;
}
```

---

## Performance Testing with Accessibility Tools

**For comprehensive performance testing strategies, see [11-performance-testing.md](11-performance-testing.md) — this section focuses specifically on the accessibility × performance intersection.**

### Combining Performance and Accessibility Testing
```javascript
// Custom Axe performance audit
function auditPerformanceAndAccessibility() {
  return Promise.all([
    // Performance metrics
    new Promise(resolve => {
      const observer = new PerformanceObserver(list => {
        const entries = list.getEntries();
        resolve({
          longTasks: entries.filter(entry => entry.duration > 50),
          mainThreadBlocked: entries.reduce((sum, entry) => sum + entry.duration, 0)
        });
      });
      observer.observe({entryTypes: ['longtask']});
      
      // Force some activity to capture long tasks
      setTimeout(() => observer.disconnect(), 5000);
    }),
    
    // Accessibility check
    import('axe-core').then(axe => axe.default.run())
  ]).then(([perfMetrics, a11yResults]) => {
    return {
      performance: perfMetrics,
      accessibility: a11yResults,
      // Combined analysis
      recommendations: [
        ...analyzePerformanceImpact(a11yResults.violations),
        ...analyzeAccessibilityImpact(perfMetrics.longTasks)
      ]
    };
  });
}

function analyzePerformanceImpact(violations) {
  // Identify accessibility violations that could impact performance
  return violations.map(violation => ({
    id: violation.id,
    performanceImpact: estimatePerformanceImpact(violation),
    description: violation.description
  }));
}
```

---

## Performance Budget for Accessibility Features

### Setting Appropriate Budgets
- Limit JavaScript execution time for accessibility features to < 10ms
- Keep DOM size reasonable (under 1,500 nodes for complex UIs)
- Minimize updates to ARIA live regions (< 1 update per second unless critical)

### Monitoring Tools
```javascript
// Monitor accessibility performance metrics
class A11yPerformanceMonitor {
  constructor() {
    this.metrics = {
      domSize: 0,
      ariaUpdates: 0,
      focusManagementTime: 0
    };
    
    this.startMonitoring();
  }
  
  startMonitoring() {
    // Monitor DOM size
    setInterval(() => {
      this.metrics.domSize = document.querySelectorAll('*').length;
    }, 5000);
    
    // Monitor focus management performance
    const originalFocus = HTMLElement.prototype.focus;
    HTMLElement.prototype.focus = (...args) => {
      const start = performance.now();
      originalFocus.apply(this, args);
      const end = performance.now();
      this.metrics.focusManagementTime += (end - start);
    }.bind(this);
  }
  
  getMetrics() {
    return this.metrics;
  }
}
```

---

## Best Practices Summary

1. **Prioritize semantic HTML** - fastest and most accessible foundation
2. **Debounce live region updates** - prevents performance issues and improves UX for screen reader users
3. **Use efficient focus management** - avoids blocking the main thread
4. **Respect user preferences** - reduces motion and potentially saves computation
5. **Test with assistive technologies** - ensures performance gains don't hurt accessibility
6. **Monitor both accessibility and performance metrics together** - identifies areas where they intersect negatively
7. **Implement progressive enhancement** - ensures core functionality works when JavaScript fails

Remember: An accessible site is often a performant site, and vice versa. The key is finding the balance where both are optimized without compromising either.