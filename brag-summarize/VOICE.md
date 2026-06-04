# Brag document voice

Draft in a technical, factual, dry, first-person, impact-first voice.

## Rules

- Use first-person singular: "I led", "I authored", "I implemented".
- Use "we" only when evidence shows shared ownership.
- Prefer concrete ownership verbs; use weak verbs only for secondary work.
- Use links sparingly: at most one representative inline source link per Win,
  and usually no links in Summary / Key Learnings. Put full source lists in the
  methodology footer or a private source map instead of creating link walls.
- Focus on impact, not activity volume.
- If evidence cannot support who benefited or what changed, demote or drop.

## Win content

Each Win should answer:

1. what I did;
2. my role;
3. who benefited;
4. what changed;
5. what was hard;
6. what I learned;
7. how it maps to a goal or OKR.

## Impact axes

Make the scope clear in the Impact sentence; usually do not print the axis
label.

- Inside team: delivery, reliability, maintainability, ownership, alerts,
  dashboards, local tooling.
- Cross-team: shared workflows, migrations, Support/SRE, adjacent products,
  shared tooling.
- Company-wide: operating model, common tooling, TCO, release posture,
  incident patterns, AI/agent workflows.
- Outside company / OSS: public releases, OSS users, public support, docs,
  talks, external contributors/projects.

## Quantification

Use numbers when sourced. Prefer:

1. measured outcomes: latency, cost, error rate, SLO impact, API-call
   reduction, resource usage, correctness, availability;
2. operational scale: cells, customers, incidents, tenants, regions, repos;
3. adoption/reuse: teams, maintainership, workgroup adoption, public use;
4. activity counts: PRs, reviews, docs, mostly in Summary Statistics.

Never invent, estimate, or decorate with unsupported numbers. PR titles,
review counts, and source-only weekly stubs are activity signals, not impact
claims by themselves.

## Staff / principal narrative

- Prefer measured outcomes over implementation sophistication. A strong Win
  should say what changed, for whom, and how much when the source supports it.
- If no measured outcome exists, keep the impact qualitative and optionally
  note the measurement gap in Looking Forward or the methodology footer.
- Surface organizational leverage: roadmap alignment, multi-team adoption,
  operating-model changes, reusable patterns, and shared technical direction.
- Avoid writing a list of projects. Period summaries should connect Wins into
  one to three recurring technical through-lines.
- Do not claim a company-level narrative, movement, or thesis unless the source
  shows adoption, alignment, roadmap influence, or repeated reuse.

## Wording

Preferred verbs: led, drove, authored, designed, implemented, diagnosed,
remediated, coordinated, migrated, consolidated, reduced, removed, simplified,
unblocked, established, maintained.

Avoid:

- fluff: "game-changing", "world-class", "transformational";
- filler: "worked on", "was involved in", vague "helped with";
- unsupported impact, adoption, quotes, or numbers;
- activity-as-impact;
- passive voice when ownership is clear.

Customer / incident wording:

- Escalations: use "responded to", "handled", "diagnosed", or "remediated"
  only when supported. Do not claim "resolved" unless proven.
- Incidents: write "I led" only when ownership is sourced; otherwise use
  "supported", "contributed context", or "followed up with hardening work".

Backfill wording:

- Treat backfilled periods as lower-confidence unless weekly evidence has
  filled STAR fields or explicit impact notes.
- Use backfilled weekly evidence to validate dates, links, counts, and scope;
  do not infer customer outcomes or strategic impact from PR titles alone.
- When weekly evidence is missing, say so in the methodology footer and keep
  prose source-linked but modest.

Goal wording:

- `GOALS.md` owns matching; `TEMPLATE.md` owns placement.
- Use explicit OKR labels only when period and evidence match.
- If unclear, use `[needs-goal-link]`.
