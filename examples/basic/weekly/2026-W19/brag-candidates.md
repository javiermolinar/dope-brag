# Brag candidates — Week 2026-W19

Synthetic evidence for example use only.

## Candidate: Checkout API cache redesign reduced p95 latency
- **Triggers**: measured performance improvement; customer-facing API path
- **Source data**:
  - PRs: [example/api-platform#142](https://example.invalid/example/api-platform/pull/142), [example/api-platform#146](https://example.invalid/example/api-platform/pull/146)
  - Benchmark: checkout API p95 latency changed from 310ms to 240ms in staging load test, a 23% reduction.
  - Issue: [example/api-platform#133](https://example.invalid/example/api-platform/issues/133) tracked slow checkout reads.
  - Slack: `#checkout-api`=18 messages on rollout and cache-key safety.

### STAR (fill in)
- **What I did**: I redesigned the checkout cache key, added negative-cache protection, and rolled it out behind a feature flag.
- **Impact**: p95 latency fell from 310ms to 240ms in the staging load test, reducing customer-facing checkout latency by 23%.
- **Challenges**: The hard part was avoiding stale prices while still caching the expensive product lookup.
- **Learnings**: Cache improvements need correctness invariants before rollout metrics are meaningful.
- **Goal alignment**: O1: Reduce checkout API p95 latency.

---

## Candidate: Rollback readiness checklist for service teams
- **Triggers**: cross-team artifact; release-readiness workstream
- **Source data**:
  - Docs: [Rollback readiness checklist](https://example.invalid/docs/rollback-readiness)
  - PRs: [example/deployment-playbooks#55](https://example.invalid/example/deployment-playbooks/pull/55)
  - Adoption: checkout, billing, and notifications teams added the checklist to their release templates.
  - Slack: `#release-engineering`=11 messages on standardizing rollback criteria.

### STAR (fill in)
- **What I did**: I authored the rollback readiness checklist and coordinated review with three service teams.
- **Impact**: Three teams adopted a shared rollback checklist, making release readiness more explicit and reusable.
- **Challenges**: The challenge was making the checklist concrete enough for incidents without making every release heavier.
- **Learnings**: Shared operational workflows work best when they define the decision points, not only the commands.
- **Goal alignment**: O2: Standardize rollback readiness across service teams.

---
