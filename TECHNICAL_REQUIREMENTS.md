# Technical Requirements

Backend for a math testing website. Scope is bounded to an MVP suitable for a university project, deployed to a single VPS.

## 1. Functional requirements

### 1.1 Actors

- **Admin** — authors tests, grades open-response answers, views all attempts.
- **Student** — takes published tests, views own attempts and grades.

### 1.2 Authentication

- Email + password registration.
- JWT-based login. Access token only in MVP (no refresh tokens).
- `GET /auth/me` returns the current user.
- The first admin is seeded by an Alembic data migration or a one-shot CLI command. Self-registration is for students only.

### 1.3 Test authoring (admin)

- Create, list, read, update, and delete tests.
- Add, update, reorder, and delete questions on a test.
- Two question types: `multiple_choice` (single correct answer) and `open_response`.
- LaTeX content allowed in question prompts and choice text. Stored as raw strings.
- Optional image attachment per question (uploaded via multipart form).
- Publish a test: flips `is_published = true` and locks structural edits (no add/remove/edit of questions or choices after publish).
- Set a time limit in minutes per test.

### 1.4 Test taking (student)

- List published tests.
- View a test in sanitized form (no `is_correct` flag on choices).
- Start an attempt: server stamps `expires_at`.
- Save or update answers individually (autosave-friendly).
- Submit the attempt to finalize.
- After expiry: writes are rejected; submit auto-finalizes whatever was saved.

### 1.5 Grading

- Multiple-choice questions are auto-graded on submit: full points for the correct choice, zero otherwise.
- Open-response questions remain ungraded (`points_awarded = null`) until an admin grades them.
- Admin can set `points_awarded` and optional `feedback` per answer.
- An attempt transitions to `graded` and gets `total_score = sum(points_awarded)` when no answers have null points.

### 1.6 Results visibility

- A student can see their own attempts and total score (once graded).
- An admin can see all attempts for tests they own.

## 2. Non-functional requirements

- **Performance**: handle ~50 concurrent students on a single small VPS. No special tuning required.
- **Availability**: best-effort. Acceptable to be down briefly during deploys.
- **Security**:
  - Passwords hashed with bcrypt (cost factor ≥ 12).
  - JWTs signed with HS256 using a secret from env.
  - `choices.is_correct` never serialized in student-facing responses.
  - File uploads validated by MIME type and size (max 5 MB per image; allowed types: `image/png`, `image/jpeg`, `image/webp`).
- **Observability**: structured request logs (method, path, status, duration, user id) via FastAPI middleware. No external APM.
- **Backups**: daily `pg_dump` cron on the host, retained 7 days.

## 3. Tech stack

- Python 3.11+
- FastAPI (async)
- SQLAlchemy 2.0 (async) with `asyncpg` driver
- PostgreSQL 16
- Alembic
- Pydantic v2 + pydantic-settings
- python-jose, passlib[bcrypt]
- pytest, pytest-asyncio, httpx
- Uvicorn (dev), Gunicorn + Uvicorn workers (prod)
- Docker, docker-compose
- nginx (prod reverse proxy + TLS via certbot)

## 4. Data model

All timestamps are `TIMESTAMPTZ` in UTC.

### users
| Column | Type | Notes |
|---|---|---|
| id | bigserial PK | |
| email | text unique not null | indexed |
| password_hash | text not null | bcrypt |
| role | enum(`admin`, `student`) not null | |
| created_at | timestamptz not null default now() | |

### tests
| Column | Type | Notes |
|---|---|---|
| id | bigserial PK | |
| title | text not null | |
| description | text | |
| created_by | bigint FK users.id not null | |
| time_limit_minutes | int not null | > 0 |
| is_published | bool not null default false | |
| created_at | timestamptz not null default now() | |
| updated_at | timestamptz not null default now() | |

### questions
| Column | Type | Notes |
|---|---|---|
| id | bigserial PK | |
| test_id | bigint FK tests.id not null on delete cascade | |
| order_index | int not null | unique per test |
| type | enum(`multiple_choice`, `open_response`) not null | |
| prompt_latex | text not null | |
| image_path | text | nullable; relative to uploads dir |
| points | int not null | > 0 |

Unique index: `(test_id, order_index)`.

### choices
| Column | Type | Notes |
|---|---|---|
| id | bigserial PK | |
| question_id | bigint FK questions.id not null on delete cascade | |
| content_latex | text not null | |
| is_correct | bool not null default false | never exposed to students |
| order_index | int not null | unique per question |

Only present for `multiple_choice` questions. Application invariant: exactly one choice per MC question has `is_correct = true`.

### test_attempts
| Column | Type | Notes |
|---|---|---|
| id | bigserial PK | |
| test_id | bigint FK tests.id not null | |
| student_id | bigint FK users.id not null | |
| started_at | timestamptz not null default now() | |
| expires_at | timestamptz not null | started_at + time_limit_minutes |
| submitted_at | timestamptz | nullable |
| status | enum(`in_progress`, `submitted`, `graded`) not null | |
| total_score | int | nullable until graded |

