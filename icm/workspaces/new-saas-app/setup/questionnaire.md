# Setup — new-saas-app

Answer all of these in one pass. They configure the **factory** for this
workspace, not any single feature. Your answers populate
`_config/project-config.md`, which every run then reads. Keep answers concrete:
where a question asks for a convention, give a short real example rather than a
description.

This workspace is greenfield. Where you have no preference, say "use the default
stack" and the factory will fall back to `engineering-vault/stack/target-spec.md`.

## Product identity
1. Working name of the application.
2. One sentence: what it does and for whom.
3. Is this a regulated / life-sciences context? If so, which regimes apply at a
   high level (e.g. handles PHI, subject to MLR review, validated-system
   expectations)? If unsure, say so — the factory will flag for stakeholder
   verification rather than assume.

## Stack
4. Confirm the default stack, or state deviations (runtime/Node version, package
   manager, framework(s), database, hosting target). Default lives in
   `engineering-vault/stack/target-spec.md`.
5. Multi-tenant or single-tenant? If multi-tenant, how is a tenant identified
   and isolated (one line on the intended mechanism)?

## Conventions (give a concrete example for each)
6. Repository / folder layout you want generated code to follow — one short
   example path for a backend service and one for a frontend component.
7. Naming convention example (e.g. how a service file, a route, and a React
   component should be named).
8. Where business logic lives vs. where I/O and framework glue live — one line.

## Compliance posture
9. List anything that must be treated as `do-not-modify` from day one (approved
   templates, validated modules, golden files). These extend
   `engineering-vault/compliance/do-not-modify.md` for this app.
10. Accessibility target (default is WCAG 2.2 AA — confirm or override).
11. What must never be logged (PII/PHI fields, secrets)? List the field names.

## Output preferences
12. Tone for user-facing docs and UI copy (one example sentence in the voice you
    want).
13. Who reviews each gate (role or name), so the pipeline knows who approval is
    routed to.

---

When answered, write the results into `_config/project-config.md`, replacing the
placeholders there. Re-run this questionnaire only when the system-level
configuration changes — not per feature.
