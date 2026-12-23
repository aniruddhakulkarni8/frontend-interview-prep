# Day 3 — Change detection deep dive

**Category:** Angular / RxJS

**Goal:** Explain OnPush, NgZone, `runOutsideAngular()`, and `ChangeDetectorRef`. Profile with DevTools.

**Study:** [Angular experienced interview questions](https://www.greatfrontend.com/blog/angular-experienced-interview-questions)

## Question

How does `ChangeDetectionStrategy.OnPush` change when Angular checks a component, and when would you use `NgZone.runOutsideAngular()`?

## Answer

With default change detection, Angular can check the whole tree on many async events. With OnPush, a component is checked when its `@Input()` references change, an event originates from the component or its children, an async pipe emits, or you mark it dirty (`markForCheck` / `detectChanges`).

`runOutsideAngular()` runs work outside the Angular zone so timers, scroll handlers, or third-party libraries do not trigger change detection on every callback. Re-enter the zone with `NgZone.run()` only when you need to update the UI.

## Code

```ts
import { ChangeDetectionStrategy, Component, NgZone, inject } from '@angular/core';

@Component({
  selector: 'app-chart',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `{{ points.length }} points`,
  standalone: true,
})
export class ChartComponent {
  private zone = inject(NgZone);
  points: number[] = [];

  startListening(el: HTMLElement) {
    this.zone.runOutsideAngular(() => {
      el.addEventListener('pointermove', (e) => {
        // heavy work outside zone...
        this.zone.run(() => {
          this.points = [...this.points, e.clientX];
        });
      });
    });
  }
}
```

## More questions
