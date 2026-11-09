# Calendar integration

Last updated: 09-11-2026

Read-only Google Calendar integration for the MVP, built on a connector
interface so Microsoft Calendar and Google Fit can be added in Phase 2 without
touching the core. Implements MVP item 10 and rule R14.

## Goals and limits

- Read the user's selected calendars to offer blocks that habits can link to
  and to attach focus sessions to the block in progress.
- Never write to the calendar. No event creation, update or deletion. The
  scope requested makes writing impossible.
- Keep tokens encrypted at rest and never expose them to the client.

## Connector interface

```mermaid
classDiagram
    class CalendarProvider {
        <<interface>>
        +key: str
        +authorization_url(state, redirect_uri) str
        +exchange_code(code, redirect_uri) TokenSet
        +refresh(token_set) TokenSet
        +revoke(token_set) None
        +list_calendars(token_set) list~RemoteCalendar~
        +sync_events(token_set, calendar_id, sync_token) SyncResult
    }
    class GoogleCalendarProvider {
        +key = "google_calendar"
    }
    class MicrosoftCalendarProvider {
        <<Phase 2>>
    }
    class GoogleFitProvider {
        <<Phase 2, different data, same auth shape>>
    }
    CalendarProvider <|.. GoogleCalendarProvider
    CalendarProvider <|.. MicrosoftCalendarProvider
    class SyncResult {
        +events: list~RemoteEvent~
        +deleted_ids: list~str~
        +next_sync_token: str
        +full_resync_required: bool
    }
```

- Providers live in `integrations/calendar/providers/<key>.py` and are
  registered in a dict keyed by `CalendarConnection.provider`.
- The core (`habits`, `sessions`, `reports`) only knows `CalendarConnection`
  and `CalendarEventCache`; it never imports a provider module.
- Adding a provider means a new module, a new `provider` choice and its OAuth
  app configuration. No change to habits, sessions or sync.

## OAuth 2.0 flow (Google)

```mermaid
sequenceDiagram
    participant PWA
    participant API
    participant Google
    PWA->>API: POST /api/v1/calendar/connections (provider=google_calendar)
    API->>API: create state (signed, 10 min), PKCE verifier
    API-->>PWA: authorization_url
    PWA->>Google: redirect, user consents (calendar.readonly)
    Google-->>PWA: redirect to callback with code + state
    PWA->>API: GET /api/v1/calendar/connections/callback?code&state
    API->>Google: exchange code (+ PKCE verifier)
    Google-->>API: access_token, refresh_token, expiry
    API->>API: encrypt tokens, store CalendarConnection(status=active)
    API->>Google: list calendars
    API-->>PWA: connection + calendars to select
```

- Scopes: `https://www.googleapis.com/auth/calendar.readonly` only. When
  Google is also the sign-in provider, sign-in uses `openid email profile`
  through django-allauth as a separate consent; the two are not merged so a
  user who signs in with email can still connect a Google calendar.
- `access_type=offline` and `prompt=consent` on first connection to obtain a
  refresh token. `state` is signed and single-use; PKCE is used.
- The redirect URI is a fixed path under `PRODUCT_DOMAIN`, registered in the
  Google Cloud project (`../deployment/vps-hostinger.md`, environment
  variables).

## Token storage

- `CalendarConnection.access_token_enc` and `refresh_token_enc` are encrypted
  with an application key from the environment
  (`CALENDAR_TOKEN_ENCRYPTION_KEY`), authenticated encryption, with a key
  version column to allow rotation by re-encrypting in a task.
- Tokens are never serialized to the API, never logged, never sent to the
  client. The client sees `status`, `provider`, `account_email` (masked
  locally), `selected calendars` and `last_sync_at`.
- Refresh happens server-side when `expires_at` is near; a refresh failure
  with `invalid_grant` sets `status = reauth_required` and creates an in-app
  notice.

## Calendar selection

- After connecting, the API lists the account's calendars; the user picks
  which to include (`CalendarConnection.selected_calendar_ids`). Only selected
  calendars are synced and cached.
- Deselecting a calendar deletes its cached events and marks habits linked to
  blocks of that calendar as `orphaned` (R14), after a confirmation that lists
  them.

## Incremental sync

- Celery task every 15 minutes per active connection
  (`background-jobs.md`), plus a manual "Sync now" button that enqueues the
  same task with a per-user throttle (one manual sync per minute).
- Per selected calendar, call `events.list` with the stored `syncToken`; on
  the first sync, a bounded window (`CALENDAR_SYNC_PAST_DAYS` default 30,
  `CALENDAR_SYNC_FUTURE_DAYS` default 90) with `singleEvents=true` so
  recurring series are expanded into instances, keeping `recurringEventId`.
- Apply the result to `CalendarEventCache`: upsert changed instances, delete
  cancelled ones, store `next_sync_token` on the connection per calendar.
- On `410 Gone` (expired token), drop the cached events of that calendar and
  run a full sync again.
- Respect rate limits: exponential backoff on 403 `rateLimitExceeded` and 429.

## Event cache

`CalendarEventCache` holds only what the product needs: provider event id,
recurring series id, calendar id, title, start, end, all-day flag, status and
the raw `updated` timestamp. No attendees, no description, no attachments,
no location. The title is personal data and is treated as such
(`../privacy/privacy-requirements.md`).

## Linking habits to blocks

- A habit with `link_mode = calendar` points at either a single event
  (`linked_event_id`) or a recurring series (`linked_series_id`). The UI
  offers upcoming cached instances grouped by series.
- `linked_block_status`: `active`, `orphaned` (R14) or `relinked` history.
- Sessions attach to the cached instance in progress at `started_at` when its
  series or id matches the habit's link (R16).

## Disconnect

- `DELETE /api/v1/calendar/connections/{id}`: revoke the token with the
  provider (best effort), delete cached events, set habits linked to its
  blocks to `orphaned`, delete the connection row. Sessions already logged
  are untouched.

## Phase 2 readiness (documented, not built)

- Microsoft Calendar: same interface; `syncToken` maps to Graph delta links.
- Google Fit: not a calendar, but the same OAuth shape and token storage; it
  would feed `HabitLog`s with `source = integration`. The `source` enum is
  defined with room for it now (`manual`, `session`; `integration` reserved).
