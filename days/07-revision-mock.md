# Day 7 — Revision + mock (Week 1)

**Category:** Review / Hands-on

**Goal:** Second pass on Days 1–5. Tighten delivery. One recorded system-design answer.

## Mock prompt set

1. Walk through bootstrapping a standalone app.
2. How do lazy routes interact with injectors?
3. What runs outside `NgZone`, and why?
4. How would you migrate a BehaviorSubject-based store toward signals?
5. Difference between `viewProviders` and `providers` on a component?
6. How do you detect an RxJS memory leak in DevTools?
7. Explain race conditions with overlapping HTTP calls.
8. When is `concatMap` the right choice?
9. What breaks if you mutate an OnPush `@Input()` object in place?
10. Design the API layer for a dashboard: caching, retries, auth refresh.

## Worked sample

**Prompt:** What breaks if you mutate an OnPush `@Input()` object in place?

**Spoken answer:** OnPush compares input references. If the parent mutates the same object or array without changing the reference, the child may not check and the UI stays stale. Prefer immutable updates — new object or array — or explicitly call `markForCheck` if mutation is unavoidable.

## Code

```ts
// Parent — prefer new reference
this.user = { ...this.user, name: 'Ada' };

// Avoid (OnPush child may not update)
this.user.name = 'Ada';
```

## More questions
