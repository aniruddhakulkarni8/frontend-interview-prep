# Day 13 — Build a mini MFE (day 1 of 2)

**Category:** Review / Hands-on

**Goal:** Shell + one remote with Module Federation. Run locally. Explain every choice.

## Mock prompt set

1. What does the shell own vs the remote?
2. Why share `@angular/core` as a singleton?
3. How do you version the remote contract (`exposes`)?
4. What happens if Angular versions diverge?
5. Where do you put shared UI components?
6. How do environments differ (local vs deployed remote URL)?
7. How do you handle a remote that fails to load?
8. Build vs runtime composition — trade-offs?
9. How will auth work in this mini app?
10. What would you demo to an interviewer in five minutes?

## Worked sample

**Prompt:** Why share `@angular/core` as a singleton?

**Spoken answer:** Angular’s DI and change detection assume one platform and one root injector model. Two copies of `@angular/core` mean two frameworks in one page — injectors break, services duplicate, and you pay double bundle cost. Federation `shared: { singleton: true }` deduplicates and fails fast on incompatible versions when `strictVersion` is on.

## Checklist for today

- [ ] Scaffold shell app and remote app
- [ ] Configure `exposes` / `remotes` / `shared`
- [ ] Load remote route from shell
- [ ] Document ports and start scripts in a short README note (local only)

## More questions
