# Stage 04 — Frontend builder (conditional)

**Job:** Apply the frontend portion of the change and update unit tests,
consuming the current API contract exactly.
**Gate:** No (local quality loop must pass).
**Run when:** the change spec marks frontend work needed. If not, skip to 05.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| API contract | ../03-backend/output/backend-summary.md | Contract / "no change" note | Build against current truth |
| Change spec | ../02-change-spec/output/change-spec.md | Part B frontend changes, flow | What to change |
| Research | ../01-research/output/research.md | Component patterns + consumers | Match existing structure |
| Agent brief | ../../../../engineering-vault/agent-briefs/frontend.md | Full | How this role behaves |
| Conventions | ../../../../engineering-vault/conventions/frontend.md, js.md | Components, state, styling, a11y | Match house style |
| Example | ../../../../engineering-vault/examples/frontend-feature.md | Full | Reference pattern |
| Project config | ../../_config/project-config.md | UI voice, accessibility target | Copy + a11y floor |

## Process
1. Restate the change in 2–3 bullets and name the components/state to touch.
2. **Checkpoint** — present scope + files; wait for confirmation before editing.
3. Produce changed code files (paths + explanations), each marked **modified**
   or **new**; update affected unit tests.
4. Build strictly against the API contract; if backend reported "no change",
   rely on the existing contract — never invent shapes.
5. Write `output/frontend-summary.md`; run the local quality loop.

## Audit (pass before writing the summary)
- [ ] Every API call matches the current contract.
- [ ] Accessibility meets WCAG 2.2 AA (or the configured target).
- [ ] Tenant-scoped data handled correctly; no secrets in client code.
- [ ] Affected unit tests updated.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Changed frontend code + tests | output/ (per-file, with paths, modified/new) | Source files |
| Summary | output/frontend-summary.md | Markdown |
