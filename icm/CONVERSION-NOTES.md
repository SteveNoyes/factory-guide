# Conversion Notes — SaaS Factory → ICM

This document records how the original **JavaScript SaaS Factory** (nine Claude
Projects) was restructured into the **Interpreted Context Methodology (ICM)**
layout, the decisions made along the way, the alternatives considered, and the
known gaps left as future work. It exists so the choices are transparent and
easy to adjust — nothing here is locked in.

ICM reference: https://github.com/RinDig/Interpreted-Context-Methdology

---

## 1. What the original was

A set of nine Claude Projects run in sequence — `00-researcher` through
`08-package` — with four human approval gates. Each Project folder contained:

- `*-instructions.md` — the **global orchestrator**, describing the whole nine-
  stage chain. This file was **byte-identical in all nine folders**.
- `*-orchestrator.md` — the section of the chain relevant to that one stage.
- `<role>.md` — the role definition scoping the Project to its single job.
- A full copy of the shared knowledge base: `compliance/`, `conventions/`,
  `examples/`, `stack/`, `workflow/`.

The operator was the orchestrator, walking artifacts from one Project to the next.

## 2. Three problems that made it an ICM candidate

1. **Massive duplication.** The 19 shared knowledge files were copied verbatim
   into all nine stage folders — 171 files where 19 would do (confirmed by
   checksum: every copy was identical). Updating one convention meant editing it
   in nine places, with drift the inevitable result.
2. **Confusing, overloaded naming.** Three different "instruction-like" file
   types (`*-instructions.md`, `*-orchestrator.md`, `<role>.md`) with names that
   did not clearly signal scope; the file literally named for "instructions" was
   the *global* document, not the stage's.
3. **Whole-knowledge-base loading.** Every Project loaded the entire knowledge
   base regardless of the stage's actual needs — the exact context-bloat problem
   ICM's selective, per-stage routing is designed to solve.

## 3. How the ICM mapping addresses them

| ICM layer | In this factory | Replaces / improves |
|-----------|-----------------|---------------------|
| 0 — `CLAUDE.md` | Repo-root orientation + workspace selector | The orchestrator's "where am I" preamble, written once |
| 1 — workspace `CONTEXT.md` | One per pipeline; lists stages, gates, routing | The chain overview from `*-instructions.md` |
| 2 — stage `CONTEXT.md` | The stage contract (Inputs / Process / Audit / Gate / Outputs) | `*-orchestrator.md` + `<role>.md`, focused to one job |
| 3 — `engineering-vault/` | **One** canonical copy of all shared knowledge | The 9× duplicated knowledge base |
| 4 — stage `output/` | Per-run handoffs between stages | The operator's manual artifact-passing |

**The headline change:** the knowledge base is now stored **once** at the repo
root in `engineering-vault/`, referenced by every stage via relative path
(`../../../../engineering-vault/...`). 171 reference copies collapsed to 19
canonical files. This is the canonical-sources principle from ICM — one home per
fact.

## 4. Workspaces

The original was a single chain. ICM organizes work into workspaces, and the
brief specified three:

- **`new-saas-app`** — greenfield build.
- **`new-saas-feature`** — add a feature to an existing app.
- **`feature-update`** — change an existing feature.

These were not arbitrary: the original README already noted the Researcher
behaves differently for greenfield ("proposed structure") vs. existing-code
("relevant-files map") work. The three workspaces make that branch explicit and
extend it through the rest of each pipeline.

### Stage composition per workspace

| Workspace | Stages | Gates | Rationale |
|-----------|--------|-------|-----------|
| `new-saas-app` | 9: research → story → spec → backend → frontend → test → validate → document → package | 4 | The full original chain, 1:1, with Research in greenfield mode. |
| `new-saas-feature` | 8: same as above **minus package** | 3 | A feature ships *inside* an existing app, so there is no standalone package/distributable step. Research runs in map-existing mode. |
| `feature-update` | 7: research → change-spec → backend* → frontend* → test → validate → document | 2 | See decisions below. (* conditional) |

## 5. Key decisions (and the alternatives)

**5.1 One repo-level vault, not one per workspace.**
*Chosen* because it eliminates duplication entirely and keeps a single source of
truth across all three pipelines. *Alternative:* a vault copy inside each
workspace (more self-contained, but reintroduces the very duplication this
conversion set out to remove). If you ever need a workspace to diverge on, say,
conventions, prefer a workspace-specific override file referenced *in addition to*
the vault, rather than forking the whole vault.

