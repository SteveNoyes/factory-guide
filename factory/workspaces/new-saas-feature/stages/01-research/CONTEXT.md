# Stage 01 — Research (map existing app)

**Job:** Map the relevant parts of the **existing** application so the new
feature can be added without surprises. Read-only; no code, not even pseudocode.
**Gate:** No.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Run seed | Provided in conversation (1–3 sentence feature idea) | Full | What to design for |
| Existing app | Connected repo / provided source | Areas the feature touches | Ground findings in reality, not assumption |
| Project config | ../../_config/project-config.md | Stack, tenancy, compliance posture | Confirm the app's actual decisions |
| Agent brief | ../../../../engineering-vault/agent-briefs/research.md | Behaviour rules + existing-app branch | How this role behaves |
| Conventions | ../../../../engineering-vault/conventions/general.md, backend.md, frontend.md | Naming, layering | Match the app's established structure |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md, do-not-modify.md | Rules touching the area | Surface risk early |

## Process
1. Echo the feature idea verbatim at the top of the output.
2. Produce a **relevant-files map**: the existing modules, services, components,
   and tests the feature will touch or extend — with paths.
3. Identify patterns already in use to follow, infrastructure to reuse, and 2–3
   reference examples from `../../../../engineering-vault/examples/`.
4. List risks: tenant isolation, accessibility, PHI/MLR, regression surface, and
   anything in `do-not-modify`. Be specific about *which* existing code is at risk.
5. Give a high-level integration plan (bullets, no code) and the tests to plan for.
6. **Checkpoint** — present the files map and top risks; let the human steer.
7. Run the audit, then write `output/research.md`.

## Audit (pass before writing)
- [ ] Feature idea echoed verbatim.
- [ ] Findings cite real existing files/paths, not invented structure.
- [ ] No code or pseudocode anywhere.
- [ ] Every `do-not-modify` / PHI / MLR / regression touch is flagged.
- [ ] Whole output under ~500 words.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Research findings | output/research.md | Markdown, <500 words, idea echoed in header |
