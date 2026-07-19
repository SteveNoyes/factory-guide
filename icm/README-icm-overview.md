# JavaScript SaaS Factory — ICM Edition

A structured, role-based workflow for building **JavaScript/TypeScript SaaS
applications in a regulated environment**, organized as a single directory tree
that follows the **Interpreted Context Methodology (ICM)** —
*folder-structure-as-agent-architecture*.

The factory turns a short feature idea into a reviewable, runnable, documented
deliverable through a fixed sequence of stages, with human approval gates at the
points that matter. There is no framework to configure and no server to run: the
filesystem itself is the orchestration. Folder numbering is execution order,
folder boundaries are separation of concerns, and `output/` folders are the
handoffs between stages.

> **New to the structure?** Read `CLAUDE.md` first (it is Layer 0), then this
> file, then the `CONTEXT.md` of whichever workspace you are using.
> The full record of how this edition was assembled — and its known gaps — is in
> [`CONVERSION-NOTES.md`](./CONVERSION-NOTES.md).
> ICM reference: https://github.com/RinDig/Interpreted-Context-Methdology

---

## What it builds

This is a full-stack factory. The default stack is fixed so the pipeline never
has to guess; a feature may deviate only with explicit, documented justification
(see `engineering-vault/stack/target-spec.md`). The core of the stack:

| Layer | Choice | Target version |
|---|---|---|
| Runtime | Node.js | 22 LTS |
| Language | TypeScript (strict, `noUncheckedIndexedAccess`) | 5.x |
| Package manager | pnpm | 9.x |
| Backend framework | Fastify | 5.x |
| Frontend framework | Next.js App Router (React 19) | 15.x |
| Database | PostgreSQL | 16+ |
| ORM / data access | Prisma | 5.x |
| Auth | Auth.js (NextAuth) | 5.x |
| Validation | Zod (at every boundary) | 3.x |
| Unit / integration tests | Vitest | 2.x |
| End-to-end tests | Playwright | 1.x |
| Linter / formatter | ESLint (flat config) / Prettier | 9.x / 3.x |
| Background jobs | BullMQ + Redis (only when needed) | 5.x / 7.x |
| Logging | Pino (structured JSON) | 9.x |

The default deployment target is **Vercel** for the Next.js app, a **managed
Postgres** provider (Neon, Supabase, or Railway) for the database, and **Upstash
Redis** for background jobs when they are used. Deployment specifics live in
`engineering-vault/stack/deployment-notes.md`, not in the stack spec — that file
describes *what the app is built with*, deployment notes describe *where it runs*.

The output of a run is code the user reviews, saves, and runs locally: schema and
migrations, services, route handlers, components, tests, documentation, and — for
a greenfield build — an assembled, distributable package.

---

## How ICM organizes the factory

The methodology defines five layers an agent reads **down**, only as far as the
current task requires. Nothing loads the whole knowledge base at once.

