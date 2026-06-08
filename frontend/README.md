# Document Copilot — Frontend

React SPA (Vite + TypeScript) for the Document Copilot chat interface.

## Stack

- **React 18** + **TypeScript** (strict)
- **Vite** for bundling and dev server
- **Tailwind CSS** for styling
- **shadcn/ui** for UI primitives
- **React Router** for client-side routing
- **Supabase JS** for authentication
- **pnpm** as package manager

## Setup

```bash
cp .env.example .env
```

Required env vars (see `src/lib/env.ts`):

| Variable | Description |
| --- | --- |
| `VITE_API_BASE_URL` | Backend FastAPI URL (e.g. `http://localhost:8000`) |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon public key |

```bash
pnpm install
pnpm dev
```

## Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Start Vite dev server with HMR |
| `pnpm build` | Type-check + production build |
| `pnpm lint` | ESLint |
| `pnpm preview` | Preview the production build locally |

## Project structure

```text
src/
├── components/         # App components; shadcn primitives under components/ui/
│   └── chat/           # Chat-specific components (messages, citations, sidebar)
├── contexts/           # React context definitions
├── hooks/              # Custom hooks
├── lib/                # Framework-agnostic helpers (http, api, auth, env, format)
├── pages/              # Route-level components
│   └── chat/           # Chat thread and empty-state pages
├── App.tsx             # Router
├── main.tsx
└── index.css           # Tailwind directives + global theme tokens
```

## Architecture notes

- All HTTP calls go through `src/lib/api.ts` — never call `fetch` directly in components. The `api` singleton handles base URL, JSON serialization, Supabase bearer tokens, and typed `ApiError`s.
- All env reads go through `src/lib/env.ts`, which validates required variables at boot.
- Routing uses React Router v6. Auth is enforced by `ProtectedRoute`; unauthenticated users are redirected to `/login`.
- The chat interface streams responses from the backend over SSE. `useChatTransport.ts` owns the transport layer.
