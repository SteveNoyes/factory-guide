# Stage 09 — Package

**Job:** Produce the packaging recipe so the application can be assembled into a
runnable, distributable archive.
**Gate:** **Gate 4** — package reviewed before distribution.

## Inputs
| Source | File / Location | Section / Scope | Why |
|--------|-----------------|-----------------|-----|
| All code | ../04-backend/output/, ../05-frontend/output/ | Full | What ships |
| Tests | ../06-test/output/ | Full | Included in package |
| Docs | ../08-document/output/ | Full | Included / referenced |
| Spec + validation | ../03-spec/output/spec.md, ../07-validate/output/validation.md | Full | Version + context |
| Agent brief | ../../../../engineering-vault/agent-briefs/package.md | Full | How this role behaves |
| Template | ../../../../engineering-vault/templates/package-manifest-template.md | Full | Manifest shape |
| Deployment | ../../../../engineering-vault/stack/deployment-notes.md | Full | Build + env expectations |

## Process
1. Produce eight artifacts: `FILE_MANIFEST.md`, `package.json`, `.env.example`,
   `.gitignore`, packaging `README.md`, `build-package.sh` **and**
   `build-package.ps1`, `ASSEMBLY_INSTRUCTIONS.md`, `PACKAGE_CHECKLIST.md`.
2. Derive dependencies from what the code actually imports; derive
   `.env.example` from actual `process.env.` usage.
3. The stage produces the **recipe**; running the build script yields the
   archive. Keep the recipe even when the build is run locally — it preserves
   auditability and portability.

## Audit (pass before writing)
- [ ] Build script runs cleanly.
- [ ] Manifest lists every file from the run.
- [ ] `.env.example` covers every env var the code uses; no secrets anywhere.
- [ ] Version bump correct (new app/feature = minor; fix = patch; breaking = major).

## Gate 4 review
Ask the five audit questions above as review gates. **After approval:** never
include the run's audit trail (the `output/` history) in the distributable;
never include `.env` — only `.env.example`.

## Outputs
| Artifact | Location | Format |
|----------|----------|--------|
| Packaging recipe (8 files) | output/ | Markdown + scripts + config |
