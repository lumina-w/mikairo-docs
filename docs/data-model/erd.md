# Data model

Last updated: 09-11-2026

Entity relationship diagram and field reference of Kairo. Nothing here exists
as code; it is the contract the Django models of `kairo-back` and the Dexie
tables of `kairo-front` will implement. Conventions:

- Primary keys are UUIDs (`id`). Every table has `created_at` and
  `updated_at` (UTC).
- Every user-data table has `user_id` (FK to `User`); all queries are scoped by
  it.
- Rows the client creates also have `client_id` (UUID v4 from the device,
  unique per user) for idempotent sync (R13).
- Soft deletes use `deleted_at`; tombstones are purged after 90 days.
- Money does not exist in the MVP. Coins are integers.
- Enumerations are lowercase snake_case strings.

## Diagram

```mermaid
erDiagram
    User ||--o{ Category : owns
    User ||--o{ Habit : owns
    User ||--o{ HabitLog : owns
    User ||--o{ CalendarConnection : has
    User ||--o{ FocusPreset : owns
    User ||--o{ FocusSession : owns
    User ||--o{ Milestone : receives
    User ||--o{ WeeklyReport : receives
    User ||--o{ CoinTransaction : has
    User ||--o{ StreakFreeze : owns
    Category ||--o{ Habit : groups
    Habit ||--o{ Reminder : has
    Habit ||--o{ HabitLog : records
    Habit ||--o{ FocusSession : focuses
    Habit ||--o{ Milestone : earns
    Habit ||--o{ HabitPeriodEvaluation : evaluates
    Habit }o--o| CalendarEventCache : "linked to (event or series)"
    CalendarConnection ||--o{ CalendarEventCache : caches
    FocusPreset ||--o{ FocusSession : "snapshot of"
    FocusSession ||--o{ HabitLog : "produces (source=session)"
    FocusSession }o--o| CalendarEventCache : "attached to"
    StreakFreeze }o--o| Habit : "used on"
    CoinTransaction }o--o| Habit : "earned from"
    CoinTransaction }o--o| StreakFreeze : "spent on"
    CoinTransaction }o--o| Milestone : "bonus for"
```

## Entities

### User

| Field | Type | Notes |
|---|---|---|
| `id` | uuid | |
| `email` | string, unique (case-insensitive) | Login identifier; stored lowercase |
| `email_verified_at` | datetime, nullable | Set by the verification flow |
| `password_hash` | string, nullable | Null for Google-only accounts |
| `display_name` | string | |
| `timezone` | string (IANA) | R1; default from the browser at first login |
| `week_start_day` | enum `mon..sun` | R12; default `mon` |
| `language` | enum `es`, `en` | i18n |
| `coin_balance` | integer >= 0 | Denormalized sum of `CoinTransaction`; recomputed by the nightly job |
| `last_evaluated_local_date` | date, nullable | Background jobs |
| `is_staff` | boolean | Admin access only |
| `deleted_at` | datetime, nullable | Account deletion grace period |

Social accounts (Google sign-in) are stored by django-allauth's own tables.

### Category

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `client_id` | | |
| `name` | string | Unique per user, case-insensitive |
| `color` | string `#RRGGBB` | |
| `deleted_at` | datetime, nullable | |

