# Setup — new-saas-feature

Answer all of these in one pass. They configure the **factory** for this
workspace against the existing application you are adding features to — not any
single feature. Answers populate `_config/project-config.md`. Keep answers
concrete: where a question asks about a convention, cite a real file or give a
real example rather than describing it.

## The existing application
1. Application name and one sentence on what it does.
2. Regulated / life-sciences context? Which regimes apply at a high level (PHI,
   MLR, validated systems)? If unsure, say so — the factory flags rather than
   assumes.
3. How will relevant code reach the research stage each run — pasted files,
   uploaded directories, or a description? (Research never invents paths; it
   works from what you provide.)

## Existing stack and structure (cite real examples)
4. Runtime/Node version, package manager, framework(s), database, hosting — as
   they actually are today (not aspirational).
5. Multi-tenant or single-tenant? How is a tenant identified and isolated in the
   current code? Name the file or module where that pattern lives.
6. One real backend feature path and one real frontend feature path that new
   work should pattern-match against.
7. Naming and folder conventions already in use — one concrete example each for a
   service, a route, and a component.

## Compliance posture
8. Everything in this app that is `do-not-modify` (approved templates, validated
   modules, golden files, locked migrations). Extends
   `engineering-vault/compliance/do-not-modify.md` for this app.
9. Accessibility target (default WCAG 2.2 AA — confirm or override).
10. Fields that must never be logged (PII/PHI, secrets) — list the names.

## Output preferences
11. Voice for user-facing docs/UI copy — one example sentence.
12. Who reviews each gate (role or name).

---

When answered, write the results into `_config/project-config.md`, replacing the
placeholders. Re-run only when the application's system-level configuration
changes, not per feature.