Index: `(student_id, test_id)`.

### answers
| Column | Type | Notes |
|---|---|---|
| id | bigserial PK | |
| attempt_id | bigint FK test_attempts.id not null on delete cascade | |
| question_id | bigint FK questions.id not null | |
| selected_choice_id | bigint FK choices.id | nullable; MC answers only |
| text_response | text | nullable; open-response only |
| points_awarded | int | nullable until graded |
| graded_by | bigint FK users.id | nullable |
| graded_at | timestamptz | nullable |
| feedback | text | nullable |

Unique index: `(attempt_id, question_id)`.

## 5. API surface

All endpoints return JSON. Errors follow `{ "detail": "..." }`. Times are ISO 8601 UTC.

### Auth
- `POST /auth/register` — student-only self-registration. Body: `{ email, password }`.
- `POST /auth/login` — body `{ email, password }`. Returns `{ access_token, token_type: "bearer" }`.
- `GET /auth/me` — returns current user.

### Tests (admin)
- `POST /tests` — create draft test.
- `GET /tests` — admin: own tests; student: published tests.
- `GET /tests/{id}` — admin: full test with `is_correct`; student: sanitized.
- `PATCH /tests/{id}` — edit metadata, time limit (only if not published, except metadata).
- `DELETE /tests/{id}`.
- `POST /tests/{id}/publish`.
- `POST /tests/{id}/questions` — add question.
- `PATCH /questions/{id}` — edit question (rejected if parent test is published).
- `DELETE /questions/{id}` — (rejected if parent test is published).
- `POST /questions/{id}/image` — multipart upload.

### Attempts (student)
- `POST /tests/{id}/attempts` — start. Rejects if test not published or student has an active attempt.
- `GET /attempts/{id}` — attempt state with answers.
- `PUT /attempts/{id}/answers/{question_id}` — upsert answer. Rejects if expired or submitted.
- `POST /attempts/{id}/submit` — finalize. Triggers MC auto-grading.

### Grading (admin)
- `GET /tests/{id}/attempts` — list attempts for a test.
- `GET /attempts/{id}` — admin view.
- `PATCH /answers/{id}` — set `points_awarded` + `feedback`.
- `POST /attempts/{id}/finalize-grade` — recompute `total_score`, set status to `graded` if all answers graded.

## 6. Authorization matrix

| Endpoint | Admin | Student |
|---|---|---|
| `POST /auth/register` | ✗ (use seed/CLI) | ✓ |
| `POST /tests` | ✓ | ✗ |
| `GET /tests` | own | published |
| `GET /tests/{id}` | own (full) | published (sanitized) |
| `PATCH /tests/{id}`, `DELETE /tests/{id}`, `POST /tests/{id}/publish` | own | ✗ |
| `POST /tests/{id}/questions`, question/image endpoints | own | ✗ |
| `POST /tests/{id}/attempts` | ✗ | ✓ |
| `GET /attempts/{id}` | own test's attempts | own attempts |
| `PUT /attempts/{id}/answers/{question_id}`, `POST /attempts/{id}/submit` | ✗ | own attempt |
| `GET /tests/{id}/attempts`, `PATCH /answers/{id}`, `POST /attempts/{id}/finalize-grade` | own test | ✗ |

## 7. Configuration (env vars)

| Name | Required | Notes |
|---|---|---|
| `DATABASE_URL` | yes | `postgresql+asyncpg://user:pass@host/db` |
| `JWT_SECRET` | yes | random ≥ 32 bytes |
| `JWT_ALGORITHM` | no | default `HS256` |
| `JWT_ACCESS_TTL_MINUTES` | no | default 60 |
| `UPLOAD_DIR` | no | default `/app/uploads` |
| `MAX_UPLOAD_BYTES` | no | default `5_242_880` (5 MB) |
| `ALLOWED_IMAGE_MIME` | no | default `image/png,image/jpeg,image/webp` |
| `CORS_ORIGINS` | no | comma-separated |
| `LOG_LEVEL` | no | default `INFO` |

## 8. Deployment

- Single VPS, three containers via `docker-compose.prod.yml`:
  - `db` — Postgres 16, persistent volume.
  - `api` — FastAPI + Gunicorn/Uvicorn. Entrypoint runs `alembic upgrade head` then starts the server.
  - `nginx` — reverse proxy, serves `/uploads/`, terminates TLS via certbot-managed certs.
- Secrets in `/etc/internshipmath/.env` on the VPS, mounted into the api container.
- Host cron job runs nightly `pg_dump` into `/var/backups/internshipmath/`.

## 9. Out of scope for MVP

OAuth, refresh tokens, password reset, multi-select MC, symbolic answer checking, question banks, randomization, anti-cheating, email/notifications, background workers (beyond the one optional sweeper), analytics, LMS integration.
