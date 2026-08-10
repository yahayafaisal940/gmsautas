# GMSA UTAS Backend

FastAPI + PostgreSQL application for the GMSA UTAS website: a server-rendered public
site, member portal, and admin/superadmin dashboard (Jinja2 + Tailwind + Alpine.js),
plus a JSON API under `/api` for programmatic access.

## Stack

- Python 3.11, FastAPI, Jinja2 (server-rendered pages)
- SQLAlchemy 2.0 (async) + asyncpg, PostgreSQL 16
- Alembic migrations
- Pydantic v2 schemas (JSON API)
- JWT auth (access + refresh tokens, cookie-based for the web app), argon2 password
  hashing, role-based access (`member`, `admin`, `superadmin`)
- Paystack (payments), Arkesel (SMS), Brevo or Gmail SMTP (email)

## Running locally

### Option A: Docker Compose (recommended)

```bash
cp .env.example .env   # fill in real secrets as needed, safe to leave optional ones blank
docker compose up --build
```

This starts a PostgreSQL 16 container, runs `alembic upgrade head`, and serves the app
at `http://localhost:8000`. Interactive API docs (JSON API only) are at
`http://localhost:8000/docs`.

### Option B: Local virtualenv

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux
pip install -r requirements.txt
cp .env.example .env

# Make sure PostgreSQL is running locally and the database in DATABASE_URL exists, then:
alembic upgrade head
uvicorn app.main:app --reload
```

### First-time setup: create a superadmin

A fresh database has zero users. To reach the admin dashboard:

1. Start the app and register a normal account at `/register`.
2. Promote it to superadmin:
   ```bash
   PYTHONPATH=. python scripts/promote_superadmin.py you@example.com
   ```
3. Log in at `/admin/login`.

There's no seed script for demo content in this snapshot. The app starts empty
(besides whichever account you promote) and everything else (projects, blog posts,
events, dues) is created through the admin dashboard.

## Environment variables

See `.env.example` for the full list with inline comments. The app boots fine with
only `DATABASE_URL` and `SECRET_KEY` set. Every third-party integration degrades
gracefully when its key is missing (payment init returns a clear error, email/SMS
sends are recorded as failed rather than crashing the request).

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | Async SQLAlchemy URL. A plain `postgres://`/`postgresql://` from a managed host (Render, Railway, Neon) is automatically rewritten to use the `asyncpg` driver and the `ssl=` param it expects. |
| `SECRET_KEY` | Yes | JWT signing key. The app refuses to start outside `ENVIRONMENT=development` if this is still the default value. Generate one with `python -c "import secrets; print(secrets.token_urlsafe(64))"`. |
| `ENVIRONMENT` | No | `development` (default) or `production`. |
| `CORS_ORIGINS` | No | Comma-separated allowed origins. |
| `PAYSTACK_SECRET_KEY` / `PAYSTACK_PUBLIC_KEY` / `PAYSTACK_CALLBACK_URL` | No | Dues/donation/project payments. |
| `ARKESEL_API_KEY` / `ARKESEL_SENDER_ID` | No | SMS campaigns. |
| `EMAIL_PROVIDER` | No | `brevo` (default) or `gmail`. Brevo is a REST API, unaffected by hosts that block outbound SMTP. `gmail` uses real SMTP and only works from a network that allows ports 587/465, i.e. not from most hosted deployments. Also settable at runtime, without a redeploy, via **Admin -> Settings -> Email & SMS**. |
| `BREVO_API_KEY` / `BREVO_FROM_EMAIL` | No | Used when `EMAIL_PROVIDER=brevo`. Also settable via the superadmin dashboard. |
| `GMAIL_SMTP_USER` / `GMAIL_SMTP_APP_PASSWORD` (up to 5 numbered accounts) | No | Used when `EMAIL_PROVIDER=gmail`. Each `*_app_password` is a 16-character App Password from Google Account > Security > App Passwords, not the account's real login password. Accounts are drained in order (1 fully before 2, and so on) to raise the effective daily send ceiling past one account's limit. |
| `SECRETS_ENCRYPTION_KEY` | No | Enables **Admin -> API Keys**, where a superadmin can set/rotate the active email provider's API key through the dashboard instead of redeploying, stored encrypted in the database. Generate with `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`. Deliberately separate from `SECRET_KEY`. |
| `DUES_AMOUNT_LEVEL_100` / `DUES_AMOUNT_CONTINUING` / `DUES_AMOUNT_FINAL_YEAR` | No | Tiered per-semester dues by academic level (see below). |

## Academic levels and tiered dues

Every member registers with a **student ID** and a **program category** (`diploma`,
`degree`, `postgraduate`, `masters` or `phd`). The first four digits of the student ID
are taken as the admission year (e.g. `2022` in `20220404172`).

From these (`app/services/academic.py`) the backend derives current level
(`100`/`200`/`300`/...), expected graduation year, and dues tier (`level_100` /
`continuing` / `final_year`), each with its own per-semester amount. An admin can
override a specific member's level/graduation year from their member detail page for
cases the formula can't handle on its own (a diploma graduate continuing into a degree
program at level 200, or a rusticated student). The override always wins over the
computed value.

