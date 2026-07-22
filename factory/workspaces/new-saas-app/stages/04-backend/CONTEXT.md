# Stage 04 — Backend builder

**Job:** Produce backend code (services, routes, jobs, schemas) and unit tests,
plus a complete API contract the Frontend stage will consume.
**Gate:** No (but the local quality loop below must pass).

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Spec | ../03-spec/output/spec.md | Full | What to build |
| Research | ../01-research/output/research.md | Full | Structure + patterns |
| Agent brief | ../../../../engineering-vault/agent-briefs/backend.md | Full | How this role behaves |
| Conventions | ../../../../engineering-vault/conventions/backend.md, js.md, general.md | Service layer, errors, logging, no-secrets | Match house style |
| Example | ../../../../engineering-vault/examples/backend-feature.md | Full | Reference pattern |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md | Do-not-log, audit, tenant | Safe implementation |

## Process
1. Restate scope in 2–3 bullets and identify the patterns you will follow.
2. **Checkpoint** — present the scope restatement and named patterns; wait for
   confirmation before producing code.
3. Produce code files, one per artifact, each with its full path and a short
   explanation; then unit tests in the same format.
4. Write `output/backend-summary.md` including the **full API contract**.
5. Local quality loop: code must pass install, typecheck, lint, and unit tests
   before handoff. If something fails, fix it before moving on.

## Audit (pass before writing the summary)
- [ ] Every endpoint lists method, exact path, auth, request body, success
      shape+status, and each distinct error shape+status.
- [ ] Tenant isolation enforced following the established pattern.
- [ ] No secrets in code or config.
- [ ] Unit tests included for new logic.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Backend code + unit tests | output/ (per-file, with paths) | Source files |
| Summary + API contract | output/backend-summary.md | Markdown (critical for Frontend) |
