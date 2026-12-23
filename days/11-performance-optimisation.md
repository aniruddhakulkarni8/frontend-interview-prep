# Day 11 — Performance optimisation

**Category:** System design

**Goal:** Lazy loading, virtual scroll, preloading strategies, bundle analysis, Core Web Vitals (LCP, CLS, INP/FID).

## Question

How would you improve LCP and INP on an Angular dashboard with a large data table?

## Answer

**LCP:** shrink and prioritize the largest contentful paint — critical CSS, preload hero fonts/images, avoid blocking scripts, lazy-load below-the-fold widgets, and ensure the primary view is in the initial route chunk.

**INP / responsiveness:** reduce main-thread work on input — virtual scroll for long tables, debounce expensive filters, move heavy compute off the critical path, use OnPush/signals to limit change detection, and avoid large synchronous JSON parsing on click.

Also: analyze bundles (`source-map-explorer` / webpack bundle analyzer), tree-shake, split vendor vs feature chunks, and choose a preloading strategy (`PreloadAllModules` vs custom selective preload) so you do not steal bandwidth from LCP.

## Code

```ts
import { ScrollingModule } from '@angular/cdk/scrolling';

@Component({
  standalone: true,
  imports: [ScrollingModule],
  template: `
    <cdk-virtual-scroll-viewport itemSize="48" class="viewport">
      <div *cdkVirtualFor="let row of rows" class="row">{{ row.name }}</div>
    </cdk-virtual-scroll-viewport>
  `,
})
export class BigTableComponent {
  rows: { name: string }[] = [];
}
```

## More questions
