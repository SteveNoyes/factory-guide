# Stage 05 — Test (regression-focused)

**Job:** Verify the change against its acceptance criteria **and** prove the
surrounding existing behaviour still works.
**Gate:** No.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Change spec | ../02-change-spec/output/change-spec.md | Part A criteria + Part B regression surface | What to verify |
| Research | ../01-research/output/research.md | Regression map | What else to retest |
| Backend summary | ../03-backend/output/backend-summary.md | Contract / "no change" | Endpoint behaviour (if run) |
| Frontend summary | ../04-frontend/output/frontend-summary.md | Components | UI behaviour (if run) |
| Agent brief | ../../../../engineering-vault/agent-briefs/test.md | Full | How this role behaves |
| Conventions | ../../../../engineering-vault/conventions/testing.md | Structure, naming, coverage | Match house style |
| Example | ../../../../engineering-vault/examples/test-suite.md | Full | Reference pattern |

## Process
1. Add/adjust acceptance tests for each changed-behaviour criterion.
2. Run the **regression surface** from research + change spec; confirm unchanged
   behaviour still passes. Treat new failures here as first-class results.
3. Cover failure paths and tenant-isolation; add accessibility checks where testable.
4. Produce a coverage + regression report.
5. If a gap belongs upstream, **route it back** — do not patch it in tests.

## Audit (pass before writing)
- [ ] Every changed-behaviour criterion has a test.
- [ ] Regression surface executed and reported (pass/fail explicit).
- [ ] Failure-path and tenant cases covered where applicable.
- [ ] Report is honest about what was and was not run.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Updated + regression tests | output/ (per-file, with paths) | Test files |
| Test + regression report | output/test-report.md | Markdown |
