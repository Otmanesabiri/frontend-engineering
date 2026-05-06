---
id: 11-performance-testing
category: testing
difficulty: intermediate
estimatedReadTime: 8
crossReferences:
  - 10-accessibility-performance
  - 09-performance-checklist
  - diagnostics/metrics
---

# 11 — Performance Testing Strategies

Sources: Web Performance Engineering in the Age of AI — Osmani · Web Performance Fundamentals — Makarevich · Performance Testing Guide — Google

---

## Overview of Performance Testing Types

Performance testing is essential to maintain performance as your application evolves. Different types of tests serve different purposes:

| Type | Purpose | When to Use |
|------|---------|-------------|
| Unit Performance Tests | Test individual components' performance | During development |
| Integration Performance Tests | Test combined components' performance | Before merging PRs |
| Regression Tests | Ensure new code doesn't degrade performance | CI/CD pipeline |
| Load Tests | Assess performance under stress | Before major releases |

---

## Unit Performance Testing

> **Tip:** When testing components used by users with accessibility needs, also reference [10-accessibility-performance.md](10-accessibility-performance.md) for intersection points between performance and a11y testing.

Unit performance tests focus on isolated pieces of code to ensure they meet performance requirements.

### Example: Testing a Sorting Algorithm

```javascript
// Performance test for sorting algorithm
describe('Sorting Algorithm Performance', () => {
  test('handles large arrays efficiently', async () => {
    const largeArray = Array.from({length: 10000}, () => Math.floor(Math.random() * 10000));
    
    const start = performance.now();
    const sorted = sophisticatedSort(largeArray);
    const end = performance.now();
    
    expect(end - start).toBeLessThan(100); // Should complete in <100ms
    expect(isSorted(sorted)).toBe(true); // Still functions correctly
  });
  
  test('memory usage stays within bounds', () => {
    const baselineMemory = performance.memory ? performance.memory.usedJSHeapSize : 0;
    const largeArray = Array.from({length: 5000}, () => ({ data: Math.random() }));
    
    const result = processArray(largeArray);
    
    const finalMemory = performance.memory ? performance.memory.usedJSHeapSize : 0;
    const memoryIncrease = finalMemory - baselineMemory;
    
    expect(memoryIncrease).toBeLessThan(50 * 1024 * 1024); // Less than 50MB increase
  });
});
```

### Testing Expensive Operations

```javascript
// Utility to measure function performance
async function measureFunction(fn, ...args) {
  const start = performance.now();
  const result = await fn(...args);
  const end = performance.now();
  
  return {
    result,
    duration: end - start
  };
}

// Usage example
test('image processing function', async () => {
  const imageData = createLargeImageData(1920, 1080);
  const { duration } = await measureFunction(applyFilter, imageData, 'blur');
  
  expect(duration).toBeLessThan(50); // Should process in <50ms to avoid blocking
});
```

---

## Integration Performance Testing

Integration tests verify that components work well together from a performance perspective.

### Testing Component Composition

```javascript
// Testing a complex UI component composition
describe('Dashboard Performance', () => {
  test('renders efficiently with full data', async () => {
    render(<Dashboard data={largeDataSet} />);
    
    // Measure time to render
    const startTime = performance.now();
    await waitForElement(() => screen.getByTestId('dashboard-loaded'));
    const endTime = performance.now();
    
    expect(endTime - startTime).toBeLessThan(1000); // Dashboard renders in <1s
    
    // Check for long tasks during render
    const longTasks = performance.getEntriesByType('longtask')
      .filter(task => task.startTime > startTime && task.startTime < endTime)
      .filter(task => task.duration > 50);
    
    expect(longTasks.length).toBeLessThan(3); // No more than 2 long tasks
  });
});
```

---

## Continuous Performance Testing

### Performance Budgets in CI/CD

Setting up automated performance checks in your pipeline:

```javascript
// Example performance budget check script
const lighthouse = require('lighthouse');
const chromeLauncher = require('chrome-launcher');

async function checkPerformanceBudget(url) {
  const chrome = await chromeLauncher.launch({chromeFlags: ['--headless']});
  const options = {logLevel: 'info', output: 'html', onlyCategories: ['performance']};
  const runnerResult = await lighthouse(url, options);
  
  const perfScore = runnerResult.lhr.categories.performance.score * 100;
  const metrics = runnerResult.lhr.audits;
  
  // Define budget thresholds
  const budgetMet = {
    performance: perfScore >= 90,
    fcp: metrics['first-contentful-paint'].numericValue <= 1800,
    lcp: metrics['largest-contentful-paint'].numericValue <= 2500,
    cls: metrics['cumulative-layout-shift'].numericValue <= 0.1,
    tti: metrics['interactive'].numericValue <= 5000,
    tbt: metrics['total-blocking-time'].numericValue <= 300
  };
  
  await chrome.kill();
  
  return {
    score: perfScore,
    budgetMet,
    allPassed: Object.values(budgetMet).every(check => check)
  };
}

// In your CI script
checkPerformanceBudget('http://localhost:3000').then(result => {
  if (!result.allPassed) {
    console.error('Performance budget violated:', result.budgetMet);
    process.exit(1); // Fail the build
  }
});
```

### Bundle Size Monitoring

