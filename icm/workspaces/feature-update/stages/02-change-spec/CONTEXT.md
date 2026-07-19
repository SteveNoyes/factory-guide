# Stage 02 — Change spec (story + spec)

**Job:** For a scoped change, capture **what changes for the user** and **how it
is built** in one combined, gated brief. Folds the Story and Spec roles together
because an update is small enough not to need two separate gates.
**Gate:** **Gate 1** — the only design gate before building.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Previous stage | ../01-research/output/research.md | Full (impact + regression) | Source material |
| Story brief | ../../../../engineering-vault/agent-briefs/story.md | Acceptance-criteria rules | How to write the "what" half |
| Spec brief | ../../../../engineering-vault/agent-briefs/spec.md | Technical-brief rules | How to write the "how" half |
| Story template | ../../../../engineering-vault/templates/story-template.md | Full | Shape of the "what" half |
| Spec template | ../../../../engineering-vault/templates/spec-template.md | Full | Shape of the "how" half |
| Conventions | ../../../../engineering-vault/conventions/backend.md, frontend.md | Layering, API, components | Credible design + paths |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md, do-not-modify.md | Applicable rules | Isolation + hard stops |
| Project config | ../../_config/project-config.md | Voice, compliance posture | House style + flags |

## Process
1. **Part A — Change stories:** the user-visible change as 1–N stories with
   testable acceptance criteria, including criteria that protect existing
   behaviour (regression) and any accessibility/compliance criteria (or N/A).
2. **Part B — Technical brief:** the eight spec sections (stack used, data-model
   changes, flow, API changes, frontend changes, tests required, risks/open
   questions, files that change or are created), naming real existing files.
3. State which builder stages are needed (backend, frontend, or both) based on
   the research; the others are skipped this run.
4. Make tenant isolation explicit and list the regression surface.
5. **Checkpoint** — present the draft for steering before finalizing.
6. Run the audit, write `output/change-spec.md`, then present for Gate 1.

## Audit (pass before writing)
- [ ] Part A criteria are all testable; regression + compliance covered or N/A.
- [ ] Part B has all eight sections; file paths match the impact map.
- [ ] Tenant isolation stated as a mechanism; needed builder stages named.
- [ ] No `do-not-modify` item is altered.

## Gate 1 review
Ask: (1) Are acceptance criteria testable? (2) Does the brief reuse existing
infrastructure and name real files? (3) Is tenant isolation explicit? (4) Is the
regression surface honest? (5) Anything in `do-not-modify` touched? (hard stop)
**Outcomes:** approve → build · request changes → revise · reject → stop.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Combined change brief | output/change-spec.md | Markdown: Part A (stories) + Part B (8-section spec) |
