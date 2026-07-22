# Stage 08 — Document

**Job:** Update the application's documentation set to reflect the new feature.
**Gate:** No.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Story | ../02-story/output/story.md | Full | Intended behaviour |
| Spec | ../03-spec/output/spec.md | Full | Design of record |
| Backend summary | ../04-backend/output/backend-summary.md | API contract | API docs |
| Frontend summary | ../05-frontend/output/frontend-summary.md | Full | User-facing behaviour |
| Test report | ../06-test/output/test-report.md | Full | Verified behaviour |
| Validation | ../07-validate/output/validation.md | Final, clean | Known limits |
| Agent brief | ../../../../engineering-vault/agent-briefs/document.md | Full | How this role behaves |
| Template | ../../../../engineering-vault/templates/documentation-template.md | Full | Output shape |
| Project config | ../../_config/project-config.md | Voice | House style |

## Process
1. Update README, API docs, user guide, architecture doc, and changelog to add
   the feature — extend existing docs, do not rewrite unrelated sections.
2. Base API docs on the actual API contract; base the user guide on actual
   behaviour — do not document intended-but-unbuilt features.
3. Add a changelog entry describing the feature.

## Audit (pass before writing)
- [ ] API docs match the API contract exactly.
- [ ] User guide reflects what was built and verified.
- [ ] Only feature-relevant sections changed; voice matches config.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Updated documentation set | output/README.md, api.md, user-guide.md, architecture.md, changelog.md | Markdown |
