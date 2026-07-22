# Stage 05 — Frontend builder

**Job:** Produce frontend code (components, pages, hooks, types) and unit tests
that consume the backend API contract exactly and fit the existing UI.
**Gate:** No (local quality loop must pass).

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| API contract | ../04-backend/output/backend-summary.md | Full API contract | Most important input — build against it |
| Spec | ../03-spec/output/spec.md | Frontend changes, flow | What to build |
| Research | ../01-research/output/research.md | Component patterns | Match existing structure |
| Agent brief | ../../../../engineering-vault/agent-briefs/frontend.md | Full | How this role behaves |
| Conventions | ../../../../engineering-vault/conventions/frontend.md, js.md | Components, state, styling, a11y | Match house style |
| Example | ../../../../engineering-vault/examples/frontend-feature.md | Full | Reference pattern |
| Project config | ../../_config/project-config.md | UI voice, accessibility target | Copy + a11y floor |

## Process
1. Restate scope in 2–3 bullets and name the component/state patterns to reuse.
2. **Checkpoint** — present scope + patterns; wait for confirmation before code.
3. Produce code files (with paths + explanations), then unit tests. Mark new vs.
   modified files.
4. Build strictly against the API contract — never invent endpoints or shapes.
5. Write `output/frontend-summary.md`. Run the local quality loop (typecheck,
   lint, tests) before handoff.

## Audit (pass before writing the summary)
- [ ] Every API call matches the contract (path, method, shapes).
- [ ] Accessibility meets WCAG 2.2 AA (or the configured target).
- [ ] Tenant-scoped data handled correctly; no secrets in client code.
- [ ] Unit tests included.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Frontend code + unit tests | output/ (per-file, with paths) | Source files |
| Summary | output/frontend-summary.md | Markdown |
