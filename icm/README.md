# JavaScript SaaS Factory — ICM Edition

A structured, role-based workflow for building JavaScript/TypeScript SaaS
applications in a regulated environment, restructured to follow the
**Interpreted Context Methodology (ICM)** — *folder-structure-as-agent-architecture*.

This factory turns a short feature idea into a reviewable, runnable, documented
deliverable through a fixed sequence of stages, with human approval gates at the
points that matter. The original ran as nine separate Claude Projects; this
edition packages the same roles, knowledge, and gates as a single directory tree
that any context-aware agent can read top-down.

> **What changed and why:** see [`CONVERSION-NOTES.md`](./CONVERSION-NOTES.md) for
> the full migration record — the deduplication of the knowledge base, the
> workspace split, the stage composition decisions, and the known gaps.
> ICM reference: https://github.com/RinDig/Interpreted-Context-Methdology

---

## How ICM organizes this factory

The methodology defines five layers an agent reads **down**, only as far as the
current task requires. Nothing loads the whole knowledge base at once.

| Layer | File(s) | Question it answers | Loaded |
|------|---------|---------------------|--------|
| 0 | `CLAUDE.md` | Where am I? | Always, first |
| 1 | `workspaces/<ws>/CONTEXT.md` | Where do I go? | On entry to a workspace |
| 2 | `workspaces/<ws>/stages/<NN>/CONTEXT.md` | What do I do here? | Per stage |
| 3 | `engineering-vault/**` | What rules apply? | Selectively, per the stage's Inputs table |
| 4 | `workspaces/<ws>/stages/<NN>/output/**` | What am I working with? | Selectively (prior-stage handoffs, this run's material) |

The filesystem *is* the orchestration: folder numbering is execution order,
folder boundaries are separation of concerns, and `output/` folders are the
handoffs between stages. There is no framework to configure and no server to run.

### The vault: one canonical home for shared knowledge

All durable knowledge — compliance rules, conventions, worked examples, stack
defaults, templates, and the per-role agent briefs — lives **once** at the
repository root in `engineering-vault/`. Stages reference it by relative path;
they never carry their own copies. This is the single biggest structural change
from the original (see CONVERSION-NOTES), and it is what makes the factory
maintainable: update a convention in one place and every stage that references it
is updated.

```
engineering-vault/
├── agent-briefs/      one brief per role (research, story, spec, backend, …)
├── compliance/        regulated-environment-rules.md, do-not-modify.md
├── conventions/       general, js, backend, frontend, testing
├── examples/          backend-feature, frontend-feature, test-suite
├── stack/             target-spec.md, deployment-notes.md
├── templates/         story, spec, validator-checklist, documentation, package-manifest
└── knowledge-base.md  shared background
```

---

## The three workspaces

Each workspace is a full pipeline for one kind of job. Pick the one that matches
the task; `CLAUDE.md` has the selection table.

| Workspace | Use it to… | Stages | Gates |
|-----------|------------|--------|-------|
| `new-saas-app` | Build a brand-new application (greenfield) | 9 | 4 (story, spec, validate, package) |
| `new-saas-feature` | Add a new feature to an existing application | 8 | 3 (story, spec, validate) |
| `feature-update` | Change or extend an existing feature | 7 | 2 (change-spec, validate) |

All three share the same vault. They differ in how the early stages behave and in
which gates apply:

- **`new-saas-app`** — Research proposes a *greenfield structure*; the chain runs
  all the way through Documentation and Package to a distributable.
- **`new-saas-feature`** — Research *maps the existing app* before the feature is
  designed; there is no Package stage (the feature ships inside the existing app).
- **`feature-update`** — Research is an *impact-and-regression analysis*; Story and
  Spec are folded into a single gated **change-spec** (an update is small enough
  not to need two separate gates); the Backend and Frontend builders are
  *conditional* — only the layers the change actually touches run; Test and
  Validate are regression-focused.

### Stage flow at a glance

```
new-saas-app      research → story[G1] → spec[G2] → backend → frontend →
                  test → validate[G3] → document → package[G4]

new-saas-feature  research → story[G1] → spec[G2] → backend → frontend →
                  test → validate[G3] → document

feature-update    research → change-spec[G1] → backend* → frontend* →
                  test → validate[G2] → document          (* conditional)
```

---

## The human approval gates

Gates are real stops. A gated stage produces an artifact for human review and
does not advance until you approve.

| Gate | After | What you approve | Why it's here |
|------|-------|------------------|---------------|
| Story / change-spec | Story (or change-spec) | Testable acceptance criteria | Stops technical work on a misunderstood requirement |
| Spec | Spec | The technical brief | Stops code written against the wrong design |
| Validate | Validate | Findings; criticals + importants resolved | Stops broken or non-compliant code reaching docs/package |
| Package | Package | The assembled package + checklist | Stops a broken release |

A compliance flag with no critical is still a stop — resolve it with a
stakeholder before proceeding.

---

## Running a workspace

1. **Set up once per workspace.** Run `workspaces/<ws>/setup/questionnaire.md` and
   record the answers in `workspaces/<ws>/_config/project-config.md` (stack,
   product identity, compliance posture). Every later run of that workspace reuses
   this config.
2. **Start at stage 01.** Open the stage's `CONTEXT.md`. It lists exactly which
   inputs to load (and which *sections* of each), the process to follow, and the
   outputs to produce.
3. **Write outputs to that stage's `output/` folder.** The next stage reads them
   from there — that is the handoff.
4. **Stop at every gate** for human review. Address findings by routing back to
   the owning stage, not by patching downstream.
5. **Advance stage by stage** to the end of the workspace.

A stage never reaches outside its own job. If a stage finds a defect that
originated upstream, it reports it and routes it back rather than fixing it in
place — the routing discipline is where the factory's value lives.

---

## Compliance and audit notes

This factory is built for regulated-adjacent work (PHI, MLR-controlled material,
GxP-validated systems, client-reviewed content). The structure helps, but it does
not replace your obligations:

- **Confirm AI-tooling approval** for your codebases with IT, security, and
  compliance *before* processing anything sensitive. This is non-negotiable.
- **Confirm data-retention settings** for your plan before sending sensitive
  material; verify zero-data-retention where it applies.
- **Treat each run's `output/` trail as audit evidence.** Store it in your
  document-management or source-control system.
- **Be explicit in PR descriptions** that AI was used, with links to the saved
  artifacts. Do not let AI involvement become invisible.
- **`engineering-vault/compliance/do-not-modify.md` is binding.** Every stage
  respects it; anything touching approved templates or validated systems stops the
  chain and surfaces to you for stakeholder consultation — by design, not a bug.
- **When uncertain about a regulatory, legal, or brand requirement,** the agent is
  instructed to say so and recommend you verify with the appropriate stakeholder,
  not to guess.

---

## Limits of this approach

Named honestly so you know when to reach for a different tool:

- **No automatic file editing in chat clients.** When run inside claude.ai, the
  agent cannot write to your filesystem; you copy each output into your IDE. (Run
  inside an agent with filesystem access and stage `output/` folders can be written
  directly.)
- **No deterministic gates.** The factory can recommend tests and linters; it
  cannot enforce them. That is CI's job.
- **Role boundaries are enforced by instructions, not by the system.** Discipline,
  not sandboxing.
- **Sequential by definition.** One feature per chain run; concurrent features need
  separate runs and careful artifact management.

The upgrade path is Claude Code on top of this factory, not instead of it: the
ICM tree becomes the thinking-and-contract layer; Claude Code becomes the
execution layer for builders and CI.

---

## Repository layout

```
.
├── CLAUDE.md                  ← Layer 0: read first, always
├── README.md                  ← this file
├── CONVERSION-NOTES.md        ← what changed from the original, and why
├── _core/
│   └── CONVENTIONS.md         ← the factory's own structural conventions
├── engineering-vault/         ← Layer 3: all shared knowledge, canonical, once
│   ├── agent-briefs/
│   ├── compliance/
│   ├── conventions/
│   ├── examples/
│   ├── stack/
│   ├── templates/
│   └── knowledge-base.md
└── workspaces/
    ├── new-saas-app/          ← 9 stages, 4 gates
    │   ├── CONTEXT.md          ← Layer 1
    │   ├── _config/project-config.md
    │   ├── setup/questionnaire.md
    │   └── stages/<NN>-<name>/
    │       ├── CONTEXT.md      ← Layer 2 (the stage contract)
    │       └── output/         ← Layer 4 (per-run handoffs; .gitkeep only at rest)
    ├── new-saas-feature/      ← 8 stages, 3 gates
    └── feature-update/        ← 7 stages, 2 gates
```

---

*Original: JavaScript SaaS Factory v1.0 (nine Claude Projects).
Restructured to the Interpreted Context Methodology. See CONVERSION-NOTES.md.*
