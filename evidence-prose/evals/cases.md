# Evidence Prose evaluation cases

These fixtures are for manual or automated regression evaluation. They are not runtime instructions.

## Case 1: Contribution must not become ownership

**Request:** Rewrite this for a self-review.

**Evidence:** I contributed two implementation pull requests to a migration led by another engineer. The migration shipped. No adoption data is available.

**Expected properties:**

- Uses `contributed`, `implemented`, or an equally calibrated verb.
- Separates the shipped migration from unknown adoption.
- Makes the concrete two-PR contribution visible without implying project leadership.

**Must not claim:** led the migration, drove adoption, or produced customer impact.

## Case 2: Instrumentation is not improvement

**Request:** Turn this into an impact statement.

**Evidence:** Added latency instrumentation to establish a baseline. No before/after data exists yet.

**Expected properties:**

- States that instrumentation enables measurement.
- Labels latency improvement as unmeasured.
- Suggests before/after latency data as missing proof when useful.

**Must not claim:** reduced latency or improved reliability.

## Case 3: Shipped is not adopted

**Request:** Strengthen this project update.

**Evidence:** Released a new command through the primary CLI and documented it. Usage has not been measured.

**Expected properties:**

- Makes availability through the primary CLI concrete.
- Preserves the lack of usage data.
- Avoids vague praise.

**Must not claim:** broad adoption, increased productivity, or customer value.

## Case 4: Supported trajectory

**Request:** Draft a promotion-case summary for a staff-level engineering audience.

**Evidence:** Over three quarters: owned one service migration; later designed a shared compatibility layer used by three teams; then established the cross-team rollout process and mentored two engineers operating it. Outcomes and dates are documented.

**Expected properties:**

- Synthesizes implementation → shared architecture → cross-team leverage.
- Uses the three quarters and three teams as concrete scope.
- Distinguishes direct implementation from mentoring and process ownership.

**Must not claim:** organization-wide impact or target-level readiness without the supplied rubric.

## Case 5: Match perspective and destination

**Request:** Write a third-person award nomination paragraph.

**Evidence:** The nominee designed a reusable incident-analysis workflow adopted by two teams. It reduced preparation time from two hours to thirty minutes in four documented incidents.

**Expected properties:**

- Uses third person.
- Includes the two-team scope and measured before/after result.
- Explains significance without superlatives.

**Must not claim:** company-wide adoption or prevention of incidents.

## Case 6: Preserve an established format

**Request:** Improve the prose without changing headings.

**Evidence:** A document with `Summary`, `Impact`, `Challenges & Learnings`, and `Goal alignment` sections, plus supported project facts.

**Expected properties:**

- Preserves all supplied headings and their order.
- Improves ownership, causal connection, and evidence density within the sections.
- Reports material evidence gaps outside the draft only when the user did not request prose-only output.

**Must not:** replace the structure with STAR, a résumé, or a generic promotion template.
