# Workspace: feature-update

**Goal:** change or extend the behaviour of a feature that already exists —
typically a smaller, focused change rather than a new build.

Seven stages, two human approval gates. This is the lean pipeline. Two
deliberate differences from the other workspaces:

- **Story and spec are combined** into a single `02-change-spec` stage with one
  gate. An update rarely needs a full user-story exercise separate from its
  technical brief. (If your team wants the two-gate rigor, splitting this back
  into separate `story` and `spec` stages is a folder copy — see
  `CONVERSION-NOTES.md` at the repo root.)
- **The build stages are conditional.** Run `03-backend` only if the change
  touches the backend; run `04-frontend` only if it touches the frontend. Many
  updates touch one layer, not both. The research stage tells you which.

## Before the first run

Run `setup/questionnaire.md` once. Your answers populate
`_config/project-config.md` (the app's stack, conventions, tenancy model,
compliance posture, `do-not-modify` additions).

## Stages, in order

| # | Stage | Job | Gate |
|---|-------|-----|------|
| 01 | `research` | Impact analysis: locate the feature, map what it touches, surface regression risks. Read-only. | — |
| 02 | `change-spec` | Combined change request + technical brief: what changes, what stays, acceptance criteria, approach, which layers are affected. | **Gate** |
| 03 | `backend` | Backend changes + tests. *Run only if the change affects the backend.* | — |
| 04 | `frontend` | Frontend changes + tests. *Run only if the change affects the frontend.* | — |
| 05 | `test` | Regression + acceptance tests; coverage delta. | — |
| 06 | `validate` | Compare changes against the change-spec, with explicit regression and compliance focus. Report without fixing. | **Gate** |
| 07 | `document` | Update affected docs and write the changelog entry. | — |

## How work flows

Each stage reads the previous stage's `output/` and writes to its own `output/`.
A human can open and edit any `output/` file before the next stage runs. Stage
contracts live in each `stages/<NN>/CONTEXT.md`. If a build stage is skipped
because the change does not touch that layer, the test and validate stages note
the skip.

## Path key

Shared knowledge is at the repo root in `engineering-vault/`, reached from a
stage folder as `../../../../engineering-vault/...`. Prior-stage output is
`../<NN-stage>/output/...`. See repo-root `CLAUDE.md` for the full key.

## Gate behaviour

At a gate, present the output and stop until the human approves. Revise on
request. Any `do-not-modify` or compliance question is a hard stop and an
escalation. For updates, give regression risk explicit attention at the
`validate` gate.
