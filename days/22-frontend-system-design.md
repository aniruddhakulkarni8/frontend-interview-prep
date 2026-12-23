# Day 22 — Frontend system design

**Category:** System design

**Goal:** Design a banking dashboard. State at scale, API layer, error boundaries.

## Question

Design a banking dashboard that shows accounts, recent transactions, and transfer status. How do you structure state, data fetching, and failures?

## Answer

**Layout:** shell with nav; widgets for balances, transactions, alerts. Each widget owns local UI state; shared domain state (selected account, session) lives in a thin store or route params.

**API layer:** typed client, request dedupeing, cache with TTL or stale-while-revalidate, retry idempotent GETs, explicit mutation invalidation after transfers. Prefer a BFF for aggregation so the browser does not fan out dozens of calls.

**Errors:** distinguish network, 401/403, and business errors. Route-level error UI for hard failures; inline banners for widget failures so one broken feed does not blank the page. Skeleton loaders for LCP-critical widgets.

**Scale:** virtualize long transaction lists, paginate or infinite-scroll with cursors, OnPush/signals, code-split admin-only features.

## Spoken answer outline

1. Clarify users, devices, offline needs, refresh rate.
2. Draw boxes: shell, widgets, BFF, auth.
3. State ownership diagram.
4. Failure and empty states.
5. Performance and security notes (tokens, PII on screen).

## More questions
