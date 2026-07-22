# Project config — feature-update

> Populated once by `setup/questionnaire.md`. Replace every `<…>` placeholder.
> Describes the EXISTING application whose features this workspace changes. Every
> stage reads this file. Keep it true to the current codebase.

## The existing application
- **Name:** <app name>
- **What it does:** <one sentence>
- **Regulated context:** <PHI / MLR / validated system — or "none known">
- **How code reaches research each run:** <pasted files | uploaded directories | description>

## Existing stack and structure (as-is)
- **Runtime / Node version:** <…>
- **Package manager:** <…>
- **Framework(s):** <…>
- **Database:** <…>
- **Hosting:** <…>
- **Tenancy:** <multi | single>; **isolation lives in:** <module/file>
- **Naming convention (service / route / component):** <real examples>
- **Test layout & command:** <where tests live; how they run>

## Compliance and regression posture
- **Do-not-modify (extends the vault list):** <approved templates, validated modules, golden files, locked migrations>
- **Known-fragile / high-blast-radius areas:** <list — research weights regression risk here>
- **Accessibility target:** WCAG 2.2 AA <or override>
- **Never log:** <field names>

## Output preferences
- **Changelog / UI voice (example sentence):** <…>
- **Gate reviewers:** change-spec gate <who> · validate gate <who>
