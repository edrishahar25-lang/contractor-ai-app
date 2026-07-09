# AGENTS.md

## Cursor Cloud specific instructions

**Product:** "Contractor AI Pro" — a Hebrew, right-to-left (RTL) construction quote/estimate PWA for
contractors. React 18 + TypeScript + Vite frontend with an optional Express backend. See
`SYSTEM_OVERVIEW.md` (Hebrew) for the full feature/route map.

### Services

| Service | Command | Port | Notes |
|---------|---------|------|-------|
| Frontend (Vite) | `npm run dev` | 5173 | Fully functional standalone; all data persists in `localStorage`. |
| Backend (Express) | `npm run dev:server` | 3001 | Optional. Serves `/api/*` (AI + Postgres persistence). |
| Both together | `npm run dev:all` | 5173 + 3001 | `concurrently` runs FE + BE. Vite proxies `/api` → `localhost:3001`. |

- Standard scripts live in `package.json`. Lint/type-check = `npx tsc --noEmit` (there is **no** dedicated
  `lint` script). Tests = `npm test` (Vitest). Production build = `npm run build`.

### Non-obvious gotchas

- **The core product needs no backend, DB, or API keys.** The whole quote flow (dashboard → new project
  wizard → estimate) runs client-side; the pricing engine is `src/lib/pricingEngine.ts` and state lives in
  `localStorage`. You can develop/test the main flow by running only `npm run dev`.
- **Optional secrets** (set via Secrets panel, not required to run):
  - `ANTHROPIC_API_KEY` — enables AI features (blueprint/photo/voice analysis, AI estimate under `/api/*`).
    Without it, `GET /api/health` returns `aiReady:false` and AI endpoints return an error; the rest works.
  - `DATABASE_URL` — Postgres connection for server-side persistence. Without it the server logs
    "persistence disabled" and still boots fine.
- **Creating a project requires company settings first.** The wizard (`/project/new`) redirects to
  `/settings` until company name + phone + tax id are filled (`isCompanyConfigured`).
- **The wizard autosaves a draft** to `localStorage` key `cap_v2_wizard_draft` every 500ms and reloads it on
  mount. A stale draft persists across sessions — clear `localStorage` (or the key) to start fresh.
- **RTL button positions are flipped:** in the wizard nav bar, "הבא" (Next) is on the **left** and "הקודם"
  (Previous) is on the **right**. It's easy to click the wrong one when automating.
- **Do not seed Zustand stores via raw `localStorage.setItem`.** Stores use `zustand/persist`, which wraps
  values as `{"state":{...},"version":N}`. Writing a bare object corrupts the store and blanks the app.
- The `npm warn config production` message on every npm command is harmless — it comes from `.npmrc`
  (`production=false`).