**5.2 `feature-update` folds Story + Spec into one gated `change-spec`.**
*Chosen* because an update to existing behaviour is usually small enough that two
separate gates (story, then spec) add ceremony without adding safety; the single
`change-spec` artifact has a "Part A — change stories" half and a "Part B —
technical brief" half, and routes to **both** the story and spec agent briefs and
**both** templates in the vault. *Alternative:* keep Story and Spec as two gated
stages exactly like the other workspaces (more rigorous, more overhead). If your
change-control process requires a separately signed-off user story, split
`02-change-spec` back into `02-story` and `03-spec` — the vault briefs and
templates already support that, and you can copy the two stage contracts from
`new-saas-feature`.

**5.3 `feature-update` builders are conditional.**
*Chosen* because many updates touch only one layer; the change-spec declares
whether backend, frontend, or both are needed, and the unneeded builder stage is
skipped for that run. *Alternative:* always run both builders (simpler mental
model, wasted effort on single-layer changes). The conditionality is expressed in
the stage contracts, not enforced by tooling — the operator honours it.

**5.4 Reference content preserved verbatim.**
The original knowledge-base files were migrated **unchanged** (only CRLF→LF line-
ending normalization). No rewriting, trimming, or re-sectioning of compliance
rules, conventions, examples, or templates. *Rationale:* in a regulated context,
silently altering the wording of compliance or convention documents during a
structural migration is exactly the kind of change that should be deliberate and
reviewed, not a side effect. The trade-off is noted in §6.

**5.5 Proceeded without a clarification round.**
The brief gave explicit workspace names and an explicit deliverable ("output the
zip"), so the conversion proceeded on documented assumptions rather than pausing
for questions. Every assumption that had a reasonable alternative is recorded in
this section so you can redirect any of them.

**5.6 Folders dropped and kept.**
The original's empty `shared/`, `skills/`, and `references/` scaffolding folders
were **dropped** — the vault now fills that role. `_config/` was **kept** (it is
genuinely used, now per-workspace). `custom-instructions/` (Project-settings text
blocks) is **not reproduced** as a separate folder because its content is folded
into the relevant `CONTEXT.md` and agent-brief files; if you still run this as
claude.ai Projects, see §7.

## 6. Known gaps / future work

**6.1 Vault files exceed the ICM 200-line reference-file guideline.**
ICM's PR checklist suggests reference files stay under ~200 lines so an agent
loads only what it needs. The migrated vault files were kept whole (decision 5.4),
so several exceed that — for example `examples/test-suite.md`, `examples/backend-
feature.md`, `templates/package-manifest-template.md`, and `compliance/regulated-
environment-rules.md` are all well over 200 lines. This is intentional for now.
The ICM-aligned remedy is **selective section routing**, which is already in
place: each stage's Inputs table names the *sections* of a file to read, not just
the file. A future pass could additionally split the largest files into smaller
focused references (e.g. `examples/test-suite-unit.md`, `-integration.md`,
`-e2e.md`) — a content edit best done with review, given the regulated material.

**6.2 The `change-spec` combination is a judgement call.**
See decision 5.2. If it proves too coarse in practice, splitting it back out is
straightforward and the supporting vault assets already exist.

**6.3 `project-config.md` files are placeholders.**
Each workspace ships a template `_config/project-config.md`. They must be filled
in per workspace (via the setup questionnaire) before a real run — the stage
contracts read stack, product identity, and compliance posture from them.

**6.4 Relative-path depth is fixed to the current tree shape.**
Stage contracts reference the vault as `../../../../engineering-vault/...` (four
levels up from `workspaces/<ws>/stages/<NN>/`). If you move stages to a different
depth, those paths need updating. They are plain text in each `CONTEXT.md`.

## 7. If you still run this as claude.ai Projects

ICM assumes an agent that reads a directory top-down. claude.ai Projects cannot
follow relative paths between uploaded files, so to run this edition as Projects:

- Upload the **vault** plus `CLAUDE.md` and the relevant workspace's `CONTEXT.md`
  to each Project, and the single matching stage `CONTEXT.md` for that Project's
  role (the stage contract replaces the old `<role>.md` + `*-orchestrator.md`).
- Treat the relative paths in the contracts as a reading guide ("load the backend
  conventions file") rather than literal links.
- The natural home for this edition is an agent with filesystem access (e.g.
  Claude Code), where the relative references resolve directly and stage `output/`
  folders can be written in place.

---

*Generated as part of the ICM restructuring. All original role content,
compliance rules, conventions, examples, and templates are preserved in
`engineering-vault/`; this document covers only what changed structurally and why.*
