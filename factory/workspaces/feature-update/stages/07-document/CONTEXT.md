# Stage 07 — Document

**Job:** Update the documentation set to reflect the change. Touch only what the
change affects.
**Gate:** No.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Change spec | ../02-change-spec/output/change-spec.md | Full | Intent + design of record |
| Backend summary | ../03-backend/output/backend-summary.md | Contract / "no change" | API docs (if changed) |
| Frontend summary | ../04-frontend/output/frontend-summary.md | Full (if run) | User-facing behaviour |
| Test report | ../05-test/output/test-report.md | Full | Verified behaviour |
| Validation | ../06-validate/output/validation.md | Final, clean | Known limits |
| Agent brief | ../../../../engineering-vault/agent-briefs/document.md | Full | How this role behaves |
| Template | ../../../../engineering-vault/templates/documentation-template.md | Full | Output shape |
| Project config | ../../_config/project-config.md | Voice | House style |

## Process
1. Update only the doc sections the change affects — API docs, user guide,
   architecture notes — leaving unrelated content intact.
2. Base API docs on the actual contract status; base the user guide on actual
   new behaviour.
3. Add a changelog entry describing the change (and any migration/behaviour
   note users need).

## Audit (pass before writing)
- [ ] Changed API docs match the contract; unchanged endpoints left alone.
- [ ] User guide reflects the actual new behaviour.
- [ ] Changelog entry present; only affected sections changed; voice matches config.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Updated documentation | output/ (changed docs only) + changelog.md | Markdown |
