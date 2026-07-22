# Stage 07 — Validate

**Job:** Compare the implementation against the approved story and spec. Report
gaps, including regressions to existing behaviour. Never write code or fixes.
**Gate:** **Gate 3** — findings reviewed; criticals/importants resolved before
Documentation.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Story | ../02-story/output/story.md | Full | Acceptance baseline |
| Spec | ../03-spec/output/spec.md | Full | Design baseline |
| Backend code | ../04-backend/output/ | Full | What was built |
| Frontend code | ../05-frontend/output/ | Full | What was built |
| Test report | ../06-test/output/test-report.md | Full | Coverage + results |
| Agent brief | ../../../../engineering-vault/agent-briefs/validate.md | Full | How this role behaves |
| Checklist | ../../../../engineering-vault/templates/validator-checklist.md | Full | Findings rubric |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md, do-not-modify.md | Full | Flag conditions |

## Process
1. Produce findings in five fixed sections: CRITICAL (with file:line),
   IMPORTANT, MINOR (mark "(opinion)" if subjective), COMPLIANCE FLAGS (PHI/MLR/
   audit/validated systems/accessibility, even if uncertain), NEXT-STEP
   RECOMMENDATION (which stage acts, in what order).
2. Explicitly check for **regressions** to existing behaviour, not just the new
   feature.
3. Stay in lane: no code, no fixes, no refactored examples.
4. On re-runs, save versioned files — `validation-v2.md`, `-v3.md` — never
   overwrite an earlier report (it is part of the audit trail).

## Audit (pass before writing)
- [ ] No code produced.
- [ ] Regression check performed and reported.
- [ ] Compliance section populated if the feature touches PHI/MLR/etc.
- [ ] Each recommendation names a stage + location.

## Gate 3 review
Ask: (1) Are criticals truly critical? (2) Are importants real? (3) Are
compliance flags surfaced? (4) Any regression to existing behaviour? (5) Did the
validator stay in its lane? **Paths:** clean + flags resolved → Document ·
findings exist → loop to the named stage, re-run Test then Validate · compliance
flag with no critical → still a stop, resolve with a stakeholder.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Validation findings | output/validation.md (versioned on re-runs) | Markdown, 5 sections |