### Habit

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `client_id` | | |
| `category_id` | FK Category | Required |
| `type` | enum `positive`, `negative` | |
| `title` | string, max 80 | |
| `description` | text, nullable | |
| `link_mode` | enum `calendar`, `free` | |
| `linked_calendar_connection_id` | FK CalendarConnection, nullable | Required when `link_mode = calendar` |
| `linked_event_id` | string, nullable | Provider event id (single block) |
| `linked_series_id` | string, nullable | Provider recurring series id; exactly one of event or series when linked |
| `linked_block_status` | enum `active`, `orphaned`, nullable | R14 |
| `unit` | enum `minutes`, `hours`, `liters`, `grams`, `times`, `check` | Null for negative habits |
| `minimum` | decimal(10,2), nullable | Positive habits; `check` fixes 1 |
| `target` | decimal(10,2), nullable | >= minimum |
| `frequency` | enum `daily`, `weekly`, `monthly` | |
| `weekdays` | array of enum `mon..sun`, nullable | Specific days |
| `times_per_period` | integer, nullable | "X times per period"; exclusive with `weekdays` for weekly and monthly |
| `allow_multiple_logs_per_day` | boolean | Default true |
| `status` | enum `active`, `archived` | |
| `archived_at` | datetime, nullable | |
| `archive_reason` | enum `auto`, `manual`, nullable | R8 |
| `auto_freeze_enabled` | boolean | R19, default true |
| `current_streak` | integer | Denormalized, in frequency units (R5) |
| `longest_streak` | integer | Denormalized |
| `streak_started_at` | date, nullable | |
| `sort_order` | integer | Today view ordering |
| `deleted_at` | datetime, nullable | R7 |

### Reminder

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `habit_id`, `client_id` | | |
| `time_local` | time `HH:MM` | In the user's timezone |
| `weekdays` | array of enum, nullable | Null means the habit's due days |
| `enabled` | boolean | |

Fired by the client as local notifications in the MVP; server push is Phase 2.

### HabitLog

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `habit_id`, `client_id` | | `client_id` unique per user (R13) |
| `local_date` | date | The user's local date the log belongs to (R1) |
| `logged_at` | datetime (UTC) | Instant of the check-in |
| `value` | decimal(10,2) | In the habit unit; 1 for `check`; 0 allowed |
| `is_relapse` | boolean | Negative habits only (R4) |
| `source` | enum `manual`, `session` (`integration` reserved for Phase 2) | |
| `focus_session_id` | FK FocusSession, nullable | Set when `source = session` |
| `note` | string, nullable | Max 280 |
| `device_updated_at` | datetime | The device's `updated_at` used for last-write-wins |
| `server_seq` | bigint | Monotonic, for pull cursors |
| `deleted_at` | datetime, nullable | |

### HabitPeriodEvaluation

Server-generated snapshot of a closed period (R3 to R6), pull-only.

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `habit_id` | | |
| `period_start`, `period_end` | date | In the user's timezone |
| `frequency_at_eval` | enum | Snapshot |
| `minimum_at_eval`, `target_at_eval` | decimal, nullable | Snapshot (R6) |
| `value` | decimal | Period sum (positive) or clean days (negative) |
| `outcome` | enum `met`, `fully_achieved`, `partial`, `missed`, `clean`, `relapse`, `frozen`, `not_due` | |
| `streak_after` | integer | |
| `coins_granted` | integer | |
| `streak_freeze_id` | FK, nullable | When `outcome = frozen` |

Unique on `(habit_id, period_start)`.

