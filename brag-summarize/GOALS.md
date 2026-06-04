# Brag document goals

Goal matching only. Output shape lives in `TEMPLATE.md`; tone lives in
`VOICE.md`.

## Source

Read optional `<root>/goals.md`, where `<root>` is the workspace root resolved
by `SKILL.md`. If missing or unmatched, use `[needs-goal-link]` and report the
gap.

Suggested shape:

```md
# Goals
- release-ownership: leading end-to-end projects from design to rollout
- communication: visibility through durable artifacts
- cross-team-influence: tooling adopted by other teams
- domain-depth: deep ownership in core technical areas

# OKRs (Q2 2026)
- O1: Major product release
- O2: Query efficiency discovery
```

## Outputs

- Period-level `Goals / OKR Alignment`: 1-3 bullets.
- Per-Win `Goal alignment`: one line per Win.

## Matching order

1. Explicit source names the goal/OKR.
2. Win belongs to a workstream named in `goals.md`.
3. Specific keyword overlap with a goal bullet.
4. Broad current-goal match.
5. No match: `[needs-goal-link]`.

Use OKR IDs only when the period overlaps the OKR period and the Win clearly
supports that OKR. If goals are stale or unclear, prefer a broad current goal;
otherwise use `[needs-goal-link]`.

## Wording

Good:

```md
**Goal alignment:** O1 — Major product release; this covered release
execution, public explanation, and supportability.
```

```md
**Goal alignment:** cross-team-influence — this turned a local operational need
into shared tooling other teams can reuse.
```

Bad:

```md
**Goal alignment:** leadership.
```

Avoid generic praise. Name the goal and the sourced connection.
