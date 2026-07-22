# Project config — new-saas-app

> Status: **CONFIRMED (v1 setup) — 2026-05-30** with Steven. Values marked ✅ are
> confirmed defaults drawn from `engineering-vault/`. Items marked **⚠ VERIFY** are
> live action items that gate connecting real Jira (they do not block design/spec work).
> Edit freely; every stage in this workspace reads this file.

## Product identity
- **Name:** Sprint Digest  *(working name — rename if you prefer, e.g. "Standup Studio")*
- **What it does / for whom:** A daily web dashboard for software teams that pulls the
  active Jira sprint, summarizes what changed since yesterday, flags stale and blocked
  tickets, and drafts standup notes — replacing the manual morning board scan.
  Audience: the scrum team (engineers, PM, scrum master).
- **Standup-note generation:** ✅ **LLM-assisted via the Anthropic (Claude) API.** The
  digest's structured signals (changes since yesterday, blocked, stale, in-progress) are
  composed into a prompt and Claude drafts the narrative standup notes. See ⚠ VERIFY (1).
- **Regulated context:** Internal developer-productivity tool. It processes Jira
  project-management data (ticket keys, summaries, statuses, assignees, timestamps) —
  not PHI and not MLR-controlled promotional content; on its face it is not a
  validated / GxP system. Two items to verify before connecting real Jira:
  - **⚠ VERIFY (1) — AI-tooling approval & data retention [ACTIVE]:** the standup-draft
    step sends ticket text to the Anthropic API. Per the factory README, confirm
    IT / security / compliance approval for that use and verify the API plan's
    data-retention / zero-data-retention posture *before connecting real Jira.* The build
    will isolate this behind a single integration boundary (`src/integrations/llm/**`) and
    a feature flag so it can be disabled without touching the rest of the app.
  - **⚠ VERIFY (2) — ticket free-text:** confirm that Jira ticket
    summaries / descriptions / comments at your org never contain PHI or other regulated
    data. If they could, that text must stay in the system of record and must not be
    sent to any LLM. (regulated-environment-rules.md §1.2, §2.4)

## Stack
- **Runtime / Node version:** ✅ Node.js 22 LTS (per `stack/target-spec.md`)
- **Package manager:** ✅ pnpm 9
- **Framework(s):** ✅ Next.js 15 App Router (React 19) for the UI. API via Next.js
  route handlers backed by services + repositories (per backend conventions).
  *Research (stage 01) to confirm whether a separate Fastify service is warranted — for
  this scope it likely is not; backend-conventions examples use Next.js route handlers.*
- **Database:** ✅ PostgreSQL 16+ with Prisma 5. Stores a daily sprint **snapshot** per
  board (this is what enables the "since yesterday" diff) plus digest history.
- **Background jobs:** ✅ BullMQ + Redis — **warranted here**: a scheduled daily sprint
  pull is the textbook "on a schedule" case (backend-conventions §7).
- **External integrations:** ✅ **Jira** (Atlassian Cloud REST/Agile API) as the source
  of sprint data; ✅ **Anthropic (Claude) API** for standup-note drafting. Both isolated
  behind dedicated adapters (`src/integrations/jira/**`, `src/integrations/llm/**`).
- **Email:** Resend — **optional**, only if a daily emailed digest is wanted; not in v1
  core unless requested.
- **Hosting target:** Default is Vercel + managed Postgres (Neon / Supabase / Railway) +
  Upstash Redis. **⚠ VERIFY:** regulated orgs often require internal or vendor-approved
  infrastructure instead (`stack/target-spec.md` §2). Final hosting is a Research /
  Package decision; flagged here so it is not silently assumed.
- **Tenancy:** ✅ **Single-tenant (v1).** One Atlassian org; users sign in and the app
  scopes views by team / board *within* that org.
- **Tenant identification & isolation mechanism:** Per-user authentication (Auth.js).
  Team / board is a **UI scoping concept, not a security boundary**. Note for builders:
  even single-tenant, queries are still scoped by the owning user / board where data is
  user-specific, and Jira/LLM credentials are per-user secrets (see "Never log").

## Conventions
- **Backend service path example:** `src/services/sprint-digest/generate-digest.ts`
  (logic) · `src/repositories/snapshot/snapshot.repository.ts` (DB I/O) ·
  `src/app/api/digests/[boardId]/route.ts` (route)
- **Frontend component path example:** `src/app/(app)/digests/_components/DigestSummary.tsx`
- **Naming example (service / route / component):** service `generate-digest.ts`
  (kebab-case) · route handler `src/app/api/digests/route.ts` · component
  `DigestSummary.tsx` (PascalCase) — general-conventions §1
- **Where business logic lives vs. I/O glue:** Business logic in services
  (`src/services/**`); database I/O in repositories (`src/repositories/**`); routes and
  components only validate input, call exactly one service, and map the result —
  backend-conventions §1.

## Compliance posture
- **Do-not-modify (extends the vault list):** Greenfield — no app-specific entries yet.
  **Register these in `compliance/do-not-modify.md` as they are first created** (with
  reviewer approval, per that file's §9): `prisma/migrations/*/migration.sql`
  (append-only — already a standing rule), the audit-write module `src/services/audit/**`,
  auth core `src/lib/auth/**`, the **Jira integration adapter `src/integrations/jira/**`**,
  and the **LLM integration adapter `src/integrations/llm/**`** (both talk to external
  systems — do-not-modify.md §6).
- **Accessibility target:** ✅ WCAG 2.2 AA
- **Never log:** Secrets — `jiraApiToken`, Jira OAuth `accessToken` / `refreshToken`,
  `anthropicApiKey`, `DATABASE_URL`, session tokens. Also redact ticket free-text from
  logs as a precaution — `*.summary`, `*.description`, `*.comment` — and prefer assignee
  IDs over `assigneeEmail`. (general-conventions §6; backend-conventions §9;
  regulated-environment-rules.md §2.2)

## Output preferences
- **Docs / UI voice (example sentence):** Professional, clear, concise, and constructive.
  e.g. *"Your sprint moved 4 tickets to Done since yesterday; 2 are blocked and need attention."*
- **Gate reviewers:** Gate 1 · Gate 2 · Gate 3 · Gate 4 — **Steven (you)** for now;
  revisit before Gate 3 if a teammate (scrum master / tech lead) should co-review.

---
*Setup confirmed 2026-05-30. Proceeding to stage 01 (research) → stage 02 (story),
stopping at Gate 1 for story approval.*
