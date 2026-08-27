# Dope Brag synthetic example

This folder is a self-contained synthetic workspace for `weekly-recap` and
`brag-summarize`.

## Contents

- `Brag doc.md` — an existing lean Wins ledger.
- `tools.yaml` — optional source categories and CLI names.
- `projects.yaml` — optional project grouping.
- `weekly/2026-W19/` and `weekly/2026-W20/` — synthetic weekly evidence.
- `expected-appended-section.md` — the Wins expected for May 4–17, 2026.

## Example request

Run from this directory, or explicitly use it as the workspace root:

```text
Append Wins for 2026-05-04 to 2026-05-17 to Brag doc.md.
```

The skill should read the weekly evidence, deduplicate the existing ledger, and
append the source-backed Wins without adding summaries, themes, goals,
statistics, or methodology.
