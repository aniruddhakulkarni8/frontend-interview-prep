# Day 6 — Revision + mock (Week 1)

**Category:** Review / Hands-on

**Goal:** Revise Days 1–5. Answer Angular questions aloud. Record one system-design style answer.

## Mock prompt set

Answer each out loud in under two minutes:

1. What problem do signals solve compared with relying only on Zone.js?
2. `computed` vs `effect` — when is each wrong?
3. Why prefer standalone + `loadComponent` over feature NgModules?
4. Explain OnPush in one minute.
5. When does `markForCheck` matter with OnPush?
6. `switchMap` vs `mergeMap` for a search box?
7. How do you prevent RxJS leaks in a component?
8. What does `providedIn: 'root'` guarantee?
9. When would you provide a service on a component instead of root?
10. Sketch how you would design a read-only account summary widget (state, API, errors).

## Worked sample

**Prompt:** `switchMap` vs `mergeMap` for a search box?

**Spoken answer:** For typeahead I use `debounceTime`, then `switchMap` to the HTTP call. Each new keystroke cancels the previous request so a slow older response cannot overwrite newer results. `mergeMap` would let every request complete and race; that is fine for fire-and-forget work, not for search results bound to the current query.

## Code

```ts
query$.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap((q) => this.http.get<Result[]>(`/api/search`, { params: { q } })),
);
```

## More questions