## Database migrations

The schema currently lives in a single Alembic migration (`alembic/versions/`), no
accumulated history to reason about yet.

```bash
# After changing app/models/models.py:
alembic revision --autogenerate -m "describe the change"

# Apply migrations:
alembic upgrade head
```

## Deploying

### Render

`render.yaml` at the repo root is a ready-to-use Blueprint: Docker runtime, builds
from the repo-root `Dockerfile`.

1. In the Render dashboard, **New -> Blueprint**, point it at this repo.
2. Render provisions the web service from `render.yaml`. Set the `sync: false` env
   vars in the dashboard once (`DATABASE_URL` and any optional integrations you want
   live). They won't be overwritten by future blueprint syncs.
3. **Database**: Render's free Postgres expires after 30 days, so `DATABASE_URL` is
   left for you to point at an external Postgres. A [Neon](https://neon.tech) free-tier
   database works well and has no forced expiry. The `postgres://` to `asyncpg` and
   `sslmode` to `ssl` rewriting happens automatically (see `app/core/config.py`).
4. Deploy runs `sh start.sh` (`alembic upgrade head` then `uvicorn`), migrations apply
   automatically on every deploy.
5. Once it's live, bootstrap your first superadmin from the **Shell** tab on the
   Render service (register the account on the live site first, same as local setup
   above):
   ```bash
   python scripts/promote_superadmin.py you@example.com
   ```

### Railway

`railway.json` at the repo root points Railway at the same `Dockerfile`, with a `/`
healthcheck and an on-failure restart policy.

1. **New Project -> Deploy from GitHub repo**, select this repo. Railway detects
   `railway.json`/the Dockerfile automatically, no Root Directory override needed.
2. **Add a database**: `+ New -> Database -> PostgreSQL` in the same project. Reference
   it in your web service's variables as `${{Postgres.DATABASE_URL}}`, or paste the
   connection string directly. The same URL rewriting in `app/core/config.py` handles
   Railway's format automatically.
3. In the web service's **Variables**, set at minimum `DATABASE_URL` and `SECRET_KEY`,
   plus any optional integrations you want live (see the table above).
4. **Before going live, attach a persistent Volume mounted at `/app/static/uploads`.**
   Without one, uploaded profile/candidate photos and payment-proof screenshots are
   lost on every redeploy, since container storage is ephemeral on Railway (same issue
   exists on Render today).
5. Deploy. `start.sh` runs migrations on every deploy automatically.
6. Bootstrap your first superadmin via Railway's **Shell** (service -> three-dot menu
   -> **Shell**, or `railway run` from the CLI):
   ```bash
   python scripts/promote_superadmin.py you@example.com
   ```

## Project layout

- `app/web/`: server-rendered public site, member portal, and admin dashboard (the
  actual application most users interact with).
- `app/api/v1/routes/`: JSON API under `/api`, for programmatic access. Not required
  for the web app to function.
- `app/services/`: business logic shared between both layers (elections, academic
  level calculation, member provisioning, storage, email).
- `app/models/models.py`: the single source of truth for the DB schema.
- `templates/` / `static/`: Jinja2 templates and assets for the web app.
- `scripts/promote_superadmin.py`: the only way to reach the admin dashboard on a
  fresh database.

## JSON API overview

All routes below are prefixed with `/api`. Run the server and visit `/docs` for full
request/response schemas.

| Area | Routes |
| --- | --- |
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `GET /auth/me` |
| Organisation | `GET/PATCH /org`, `GET /org/stats`, `POST /contact` |
| Projects | `GET /projects`, `GET /projects/{slug}`, admin CRUD |
| Blog | `GET /blog`, `GET /blog/{slug}`, `GET /blog/admin/all`, admin CRUD |
| Leadership | `GET /leadership`, admin board/member CRUD |
| Announcements | `GET /announcements` (auth required), admin CRUD |
| Resources | `GET /resources` (auth required), admin CRUD |
| Events | `GET /events`, `GET /events/{id}`, RSVP endpoints, `GET /me/rsvps`, admin CRUD |
| Dues | `GET /me/dues`, `GET /admin/dues`, `POST /admin/dues/generate` |
| Members | `GET/PATCH /admin/members`, `GET /admin/members/{id}`, `POST /admin/members/bulk` |
| Finance | `GET /admin/transactions`, `GET/POST /admin/expenses`, `GET /admin/finance/summary` |
| Payments | `POST /payments/initialize`, `GET /payments/verify/{reference}`, `POST /payments/webhook` |
| Communications | `GET/POST /admin/sms-campaigns`, `GET/POST /admin/email-campaigns` |

Members, elections, page content (home/About page copy), and prayer times are managed
through the admin web dashboard rather than the JSON API. See `app/web/admin_web.py`,
`app/web/elections_web.py`, and `app/web/secrets_web.py`.

## License

See [LICENSE](LICENSE).
