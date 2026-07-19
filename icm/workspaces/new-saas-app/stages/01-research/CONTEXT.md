# Stage 01 — Research (greenfield)

**Job:** Propose an architecture and structure for the new application before any
code is written. Read-only thinking; no code, not even pseudocode.
**Gate:** No.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| Run seed | Provided in conversation (1–3 sentence app idea) | Full | What to design for |
| Project config | ../../_config/project-config.md | Stack, tenancy, compliance posture | Ground the proposal in chosen decisions |
| Agent brief | ../../../../engineering-vault/agent-briefs/research.md | Behaviour rules + greenfield branch | How this role behaves |
| Conventions | ../../../../engineering-vault/conventions/general.md, js.md, backend.md, frontend.md | Naming, folder layout, layering | Anchor the proposed structure |
| Stack | ../../../../engineering-vault/stack/target-spec.md | Full | Default stack to propose from |
| Compliance | ../../../../engineering-vault/compliance/regulated-environment-rules.md, do-not-modify.md | Rules that apply to the idea | Surface risk early |

## Process
1. Echo the app idea verbatim at the top of the output.
2. Produce a **proposed structure** (folders, key modules) anchored to the
   conventions and the configured/target stack — not a relevant-files list.
3. Note patterns to establish, 2–3 reference examples from `../../../../engineering-vault/examples/`, and
   the infrastructure to reuse vs. build.
4. List risks: tenant isolation, accessibility, PHI/MLR, anything in
   `do-not-modify`. Be specific.
5. Give a high-level plan (bullets, no code) and the tests to plan for.
6. **Checkpoint** — present the proposed structure and top risks; let the human
   steer before finalizing.
7. Run the audit, then write `output/research.md`.

## Audit (pass before writing)
- [ ] App idea echoed verbatim.
- [ ] Proposal uses the configured/target stack; no invented deviations.
- [ ] No code or pseudocode anywhere.
- [ ] Every `do-not-modify` / PHI / MLR touch is flagged, not designed around.
- [ ] Whole output under ~500 words.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Research findings | output/research.md | Markdown, <500 words, idea echoed in header |
