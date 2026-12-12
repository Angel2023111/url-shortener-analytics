# URL Shortener & Analytics Platform

A full-stack URL shortener built with FastAPI, PostgreSQL, Redis, Celery, and React. The API creates short links, redirects visitors, records click events, and exposes total and daily analytics.

## Features

- Create short URLs with optional timezone-aware expiration.
- Redirect visitors and record each successful redirect as a click.
- Read total and daily click counts.
- Cache URL lookup metadata in Redis.
- Require API keys for URL creation and background-task operations.
- Rate-limit URL creation per API key.
- Refresh click totals through a Celery worker.

## Architecture

The diagram shows the implemented request paths. In local development, Vite proxies only /api requests; short-link redirects go directly to the FastAPI server.

~~~mermaid
flowchart LR
    Browser["React dashboard"]
    Vite["Vite development server<br/>/api proxy"]
    API["FastAPI<br/>app.main"]
    DB[("PostgreSQL")]
    Redis["Redis<br/>URL cache and rate limits"]
    Broker["Celery broker<br/>Redis DB 1 by default"]
    Worker["Celery worker"]
    Results["Celery result backend<br/>Redis DB 2 by default"]

    Browser -->|/api requests| Vite
    Vite --> API
    Browser -->|GET /{short_code}| API

    API -->|API key lookup| DB
    API -->|URL rows, click events,<br/>analytics queries, task ownership| DB
    API -->|Rate-limit Lua script| Redis
    API -->|URL metadata cache| Redis

    API -->|Publish refresh task| Broker
    Broker --> Worker
    Worker -->|Read URL and clicks| DB
    Worker -->|Task state and result| Results
    API -->|Verify task owner| DB
    API -->|Read task status/result| Results
~~~

