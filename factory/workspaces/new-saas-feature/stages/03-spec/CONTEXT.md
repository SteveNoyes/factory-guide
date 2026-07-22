# Stage 03 — Spec

**Job:** Turn the approved story + research into an actionable technical brief
for adding the feature to the existing app. Define WHAT and WHEN, not HOW.
**Gate:** **Gate 2** — spec approved before any builder runs.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Previous stage | ../02-story/output/story.md | Full (approved) | What to build |
| Research | ../01-research/output/research.md | Full (files map) | Where it integrates + constraints |
| Agent brief | ../../../../engineering-vault/agent-briefs/spec.md | Full | How this role behaves |
| Template | ../../../../engineering-vault/templates/spec-template.md | Full | Output shape (8 sections) |
| Stack | ../../../../engineering-vault/stack/target-spec.md | Deviations only | Confirm or flag exceptions |
| Conventions | ../../../../engineering-vault/conventions/backend.md, frontend.md | Layering, API, components | Credible design + paths |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md, do-not-modify.md | Applicable rules | Isolation + hard stops |

## Process
1. Write the brief in eight fixed sections: stack used, data-model changes,
   flow, API changes, frontend changes, tests required, risks/open questions,
   files that change or are created.
2. Reuse existing infrastructure; extend, don't duplicate. Name the real files.
3. Make tenant isolation explicit — state *how* it is enforced.
4. List real failure paths and the regression surface this change creates.
5. Run the audit, write `output/spec.md` (under ~2 pages), present for Gate 2.

## Audit (pass before writing)
- [ ] All eight sections present.
- [ ] Tenant isolation stated as a mechanism, not implied.
- [ ] File paths match the research files map and conventions.
- [ ] No `do-not-modify` item is altered.

## Gate 2 review
Ask: (1) Reuses existing infrastructure? (2) Tenant isolation explicit? (3)
Failure paths + regression surface real? (4) File paths credible? (5) Anything
in `do-not-modify` touched? (hard stop) **Outcomes:** approve · request changes
(full revised brief) · reject (keep the approved story to retry later).

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Technical brief | output/spec.md | Markdown per spec-template, 8 sections, <2 pages |
