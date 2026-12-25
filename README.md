# EmbedLead

**Multi-tenant backend for embeddable lead-capture widgets.**

A customer adds one `<script>` tag to their website. Visitors submit leads from a page EmbedLead does not control, and the API validates, rate-limits, enriches and stores each one under the correct tenant.

> Accepted capstone for the FlyRank AI Backend AI Engineering internship (July 1 – September 1, 2026). It is a backend systems project and does not use an LLM.

**Stack:** Python 3.11 · FastAPI · PostgreSQL 17 · SQLAlchemy 2 (async) · Alembic · Redis · Celery · Docker Compose

## The problem

The submission endpoint is public and called from arbitrary websites, so nothing about the request can be trusted, and third-party services it depends on will sometimes fail. The design follows from that:

- **Untrusted input is stopped early.** Payload size, schema, rate limit and honeypot are all checked before anything is stored.
- **Secondary failures never lose a lead.** If geolocation or the notification queue is down, the lead is still saved.
- **Tenants stay separate.** Every owner-facing query is scoped by the tenant of the authenticated user.

## Architecture

```mermaid
flowchart LR
    Site["Customer website<br/>widget.v1.js"] -->|"config + lead"| Public["Public API"]
    Owner["Widget owner"] -->|"JWT"| Private["Owner API<br/>widgets, leads, analytics"]
    Public --> Checks["Size limit, validation,<br/>rate limit, honeypot"]
    Checks --> Geo["Geo lookup<br/>primary, then fallback"]
    Geo --> DB[("PostgreSQL")]
    Private --> DB
    Public <-->|"widget config cache"| Redis[("Redis")]
    DB -->|"after commit"| Queue["Celery task<br/>new-lead notification"]
    Queue --- Redis
```

Requests go through routers, then services, then repositories. Only repositories build queries.

### Design decisions

| Decision | Reason |
|---|---|
| Versioned `widget.v1.js` with an immutable one-year cache | Embedded scripts can be cached hard; a new version gets a new URL |
| Widget config cached in Redis with a short TTL, cleared on update or delete | Config changes reach customer sites without a new script |
| Honeypot submissions get a normal success response | Bots receive no signal that they were detected |
| Notification is queued after the commit, and queueing errors are suppressed | A broker outage cannot fail the visitor's request |

## API

All routes are under `/api/v1`. Interactive docs are at `/docs`.

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `POST` | `/auth/register`, `/auth/login` | – | Create a user in an existing tenant; get a JWT |
| `POST` | `/widgets` | JWT | Create a widget and its public key |
| `GET` `PATCH` `DELETE` | `/widgets/{id}` | JWT | Manage a widget |
| `GET` | `/widgets/{id}/embed` | JWT | Get the `<script>` snippet |
| `GET` | `/leads`, `/leads/{id}` | JWT | Paginated leads for the tenant |
| `GET` | `/analytics/overview` | JWT | Tenant-scoped counts |
| `GET` | `/public/widgets/{public_key}/config` | – | Public widget configuration |
| `POST` | `/public/widgets/{public_key}/leads` | – | Submit a lead |
| `GET` | `/widget.v1.js` | – | Widget script |
| `GET` | `/health`, `/ready` | – | Liveness; PostgreSQL and Redis readiness |

```bash
curl -X POST http://127.0.0.1:8000/api/v1/public/widgets/$PUBLIC_KEY/leads \
  -H "Content-Type: application/json" \
  -d '{"name": "Example User", "email": "user@example.com", "message": "Hello"}'
```

## Run it locally

You need Python 3.11 (the project pins `>=3.11,<3.12`) and Docker.

```bash
git clone https://github.com/arifxlab/EmbedLead.git
cd EmbedLead

python -m venv .venv
source .venv/bin/activate          # Windows: .\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"

cp .env.example .env               # required: the app will not start without a 32+ character SECRET_KEY
docker compose up -d
alembic upgrade head
uvicorn app.main:app --reload
```

There is no public endpoint for creating tenants. For local use, this script creates a tenant and a widget and prints the public key:

```bash
python scripts/e2e_setup.py
```

To run the notification worker: `celery -A app.workers.celery_app worker --loglevel=info` (add `--pool=solo` on Windows).

### Try the widget from another origin

1. In `.env`, set `CORS_ALLOWED_ORIGINS=http://127.0.0.1:5500` and restart the API.
2. In `demo/second-origin/index.html`, replace the `key` value with your public key.
3. Run `python -m http.server 5500` and open <http://127.0.0.1:5500/demo/second-origin/>.

### Configuration

| Variable | Default | Notes |
|---|---|---|
| `SECRET_KEY` | placeholder | Signs JWTs. At least 32 characters; generate your own with `python -c "import secrets; print(secrets.token_hex(32))"` |
| `DATABASE_URL`, `REDIS_URL` | local Compose services | |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:3000` | Comma-separated |
| `RATE_LIMIT_PER_MINUTE` | `60` | Per client IP |
| `MAX_SUBMISSION_PAYLOAD_BYTES` | `16384` | Larger requests get `413` |
| `WIDGET_CACHE_TTL_SECONDS` | `300` | |
| `GEO_PRIMARY_URL`, `GEO_FALLBACK_URL` | ipapi.co, ipwho.is | |

## Tests

```bash
pytest          # needs PostgreSQL and Redis running, with migrations applied
ruff check .
```

The suite has 21 tests. They cover tenant isolation, inactive widgets, invalid and oversized payloads, rate limiting, the honeypot, geo fallback, pagination, analytics access, and saving a lead when the notification fails.

Last verified December 2026 from a clean checkout in a Linux container: 21 passed, Ruff clean. `mypy app` was clean when the capstone was submitted; with the newest SQLAlchemy release it reports one typing error in `app/repositories/analytics.py`.

## Limitations

- Runs locally; there is no hosted deployment.
- Tenant provisioning is script-only, and registration accepts any known `tenant_id`. An invitation flow would be needed for real use.
- The CORS allowlist is global, not per widget.
- Rate-limit counters are held in process memory, so they are not shared between API instances.
- The notification task logs the new lead. It does not send email.

## More detail

- [EVIDENCE.md](EVIDENCE.md): proof for each capstone requirement
- [BUILDLOG.md](BUILDLOG.md): development log, including how AI assistance was used and checked

## License

[MIT](LICENSE)
