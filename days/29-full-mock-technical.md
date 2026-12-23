# Day 29 — Full mock interview (technical)

**Category:** Review / Hands-on

**Goal:** ~1 hour technical mock. Mix Angular, RxJS, MFE, DSA, and system design. Review answers afterward.

## Mock prompt set (~1 hour)

**Warm-up (10 min)**

1. Signals vs RxJS — when each?
2. OnPush pitfalls with mutable inputs.

**Coding (25 min)**

3. Implement debounce + a small LRU.
4. Sliding window: longest substring without repeats (talk through first).

**Architecture (15 min)**

5. Design a notifications inbox widget for a shell + remote world.
6. Auth token refresh under Module Federation.

**Drill (10 min)**

7. `switchMap` vs `concatMap` for payment submit.
8. XSS vs CSRF in a banking SPA.
9. Virtual scroll vs pagination.
10. How you would test the notifications widget.

## Worked sample

**Prompt:** Auth token refresh under Module Federation.

**Spoken answer:** Shell owns login and refresh to avoid N remotes racing the refresh endpoint. Shared auth library exposes an observable or interceptor factory that remotes import from the singleton shared bundle. On logout, shell broadcasts an event and clears in-memory tokens; remotes navigate to login. Remote URLs and shared Angular versions are pinned so interceptors do not bind to a second Angular copy.

## More questions
