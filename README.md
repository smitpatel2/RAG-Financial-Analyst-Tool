# Document Copilot

An AI-powered chat interface for querying a corpus of SEC filings. Analysts ask questions in plain English and get sourced, citable answers grounded in retrieved filing passages — no fabricated claims, every fact traceable to a document chunk.

## Stack

| Layer | Choice |
| --- | --- |
| Backend | Python 3.12 + FastAPI |
| Frontend | Vite + React SPA + TypeScript |
| Database | Supabase Postgres (users, chats, documents, chunks) |
| Migrations | SQLAlchemy models + Alembic |
| Retrieval | Supabase `pgvector` (semantic) + Postgres full-text search, fused with RRF |
| Auth | Supabase Auth (email) |
| Hosting | Railway |
| LLM + embeddings | OpenAI (`gpt-4.1`, `text-embedding-3-small`) |

## Repo layout

```text
document-copilot/
├── README.md
├── backend/            # FastAPI service
├── frontend/           # React SPA (Vite)
├── docs/               # Architecture notes and design decisions
└── data/               # Local corpus download script (payloads gitignored)
```

## Prerequisites

| Tool | Version | Install |
| --- | --- | --- |
| Python | 3.12+ | python.org or OS package manager |
| [uv](https://docs.astral.sh/uv/) | latest | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| Node.js | 20+ LTS | nodejs.org |
| pnpm | latest | `corepack enable && corepack prepare pnpm@latest --activate` |

You'll also need a [Supabase](https://supabase.com) project and an [OpenAI API key](https://platform.openai.com/api-keys).

## Local setup

**Backend:**

```bash
cd backend
cp .env.example .env
# Fill in SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY, DATABASE_URL, OPENAI_API_KEY
uv sync
uv run alembic upgrade head
uv run uvicorn app.main:app --reload
```

API available at `http://localhost:8000`. Interactive docs at `/docs`.

**Frontend** (separate terminal):

```bash
cd frontend
cp .env.example .env
# Fill in VITE_API_BASE_URL, VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY
pnpm install
pnpm dev
```

Open the Vite dev URL (default `http://localhost:5173`).

## Corpus ingestion

Download a sample SEC EDGAR corpus (10-K filings for major tickers):

```bash
uv run data/download.py        # download filings to data/downloads/
uv run data/convert_to_markdown.py
cd backend
uv sync --extra ingest
uv run python -m ingest.load_source_documents   # load metadata into Supabase
uv run python -m ingest.chunk_and_embed --all   # chunk + embed + store
```

Re-run `load_source_documents` and `chunk_and_embed --all` to update an existing corpus. Use `--accession <number> --force` to force-refresh a single filing.

## Checks

```bash
# Backend
cd backend
uv run pytest -m "not integration"
uv run ruff check .
uv run python scripts/smoke_retrieval.py
uv run python -u scripts/smoke_assistant.py

# Frontend
cd frontend
pnpm lint
pnpm build
```

## Environment variables

See `backend/.env.example` for the full list with inline documentation. All backend config flows through `app/config.py`; all frontend config flows through `src/lib/env.ts`. Neither reads `os.getenv` / `import.meta.env` directly in app code.