| Layer | File(s) | Question it answers | When loaded |
|---|---|---|---|
| 0 | `CLAUDE.md` | Where am I? | Always, first |
| 1 | `workspaces/<ws>/CONTEXT.md` | Where do I go? | On entry to a workspace |
| 2 | `workspaces/<ws>/stages/<NN>/CONTEXT.md` | What do I do here? | Per stage |
| 3 | `engineering-vault/**` | What rules apply? | Selectively, per the stage's Inputs table |
| 4 | `workspaces/<ws>/stages/<NN>/output/**` | What am I working with? | Selectively (prior-stage handoffs, this run's material) |

Each stage's `CONTEXT.md` names not just *which files* to load but *which
sections* of them — "selective section routing." This is how the factory keeps
each stage's context small even when a source reference is long.

---

## Repository layout

```
.
├── CLAUDE.md                  ← Layer 0: read first, always
├── README.md                  ← this file
├── CONVERSION-NOTES.md        ← how this edition was assembled, and why
├── _core/
│   └── CONVENTIONS.md         ← the factory's own structural conventions
├── engineering-vault/         ← Layer 3: all shared knowledge, canonical, stored once
│   ├── agent-briefs/          ← one role brief per stage
│   ├── compliance/            ← regulated-environment-rules.md, do-not-modify.md
│   ├── conventions/           ← general, js, backend, frontend, testing
│   ├── examples/              ← backend-feature, frontend-feature, test-suite
│   ├── stack/                 ← target-spec.md, deployment-notes.md
│   ├── templates/             ← story, spec, validator-checklist, documentation, package-manifest
│   └── knowledge-base.md      ← cross-cutting domain knowledge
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

## The engineering vault

All durable knowledge — compliance rules, conventions, worked examples, stack
defaults, templates, and the per-role agent briefs — lives **once** at the
repository root in `engineering-vault/`. Stages reference it by relative path;
they never carry their own copies. One-way references hold throughout: stages
point at the vault, the vault never points back into a workspace.

This is the single most important structural property of the factory. Update a
convention, compliance rule, or stack default **here, once**, and every workspace
and every stage that references it is updated. (The previous version of this
factory copied every reference file into all nine stage folders; this vault
replaces that with one canonical copy of each.)

| Folder / file | Holds | Who reads it |
|---|---|---|
| `agent-briefs/` | The role definition for each stage (`research`, `story`, `spec`, `backend`, `frontend`, `test`, `validate`, `document`, `package`) | The matching stage |
| `compliance/` | `regulated-environment-rules.md`, `do-not-modify.md` | Every stage |
| `conventions/` | `general`, `js`, `backend`, `frontend`, `testing` standards | Research, spec, both builders, test, validate |
| `examples/` | Reference `backend-feature`, `frontend-feature`, `test-suite` patterns | Builders, test |
| `stack/` | `target-spec.md` (the default stack), `deployment-notes.md` | Research, spec, package |
| `templates/` | Output shapes: `story`, `spec`, `validator-checklist`, `documentation`, `package-manifest` | The stage that produces that artifact |
| `knowledge-base.md` | Cross-cutting domain knowledge | Loaded selectively where a stage calls for it |

---

## The three workspaces

Each workspace is a full pipeline for one kind of job. Pick the one that matches
the task; `CLAUDE.md` has the selection table. All three share the same vault and
the same setup-once configuration model — they differ in how the early stages
behave and in which gates apply.

| Workspace | Use it to… | Stages | Gates |
|---|---|---|---|
| `new-saas-app` | Build a brand-new application (greenfield) | 9 | 4 (story, spec, validate, package) |
| `new-saas-feature` | Add a new feature to an existing application | 8 | 3 (story, spec, validate) |
| `feature-update` | Change or extend an existing feature | 7 | 2 (change-spec, validate) |

- **`new-saas-app`** — Research proposes a *greenfield structure*; the chain runs
  all the way through Documentation and Package to a distributable.
- **`new-saas-feature`** — Research *maps the existing app* before the feature is
  designed; there is no Package stage (the feature ships inside the existing app).
- **`feature-update`** — Research is an *impact-and-regression analysis*; Story and
  Spec are folded into a single gated **change-spec**; the Backend and Frontend
  builders are *conditional* — only the layers the change actually touches run;
  Test and Validate are regression-focused.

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
does not advance until you approve. A compliance flag with no critical is still a
stop — resolve it with a stakeholder before proceeding.

| Gate | After | What you approve | Why it's here |
|---|---|---|---|
| Story / change-spec | Story (or change-spec) | Testable acceptance criteria | Stops technical work on a misunderstood requirement |
| Spec | Spec | The technical brief | Stops code written against the wrong design |
| Validate | Validate | Findings; criticals + importants resolved | Stops broken or non-compliant code reaching docs/package |
| Package | Package | The assembled package + checklist | Stops a broken release |

When findings come back from a gate, address them by **routing back to the stage
that owns the defect**, not by patching downstream. A stage never reaches outside
its own job; that routing discipline is where the factory's value lives.

---

## Running a workspace

1. **Set up once per workspace.** Run `workspaces/<ws>/setup/questionnaire.md`
   and record the answers in `workspaces/<ws>/_config/project-config.md` (stack,
   product identity, compliance posture). Every later run of that workspace
   reuses this configuration.
2. **Start at stage 01.** Open the stage's `CONTEXT.md`. It lists exactly which
   inputs to load (and which *sections* of each), the process to follow, the
   audit checklist to pass, and the outputs to produce.
3. **Write outputs to that stage's `output/` folder.** The next stage reads them
   from there — that is the handoff. Edit any output before the next stage runs
   and the next stage picks up your edit.
4. **Stop at every gate** for human review.
5. **Advance stage by stage** to the end of the workspace.

### How stages reference the factory (path key)

The shared knowledge lives once, at the repository root. Stage `CONTEXT.md` files
reference it with a relative path. From inside a stage folder
(`workspaces/<ws>/stages/<NN>/`), the vault is four levels up and prior-stage
output is a sibling one level up:

```
../../../../engineering-vault/conventions/backend.md   # shared knowledge
../01-research/output/research.md                       # prior-stage handoff
```

---

## Where it runs

The factory is plain text, so it runs in more than one environment — but the two
differ in what they can do with the filesystem:

- **An agent with filesystem access (e.g. Claude Code).** This is the factory's
  natural home: the relative references resolve directly and each stage's
  `output/` folder is written in place. The ICM tree becomes the
  thinking-and-contract layer; the agent becomes the execution layer.
- **A chat client (claude.ai / Projects).** The agent cannot write to your
  filesystem, so you copy each produced artifact into your IDE and save it to the
  path the stage specifies. Uploaded-file Projects also cannot follow relative
  paths between files, so treat the paths in the contracts as a *reading guide*
  ("load the backend conventions file") rather than literal links, and upload the
  vault plus the relevant `CLAUDE.md`, workspace `CONTEXT.md`, and stage
  `CONTEXT.md` into the Project.

---

## Compliance and audit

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
- **`engineering-vault/compliance/do-not-modify.md` is binding.** Anything
  touching approved templates or validated systems stops the chain and surfaces
  to you for stakeholder consultation — by design, not a bug.
- **When uncertain about a regulatory, legal, or brand requirement,** the agent
  is instructed to say so and recommend you verify with the appropriate
  stakeholder, rather than guess or invent a business rule.

---

## Limits of this approach

Named honestly so you know when to reach for a different tool:

- **No automatic file editing in chat clients.** When run inside claude.ai, you
  copy each output into your IDE. (Filesystem-access agents can write `output/`
  folders directly.)
- **No deterministic gates.** The factory can recommend tests and linters; it
  cannot enforce them. That is CI's job.
- **Role boundaries are enforced by instructions, not by the system.** Discipline,
  not sandboxing.
- **Sequential by definition.** One feature per chain run; concurrent features
  need separate runs and careful artifact management.

The upgrade path is Claude Code *on top of* this factory, not instead of it: the
ICM tree is the contract layer, Claude Code is the execution layer for builders
and CI.

---

*Original: JavaScript SaaS Factory v1.0 (nine Claude Projects). Restructured to
the Interpreted Context Methodology; all role content, compliance rules,
conventions, examples, and templates are preserved in `engineering-vault/`.
See `CONVERSION-NOTES.md` for the full migration record.*