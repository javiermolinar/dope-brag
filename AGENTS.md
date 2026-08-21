# AGENTS.md

Guidance for agents working in this repo or in a cloned workspace that uses
these skills.

## Repo rules

- Follow Agent Skills conventions: each skill directory has `SKILL.md`, and
  helper files stay next to that `SKILL.md`.
- Keep `.agents/skills/*` and `.claude/skills/*` as symlinks to the real skill
  directories. Use lowercase `skills/`; the skill file is uppercase `SKILL.md`.
- Do not add `SKILL.md` under `examples/`; examples are fixtures, not skills.
- Keep skill defaults generic. Do not add company names, personal names,
  internal links, private channels, or customer data to skill files.
- Prefer repo-local paths. Do not hardcode home directories or absolute paths.
- Generated weekly/brag outputs may contain private evidence. Do not commit
  them unless they are explicitly synthetic examples under an `examples/`
  directory.
- Treat `evidence-prose/evals/cases.md` as behavioral regression fixtures.
  Update them when evidence calibration, output shape, or destination behavior
  changes.
- Weekly recap sources default to enabled. A cloned workspace should still be
  usable when only GitHub is available; missing non-GitHub sources should warn,
  not fail.

## Workspace shape

A minimal workspace can be:

```text
.
├── Brag doc.md          # existing brag doc to append to
├── goals.md             # goals / OKRs to adapt
├── tools.yaml           # source categories and CLI names
├── projects.yaml        # optional project grouping/tagging
└── weekly/              # created by weekly-recap
    └── YYYY-Www/
        ├── recap.md
        ├── brag-candidates.md
        └── status-update.md
```

## Backfills and historical rewrites

The workflow is strongest when weekly evidence is collected close to the work.
Backfills are lower-confidence: they can validate dates, links, counts, and
rough scope, but they often cannot recover impact, customer outcomes, or
leadership context unless the old notes already captured it.

For historical rewrites:

- rewrite only when explicitly asked;
- use existing weekly evidence to validate claims, not to infer impact from PR
  titles alone;
- treat missing weekly evidence as a methodology warning;
- write the impact narrative first;
- use at most one representative inline source link per Win;
- keep full source maps in methodology notes or private sidecars, not in the
  prose.

## `tools.yaml` guidance

Keep tool configuration at the workspace root. Everything is enabled by
default; missing CLIs/auth should warn, not fail.

```yaml
source_control: { enabled: true, provider: github, cli: gh }
code_review:    { enabled: true, provider: github, cli: gh }
planning:       { enabled: true, provider: github, cli: gh }
chat:           { enabled: true, provider: slack, cli: slackcli }
calendar:       { enabled: true, provider: google-workspace, cli: gws }
docs:           { enabled: true, provider: google-workspace, cli: gws }
```

## Adapting an existing private workspace

When the user wants to use this repo with an existing private brag workspace:

- Prefer repo-local skill symlinks in the private workspace:
  `.agents/skills/{weekly-recap,brag-summarize,evidence-prose}` and
  `.claude/skills/{weekly-recap,brag-summarize,evidence-prose}` pointing at the
  canonical skill directories.
- Copy root config files into that workspace only when asked: `tools.yaml`,
  `projects.yaml`, `goals.md`.
- Do not copy private workspace data back into this repo, except fully
  synthetic examples under `examples/`.
- If the workspace already has an `AGENTS.md`, preserve any stricter privacy,
  no-commit, no-publish, or no-shared-doc-write rules. Do not weaken them.
- If the user asks to initialize git in a private workspace, initialize only a
  local repo. Do not create commits, remotes, or pushes unless explicitly asked
  and workspace policy permits it.
- Keep private project tags, customer names, internal links, channel names, and
  document IDs in the private workspace, not in this generic repo.

## `projects.yaml` guidance

Do not add project rules unless the user wants custom grouping. If `projects`
is empty, weekly-recap should fall back to repository-level or untagged
grouping.

Start small:

```yaml
projects: []

incident_channel_regex: "^i-\\d{4}-\\d{2}-\\d{2}"
brag_qualifying_channels: []
catch_all_wg_prefix: "wg-"
```

Add a project only when it changes the output in a useful way:

```yaml
projects:
  - id: checkout-latency
    weekly_doc_heading: "Checkout latency"
    tags:
      github_repos: ["example/api-platform"]
      github_labels: ["area/checkout"]
      pr_title_contains: ["checkout", "latency", "cache"]
      chat_channels: ["proj-checkout-latency"]
```

For a side/workgroup stream that should appear only in personal/status updates:

```yaml
projects:
  - id: shared-cli
    personal_update_prefix: "[shared-cli]"
    tags:
      github_repos: ["example/shared-cli"]
      chat_channels: ["wg-shared-cli"]
```

Rules:

- Use the fewest tags that correctly classify the work.
- Avoid broad shared repos unless every item in that repo belongs to the
  project.
- Order specific projects before broad projects; first match wins.
- Leave source-specific tags out when the user does not use or cannot access
  that source.
- Do not add private channel names, customer names, or internal document IDs to
  committed examples.