### CalendarConnection

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id` | | |
| `provider` | enum `google_calendar` (Phase 2 adds values) | |
| `provider_account_id` | string | Provider's subject id |
| `account_email` | string | Shown masked |
| `access_token_enc`, `refresh_token_enc` | bytes | Encrypted at rest, key version in `token_key_version` |
| `token_key_version` | integer | Rotation |
| `expires_at` | datetime | |
| `scopes` | array of string | Must be read-only |
| `status` | enum `active`, `reauth_required`, `revoked` | |
| `selected_calendar_ids` | array of string | |
| `sync_tokens` | json `{calendar_id: sync_token}` | Per calendar |
| `last_sync_at`, `last_sync_error` | datetime, string nullable | |

Unique on `(user_id, provider, provider_account_id)`.

### CalendarEventCache

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `connection_id` | | |
| `calendar_id` | string | Provider calendar id |
| `provider_event_id` | string | Instance id |
| `series_id` | string, nullable | `recurringEventId` |
| `title` | string | Personal data |
| `starts_at`, `ends_at` | datetime (UTC) | |
| `is_all_day` | boolean | |
| `status` | enum `confirmed`, `tentative`, `cancelled` | |
| `provider_updated_at` | datetime | |

Unique on `(connection_id, calendar_id, provider_event_id)`. Only the fields
above are stored; no attendees, description or location.

### FocusPreset

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `client_id` | | |
| `name` | string | |
| `work_minutes` | integer 1..240 | |
| `break_minutes` | integer 0..60 | |
| `cycles` | integer, nullable | Null = open-ended |
| `long_break_minutes` | integer, nullable | |
| `long_break_every` | integer, nullable | Cycles between long breaks |
| `deleted_at` | datetime, nullable | |

### FocusSession

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `habit_id`, `client_id` | | |
| `preset_id` | FK FocusPreset, nullable | Reference only |
| `preset_snapshot` | json | Work, break, cycles, long break at start |
| `device_id` | string | Installation that owns the running session |
| `calendar_event_id` | FK CalendarEventCache, nullable | Block in progress at start |
| `started_at`, `ended_at` | datetime (UTC) | `ended_at` null while running |
| `pauses` | json array of `{paused_at, resumed_at}` | |
| `cycles_completed` | integer | |
| `focus_seconds` | integer | Server-authoritative (R16) |
| `status` | enum `working`, `paused`, `on_break`, `finished` | |
| `device_updated_at`, `server_seq`, `deleted_at` | | Sync |

### Milestone

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `habit_id` | | |
| `threshold_days` | integer in {7, 14, 30, 90, 180, 365} | |
| `reached_on` | date | |
| `message_key` | string | Translated on display |
| `status` | enum `new`, `seen`, `revoked` | R9 |

Unique on `(habit_id, threshold_days)`.

### WeeklyReport

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id` | | |
| `week_start`, `week_end` | date | By the user's week start day |
| `week_number` | integer | R12 |
| `lines` | json array `{habit_id, title, kind, minimum, average_or_total, unit, met, clean_days, due_days}` | R11 |
| `totals` | json `{habits_met, habits_fully_achieved, focus_minutes, coins_earned, freezes_used}` | |
| `generated_at` | datetime | Refreshed at week end |

Unique on `(user_id, week_start)`.

### CoinTransaction

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `client_id` | | `client_id` only for client-initiated spends |
| `kind` | enum `earn`, `spend`, `adjust` | R18 |
| `amount` | integer (signed) | |
| `balance_after` | integer | |
| `habit_id` | FK, nullable | |
| `period_start` | date, nullable | Unique with `(kind=earn, habit_id)` |
| `streak_freeze_id` | FK, nullable | For spends |
| `milestone_id` | FK, nullable | For bonuses |
| `reason` | string | Machine key |

### StreakFreeze

| Field | Type | Notes |
|---|---|---|
| `id`, `user_id`, `client_id` | | |
| `status` | enum `available`, `used`, `expired` | R19 |
| `purchased_at` | datetime | |
| `used_on_habit_id` | FK Habit, nullable | |
| `used_for_period_start` | date, nullable | |
| `used_at` | datetime, nullable | |

### Supporting entities

| Entity | Purpose |
|---|---|
| `Notice` | In-app notification: `kind` (`archived`, `milestone`, `report_ready`, `block_orphaned`, `reauth_required`), `payload`, `read_at` |
| `DataExport` | Export request: `status`, `file_path`, `expires_at`, `download_token_hash` |
| `AccountDeletionRequest` | `requested_at`, `confirmed_at`, `execute_after`, `executed_at` |
| `AuditEvent` | Security-relevant events: login, failed login, password change, calendar connect/disconnect, export, deletion, token rotation; `actor`, `action`, `ip_hash`, `user_agent`, no payload content |
| `ImportJob` | CSV import: `status`, `row_count`, `errors` (per row and field) |

## Indexes worth planning

- `HabitLog (user_id, habit_id, local_date)`, `HabitLog (user_id, server_seq)`,
  unique `HabitLog (user_id, client_id)`.
- `FocusSession (user_id, started_at)`, unique `(user_id, client_id)`.
- `CalendarEventCache (connection_id, starts_at)`, `(series_id)`.
- `HabitPeriodEvaluation (habit_id, period_start)` unique.
- `CoinTransaction (user_id, created_at)`.
