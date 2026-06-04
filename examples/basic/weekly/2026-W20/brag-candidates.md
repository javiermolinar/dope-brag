# Brag candidates — Week 2026-W20

Synthetic evidence for example use only.

## Candidate: Checkout error-budget alert tightened to direct ownership signal
- **Triggers**: SLO/alert work; measured noise reduction
- **Source data**:
  - PRs: [example/api-platform#153](https://example.invalid/example/api-platform/pull/153), [example/api-platform#154](https://example.invalid/example/api-platform/pull/154)
  - Incident: `#i-2026-05-13-checkout-latency` follow-up converted symptom alert to route-level burn alert.
  - Metric: alert evaluations dropped from 50 to 30 per week after removing duplicate route checks, a 40% reduction.
  - Slack: `#checkout-api`=21 messages on alert threshold and owner routing.

### STAR (fill in)
- **What I did**: I replaced duplicate route-level checks with a single burn-rate alert tied to checkout ownership.
- **Impact**: Alert evaluations dropped from 50 to 30 per week, reducing noise by 40% while preserving the customer-facing SLO signal.
- **Challenges**: The challenge was preserving sensitivity for real checkout failures while removing duplicate checks.
- **Learnings**: The best alert is the one that maps directly to an owner and a decision.
- **Goal alignment**: reliability: improve production safety with measurable operational signals.

---

## Candidate: Public SDK examples and issue response
- **Triggers**: public support; docs; outside-company impact
- **Source data**:
  - PRs: [example/public-sdk#88](https://example.invalid/example/public-sdk/pull/88), [example/public-sdk#89](https://example.invalid/example/public-sdk/pull/89)
  - Issues: responded to [example/public-sdk#81](https://example.invalid/example/public-sdk/issues/81) and [example/public-sdk#84](https://example.invalid/example/public-sdk/issues/84)
  - Docs: added authentication and retry examples for public SDK users.
  - Community: public discussion thread had 6 follow-up messages after the examples shipped.

### STAR (fill in)
- **What I did**: I added authentication and retry examples to the public SDK and responded to two public user issues.
- **Impact**: Public users got copy-pasteable examples for the two most common setup failures, reducing the need for one-off issue explanations.
- **Challenges**: The challenge was keeping examples short while still covering error handling and retries.
- **Learnings**: Public examples are support infrastructure when they turn repeated explanations into durable docs.
- **Goal alignment**: O3: Improve public SDK adoption and self-service support.

---
