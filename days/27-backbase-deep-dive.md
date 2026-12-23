# Day 27 — Banking portal / widget platforms

**Category:** Domain

**Goal:** Explain widget-based banking portals at a public, conceptual level. Compare with a vanilla Angular SPA. Do not include internal or employer-specific architecture.

## Question

How does a widget-based banking portal architecture differ from a single vanilla Angular application, and what trade-offs should you mention in an interview?

## Answer

**Widget / experience platform model (public concept):** the bank shell provides navigation, session, and layout. Features ship as widgets or modules that plug into slots. A platform layer often supplies shared services (auth context, localization, theming, payment rails) so product teams do not reimplement them. Composition may be build-time, runtime (federation-style), or both.

**Vanilla Angular SPA:** one app owns routing, state, and UI end-to-end. Faster for a single team; clearer local reasoning; fewer integration seams.

**Trade-offs of widgets/platforms:** stronger team autonomy and reuse across brands or channels; cost is platform coupling, versioning of shared APIs, consistent UX governance, and harder local debugging across widget boundaries. Prefer vanilla modular Angular when one team owns the whole journey and release train.

## Spoken answer outline

1. Shell vs feature ownership
2. Shared platform services vs app-local services
3. Independent delivery vs single pipeline
4. When you would not introduce a platform

## More questions
