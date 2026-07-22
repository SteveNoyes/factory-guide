# Stage 03 — Backend builder (conditional)

**Job:** Apply the backend portion of the change and update unit tests, plus the
API contract if endpoints change.
**Gate:** No (local quality loop must pass).
**Run when:** the change spec marks backend work needed. If not, skip to 04/05.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Change spec | ../02-change-spec/output/change-spec.md | Part B (+ Part A for intent) | What to change |
| Research | ../01-research/output/research.md | Impact + regression map | What else this touches |
| Agent brief | ../../../../engineering-vault/agent-briefs/backend.md | Full | How this role behaves |
| Conventions | ../../../../engineering-vault/conventions/backend.md, js.md, general.md | Service layer, errors, logging, no-secrets | Match house style |
| Example | ../../../../engineering-vault/examples/backend-feature.md | Full | Reference pattern |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md | Do-not-log, audit, tenant | Safe implementation |

## Process
1. Restate the change in 2–3 bullets and name the existing patterns + files.
2. **Checkpoint** — present the restatement and named files; wait for
   confirmation before editing code.
3. Produce changed code files with full paths, each marked **modified** or
   **new**, with a short explanation; update affected unit tests.
4. If the API changes, update the **API contract** in `output/backend-summary.md`;
   if it does not, say so explicitly so Frontend knows.
5. Local quality loop: install, typecheck, lint, unit tests must pass.

## Audit (pass before writing the summary)
- [ ] Each changed endpoint lists method, path, auth, request, success + error shapes.
- [ ] Tenant isolation preserved; existing behaviour not silently changed.
- [ ] No secrets in code or config.
- [ ] Affected unit tests updated.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Changed backend code + tests | output/ (per-file, with paths, modified/new) | Source files |
| Summary + API contract status | output/backend-summary.md | Markdown |
