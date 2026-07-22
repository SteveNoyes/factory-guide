# Workspace: new-saas-app

**Goal:** turn an idea for a brand-new SaaS application into a reviewable,
runnable, documented, packaged deliverable — greenfield, no existing codebase.

This is the fullest pipeline: nine stages, four human approval gates.

## Before the first run

Run `setup/questionnaire.md` once. Your answers populate
`_config/project-config.md` (stack, product identity, tenancy model, compliance
posture). Every run of this workspace then uses that configuration.

## Stages, in order

| # | Stage | Job | Gate |
|---|-------|-----|------|
| 01 | `research` | Propose an architecture and structure for the new app, anchored to the conventions and target stack. | — |
| 02 | `story` | Write the user stories for the initial scope. | **Gate 1** |
| 03 | `spec` | Turn approved stories + research into a technical brief. | **Gate 2** |
| 04 | `backend` | Produce backend code (services, routes, jobs, schemas) + unit tests + an API contract. | — |
| 05 | `frontend` | Produce frontend code + unit tests against the API contract. | — |
| 06 | `test` | Produce acceptance tests + a coverage report. | — |
| 07 | `validate` | Compare implementation against story + spec; report gaps without fixing. | **Gate 3** |
| 08 | `document` | Produce README, API docs, user guide, architecture doc, changelog. | — |
| 09 | `package` | Produce file manifest, build scripts, env template, assembly + release checklist. | **Gate 4** |

## How work flows

Each stage reads the previous stage's `output/` and writes to its own `output/`.
A human can open and edit any `output/` file before the next stage runs; the
next stage uses whatever is there. Stage contracts (Inputs / Process / Outputs)
live in each `stages/<NN>/CONTEXT.md`. Open the stage you are running and follow
its contract.

## Path key

Shared knowledge is at the repo root in `engineering-vault/`, reached from a
stage folder as `../../../../engineering-vault/...`. Prior-stage output is
`../<NN-stage>/output/...`. See repo-root `CLAUDE.md` for the full key.

## Gate behaviour

At a gate, present the output and stop. Do not start the next stage until the
human approves. If the human requests changes, revise and re-present. If a gate
surfaces a `do-not-modify` or compliance question, stop and escalate regardless
of other findings.
