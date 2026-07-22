# Setup — feature-update

Answer all of these in one pass. They configure the **factory** for this
workspace against the existing application whose features you will be changing.
Answers populate `_config/project-config.md`. Be concrete and cite real files.

This is the lean workspace. The same configuration supports many small changes;
set it once.

## The existing application
1. Application name and one sentence on what it does.
2. Regulated / life-sciences context? Which regimes apply at a high level (PHI,
   MLR, validated systems)? If unsure, say so — the factory flags rather than
   assumes.
3. How will the relevant existing code reach the research stage each run —
   pasted files, uploaded directories, or a description?

## Existing stack and structure (cite real examples)
4. Runtime/Node version, package manager, framework(s), database, hosting as
   they are today.
5. Multi-tenant or single-tenant? Where is tenant isolation enforced today
   (name the module)? Changes must preserve that pattern.
6. Naming and folder conventions already in use — one concrete example for a
   service, a route, and a component, so changes match.
7. Test layout and command in the existing repo (so regression tests land in the
   right place and run the right way).

## Compliance and regression posture
8. Everything that is `do-not-modify` (approved templates, validated modules,
   golden files, locked migrations). Extends
   `engineering-vault/compliance/do-not-modify.md` for this app.
9. Areas known to be fragile or high-blast-radius, so research weights
   regression risk there.
10. Accessibility target (default WCAG 2.2 AA — confirm or override).
11. Fields that must never be logged (PII/PHI, secrets).

## Output preferences
12. Voice for changelog and user-facing copy — one example sentence.
13. Who reviews each gate (role or name).

---

When answered, write the results into `_config/project-config.md`, replacing the
placeholders. Re-run only when the application's system-level configuration
changes, not per change request.
