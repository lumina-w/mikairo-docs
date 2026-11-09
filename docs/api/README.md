# API conventions

Last updated: 09-11-2026

Design conventions of the Kairo REST API. The OpenAPI 3.1 design document is
`openapi.yaml`; the readable reference per resource is `endpoints.md`. No
endpoint exists yet; `kairo-back/docs/api.md` links here as the single source
of truth.

## Base URL and versioning

- All endpoints live under `/api/v1/` on the app origin (same origin as the
  PWA so cookies are first-party).
- The version is in the path. Breaking changes create `/api/v2/`; additive
  changes (new optional fields, new endpoints) do not bump the version.
- Deprecations are announced with the `Deprecation` and `Sunset` headers and
  documented in `CHANGELOG.md` for at least one release before removal.

## Authentication

- Session cookie set by the auth endpoints (django-allauth headless flow),
  `httpOnly`, `Secure`, `SameSite=Lax`. The client never handles a token.
- CSRF: `GET /api/v1/auth/csrf` returns the token; every unsafe request sends
  it in `X-CSRFToken`.
- Unauthenticated requests to protected endpoints answer `401` with a problem
  detail; a session without the required state (unverified email) answers
  `403`.
- Public endpoints: registration, login, verification, resend, recovery,
  reset, Google sign-in start and callback, health. All are rate limited
  (SR-7).

## Content types

- Requests and responses are `application/json; charset=utf-8`, except the
  CSV template (`text/csv`), the CSV import upload (`multipart/form-data`)
  and the export download (`application/zip`).
- Dates: `YYYY-MM-DD` for local dates; RFC 3339 UTC (`Z`) for instants.
  Decimals are JSON numbers with at most two decimals. Enums are lowercase
  snake_case strings. Identifiers are UUID strings.

## Resources and naming

- Plural nouns, kebab-case paths: `/habits`, `/habit-logs`,
  `/focus-sessions`, `/calendar/connections`.
- Nested only when the child cannot exist alone and the list is always
  filtered by the parent: `/habits/{id}/reminders`. Otherwise top-level with
  filters: `/habit-logs?habit=<id>&from=&to=`.
- Actions that are not CRUD are sub-resources with `POST`:
  `/habits/{id}/archive`, `/focus-sessions/{id}/pause`,
  `/calendar/connections/{id}/sync`.

## Pagination

- Cursor pagination on every list: `?cursor=<opaque>&limit=<1..200>`
  (default 50). Response envelope:

```json
{
  "results": [],
  "next_cursor": "opaque-or-null",
  "has_more": false
}
```

- Lists are ordered by a stable key (`created_at, id` or `local_date, id`);
  the cursor encodes the last key.

## Filtering and sorting

- Filters are query parameters named after the field: `?status=active`,
  `?habit=<uuid>`, `?from=2026-11-01&to=2026-11-30` (local dates, inclusive).
- Sorting is fixed per endpoint and documented; no free-form `ordering`
  parameter in the MVP.

## Errors (RFC 9457)

Every error is `application/problem+json`:

```json
{
  "type": "https://PRODUCT_DOMAIN/problems/validation-error",
  "title": "Validation error",
  "status": 400,
  "detail": "One or more fields are invalid.",
  "instance": "/api/v1/habits",
  "errors": {
    "target": ["Must be greater than or equal to minimum."]
  }
}
```

- `type` is a stable URI under `/problems/` that identifies the error class;
  the page it points to is documentation, not code.
- `title` and `detail` are translated to the user's language; `type` and
  field names are not.
- `errors` (validation only) maps field names to arrays of messages; nested
  serializers use dotted paths (`reminders.1.time_local`).
- Standard types: `validation-error` (400), `authentication-required` (401),
  `forbidden` (403), `not-found` (404), `conflict` (409),
  `session-precondition` (422), `rate-limited` (429), `server-error` (500).
- No stack traces, SQL or internal identifiers in any environment but local
  development.

## Rate limiting

- Enforced per IP for public endpoints and per user for authenticated ones,
  with DRF throttling scopes backed by Redis; the proxy adds a coarse limit.
- A limited request answers `429` with `Retry-After` (seconds) and the problem
  type `rate-limited`. Every response carries `RateLimit-Limit`,
  `RateLimit-Remaining` and `RateLimit-Reset` for the scope it consumed.
- Scopes and defaults (configuration, not code): `auth` (10/min per IP),
  `auth_account` (5/min per email), `sync` (60/min per user), `calendar_sync`
  (1/min per user), `export` (2/day per user), `import` (10/hour per user),
  `default` (600/min per user).

## Idempotency

- Sync push is idempotent by `client_id` (`../architecture/offline-sync.md`).
- Non-sync `POST`s that create resources accept an `Idempotency-Key` header
  (UUID); the server stores the key and the response for 24 hours per user
  and replays the same response for the same key. The client sends it for
  purchases (streak freeze), export requests and import jobs.
- `PUT` and `DELETE` are idempotent by definition; `PATCH` is used for
  partial updates and is not idempotent in general.

## Concurrency

- Resources editable through sync carry `updated_at`; REST `PATCH` on them
  accepts `If-Unmodified-Since` or the `updated_at` field and answers `409
  conflict` with the current version when stale. The sync endpoints apply
  last-write-wins instead (R13).

## Localization

- `Accept-Language` for anonymous requests; the account language once
  authenticated. Translated fields: problem `title` and `detail`, milestone
  messages, report lines, notice texts. Everything else is machine-facing.

## Security headers and CORS

- The API sets `Cache-Control: no-store` on every authenticated response.
- CORS allows only the PWA origin with credentials; the landing never calls
  the API (SR-14).

## Health and metadata

- `GET /api/v1/health`: liveness (`{"status": "ok"}`), no auth, no database
  call. `GET /api/v1/health/ready`: readiness, checks database and Redis,
  restricted to the VPS network.
- `GET /api/v1/meta`: public configuration the client needs before login
  (`app_name`, supported languages, Google sign-in enabled), cacheable.

## Evolution rules

- Add fields as optional, never change a field's type, never reuse a removed
  name.
- New enum values are announced one release ahead; clients treat unknown
  enum values as "other" and never crash.
