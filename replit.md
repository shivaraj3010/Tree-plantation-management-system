# Tree Plantation Management System

A centralized digital platform for managing tree plantation campaigns — from planning and planting to maintenance, growth monitoring, and impact reporting.

## Run & Operate

- `pnpm --filter @workspace/tree-plantation run dev` — run the frontend (port 22903, served at `/`)
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, served at `/api`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Tailwind CSS, Recharts, Wouter, TanStack Query
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — single source of truth for all API contracts
- `lib/db/src/schema/` — Drizzle table schemas (users, locations, trees, growth, maintenance, volunteers, notifications, feedback)
- `artifacts/api-server/src/routes/` — Express route handlers (dashboard, users, locations, trees, growth, maintenance, volunteers, reports, notifications, feedback)
- `artifacts/tree-plantation/src/pages/` — React pages for every module
- `artifacts/tree-plantation/src/components/` — Shared UI components and layout

## Architecture decisions

- OpenAPI-first: all types flow from `lib/api-spec/openapi.yaml` → codegen → typed hooks & Zod validators
- Password field is stored but never returned in API responses (stripped in all user route handlers)
- Maintenance tasks are auto-marked overdue at query time when `scheduledDate < today`
- Survival rate counts both "healthy" and "replaced" trees as survivors

## Product

- **Dashboard** — live stats: total trees, survival rate, active locations, pending maintenance, monthly trend chart, species breakdown, health status bars
- **Trees** — searchable/filterable plantation records with add/edit/delete
- **Tree Detail** — growth history timeline + maintenance history tabs
- **Locations** — zone cards with tree counts; location detail with tree list
- **Growth Monitoring** — inspection log records with health condition tracking
- **Maintenance** — task board by status (overdue/pending/completed); mark complete
- **Volunteers** — roster with performance stats; add/edit/deactivate
- **Reports** — tabbed: Plantation Summary, By Location, Survival Rate, Maintenance
- **Notifications** — bell with unread count; mark read/all-read
- **Feedback** — submit/view/respond to reports of damaged trees, suggestions, complaints
- **Users & Roles** — user management with role badges (admin/staff/volunteer/user)

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- After any change to `lib/api-spec/openapi.yaml`, run codegen before touching frontend code
- Do not use `pnpm dev` at workspace root — run via workflows or `pnpm --filter`
- Verify with `pnpm --filter @workspace/<slug> run typecheck` not `build` (build needs workflow-provided PORT/BASE_PATH)

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
