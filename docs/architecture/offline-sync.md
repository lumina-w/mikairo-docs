# Offline sync protocol

Last updated: 09-11-2026

How the PWA and the API keep the user's data consistent across devices with
intermittent connectivity. Implements rule R13 of
`../product/business-rules.md`.

## Principles

1. **The device is always writable.** Every write goes to IndexedDB first and
   is rendered immediately.
2. **Idempotent by construction.** Every client-created row carries a
   `client_id` (UUID v4 generated on the device). The server upserts by
   `(user, client_id)`.
3. **Last-write-wins by `updated_at`.** The version with the latest
   `updated_at` is kept. On equal values the server copy wins. Nothing is lost
   silently: the losing version is returned as `rejected` and shown to the
   user.
4. **Ordered replay.** The outbox is replayed in insertion order so a log never
   arrives before the habit it belongs to.
5. **Cursor-based pull.** The client asks for everything that changed since its
   last cursor; the server answers with rows ordered by a monotonic
   `server_seq`.

## Synced entities

| Entity | Created on device | Edited on device | Notes |
|---|---|---|---|
| `Category` | yes | yes | Name uniqueness checked on the server; a conflict returns 409 with the existing row |
| `Habit` | yes | yes | Calendar link fields are server-validated against the cached events |
| `Reminder` | yes | yes | Part of the habit payload |
| `HabitLog` | yes | yes | `local_date`, `source`, `is_relapse`, `value` |
| `FocusPreset` | yes | yes | |
| `FocusSession` | yes | yes | Creates its `HabitLog`s on the server at finish; the client mirrors them locally with deterministic `client_id`s (session id + date) |
| `StreakFreeze` | purchase only | no | Purchase is a server action (needs the coin balance); offline it is queued as a deferred action and may be refused |
| `CoinTransaction`, `Milestone`, `WeeklyReport`, `HabitPeriodEvaluation`, `CalendarEventCache` | no | no | Server-generated, pull only |

## Endpoints

Design only; definitions in `../api/openapi.yaml`.

- `POST /api/v1/sync/push`: body `{ "device_id", "entries": [ { "entity",
  "op": "upsert" | "delete", "client_id", "updated_at", "payload" } ] }`.
  Response `{ "accepted": [...], "rejected": [...], "server_cursor" }`.
  Each accepted item returns the server version (including server-set fields
  such as `id`, `server_seq`); each rejected item returns `client_id`,
  `reason` (`conflict_older`, `validation`, `not_found`, `forbidden`,
  `clock_skew`) and, for conflicts, the winning `server_version`.
- `GET /api/v1/sync/pull?cursor=<server_seq>&limit=<n>`: response
  `{ "changes": [ { "entity", "op", "server_seq", "row" } ], "next_cursor",
  "has_more" }`. Deletions are tombstones (`op: delete`) kept for 90 days.
- Both require an authenticated session and are rate limited per user
  (`../api/README.md`).

## Push algorithm (server)

```mermaid
flowchart TD
    A[entry] --> B{updated_at > now + 24h?}
    B -- yes --> C[replace with server time, flag clock_skew, continue]
    B -- no --> D{row with client_id exists?}
    C --> D
    D -- no --> E[validate payload] --> F{valid?}
    F -- yes --> G[insert, server_seq++] --> H[accepted]
    F -- no --> I[rejected: validation]
    D -- yes --> J{entry.updated_at > row.updated_at?}
    J -- yes --> K[validate] --> L{valid?}
    L -- yes --> M[update, server_seq++] --> H
    L -- no --> I
    J -- no --> N[rejected: conflict_older + server_version]
```

Deletes are soft (tombstone with `deleted_at`) and follow the same
`updated_at` comparison. A delete older than a later edit is rejected as
`conflict_older`.

## Pull and reconciliation (client)

1. After a push, pull from the stored cursor until `has_more` is false.
2. For each change, write the server row into Dexie if its `updated_at` is
   newer than the local one or the local row has no pending outbox entry; a
   local row with a pending entry is left alone until its push resolves.
3. Store the new cursor in `sync_state`.
4. Recompute local evaluations for the affected dates; server evaluations
   (`HabitPeriodEvaluation`) replace local estimates when present.
5. Emit a `data-synced` event so screens refresh.

## Triggers

- App open, `online` event, after any local write (debounced 2 s while
  online), every 5 minutes while the app is open, and before showing the
  weekly report.
- A failed push because of the network stops the run and keeps the outbox;
  5xx and 429 back off exponentially (5 s doubling up to 10 min, 6 attempts
  per run).

## Edge cases

| Case | Behavior |
|---|---|
| Same check-in sent twice (timeout then retry) | Same `client_id`: one row |
| Same habit logged on two offline devices | Two `client_id`s: both rows kept and summed (R3) |
| Same log edited on two devices | Latest `updated_at` wins; the other appears in the sync report with both values |
| Device clock far ahead | `updated_at` replaced by server time, flagged `clock_skew`; the client corrects its local copy |
| Device clock behind | Its edits may lose to a newer server version; shown in the report |
| Habit deleted on device A, logged on device B offline | The log arrives for a soft-deleted habit: accepted and attached to the deleted habit (kept for export); the Today view does not show it |
| Session across midnight | Two logs with deterministic `client_id`s, one per `local_date` |
| Account switch on the device | IndexedDB wiped after confirming when unsynced changes exist |
| Outbox older than 90 days (tombstone retention) | Push still works for upserts; a delete of a row the server already purged answers `not_found` and the client drops it |

## Security

- `device_id` is an opaque random identifier per installation, used only for
  diagnostics and rate limiting; it carries no personal data.
- The server never trusts `user` from the payload; the session decides.
- Payload size and entry count per push are capped (`SYNC_MAX_ENTRIES`,
  default 500); oversized pushes are split by the client.
- Threats and mitigations: `../security/threat-model.md` (offline sync
  section).
