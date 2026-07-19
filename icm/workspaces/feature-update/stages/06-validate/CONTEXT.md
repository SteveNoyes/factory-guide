# Stage 06 — Validate (regression & compliance)

**Job:** Compare the change against the approved change spec, with explicit focus
on regressions and compliance. Report gaps. Never write code or fixes.
**Gate:** **Gate 2** — findings reviewed; criticals/importants resolved before
Documentation.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Change spec | ../02-change-spec/output/change-spec.md | Full (Part A + B) | Acceptance + design baseline |
| Research | ../01-research/output/research.md | Regression map | What to re-check |
| Backend code | ../03-backend/output/ | Full (if run) | What changed |
| Frontend code | ../04-frontend/output/ | Full (if run) | What changed |
| Test report | ../05-test/output/test-report.md | Full | Coverage + regression results |
| Agent brief | ../../../../engineering-vault/agent-briefs/validate.md | Full | How this role behaves |
| Checklist | ../../../../engineering-vault/templates/validator-checklist.md | Full | Findings rubric |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md, do-not-modify.md | Full | Flag conditions |

## Process
1. Produce findings in five fixed sections: CRITICAL (file:line), IMPORTANT,
   MINOR ("(opinion)" if subjective), COMPLIANCE FLAGS (PHI/MLR/audit/validated
   systems/accessibility, even if uncertain), NEXT-STEP RECOMMENDATION.
2. Lead with **regression**: confirm no existing behaviour broke, and that the
   regression tests actually exercised the blast radius from research.
3. Treat any `do-not-modify` or validated-system touch as an automatic flag.
4. Stay in lane: no code, no fixes. Version re-runs (`validation-v2.md`, …);
   never overwrite a prior report.

## Audit (pass before writing)
- [ ] No code produced.
- [ ] Regression explicitly assessed against the research blast radius.
- [ ] Compliance section populated if PHI/MLR/validated systems are touched.
- [ ] Each recommendation names a stage + location.

## Gate 2 review
Ask: (1) Criticals truly critical? (2) Any regression to existing behaviour? (3)
Compliance flags surfaced? (4) Recommendation actionable? (5) Validator stayed in
lane? **Paths:** clean + flags resolved → Document · findings exist → loop to the
named stage, re-run Test then Validate · compliance flag with no critical → still
a stop, resolve with a stakeholder.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Validation findings | output/validation.md (versioned on re-runs) | Markdown, 5 sections |
