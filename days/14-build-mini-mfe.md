# Day 14 — Build a mini MFE (day 2 of 2)

**Category:** Review / Hands-on

**Goal:** Finish shell + remote. Deploy locally. Practice explaining architecture decisions.

## Mock prompt set

1. Walk me through the request flow when I open the remote route.
2. How would you add a second remote tomorrow?
3. CSS isolation strategy (emulation, Shadow DOM, naming)?
4. How do you share a design system without coupling releases forever?
5. Rollback plan if a remote deploy is bad?
6. Performance budget for federation overhead?
7. Testing strategy across shell and remotes?
8. Security: who owns CSP and frame ancestors?
9. Observability: how do you correlate errors to a remote version?
10. When would you unwrap this back into a monolith?

## Worked sample

**Prompt:** Rollback plan if a remote deploy is bad?

**Spoken answer:** Keep remotes independently versioned and addressable by URL. The shell can pin a known-good remote entry via config or feature flag. Health-check the remote at load time and fall back to an error boundary or previous version. Because deploys are independent, rolling back the remote does not require rebuilding the shell if the public contract is unchanged.

## Spoken architecture pitch (60s)

Shell owns routing chrome and auth. One remote exposes a dashboard route. Angular and RxJS are shared singletons. Cross-app messages use URL params and a logout event. Next step would be CI per package and contract tests on `exposes`.

## More questions
