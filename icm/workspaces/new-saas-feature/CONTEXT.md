# Workspace: new-saas-feature

**Goal:** add a new feature to an existing SaaS application — code that
integrates into a codebase that already exists, following its established
patterns.

Eight stages, three human approval gates. (No packaging stage: a feature merges
into an existing app rather than shipping as a standalone archive. The
documentation stage produces the changelog and handoff notes.)

## Before the first run

Run `setup/questionnaire.md` once. Your answers populate
`_config/project-config.md` (the existing app's stack, repo conventions, tenancy
model, compliance posture, and `do-not-modify` additions specific to this app).

## Stages, in order

| # | Stage | Job | Gate |
|---|-------|-----|------|
| 01 | `research` | Map the existing code: relevant files, patterns to follow, similar features, risks. Read-only. | — |
| 02 | `story` | Write the feature's user story. | **Gate 1** |
| 03 | `spec` | Turn approved story + research into a technical brief. | **Gate 2** |
| 04 | `backend` | Produce backend changes + unit tests + an API contract. | — |
| 05 | `frontend` | Produce frontend changes + unit tests against the API contract. | — |
| 06 | `test` | Produce acceptance tests + a coverage report. | — |
| 07 | `validate` | Compare implementation against story + spec; report gaps without fixing. | **Gate 3** |
| 08 | `document` | Update docs, write the changelog entry and PR/handoff notes. | — |

## How work flows

Each stage reads the previous stage's `output/` and writes to its own `output/`.
A human can open and edit any `output/` file before the next stage runs. Stage
contracts live in each `stages/<NN>/CONTEXT.md`.

Because this workspace changes an existing codebase, the research stage runs in
its **existing-codebase** mode: it maps and cites real files and never invents
paths. If the relevant code cannot be provided, research says so plainly rather
than guessing.

## Path key

Shared knowledge is at the repo root in `engineering-vault/`, reached from a
stage folder as `../../../../engineering-vault/...`. Prior-stage output is
`../<NN-stage>/output/...`. See repo-root `CLAUDE.md` for the full key.

## Gate behaviour

At a gate, present the output and stop until the human approves. Revise on
request. Any `do-not-modify` or compliance question is a hard stop and an
escalation, regardless of other findings.
