# Brag candidates — Week 2026-W19

Synthetic evidence for example use only.

## Candidate: Checkout API cache redesign reduced p95 latency
- **Date:** 2026-05-04 to 2026-05-10
- **What I did:** I redesigned the checkout cache key, added negative-cache protection, and rolled the change out behind a feature flag.
- **Impact:** Checkout API p95 latency moved from 310ms to 240ms in the staging load test, a 23% reduction.
- **Evidence:** [example/api-platform#142](https://example.invalid/example/api-platform/pull/142), [example/api-platform#146](https://example.invalid/example/api-platform/pull/146), [example/api-platform#133](https://example.invalid/example/api-platform/issues/133)
- **Context:** The design had to improve lookup performance without serving stale prices.

## Candidate: Rollback readiness checklist for service teams
- **Date:** 2026-05-04 to 2026-05-10
- **What I did:** I authored a rollback readiness checklist and coordinated its review with the checkout, billing, and notifications teams.
- **Impact:** Three service teams adopted shared release and rollback criteria.
- **Evidence:** [rollback readiness checklist](https://example.invalid/docs/rollback-readiness), [example/deployment-playbooks#55](https://example.invalid/example/deployment-playbooks/pull/55)
- **Context:** The checklist had to define useful decision points without making routine releases heavier.
