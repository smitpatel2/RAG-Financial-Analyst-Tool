# Document Copilot — Backend

FastAPI service for Document Copilot. Python 3.12+, managed with [uv](https://docs.astral.sh/uv/).

## Setup

```bash
cd backend
cp .env.example .env   # fill in Supabase, Postgres, and OpenAI values
uv sync
uv run alembic upgrade head
```

## Run

```bash
uv run uvicorn app.main:app --reload
```

- API: `http://127.0.0.1:8000`
- Health: `http://127.0.0.1:8000/health`
- Interactive docs: `http://127.0.0.1:8000/docs`

## Day-to-day

| Task | Command |
| --- | --- |
| Install / update deps | `uv sync` |
| Install ingestion extras | `uv sync --extra ingest` |
| Add a dependency | `uv add <package>` |
| Lint | `uv run ruff check .` |
| Run tests | `uv run pytest` |
| Run fast tests only | `uv run pytest -m "not integration"` |
| Apply migrations | `uv run alembic upgrade head` |
| New migration | `uv run alembic revision --autogenerate -m "description"` |

## Project layout

```text
backend/
├── alembic/
│   ├── env.py           # Imports SQLAlchemy metadata for autogenerate
│   └── versions/        # Migration files
├── alembic.ini
├── app/
│   ├── main.py          # FastAPI entrypoint
│   ├── config.py        # Pydantic settings — single source of truth for env
│   ├── api/             # FastAPI routers (chat, auth)
│   ├── auth/            # Supabase JWT verification + current user dependency
│   ├── chat/            # Turn orchestration, SSE streaming, message persistence
│   ├── assistant/       # PydanticAI agent, deps, outputs, system prompt
│   ├── retrieval/       # Hybrid search: pgvector + FTS + RRF fusion
│   ├── grounding/       # Citation validation
│   └── database/        # SQLAlchemy models, Supabase client wrapper, query helpers
├── ingest/              # Ingestion scripts (chunking, embedding, Supabase writes)
├── tests/
└── pyproject.toml
```

## Configuration

All configuration flows through `app/config.py` (Pydantic settings). Never call `os.getenv` in app code. Set environment variables in `.env` — see `.env.example` for the full reference with comments.

## Database migrations

Alembic is the source of truth for schema. Do not modify tables manually in the Supabase dashboard.

1. Edit SQLAlchemy models in `app/database/models/`
2. Generate: `uv run alembic revision --autogenerate -m "description"`
3. Review the generated file in `alembic/versions/`
4. Apply: `uv run alembic upgrade head`

Use the direct Postgres connection URL (not the Supabase transaction pooler) for migrations.

## Tests

- Unit tests: `uv run pytest -m "not integration"` — no network, no DB required
- Integration tests: `uv run pytest -m integration` — requires live Supabase and OpenAI credentials
- Smoke scripts: `scripts/smoke_retrieval.py`, `scripts/smoke_assistant.py`
