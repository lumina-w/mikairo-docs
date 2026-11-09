# Endpoint reference

Last updated: 09-11-2026

Readable summary of `openapi.yaml`, grouped by resource. Design only: no
endpoint exists yet. All paths are under `/api/v1/`. Unless noted, every
endpoint requires a session cookie, unsafe methods require `X-CSRFToken`, and
every resource is scoped to the authenticated user (another user's id answers
404). Errors follow RFC 9457 (`README.md`).

## Meta

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/health` | none | Liveness |
| GET | `/meta` | none | App name, languages, Google sign-in enabled |

## Auth

| Method | Path | Auth | Purpose | Notes |
|---|---|---|---|---|
| GET | `/auth/csrf` | none | CSRF token | |
| POST | `/auth/register` | none | Create account, send verification | Always `202`, no enumeration; records policy version and sensitive data consent |
| POST | `/auth/verify-email` | none | Confirm email with key | Signs in |
| POST | `/auth/verify-email/resend` | none | Resend verification | Always `202` |
| POST | `/auth/login` | none | Email and password login | `403` if unverified |
| POST | `/auth/logout` | session | End session | |
| POST | `/auth/password/forgot` | none | Send recovery email | Always `202` |
| POST | `/auth/password/reset` | none | Set new password with key | Invalidates other sessions |
| POST | `/auth/password/change` | session | Change password | Current password unless Google-only |
| POST | `/auth/google/start` | none | Google sign-in URL | `openid email profile` |
| GET | `/auth/google/callback` | none | OAuth callback | Redirects to the PWA |
| GET | `/auth/sessions` | session | List active sessions | |
| DELETE | `/auth/sessions` | session | Sign out everywhere else | |

Rate limits: `auth` and `auth_account` scopes.

## Account

| Method | Path | Purpose | Rules |
|---|---|---|---|
| GET | `/me` | Current user | |
| PATCH | `/me` | Display name, timezone, week start day, language, sensitive data consent | R1, R12 |

## Categories

| Method | Path | Purpose | Notes |
|---|---|---|---|
| GET | `/categories` | List | Cursor pagination |
| POST | `/categories` | Create | Name unique per user (`409`) |
| GET | `/categories/{id}` | Detail | |
| PATCH | `/categories/{id}` | Update | |
| DELETE | `/categories/{id}?reassign_to=` | Delete | `409` when it has habits and no `reassign_to` |

## Habits

| Method | Path | Purpose | Rules |
|---|---|---|---|
| GET | `/habits?status=&category=&type=` | List with current period summary | R3, R5, R10 |
| POST | `/habits` | Create (with reminders, optional calendar link) | MVP item 3 |
| GET | `/habits/{id}` | Detail | |
| PATCH | `/habits/{id}` | Update; definition changes apply from the current period | R6 |
| DELETE | `/habits/{id}` | Soft delete | R7 |
| POST | `/habits/{id}/archive` | Manual archive | R8 |
| POST | `/habits/{id}/unarchive` | Unarchive | R8 |
| POST | `/habits/{id}/relink` | Relink an orphaned habit or convert to free | R14 |
| GET | `/habits/{id}/evaluations?from=&to=` | Closed period evaluations | R3 to R6 |

## Habit logs

| Method | Path | Purpose | Rules |
|---|---|---|---|
| GET | `/habit-logs?habit=&from=&to=&source=` | List | |
| POST | `/habit-logs` | Online check-in, upsert by `client_id` | R3, R4, R13 |
| PATCH | `/habit-logs/{id}` | Edit (`409` when stale) | R13 |
| DELETE | `/habit-logs/{id}` | Delete (tombstone) | |

The PWA writes logs through `/sync/push`; these REST routes exist for
completeness and tests.

## Focus presets and sessions

| Method | Path | Purpose | Rules |
|---|---|---|---|
| GET | `/focus-presets` | List | |
| POST | `/focus-presets` | Create | |
| PATCH | `/focus-presets/{id}` | Update | |
| DELETE | `/focus-presets/{id}` | Delete; sessions keep their snapshot | |
| GET | `/focus-sessions?habit=&from=&to=` | List | |
| POST | `/focus-sessions` | Start (`422` if preconditions fail) | R15 |
| GET | `/focus-sessions/{id}` | Detail | |
| POST | `/focus-sessions/{id}/pause` | Pause at instant `at` | R16 |
| POST | `/focus-sessions/{id}/resume` | Resume | R16 |
| POST | `/focus-sessions/{id}/skip-break` | Skip the current break | R16 |
| POST | `/focus-sessions/{id}/finish` | Finish, compute focus time, create logs | R16, R17 |

## Calendar

| Method | Path | Purpose | Notes |
|---|---|---|---|
| GET | `/calendar/connections` | List connections | Tokens never returned |
| POST | `/calendar/connections` | Start OAuth (`calendar.readonly`, PKCE) | |
| GET | `/calendar/connections/callback` | OAuth callback | Signed single-use state |
| PATCH | `/calendar/connections/{id}` | Save calendar selection | Deselected calendars purged |
| DELETE | `/calendar/connections/{id}` | Disconnect, revoke, purge cache | R14 |
| GET | `/calendar/connections/{id}/calendars` | Calendars of the account | |
| POST | `/calendar/connections/{id}/sync` | Manual sync | `calendar_sync` scope, 1/min |
| GET | `/calendar/events?from=&to=&series=` | Cached events | |

## Sync

| Method | Path | Purpose | Rules |
|---|---|---|---|
| POST | `/sync/push` | Push outbox entries (max 500) | R13 |
| GET | `/sync/pull?cursor=&limit=` | Changes since cursor | R13 |

Protocol: `../architecture/offline-sync.md`.

## Gamification

| Method | Path | Purpose | Rules |
|---|---|---|---|
| GET | `/coins` | Balance and transactions | R18 |
| GET | `/streak-freezes` | List | R19 |
| POST | `/streak-freezes` | Buy one (`Idempotency-Key`) | R19 |
| GET | `/milestones?status=` | List | R9 |
| POST | `/milestones/{id}/seen` | Mark seen | R9 |

## Reports

| Method | Path | Purpose | Rules |
|---|---|---|---|
| GET | `/reports/week-header?date=` | Week number, range, localized label | R12 |
| GET | `/reports/weekly` | List weekly reports | R11 |
| GET | `/reports/weekly/{week_start}` | One report | R11 |
| GET | `/reports/dashboard?range=week\|month\|quarter&anchor=` | Dashboard aggregates | R10, MVP item 12 |

## Notices

| Method | Path | Purpose |
|---|---|---|
| GET | `/notices?unread=` | In-app notices (archive, milestone, report ready, orphaned block, reauth required) |
| POST | `/notices/{id}/read` | Mark read |

## Import

| Method | Path | Purpose | Rules |
|---|---|---|---|
| GET | `/imports/habits/template` | CSV template | R20 |
| POST | `/imports/habits` | Upload (`validate`, `import_valid_rows`, `all_or_nothing`) | R20 |
| GET | `/imports/habits/{id}` | Job status and per-row report | R20 |

## Privacy

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/privacy/exports` | session | Request export (`Idempotency-Key`) |
| GET | `/privacy/exports/{id}` | session | Status |
| GET | `/privacy/exports/{id}/download?token=` | session | Download archive (signed, single use, 72 h) |
| POST | `/privacy/deletion` | session | Request deletion, email confirmation |
| DELETE | `/privacy/deletion` | session | Cancel during the grace period |
| POST | `/privacy/deletion/confirm` | none | Confirm with emailed key |

Requirements: `../privacy/privacy-requirements.md`, SR-16.
