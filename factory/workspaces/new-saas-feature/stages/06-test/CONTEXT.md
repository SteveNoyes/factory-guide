# Stage 06 — Test

**Job:** Produce acceptance tests from the story + spec, exercise the feature
end to end, and confirm existing behaviour still passes (regression).
**Gate:** No.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Story | ../02-story/output/story.md | Acceptance criteria | What to verify |
| Spec | ../03-spec/output/spec.md | Tests required, failure paths, regression surface | Scope of testing |
| Backend summary | ../04-backend/output/backend-summary.md | API contract | Endpoint behaviour |
| Frontend summary | ../05-frontend/output/frontend-summary.md | Components | UI behaviour |
| Agent brief | ../../../../engineering-vault/agent-briefs/test.md | Full | How this role behaves |
| Conventions | ../../../../engineering-vault/conventions/testing.md | Structure, naming, coverage | Match house style |
| Example | ../../../../engineering-vault/examples/test-suite.md | Full | Reference pattern |

## Process
1. Write acceptance tests covering every story acceptance criterion.
2. Cover failure paths and tenant-isolation behaviour; add accessibility checks
   where testable.
3. Add/confirm regression coverage for the existing behaviour the spec flagged.
4. Produce a coverage report.
5. If you find a missing acceptance criterion or an upstream gap, **route it
   back** to the owning stage — do not patch it in tests.

## Audit (pass before writing)
- [ ] Every story acceptance criterion has at least one test.
- [ ] Failure paths and tenant-isolation cases tested (where applicable).
- [ ] Regression surface from the spec is covered.
- [ ] Coverage report included and honest.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Acceptance + regression tests | output/ (per-file, with paths) | Test files |
| Test + coverage report | output/test-report.md | Markdown |
