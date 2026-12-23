# Day 4 — RxJS mastery

**Category:** Angular / RxJS

**Goal:** Compare `switchMap`, `mergeMap`, and `concatMap`. Use `takeUntilDestroyed()`. Spot memory leaks and race conditions.

**Study:** [Learn RxJS](https://www.learnrxjs.io)

## Question

When do you choose `switchMap` vs `mergeMap` vs `concatMap` for an HTTP call driven by user input?

## Answer

- **switchMap** — cancel the previous inner observable when a new outer value arrives. Best for typeahead and route-param-driven fetches so only the latest request matters.
- **mergeMap** — run inner observables concurrently. Use when every click or event must fire and order of completion does not matter (e.g. independent analytics pings). Cap concurrency if needed.
- **concatMap** — queue inner observables one after another. Use when order and completion of each request matter (e.g. sequential writes).

Pair long-lived subscriptions with `takeUntilDestroyed()` (or `DestroyRef`) so components do not leak.

## Code

```ts
import { inject, DestroyRef } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { switchMap, debounceTime, distinctUntilChanged } from 'rxjs';

readonly destroyRef = inject(DestroyRef);

this.searchControl.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap((q) => this.api.search(q)),
  takeUntilDestroyed(this.destroyRef),
).subscribe((results) => {
  this.results = results;
});
```

## More questions
