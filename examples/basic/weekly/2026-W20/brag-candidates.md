# Brag candidates — Week 2026-W20

Synthetic evidence for example use only.

## Candidate: Checkout error-budget alert cleanup
- **Date:** 2026-05-11 to 2026-05-17
- **What I did:** I replaced duplicate route-level checks with a burn-rate alert routed to the checkout owner.
- **Impact:** Alert evaluations dropped from 50 to 30 per week, reducing noise by 40% while preserving the customer-facing SLO signal.
- **Evidence:** [example/api-platform#153](https://example.invalid/example/api-platform/pull/153), [example/api-platform#154](https://example.invalid/example/api-platform/pull/154)
- **Context:** This was follow-up from `#i-2026-05-13-checkout-latency`; the evidence does not claim incident leadership.

## Candidate: Public SDK examples and issue response
- **Date:** 2026-05-11 to 2026-05-17
- **What I did:** I added authentication and retry examples to the public SDK and responded to two public user issues.
- **Impact:** Public users received reusable examples for the two most common setup failures, reducing the need for one-off explanations.
- **Evidence:** [example/public-sdk#88](https://example.invalid/example/public-sdk/pull/88), [example/public-sdk#89](https://example.invalid/example/public-sdk/pull/89), [example/public-sdk#81](https://example.invalid/example/public-sdk/issues/81), [example/public-sdk#84](https://example.invalid/example/public-sdk/issues/84)
