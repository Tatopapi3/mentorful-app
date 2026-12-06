# Mentorful app

The Mentorful web app: a Learning and Leadership Operating System that builds teacher
collective efficacy through structured peer cycles and a Culture Scan survey. This repository
was worked on by Nicholas Kurian and a Pursuit capstone team. It is a
monorepo, and the app itself lives in [`apps/web`](apps/web).

A separate repository, `mentorful-engine`, holds the capstone team's peer-matching and
mentoring engine.

> **Demo and pilot warning.** The deployed app is intentionally open for demos: `/report` is
> public and shows synthetic data, and `/survey` accepts anonymous submissions. Several
> values are hard-coded to keep the demo working. **None of this is safe for a real school's
> data.** Read [`apps/web/CLAUDE.md`](apps/web/CLAUDE.md) ("Demo/pilot open access" and
> "Pre-pilot gate") and finish that checklist before any real data goes in.

## What is in here

| Path | What it is |
|---|---|
| `apps/web` | Next.js 16 (App Router) + React 19 + TypeScript app. Routes: `/` (landing), `/login`, `/dashboard`, `/admin`, `/survey` (Culture Scan), `/report` |
| `apps/web/db`, `apps/web/scripts` | Database dump (synthetic demo data) and numbered SQL migrations |
| `docs/PRODUCT_SPEC.md` | Phase 1 product spec: roles, philosophy, cycle design |
| `docs/ACCEPTANCE_TESTS.md` | Acceptance tests for the MVP |
| `tasks/` | The original bootstrap task breakdown |

Product principles from the spec: developmental rather than evaluative, no scoring, rubrics
or ratings, and the collaboration cycle (not the dashboard) is the engine.

## Run it locally

```bash
cd apps/web
npm install
npm run dev        # http://localhost:3000
```

Create `apps/web/.env.local` with your own values for:

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your Supabase project |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only key. Never expose to the client |
| `DATABASE_URL` | Direct Postgres connection, used only by `apps/web/scripts/restore-handoff.sh` to restore the database dump |
| `NEXT_PUBLIC_CULTURE_SCAN_SURVEY_ID`, `NEXT_PUBLIC_CULTURE_SCAN_SCHOOL_ID` | Which survey and school the public `/survey` page serves |

The database schema and its synthetic demo data are in `apps/web/db/mentorful_handoff.sql`;
`apps/web/scripts/restore-handoff.sh` restores it. The numbered SQL files in `apps/web/scripts`
are changes that were applied to that schema over time (for example `003_demo_open_access.sql`).

## Useful commands (run in `apps/web`)

| Command | What it does |
|---|---|
| `npm run dev`, `npm run build`, `npm start` | Develop, build and serve |
| `npm test` | Vitest |
| `npm run lint` | ESLint |
| `npm run items`, `items:dry`, `items:verify` | Seed or verify the Culture Scan question set |
| `npm run synthetic`, `synthetic:dry`, `synthetic:stats`, `synthetic:clean` | Create, preview, summarize or remove the 50 synthetic survey respondents |
