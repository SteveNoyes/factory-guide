# Stage 06 — Test

**Job:** Produce acceptance tests from the story + spec and a coverage report.
**Gate:** No.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Story | ../02-story/output/story.md | Acceptance criteria | What to verify |
| Spec | ../03-spec/output/spec.md | Tests required, failure paths | Scope of testing |
| Backend summary | ../04-backend/output/backend-summary.md | API contract | Endpoint behaviour |
| Frontend summary | ../05-frontend/output/frontend-summary.md | Components | UI behaviour |
| Agent brief | ../../../../engineering-vault/agent-briefs/test.md | Full | How this role behaves |
| Conventions | ../../../../engineering-vault/conventions/testing.md | Structure, naming, coverage | Match house style |
| Example | ../../../../engineering-vault/examples/test-suite.md | Full | Reference pattern |

## Process
1. Write acceptance tests covering every story acceptance criterion.
2. Cover failure paths and tenant-isolation behaviour; add accessibility checks
   where testable.
3. Produce a coverage report.
4. If you find a missing acceptance criterion or a gap that belongs upstream,
   **route it back** to the owning stage — do not patch it in tests.

## Audit (pass before writing)
- [ ] Every story acceptance criterion has at least one test.
- [ ] Failure paths and tenant-isolation cases are tested (where applicable).
- [ ] Coverage report included and honest.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Acceptance tests | output/ (per-file, with paths) | Test files |
| Test + coverage report | output/test-report.md | Markdown |
