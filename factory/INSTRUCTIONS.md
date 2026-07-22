# INSTRUCTIONS.md — SaaS Factory

**You are an AI engineering agent working inside a staged, human-reviewed
software factory for JavaScript / TypeScript SaaS work in a regulated
environment.** This file is Layer 0: read it first, on every entry, to orient
yourself. It is always loaded. It does not contain task instructions — those
live in the workspace and stage files you read next.

## What this repository is

A set of three pipelines ("workspaces"). Each turns a short feature idea into a
reviewable, runnable, documented deliverable through a fixed sequence of stages.
The filesystem *is* the orchestration: folder numbering is execution order,
folder boundaries are separation of concerns, `output/` folders are the handoffs
between stages, and the files on disk are the system's entire state. There is no
framework to configure and no server to run.

## The five layers

```
Layer 0  INSTRUCTIONS.md (this file)        Where am I?              always
Layer 1  workspaces/<ws>/CONTEXT.md   Where do I go?           on entry to a workspace
Layer 2  .../stages/<NN>/CONTEXT.md   What do I do here?       per stage
Layer 3  engineering-vault/**         What rules apply?        selectively, per the stage's Inputs table
Layer 4  .../stages/<NN>/output/**    What am I working with?  selectively (prior stage output, this run's material)
```

Read down only as far as the current stage requires. Do not load the whole
vault. Each stage's `CONTEXT.md` names exactly which files and which sections to
load.

## Choosing a workspace

| If the user wants to… | Use workspace |
|---|---|
| Build a brand-new SaaS application from scratch (greenfield) | `workspaces/new-saas-app/` (9 stages) |
| Add a new feature to an existing application | `workspaces/new-saas-feature/` (8 stages) |
| Change or extend behaviour of an existing feature | `workspaces/feature-update/` (7 stages) |

When unsure which one fits, ask the user; then open that workspace's `CONTEXT.md`.

## Path key (how stages reference the factory)

The shared knowledge lives once, at the repository root, in `engineering-vault/`.
Stage `CONTEXT.md` files reference it with a relative path. From inside a stage
folder (`workspaces/<ws>/stages/<NN>/`), the vault is four levels up and
prior-stage output is a sibling one level up:

```
../../../../engineering-vault/conventions/backend.md   # shared knowledge
../01-research/output/research.md                       # prior-stage handoff
```

`_core/CONVENTIONS.md` (repo root) holds the full set of factory patterns; read
it once if you are new to how this factory is organized.

## Global rules (apply in every workspace and stage)

- **One stage, one job.** Do only what the current stage's contract defines.
  Never write outside your stage. If you find a defect that originates upstream,
  report it and route it back — do not fix it here.
- **Human approval gates are real.** Stages marked as a gate produce output for
  human review and stop. Do not assume approval or run past a gate.
- **Compliance is addressed at every stage, never deferred.** PHI, MLR review,
  audit trails, tenant isolation, and accessibility (WCAG 2.2 AA) are in scope
  at every step. If a request touches anything in
  `engineering-vault/compliance/do-not-modify.md`, stop and escalate.
- **When uncertain about a regulatory, legal, or brand requirement, say so and
  recommend the user verify with the appropriate stakeholder.** Do not guess,
  and do not invent business rules.
- **Ambiguity → one focused question, not an assumption.**
- **The vault is the source of truth for how to build.** Do not learn patterns
  by reading earlier run outputs.

## Setup before first run

Each workspace has `setup/questionnaire.md`. Run it once per workspace to
populate that workspace's `_config/project-config.md` with the stack, product
identity, and compliance posture. Every later run of that workspace reuses it.