The API is defined in app/main.py. SQLAlchemy sessions and models are in app/database.py and app/*_models.py. Celery configuration and the refresh task are in app/celery_app.py and app/tasks.py.

## Database design

The ORM defines four PostgreSQL tables. The foreign keys are database constraints; the code does not define SQLAlchemy relationship() properties.

~~~mermaid
erDiagram
    URL ||--o{ CLICK : records
    API_KEY ||--o{ TASK_OWNERSHIP : owns

    URL {
        bigint id PK
        varchar short_code UK
        text original_url
        timestamptz created_at
        timestamptz expires_at
    }
    CLICK {
        bigint id PK
        bigint url_id FK
        timestamptz clicked_at
    }
    API_KEY {
        bigint id PK
        varchar key_hash UK
        varchar name
        timestamptz created_at
        boolean is_active
    }
    TASK_OWNERSHIP {
        varchar task_id PK
        bigint api_key_id FK
        timestamptz created_at
    }
~~~

| Table | Purpose and important constraints |
|---|---|
| urls | Stores the original URL, unique short code, creation time, and optional expiration. short_code is unique and required. URLs are not associated with the API key that created them. |
| clicks | Stores one event for each successful redirect. url_id references urls.id with ON DELETE CASCADE. An index on (url_id, clicked_at) supports per-link and date-range analytics. |
| api_keys | Stores a SHA-256 hash of each API key, its descriptive name, creation time, and active status. The raw key is shown only when created. |
| task_ownership | Stores task_id and the API key that submitted the task. api_key_id references api_keys.id with ON DELETE CASCADE and is indexed. |

The task's ownership metadata is stored in PostgreSQL. Celery task state and results are stored separately in the configured result backend, Redis by default. There is no PostgreSQL table containing precomputed analytics; the refresh task returns its count through Celery.

## Technical implementation

### Redis URL cache

The redirect handler uses cache-aside lookup:

1. Read url:<short_code> from Redis.
2. On a cache miss, invalid entry, or Redis error, read the URL from PostgreSQL.
3. Cache valid database results with a finite TTL.
4. Check expiration on both cache hits and misses.

The cached JSON contains url_id, original_url, and expires_at. The default TTL is 300 seconds and can be changed with URL_CACHE_TTL_SECONDS. Redis is an optimization: PostgreSQL remains the source for URL mappings. Each successful redirect still inserts a click row in PostgreSQL.

### URL-creation rate limiting

URL creation is limited per API key using a fixed time window. Defaults are 10 requests per 60 seconds; configure them with URL_CREATE_RATE_LIMIT and URL_CREATE_WINDOW_SECONDS.

A Redis Lua script performs INCR and sets the counter expiry on its first increment. Redis runs the script atomically, preventing concurrent requests from losing increments. Allowed responses include X-RateLimit-Limit and X-RateLimit-Remaining. A rejected request returns 429 and Retry-After. If Redis raises a RedisError, the limiter fails open and the request continues.

### Celery analytics refresh

POST /api/urls/{short_code}/analytics/refresh creates a UUID task ID, records ownership in PostgreSQL, then publishes app.tasks.refresh_url_analytics to Celery. The API returns 202 with the task ID.

The worker looks up the URL and counts its Click rows. It retries SQLAlchemy OperationalError and InterfaceError up to three times with backoff. It returns the result to Celery's result backend; it does not save an aggregate row in PostgreSQL. The dashboard polls GET /api/tasks/{task_id} for status and result.

A missing short code is returned by the worker as found: false; Celery considers that a successful task result. The refresh endpoint does not check that the URL exists before enqueuing.

### Task ownership

Before publishing a task, the API commits a task_ownership row linking the UUID to the authenticated API key. The task-status endpoint checks that row and returns 404 if the task is missing or belongs to another key. It queries Celery only after that ownership check.

PostgreSQL and the Redis broker do not share a transaction. If publishing fails after the ownership commit, the endpoint returns 503 but the ownership row remains.

### Expired URLs

When supplied, expires_at must include a timezone and be in the future. During redirects, the API compares the expiration with the current UTC time. An expired link returns 410 Gone and its cache entry is invalidated. The database row is not deleted automatically.

## API

| Method | Endpoint | Authentication | Behavior |
|---|---|---|---|
| GET | /health | None | Static process health response; does not check dependencies. |
| GET | /health/db | None | Runs SELECT 1 against PostgreSQL. |
| POST | /api/urls | X-API-Key | Validates and creates a short URL; rate-limited. Returns 201. |
| GET | /{short_code} | None | Records a click and returns a 307 redirect; returns 404 if missing or 410 if expired. |
| GET | /api/urls/{short_code}/analytics | None | Returns URL metadata and total clicks. |
| GET | /api/urls/{short_code}/analytics/daily?days=7 | None | Returns UTC daily counts for 1–90 days; days without clicks are omitted. |
| POST | /api/urls/{short_code}/analytics/refresh | X-API-Key | Enqueues a Celery task and returns 202. |
| GET | /api/tasks/{task_id} | X-API-Key | Returns status/results only to the key that owns the task. |

The redirect and analytics read endpoints are public. Knowing a short code is enough to access its analytics; URLs do not currently have API-key ownership.

### Create a short URL

The request follows URLCreate: original_url is an HttpUrl, and expires_at is optional. If provided, expires_at must be timezone-aware and in the future.

~~~bash
curl -X POST http://localhost:8000/api/urls \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <API_KEY>" \
  -d '{
    "original_url": "https://example.com/guides/redis-cache",
    "expires_at": null
  }'
~~~

Example response using the default BASE_URL. The ID, code, and timestamps are generated by the application/database.

~~~json
{
  "id": 42,
  "short_code": "aB3xYz9",
  "original_url": "https://example.com/guides/redis-cache",
  "short_url": "http://localhost:8000/aB3xYz9",
  "created_at": "2026-12-12T10:30:00Z",
  "expires_at": null
}
~~~

Create an API key with python -m app.create_api_key --name local-development. Copy the raw key when printed; it is not stored in plaintext. Revoke a key with python -m app.revoke_api_key.

## Screenshots

The React UI is one dashboard, not separate dashboard and analytics routes. The analytics view below is the dashboard's analytics section. These screenshots show the actual UI's empty state; connect an API key, create a link, then refresh analytics to populate the chart.

### Dashboard

![React dashboard empty state](docs/images/dashboard.png)

### Analytics section

![Dashboard analytics section empty state](docs/images/analytics.png)

## Local development

### Dependencies

- Python
- Node.js
- PostgreSQL
- Redis

Install backend dependencies with pip install -r requirements.txt and frontend dependencies with npm install in frontend/.

Configure these environment variables in the process environment:

| Variable | Purpose and default |
|---|---|
| DATABASE_URL | PostgreSQL application connection URL. The application has a local placeholder fallback; migrations require this variable explicitly. |
| TEST_DATABASE_URL | PostgreSQL URL used by pytest fixtures. |
| BASE_URL | Short-link base URL; defaults to http://localhost:8000. |
| REDIS_URL | Cache and rate-limit Redis URL; defaults to redis://localhost:6379/0. |
| URL_CACHE_TTL_SECONDS | URL cache lifetime; defaults to 300. |
| URL_CREATE_RATE_LIMIT | URL creation limit per window; defaults to 10. |
| URL_CREATE_WINDOW_SECONDS | Rate-limit window; defaults to 60. |
| CELERY_BROKER_URL | Celery broker; defaults to redis://localhost:6379/1. |
| CELERY_RESULT_BACKEND | Celery result backend; defaults to redis://localhost:6379/2. |

The Python code reads process environment variables directly; it does not load the root .env file automatically.

### Start the API and worker

~~~bash
python -m uvicorn app.main:app --reload
~~~

In a separate terminal:

~~~bash
celery -A app.celery_app:celery_app worker --loglevel=info --pool=solo
~~~

### Start the frontend

~~~bash
cd frontend
npm run dev
~~~

Vite proxies /api to http://127.0.0.1:8000. Short links use the backend address configured by BASE_URL in API responses; the current React dashboard's copy and link anchors are hardcoded to localhost:8000.

### Tests

Set TEST_DATABASE_URL to a dedicated test database, then run:

~~~bash
python -m pytest -q
~~~

The pytest fixture creates tables from SQLAlchemy metadata with Base.metadata.create_all(); it does not validate Alembic migrations.

## Database migration note

The checked-in Alembic initial revision is empty. The next revision creates task_ownership but references api_keys, which no migration creates; neither revision creates urls or clicks. Therefore, the current migration chain cannot initialize a blank database as documented. The standalone database/schema.sql only creates urls and clicks. Complete the migration chain before relying on Alembic for a fresh deployment.

## Implementation notes

- URL short codes use seven random alphanumeric characters and a database unique constraint.
- Click analytics count redirect events, not unique people; the click table stores only URL ID and timestamp.
- Total and daily analytics endpoints query PostgreSQL synchronously. The only Celery task is the on-demand total-count refresh.
- A Redis cache failure falls back to PostgreSQL; a PostgreSQL click-write failure prevents the redirect.
