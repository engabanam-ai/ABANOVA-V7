# ABANOVA V7 — Phase 1 Foundation (Work in Progress)

This is a separate V7 working copy derived from the supplied ABANOVA V6 archive. The original V6 ZIP is not modified.

## Approved direction
- Visual identity: Minimal Professional; light-first, with optional dark mode.
- Completion target: Complete Platform.
- Backend: Supabase (approved; not connected to a live project yet).
- NOVA: provider-adapter architecture (approved; no provider credentials or live AI endpoint included).
- Languages planned: English, Arabic, French, Japanese. Translation coverage is not yet complete.

## Phase 1 work completed
- Created an independent V7 copy and preserved the supplied V6 archive unchanged.
- Added a V7 minimal visual foundation layer.
- Repaired the empty shared subpage runtime for mobile navigation and theme preference behavior.
- Moved V6-added navigation links inside the primary navigation container.
- Removed direct publication of the personal email address from the V7 public pages.
- Corrected the Egypt Historical Landmarks demo URL to the URL supplied in the profile data file.
- Added Supabase and NOVA adapter scaffolding with no client-side secrets.
- Added a draft database schema with per-user Row Level Security policies.

## Run locally
From this directory run `python -m http.server 8000`, then open `http://localhost:8000`.

## Supabase setup status
The SQL schema is a starting migration only. Create a Supabase project, review and apply `supabase/migrations/001_initial_schema.sql`, configure Auth redirect URLs and Storage buckets, then add only the public project URL and anon key to local configuration. Never put a service-role key in browser code.

## NOVA status
`js/nova/provider-adapter.js` defines a provider interface. A real provider must be called through a server-side Edge Function or trusted backend proxy. The browser adapter intentionally remains disabled until that endpoint is configured.

## Verification boundary
Phase 1 includes static checks and structural repairs. It does not claim that Supabase auth, cloud sync, Admin authorization, NOVA General AI, or end-to-end browser behavior is live or production-ready. See `docs/V7_PHASE1_AUDIT.md` and `docs/V7_PHASE1_PLAN.md`.
