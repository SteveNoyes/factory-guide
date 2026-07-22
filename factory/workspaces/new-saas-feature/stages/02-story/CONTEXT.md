# Stage 02 — Story

**Job:** Turn the feature idea + research into user stories with testable
acceptance criteria, scoped to the new feature on the existing app.
**Gate:** **Gate 1** — stories approved before Spec runs.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Previous stage | ../01-research/output/research.md | Full (incl. echoed idea + files map) | Source material |
| Agent brief | ../../../../engineering-vault/agent-briefs/story.md | Full | How this role behaves |
| Template | ../../../../engineering-vault/templates/story-template.md | Full | Output shape |
| Project config | ../../_config/project-config.md | Voice, compliance posture | Match house style and flags |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md | Sections relevant to the feature | Capture compliance acceptance criteria |

## Process
1. Derive user stories for the new feature; keep scope tight — no gold-plating,
   no rebuilding what the app already does.
2. Give each story acceptance criteria a test could check.
3. Add accessibility (WCAG 2.2 AA), tenant-isolation, and audit-trail acceptance
   criteria where relevant — or mark explicitly N/A.
4. Note any acceptance criteria that protect **existing** behaviour (regression).
5. Do **not** specify technical design; that is the Spec stage's job.
6. **Checkpoint** — present draft stories for steering before finalizing.
7. Run the audit, write `output/story.md`, then present for Gate 1.

## Audit (pass before writing)
- [ ] Every story traces to the idea/research.
- [ ] Every acceptance criterion is testable.
- [ ] Compliance/accessibility/regression criteria captured or explicitly N/A.
- [ ] No technical/implementation detail.

## Gate 1 review
Ask: (1) Does each story have clear, testable acceptance criteria? (2) Are
compliance/accessibility criteria present where relevant? (3) Is scope just the
feature, not over-built? (4) Does anything touch `do-not-modify`? (hard stop)
**Outcomes:** approve → proceed · request changes → revise · reject → stop.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| User stories | output/story.md | Markdown per story-template |