```javascript
// Webpack bundle analysis in CI
const webpack = require('webpack');
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

// Configuration for CI builds
const ciWebpackConfig = {
  // ... your normal config
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      reportFilename: 'bundle-report.html',
      openAnalyzer: false,
      // Generate stats file for comparison
      generateStatsFile: true,
      statsFilename: 'bundle-stats.json'
    })
  ]
};

// Compare against baseline
function compareBundleSizes(currentStats, baselineStats) {
  const currentSize = currentStats.totalSize;
  const baselineSize = baselineStats.totalSize;
  const diff = ((currentSize - baselineSize) / baselineSize) * 100;
  
  if (diff > 5) { // Threshold: 5% increase
    throw new Error(`Bundle size increased by ${diff.toFixed(2)}%`);
  }
}
```

---

## Automated Regression Detection

### Tracking Performance Over Time

```javascript
// Performance regression detection
class PerformanceRegressionDetector {
  constructor(threshold = 5) { // 5% threshold
    this.threshold = threshold;
  }
  
  async detectRegression(metricName, currentValue, historicalData) {
    // Calculate trend using last 10 measurements
    const recentValues = historicalData.slice(-10).map(d => d[metricName]);
    const historicalAvg = recentValues.reduce((a, b) => a + b, 0) / recentValues.length;
    
    const changePercent = ((currentValue - historicalAvg) / historicalAvg) * 100;
    
    if (changePercent > this.threshold) {
      return {
        regressionDetected: true,
        changePercent,
        historicalAvg,
        currentValue
      };
    }
    
    return {
      regressionDetected: false,
      changePercent
    };
  }
}

// Example usage in test
test('check for performance regression', async () => {
  const detector = new PerformanceRegressionDetector(10); // 10% threshold
  
  const renderTime = await measureRenderTime(<MyComponent />);
  const historicalData = await getHistoricalPerformanceData('renderTime');
  
  const result = await detector.detectRegression('renderTime', renderTime, historicalData);
  
  if (result.regressionDetected) {
    console.warn(`Performance regression detected: ${result.changePercent}% slower`);
    // Optionally fail the test or create a GitHub issue
  }
  
  expect(result.changePercent).toBeLessThan(10);
});
```

---

## Synthetic vs Real User Monitoring (RUM)

### Synthetic Testing

Synthetic tests run in controlled environments:

```javascript
// Puppeteer script for synthetic performance testing
const puppeteer = require('puppeteer');

async function syntheticPerformanceTest() {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  
  // Enable performance metrics
  await page.tracing.start({path: 'trace.json'});
  await page.goto('https://yoursite.com');
  await page.tracing.stop();
  
  // Collect performance metrics
  const metrics = await page.metrics();
  const performanceTiming = JSON.parse(
    await page.evaluate(() => JSON.stringify(window.performance.timing))
  );
  
  const fcp = performanceTiming.responseStart - performanceTiming.navigationStart;
  const domContentLoaded = performanceTiming.domContentLoadedEventEnd - performanceTiming.navigationStart;
  
  await browser.close();
  
  return { fcp, domContentLoaded, metrics };
}
```

### Real User Monitoring (RUM)

RUM captures actual user experience:

```javascript
// RUM implementation using web-vitals
import { getCLS, getFID, getFCP, getLCP, getTTFB, getINP } from 'web-vitals';

const sendToAnalytics = ({ name, value, id, attribution }) => {
  // Replace with your analytics endpoint
  navigator.sendBeacon('/analytics', JSON.stringify({
    metricName: name,
    metricValue: value,
    pageId: id,
    timestamp: Date.now(),
    attribution, // Detailed breakdown of the metric
  }));
};

// Capture all Core Web Vitals
getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getFCP(sendToAnalytics);
getLCP(sendToAnalytics);
getTTFB(sendToAnalytics);
getINP(sendToAnalytics); // Captures all interactions, not just first
```

---

## Performance Testing Checklist

### Before Release:
- [ ] Run Lighthouse audit (score ≥ 90)
- [ ] Verify Core Web Vitals targets met
- [ ] Check for long tasks (>50ms) 
- [ ] Validate bundle size hasn't increased significantly
- [ ] Confirm RUM metrics in staging environment
- [ ] Test on representative devices/network conditions

### In CI/CD Pipeline:
- [ ] Unit performance tests pass
- [ ] Integration performance tests pass
- [ ] Performance budget not exceeded
- [ ] No regressions compared to baseline
- [ ] Bundle size within limits
- [ ] Automated accessibility-performance checks pass

### For Complex Applications:
- [ ] Stress test under expected load
- [ ] Verify performance under poor network conditions
- [ ] Test with multiple users interacting simultaneously
- [ ] Validate performance of critical user journeys
- [ ] Check memory leaks during extended usage

---

## Tools and Resources

### Testing Tools:
- **Lighthouse CI**: Automated performance auditing
- **WebPageTest**: Detailed performance analysis
- **Speedlify**: Performance comparison tool
- **Percy/Loki**: Visual regression testing
- **Webpack Bundle Analyzer**: Bundle size insights

### Metrics to Track:
- **Core Web Vitals**: LCP, FID/INP, CLS
- **Additional Metrics**: FCP, TTI, TBT, Speed Index
- **Business Metrics**: Conversion rate, bounce rate, session duration
- **Technical Metrics**: Bundle size, number of requests, cache hit ratios

Remember: Performance testing should be integrated throughout the development lifecycle, not just at the end. This helps catch regressions early when they're cheaper to fix.