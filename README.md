# Dope Brag

A lean, source-backed workflow for collecting accomplishments and reusing them
without turning the brag document into a performance-review form.

The system has one evidence path and two derived outputs:

```text
weekly source evidence ────────> weekly status update
        ↓
curated Wins ledger
        ↓
promotion cases, self-reviews, and interview stories
```

The weekly status is disposable. The Wins ledger is the durable artifact for
career writing; destination-specific prose is generated from it when needed.

Generated prose is always a draft. Review it, add your voice, and remove weak
claims before sharing it.

## Install

Install the skills globally with the Agent Skills installer:

```bash
npx skills@latest add javiermolinar/dope-brag -g
```

Select `weekly-recap`, `brag-summarize`, and `evidence-prose`, then choose the
agent harnesses where they should be available.

Open your coding agent in a private workspace containing `Brag doc.md`. In Pi,
run the skills with:

```text
/skill:weekly-recap
/skill:brag-summarize
/skill:evidence-prose
```

Update installed skills with:

```bash
npx skills@latest update -g
```

## Requirements

None. External CLIs are optional. Missing tools warn instead of failing the
whole run.

Useful evidence sources include source control, code review, chat, docs,
calendar, planning, support, and incident tools.

## Workspace

A minimal private workspace looks like this:

```text
.
├── Brag doc.md          # curated Wins ledger
├── tools.yaml           # optional source-tool overrides
├── projects.yaml        # optional custom project grouping
└── weekly/
    └── YYYY-Www/
        ├── recap.md
        ├── status-update.md
        └── brag-candidates.md
```

`examples/basic/` contains a synthetic workspace.

## Flow

### 1. Collect weekly evidence

```text
/weekly-recap
```

This writes:

- `recap.md` — source evidence and counts;
- `status-update.md` — a disposable weekly view;
- `brag-candidates.md` — the small set of items worth preserving.

No weekly score or mandatory STAR form is produced.

### 2. Curate the Wins ledger

```text
/brag-summarize append last month
/brag-summarize append wins from the last quarter
```

This reads the weekly evidence, merges related candidates, deduplicates prior
entries, and appends only source-backed Wins to the existing brag document.

A Win contains only the information later writing cannot reliably reconstruct:

```md
### <Win title>
- **Date:** <date or period>
- **What I did:** <ownership and action>
- **Impact:** <what changed and scope>
- **Evidence:** <source links>
- **Context:** <optional constraint or detail that affects interpretation>
```

The ledger does not contain fixed summaries, learnings, future plans, themes,
goal alignment, activity statistics, or methodology sections.

### 3. Generate destination-specific prose

```text
/evidence-prose turn these Wins into a promotion case
/evidence-prose draft my self-review from the last two quarters
/evidence-prose create three interview stories from these Wins
```

Supply the destination rubric, goals, requested structure, and audience at this
stage. They are presentation inputs, not fields in the canonical Wins ledger.

## Optional configuration

`tools.yaml` changes source categories or CLI names. All source categories are
enabled by default, and unavailable CLIs are skipped with a warning.

`projects.yaml` adds custom grouping rules. Leave `projects: []` when repository
level grouping is sufficient. Rules are first-match-wins, so keep specific
rules before broad ones.

## Privacy

Weekly evidence and Wins may contain private links, customer context, or
internal operational details. Keep the workspace private. Do not publish or
commit generated personal evidence unless it is explicitly synthetic example
data.
