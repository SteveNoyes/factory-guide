# Stage 01 — Research (impact & regression)

**Job:** Analyse the impact of changing an **existing** feature and map the
regression surface before any change is designed. Read-only; no code.
**Gate:** No.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Run seed | Provided in conversation (what should change + why) | Full | The change request |
| Existing app | Connected repo / provided source | The feature + everything that calls it | Ground impact in reality |
| Project config | ../../_config/project-config.md | Stack, tenancy, compliance posture | Confirm the app's actual decisions |
| Agent brief | ../../../../engineering-vault/agent-briefs/research.md | Behaviour rules + existing-app branch | How this role behaves |
| Conventions | ../../../../engineering-vault/conventions/general.md, backend.md, frontend.md | Naming, layering | Locate code correctly |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md, do-not-modify.md | Rules touching the area | Surface risk early |

## Process
1. Echo the change request verbatim at the top of the output.
2. Map the **current** behaviour of the feature and every caller/consumer that
   depends on it — with paths. This is the blast radius.
3. Identify the **regression surface**: what could break elsewhere if this
   changes, and which existing tests cover it.
4. Note whether the change is likely backend-only, frontend-only, or both — this
   drives which builder stages run.
5. List risks: tenant isolation, accessibility, PHI/MLR, data migration, and
   anything in `do-not-modify`. Be specific.
6. **Checkpoint** — present the blast radius and regression surface; let the
   human steer.
7. Run the audit, then write `output/research.md`.

## Audit (pass before writing)
- [ ] Change request echoed verbatim.
- [ ] Current behaviour + all consumers identified with real paths.
- [ ] Regression surface and likely-affected layers stated.
- [ ] Every `do-not-modify` / PHI / MLR / migration touch is flagged.
- [ ] No code or pseudocode; output under ~500 words.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Impact analysis | output/research.md | Markdown, <500 words, request echoed in header |
