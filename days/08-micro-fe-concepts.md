# Day 8 — Micro FE concepts

**Category:** Micro FE

**Goal:** Explain what micro frontends are, why teams adopt them, trade-offs, monorepo vs polyrepo, and when not to use them.

**Study:** [Module Federation](https://module-federation.io) · [Angular Architects](https://www.angulararchitects.io)

## Question

When should a team adopt micro frontends, and when should they avoid them?

## Answer

Adopt MFEs when multiple teams ship independently on one product surface, release cadences differ, and ownership boundaries are clear (e.g. payments vs onboarding). Benefits: independent deploy, smaller blast radius, team autonomy.

Avoid them for a small team or a single codebase that does not need independent releases. Costs include duplicated dependencies, version skew, shared-auth complexity, performance overhead, and harder UX consistency. Prefer a well-structured modular monolith or monorepo libraries first.

Monorepo helps shared tooling and atomic refactors; polyrepo maximizes team isolation but makes cross-cutting changes harder.

## Spoken answer outline

1. Define MFE in one sentence (independently deliverable frontend slices composed at runtime or build time).
2. Name two benefits and three costs.
3. Give a concrete “do not use MFE” example (three developers, one app).
4. Mention team topology: aligned ownership beats technical cleverness.

## More questions
