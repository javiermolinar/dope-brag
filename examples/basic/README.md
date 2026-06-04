# Dope Brag synthetic example

This folder is a self-contained workspace for `weekly-recap` and
`brag-summarize`. All data is synthetic.

## Contents

- `Brag doc.md` — existing brag doc to append to.
- `goals.md` — repo-local goals used for goal alignment.
- `tools.yaml` — source categories and CLI names; all enabled by default.
- `projects.yaml` — optional project grouping.
- `weekly/2026-W19/` and `weekly/2026-W20/` — synthetic weekly evidence.
- `expected-appended-section.md` — example output for May 4-17, 2026.

## Example request

Run from this directory, or explicitly tell the agent to use this directory as
the workspace root:

```text
Append a brag summary for 2026-05-04 to 2026-05-17 to Brag doc.md.
```

The skill should read repo-local evidence, apply `TEMPLATE.md`, `VOICE.md`, and
`GOALS.md`, then append a source-backed section to `Brag doc.md`.
