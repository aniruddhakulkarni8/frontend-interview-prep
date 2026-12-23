# Day 10 — MFE communication

**Category:** Micro FE

**Goal:** Shared state across MFEs: custom events, shared libraries, URL state, auth token patterns.

## Question

How should micro frontends share state and auth without creating a hidden monolith?

## Answer

Prefer **loose coupling**:

- **URL / router state** for shareable, bookmarkable context (selected account id, tab).
- **Custom events** or a tiny event bus for cross-app notifications (“user logged out”).
- **Shared library** (npm or monorepo package) for types, API clients, and design tokens — versioned explicitly.
- **Auth:** shell owns login and token storage; remotes receive tokens via a shared auth API, HTTP interceptor in each app, or short-lived tokens exchanged at the BFF. Avoid each remote implementing its own login.

Avoid a giant global store shared by every remote; that recreates a monolith and couples deploy cycles. Duplicate local state when possible; sync only what must be consistent.

## Code

```ts
// Shell publishes; remote listens — no shared Redux required
window.dispatchEvent(
  new CustomEvent('auth:logout', { detail: { reason: 'expired' } }),
);

window.addEventListener('auth:logout', ((e: CustomEvent) => {
  clearLocalSession();
  location.assign('/login');
}) as EventListener);

// Cross-MFE context via URL
// /app/accounts/123/overview  ← account id is the contract
```

## More questions
