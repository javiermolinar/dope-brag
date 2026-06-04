# Brag document template

Output shape only. Workflow lives in `SKILL.md`, goal matching in `GOALS.md`,
and tone in `VOICE.md`.

## New period

```md
# <period_header>

Period: <period_range>

## **Summary**

<summary_bullets>

## **Top 4 Key Learnings**

<key_learning_bullets>

## Looking Forward

<looking_forward_bullets>

## Goals / OKR Alignment

<goal_alignment_bullets>

## **Strategic Leadership & Architecture**

<wins>

## **Engineering Leverage & Efficiency**

<wins>

## **Technical Leadership & Community**

<wins>

## **Reliability & Operational Response**

<wins>

## Summary Statistics

<summary_statistics>

## Methodology footer (delete before pasting into a shared doc)

<methodology_footer>
```

Omit empty theme sections unless needed for insertion into an existing section.

## Additive fallback

Use only when the requested period already exists and exact theme insertion is
ambiguous.

```md
## Additive update — <date generated>

Source-backed additions for <requested period>. Existing Summary, Top Key
Learnings, Looking Forward, Goals / OKR Alignment, and Summary Statistics were
not rewritten in append-only mode.

<wins_by_theme_or_flat_win_blocks>

## Methodology footer (delete before pasting into a shared doc)

<methodology_footer>
```

## Win block

```md
### **Win: <terse title>**

I <one-to-three sentence first-person description of what I did and my role>.

**Impact:** <who benefited and what changed; include sourced numbers>.

**Challenges & Learnings:** <challenge and takeaway>.

**Goal alignment:** <goal/OKR alignment, or [needs-goal-link]>.
```

## Goal bullets

```md
* **<Goal / OKR name>:** <How the source-backed Wins support this goal.>
```

## Summary statistics

Use sourced counts only; omit unavailable lines.

```md
- PRs merged in source-backed period: <count>
- PR reviews completed: <count>
- Design docs created: <count>
- Customer escalations handled/responded to: <count>
- Incident channels engaged: <count>
- External-project contributions: <count>
```

## Methodology footer

Include only relevant lines.

```md
- Target doc: <path>
- Append mode: <new period section | additive update to existing period>
- Requested period: <date range>
- Source weeks: <list>
- Missing source weeks: <list, if any>
- Weeks partial: <list, if any>
- Target-doc period gaps: <list, if any>
- Malformed or ambiguous period headers: <list, if any>
- Existing period matched: <header / date range, if additive update>
- Existing brag docs read for dedup: <list>
- Existing brag docs treated as subsumed: <list, if any>
- Rewrite-merge warnings: <list, with pointers>
- Possible-duplicate flags: <list>
- Thin-source candidates dropped or de-emphasized: <list>
- Source confidence: <current weekly evidence | backfilled weekly evidence | existing-doc links only | mixed>
- Evidence limitations: <missing weeks, source-only STAR stubs, missing impact notes, if any>
- Representative-link policy: <e.g. at most one inline source link per Win; full source list intentionally omitted from prose>
- Source map location: <methodology footer | private sidecar | not produced>
- Goal source: <goals.md or placeholder>
- Goal-alignment gaps: <list with [needs-goal-link], if any>
- Consolidation warning: <if additive update leaves Summary / Learnings / Goals / Stats stale>
```

## Formatting

- Terse Win titles.
- Narrative first; avoid link walls.
- Use at most one representative inline source link per Win unless the user
  explicitly asks for an audit-trail draft.
- Keep Summary and Key Learnings mostly link-free.
- Bullets for Summary, Key Learnings, Looking Forward, Goals, and Statistics.
- Delete Methodology footer before pasting into shared docs.
