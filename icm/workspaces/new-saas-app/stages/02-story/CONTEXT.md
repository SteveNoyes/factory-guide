# Stage 02 — Story

**Job:** Turn the idea + research into user stories with testable acceptance
criteria for the initial app scope.
**Gate:** **Gate 1** — stories approved before Spec runs.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Previous stage | ../01-research/output/research.md | Full (incl. echoed idea) | Source material |
| Agent brief | ../../../../engineering-vault/agent-briefs/story.md | Full | How this role behaves |
| Template | ../../../../engineering-vault/templates/story-template.md | Full | Output shape |
| Project config | ../../_config/project-config.md | Voice, compliance posture | Match house style and flags |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md | Sections relevant to the idea | Capture compliance acceptance criteria |

## Process
1. Derive user stories from the idea and research; keep scope to the initial
   build, not gold-plating.
2. Give each story acceptance criteria that a test could check.
3. Where relevant, add accessibility (WCAG 2.2 AA), tenant-isolation, and
   audit-trail acceptance criteria — or mark explicitly N/A.
4. Do **not** specify technical design; that is the Spec stage's job.
5. **Checkpoint** — present draft stories for steering before finalizing.
6. Run the audit, write `output/story.md`, then present for Gate 1.

## Audit (pass before writing)
- [ ] Every story traces to the idea/research.
- [ ] Every acceptance criterion is testable.
- [ ] Compliance/accessibility criteria captured or explicitly N/A.
- [ ] No technical/implementation detail.

## Gate 1 review
Ask: (1) Does each story have clear, testable acceptance criteria? (2) Are
compliance/accessibility criteria present where relevant? (3) Is scope the
initial app, not over-built? (4) Does anything touch `do-not-modify`? (hard stop)
**Outcomes:** approve → proceed · request changes → revise and re-present ·
reject → stop.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| User stories | output/story.md | Markdown per story-template |
