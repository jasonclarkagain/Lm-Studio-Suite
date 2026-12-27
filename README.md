# Lm-Studio-Suite

A Replit-built dashboard for a locally running LM Studio server. The `lm-studio-dashboard` web artifact is a React app with Dashboard, Models, Chat, and Settings pages that talks to LM Studio's OpenAI-compatible local API (`@/lib/lm-studio`), including streaming chat completions and a connection-status indicator. The bundled api-server artifact exposes only a health-check route.

## What's inside

- `artifacts/lm-studio-dashboard/` — React + Vite + Tailwind app (wouter routing, React Query, shadcn/ui). Pages: Dashboard, Models, Chat (streaming chat UI), Settings; libs: `lm-studio.ts` (server URL, model fetch, chat streaming), `connection.tsx` (connectivity context).
- `artifacts/api-server/` — Express 5 + TypeScript scaffold with health route only.
- Replit workspace config (`.replit`, `.npmrc`, `.replitignore`); artifact serves at path `/lm-studio` on port 20545.

## Run

- Frontend: `pnpm --filter @workspace/lm-studio-dashboard run dev`. Requires LM Studio running locally with its server enabled.
- API: `pnpm --filter @workspace/api-server run dev`.

**Status:** Partially built — the dashboard UI and LM Studio client are implemented; the api-server is still an unfilled template.
