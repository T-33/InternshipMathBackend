# CLAUDE.md

Guidelines for Claude Code when working in this repository.

## Project overview

A backend for a math testing website (university project). Admins author tests containing multiple-choice and open-response questions with LaTeX math and optional images. Students take timed tests; MC questions are auto-graded; open-response questions are graded manually by admins.

## Tech stack

- **Python 3.11+**, **FastAPI** (async)
- **PostgreSQL 16** via **SQLAlchemy 2.0 async** + **Alembic**
- **Pydantic v2** for schemas and settings
- **python-jose** (JWT) + **passlib[bcrypt]** (password hashing)
- **pytest** + **httpx.AsyncClient** for tests
- **Uvicorn** (dev) / **Gunicorn + Uvicorn workers** (prod)
- **Docker** + **docker-compose** for local dev and VPS deployment

## Architectural rules

- Single FastAPI monolith. No microservices.
- Layered structure: `routers → services → repositories → models`.
  - **Routers** handle HTTP only: parse input, call services, return responses. No business logic, no DB queries.
  - **Services** contain business logic (grading, time checks, scoring). No HTTP concerns.
  - **Repositories** own all SQLAlchemy queries. Services call repositories, never the session directly for queries.
  - **Models** are SQLAlchemy ORM classes only.
- **Pydantic schemas** live in `app/schemas/` and are distinct from ORM models. Never return ORM objects directly from routers.
- Authentication is stateless JWT (access token only for MVP).
- LaTeX is stored as raw strings — no server-side parsing or rendering. Frontend renders with KaTeX/MathJax.
- Images are stored on a mounted Docker volume under `uploads/` and served as static files.

## Security rules

- **Never** expose `choices.is_correct` to students. Use a separate sanitized schema for the student-facing test view.
- **Never** log passwords, JWT secrets, or full JWT tokens.
- Password hashing is bcrypt via passlib. No plain-text passwords anywhere, including tests.
- Role checks go through FastAPI dependencies (`require_admin`, `require_student`) — never check `current_user.role` ad-hoc inside route bodies.
- Validate uploaded image MIME type and size at the upload endpoint. Reject anything that isn't a real image.
- Secrets come from environment variables via `pydantic-settings`. Never commit `.env`; commit `.env.example` only.

## Time limit enforcement

- `test_attempts.expires_at` is the single source of truth — set by the server on attempt creation as `now + time_limit_minutes`.
- Every mutation on an attempt (answer save, submit) must verify `now < expires_at` before applying changes.
- Submitting after expiry must auto-finalize whatever was saved instead of accepting new data.

## Coding conventions

- Async everywhere on the request path. No sync DB calls in route handlers.
- Type-annotate every function signature. Return types included.
- File and module names are `snake_case`; classes are `PascalCase`; constants are `UPPER_SNAKE`.
- Keep route handlers small (typically under ~20 lines). Push logic into services.
- Prefer explicit imports over wildcard imports.
- One SQLAlchemy model per file is fine but not required; group related models together.
- Database column names are `snake_case`. Foreign keys are named `<table>_id`.
- All timestamps stored as `TIMESTAMPTZ` in UTC. Never store naive datetimes.

## Database & migrations

- Schema changes go through Alembic. Never edit existing migration files after they've been applied to a shared environment.
- Generate migrations with `alembic revision --autogenerate -m "..."` and **review the output** before committing — autogenerate misses things like enum changes and column renames.
- Migrations run via the API container's entrypoint (`alembic upgrade head`) before the app starts.

## Testing rules

- Integration tests run against a real disposable Postgres (test database), not mocks or SQLite.
- Each test uses a transactional rollback fixture so tests don't leak state.
- Cover the high-risk paths first: auth flow, attempt-expiry rejection, grading math, role-based access control.
- A test that asserts a student cannot see `is_correct` is non-negotiable — add and keep it.

## What's out of scope (do not build unless asked)

- OAuth, refresh tokens, password reset flows
- Question types beyond multiple choice and open response
- SymPy-based symbolic answer checking
- Randomization, question banks, anti-cheating
- Email/notifications, background workers beyond what's specified
- Analytics beyond per-student scoring
- LMS integrations

## When in doubt

- Prefer the simpler implementation that solves the stated requirement. This is a university project — clarity and correctness beat cleverness.
- Don't introduce new dependencies without a clear reason. Check `pyproject.toml` first.
- Don't add abstractions for hypothetical future requirements. Three similar lines beat a premature abstraction.
- If a task isn't covered by `IMPLEMENTATION.md` or `TECHNICAL_REQUIREMENTS.md`, ask before going wide.
