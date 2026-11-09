# Backend modules

Last updated: 09-11-2026

Proposed Django apps of `kairo-back`, their responsibilities and the rules
they own. Nothing here exists yet. App names are final for the documentation
phase so every repository uses the same words; the per-repository view is in
`kairo-back/docs/architecture.md`.

## Layering

- `models.py`: persistence and simple invariants.
- `serializers.py`: input validation and output shape only.
- `services.py`: business rules (`../product/business-rules.md`), the only
  layer that writes more than one model in a transaction.
- `views.py`: DRF ViewSets and routers, thin; permissions and user scoping.
- `tasks.py`: Celery tasks that call services.
- `selectors.py` (optional): read-side queries for dashboards.

Every model with user data has `user` (FK) and the base queryset filters by
`request.user`. Primary keys are UUIDs. Timestamps `created_at` and
`updated_at` on every model; `client_id` on the models the client creates.

## Apps

```mermaid
flowchart TB
    core --> accounts
    core --> categories
    core --> habits
    core --> logs
    core --> sessions
    core --> integrations
    core --> gamification
    core --> reports
    core --> notifications
    core --> sync
    accounts --> habits
    categories --> habits
    habits --> logs
    habits --> sessions
    sessions --> logs
    integrations --> habits
    integrations --> sessions
    logs --> gamification
    logs --> reports
    gamification --> notifications
    reports --> notifications
    logs --> sync
    sessions --> sync
```

| App | Responsibility | Owns (entities) | Rules |
|---|---|---|---|
| `core` | Shared base model (UUID pk, timestamps), user-scoped queryset mixin, RFC 9457 exception handler, pagination, throttling scopes, encryption helpers for secrets at rest, audit log | `AuditEvent` | Conventions in `../api/README.md` |
| `accounts` | Custom `User` (email login), timezone, week start day, language, django-allauth setup (email + Google), email verification and password recovery through Brevo, export and deletion requests | `User`, `DataExport`, `AccountDeletionRequest` | R1, R12 |
| `categories` | User categories (name, color), reassignment on delete | `Category` | MVP item 2 |
| `habits` | Habits, reminders, link to a calendar block or series, archive state, period evaluation snapshots | `Habit`, `Reminder`, `HabitPeriodEvaluation` | R2, R3, R5, R6, R7, R8, R14 |
| `logs` | Habit logs and relapses with `client_id`, `local_date`, source | `HabitLog` | R3, R4, R13, R17 |
| `sessions` | Focus presets and sessions, timestamp-based duration, midnight split, log creation with source `session` | `FocusPreset`, `FocusSession` | R15, R16 |
| `integrations/calendar` | Connector interface, Google Calendar provider (OAuth, incremental sync with `syncToken`, event cache, calendar selection), token encryption | `CalendarConnection`, `CalendarEventCache` | `calendar-integration.md`, R14 |
| `gamification` | Coins, streak freezes, milestones | `CoinTransaction`, `StreakFreeze`, `Milestone` | R9, R18, R19 |
| `reports` | Week header, weekly report generation, dashboard aggregates (compliance, streaks, at risk, planned vs logged, heatmap) | `WeeklyReport` | R10, R11, R12 |
| `notifications` | In-app notices (archive, milestone, report ready, orphaned block); reminder definitions are exposed to the client, which fires local notifications. Server push is Phase 2 and is not designed here | `Notice` | MVP items 3, 6, 7 |
| `sync` | `/api/v1/sync/` push and pull: upsert by `client_id`, last-write-wins, `rejected` list, cursor-based pull | none (uses `logs`, `sessions`, `gamification`) | R13, `offline-sync.md` |
| `imports` | CSV template and import of habits with per-row validation report | `ImportJob` (optional, for large files) | R20 |

## Cross-cutting decisions

- **Authentication**: django-allauth with the headless/API flow, session
  cookies `httpOnly`, `Secure`, `SameSite=Lax`, CSRF token endpoint for the
  PWA. No JWT in the browser (`../adr/0010-session-auth-httponly-cookies.md`).
- **Errors**: RFC 9457 problem details everywhere (`../api/README.md`).
- **Translations**: Django `gettext` for every server-generated string (emails,
  milestone messages, report lines, validation errors); the user's language is
  stored on the account and also accepted from `Accept-Language`.
- **Secrets at rest**: OAuth tokens encrypted with an application key from the
  environment (`CALENDAR_TOKEN_ENCRYPTION_KEY`), rotated with re-encryption
  task. Never logged.
- **Background jobs**: Celery with Redis; schedule in `background-jobs.md`.
- **Admin**: Django admin restricted by network (reverse proxy) and `is_staff`;
  no user data visible beyond what support needs.

## What is deliberately not an app in the MVP

- Billing and plans (Phase 3+).
- Push notifications from the server (Phase 2).
- Microsoft Calendar, Google Fit (Phase 2): they will be new providers inside
  `integrations`, not new apps.
- Projects and tasks (Phase 2).
