# Day 1 — Angular Signals

**Category:** Angular / RxJS

**Goal:** Learn `signal()`, `computed()`, and `effect()`. Replace common zone.js patterns. Understand zoneless change detection.

**Study:** [Angular Signals docs](https://angular.dev/guide/signals)

## Question

When do you use `signal()`, `computed()`, and `effect()` — and what should you avoid doing inside an `effect()`?

## Answer

`signal()` holds writable reactive state. `computed()` derives read-only state from other signals and caches the result until dependencies change. `effect()` runs side effects (logging, syncing to localStorage, imperative DOM) when dependencies change.

Do not use `effect()` to derive state you could express with `computed()`. Avoid writing back into the same signals that the effect reads unless you have a clear, bounded pattern — that easily creates loops.

## Code

```ts
import { signal, computed, effect } from '@angular/core';

const count = signal(0);
const doubled = computed(() => count() * 2);

effect(() => {
  console.log('count=', count(), 'doubled=', doubled());
});

count.set(1);
count.update((n) => n + 1);
```

## More questions
