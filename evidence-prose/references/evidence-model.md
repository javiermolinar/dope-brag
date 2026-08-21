# Detailed evidence model

Use this reference when a claim needs deeper calibration, ownership analysis, or gap detection.

## Claim anatomy

For each meaningful claim, look for:

**Activity → Ownership → Scope/Difficulty → Outcome → Leverage/Significance**

Do not force every element into every claim. Preserve unsupported gaps.

### Activity

What happened? Keep the concrete action visible, but do not confuse activity with impact.

### Ownership

What did the person personally decide, create, lead, implement, resolve, coordinate, or shape? Match the verb to the evidence.

### Scope and difficulty

How broad, ambiguous, constrained, novel, or technically difficult was the work? Make scope concrete through teams, systems, customers, repositories, products, domains, time, or organizational boundaries.

### Outcome

What changed because of the work? Separate demonstrated outcomes from intended outcomes and from work that only enables future measurement.

### Leverage and significance

Did the work create a reusable mechanism, broaden influence, simplify architecture, improve reliability, multiply other people's effectiveness, change direction, or persist beyond the original task?

## Calibration and gap detection

Before strengthening a claim, test:

1. **Attribution:** What did this person personally do?
2. **Scope:** How far did the work or impact extend?
3. **Outcome:** What changed, and is it demonstrated?
4. **Durability/Leverage:** Did it persist, scale, or help others?
5. **Fit:** Why is this relevant to the target audience or decision?

Common gaps:

- unclear ownership
- unclear scope
- no observable outcome
- intended impact presented as achieved
- instrumentation presented as improvement
- shipped implementation presented as adoption
- internal use presented as external impact
- one isolated example presented as a sustained pattern
- technical detail without significance
- organizational claim without concrete evidence

When useful, identify the evidence that would strengthen the claim: a metric, user example, adoption signal, before/after comparison, design decision, stakeholder feedback, link, scope boundary, or follow-on outcome.

Explicit calibration is a strength:

> The experimental CLI surfaces are available, but I do not yet have adoption or evaluation numbers.

A bounded claim is stronger than an inflated one.

## Ownership vocabulary

Choose verbs that match the evidence.

When justified:

- led
- designed
- authored
- implemented
- drove
- established
- introduced
- defined
- owned
- coordinated
- resolved
- initiated
- shaped

When stronger ownership is unsupported:

- contributed to
- supported
- partnered on
- reviewed
- helped implement
- advised
- participated in

Never upgrade contribution into ownership merely to improve the prose.

## Scope vocabulary

Make scope concrete.

Prefer:

> across three repositories

> across the API, CLI, and operator surfaces

> used by operators, scripts, and agents

Over:

> across the organization

> at broad scale

unless those broader claims are supported.

Useful scope dimensions include teams, repositories, products, systems, customers, domains, time, environments, architectural layers, and organizational boundaries.

## Impact writing

For every impact statement, ask:

> **What changed because this person did this?**

Classify the consequence when helpful:

- customer value
- product value
- engineering leverage
- operational reliability
- architectural simplification
- organizational leverage
- reusable infrastructure
- developer efficiency
- community value
- strategic positioning

Do not restate activity as impact.

Weak:

> **Impact:** I shipped the feature across multiple repositories.

Better:

> **Impact:** The capability is now reachable through the main product and shared CLI surfaces, giving users a consistent path instead of a repository-specific experiment.

## Trajectory and pattern

When multiple examples are available, look for repeated movement such as:

- local execution → cross-team ownership
- implementation → architecture and direction
- feature delivery → reusable platform capability
- project ownership → organizational leverage
- one-off tooling → shared infrastructure
- technical expertise → influence beyond the immediate domain
- experiment → durable capability
- defined → implemented → shipped → operated → scaled

Do not claim a sustained pattern from one isolated example.

Prefer factual progression over self-evaluation.

Weak:

> I have become an exceptional organization-wide technical leader.

Better:

> My work expanded from owning implementation into shaping shared tooling, user-facing workflows, and cross-team operational practices.

## Agency and direction

Look for evidence that the person:

- identified an important problem
- proposed a direction
- created buy-in
- connected separate workstreams
- created a new priority
- built momentum without waiting for perfect instructions

Make the difference between executing direction and creating or shaping direction visible when supported. Do not manufacture self-direction where the evidence shows assigned execution.

## Reusable signal patterns

Use these transformations only when the evidence supports them.

**Execution → ownership**

> I implemented X.

→

> I owned X from design through rollout, including...

**Project → platform**

> I built X for one team.

→

> I turned X into a reusable mechanism for multiple teams.

**Feature → direction**

> I shipped X.

→

> I identified X as a gap, authored the direction, and carried it into implementation.

**Local expertise → broader influence**

> I advised another team on X.

→

> I brought X's requirements into a shared mechanism used across...

**Experiment → durable capability**

> I prototyped X.

→

> What started as an experiment became Y, now available through...

**Activity → measurement foundation**

> I added telemetry.

→

> I added telemetry to establish the baseline needed to measure...

The stronger version is invalid unless the evidence supports it.
