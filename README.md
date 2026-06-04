# Dope Brag

Opinionated, source-backed brag-doc workflow.

Collect weekly evidence, promote only the strongest work into brag candidates,
and periodically append reviewed Wins to your brag doc. Focus on impact: what
changed, who benefited, and why it mattered.

Generated prose is a draft. Review it, rewrite it, add your voice, and delete
weak claims. Do not slop-bomb a shared document.

## Start

Clone this repo. Do **not** fork it for personal use; forks of public repos are
public, and your workspace may contain private evidence.

```bash
git clone <repo-url> dope-brag
cd dope-brag
```

First edit `goals.md`, then optionally edit `tools.yaml` and `projects.yaml`.

Open your coding agent in this repo:

```text
/weekly-recap
/brag-summarize
```

Skill discovery is wired through repo-local symlinks:

```text
.agents/skills/weekly-recap     -> ../../weekly-recap
.agents/skills/brag-summarize   -> ../../brag-summarize
.claude/skills/weekly-recap     -> ../../weekly-recap
.claude/skills/brag-summarize   -> ../../brag-summarize
```

Use lowercase `skills/`; the skill file itself is uppercase `SKILL.md`. If your
agent uses a different command syntax, ask it to run the `weekly-recap` or
`brag-summarize` skill.

## Requirements

None. External CLIs are recommended but optional. Missing tools warn, not fail.
Useful sources: source control, code review, chat, docs, calendar, planning,
support, and incident tools.

## Workspace

```text
.
├── Brag doc.md          # target doc; brag-summarize appends here
├── goals.md             # goals / OKRs
├── tools.yaml           # source categories and CLI names
├── projects.yaml        # optional custom grouping
└── weekly/YYYY-Www/     # recap.md, status-update.md, brag-candidates.md
```

See `examples/basic/` for a synthetic workspace.

## Configure

`tools.yaml` names your CLIs. Defaults:

```yaml
source_control: { enabled: true, provider: github, cli: gh }
code_review:    { enabled: true, provider: github, cli: gh }
planning:       { enabled: true, provider: github, cli: gh }
chat:           { enabled: true, provider: slack, cli: slackcli }
calendar:       { enabled: true, provider: workspace, cli: gws }
docs:           { enabled: true, provider: workspace, cli: gws }
```

`goals.md` provides goal / OKR alignment. No match becomes
`[needs-goal-link]`.

`projects.yaml` is optional. Keep it small:

```yaml
projects: []
incident_channel_regex: "^i-\\d{4}-\\d{2}-\\d{2}"
brag_qualifying_channels: []
catch_all_wg_prefix: "wg-"
```

Add project rules only when they improve grouping. First match wins.

## Flow

Weekly:

```text
/weekly-recap
```

Writes `weekly/YYYY-Www/recap.md`, `status-update.md`, and
`brag-candidates.md`. Review evidence and fill STAR fields only when sources
support the claim.

Monthly or quarterly:

```text
/brag-summarize append last month
/brag-summarize roll up the last quarter and append it to my brag doc
```

Reads `weekly/`, applies `brag-summarize/{TEMPLATE,VOICE,GOALS}.md`,
deduplicates, warns about gaps, and appends source-backed Wins.

Before sharing: delete the methodology footer, verify every number and link,
remove weak claims, and tighten the voice.

## Layout

```text
.agents/skills/   symlinks for agents using the `.agents` convention
.claude/skills/   symlinks for agents using the `.claude` convention
weekly-recap/     SKILL.md, rubric.md
brag-summarize/   SKILL.md, TEMPLATE.md, VOICE.md, GOALS.md
examples/basic/   synthetic fixture
```

## Privacy

Weekly and brag outputs may contain private evidence. Keep your workspace
private. Do not publish generated outputs unless they are synthetic examples.
