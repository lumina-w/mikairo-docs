# Background jobs

Last updated: 09-11-2026

Celery tasks of `kairo-back`, their schedule and what they own. Redis is the
broker and result backend; Celery Beat holds the schedule
(`django-celery-beat`, database scheduler). Every task is idempotent and safe
to re-run.

## Schedule

| Task | Frequency | Owner app | What it does | Rules |
|---|---|---|---|---|
| `sync_calendar_connection(connection_id)` | Every 15 min per active connection (fan-out from `enqueue_calendar_syncs`); also on manual request (throttled 1/min per user) | `integrations` | Incremental `syncToken` sync of selected calendars, cache update, orphan flagging, `410` full resync | R14 |
| `enqueue_period_evaluations()` | Every hour at :05 | `habits` | Finds users whose local time just passed midnight (timezone buckets) and enqueues `evaluate_user_periods(user_id)` | R1, R2 |
| `evaluate_user_periods(user_id)` | Per user, after local midnight | `habits`, `gamification` | Closes finished periods: computes met / fully achieved / clean, writes `HabitPeriodEvaluation`, applies streak freezes, grants coins, updates streaks, creates milestones, archives habits at 30 periods, creates notices | R3 to R9, R18, R19 |
| `generate_weekly_reports()` | Every hour at :15 | `reports` | For users whose last week day is today and local time >= 20:00, generates or refreshes the `WeeklyReport`; refreshes again at week end if new logs arrived | R11, R12 |
| `send_email(template, user_id, context)` | On demand | `accounts` | Verification, password recovery, deletion confirmation, export ready, through Brevo; retries with backoff on transient failures | MVP items 1, 15 |
| `build_data_export(export_id)` | On demand | `accounts` | Produces the JSON + CSV archive, stores it with a signed, expiring download link, emails the user | MVP item 15 |
| `execute_account_deletion(request_id)` | Daily at 03:00 UTC for confirmed requests past the grace period | `accounts` | Revokes calendar tokens, deletes user data, writes an anonymized audit event | Privacy |
| `purge_tombstones()` | Daily at 04:00 UTC | `sync` | Deletes soft-deleted rows older than 90 days | `offline-sync.md` |
| `purge_expired_artifacts()` | Daily at 04:30 UTC | `accounts`, `core` | Removes expired export archives, OAuth states, used tokens | Security |
| `rotate_token_encryption(key_version)` | Manual | `integrations` | Re-encrypts stored tokens with a new key version | Security |
| `import_habits_csv(job_id)` | On demand for files above a size threshold | `imports` | Validates and creates habits, writes the per-row report | R20 |

Celery Beat is a single instance; a Redis lock per task name prevents overlap
when a run outlasts its interval.

## Timezone buckets

`enqueue_period_evaluations` groups users by the UTC offset of their IANA
timezone at that moment (DST aware) and enqueues the users whose local time is
between 00:00 and 01:00. A user is evaluated at most once per local date
(`last_evaluated_local_date` on the user); a missed hour (worker down) is
caught up on the next run because the task evaluates every closed period not
yet evaluated, not just yesterday's.

## Idempotency and retries

- Evaluations are keyed by `(habit, period_start)`; re-running recomputes and
  updates the same row and never duplicates coins (`CoinTransaction` has a
  unique `(kind, habit, period_start)` for `earn`).
- Milestones are unique per `(habit, threshold)`.
- Calendar syncs store the `syncToken` only after a successful apply.
- Transient failures retry with exponential backoff (max 5); permanent
  failures create an in-app notice when the user needs to act (reauthorize
  calendar) and are logged otherwise.

## Observability

- Every task logs start, end, duration and counts (never user content).
- Failure alerts: a task that fails its last retry writes an `AuditEvent` with
  `severity = error`; the deployment document describes how logs are read on
  the VPS.

## Not in the MVP

- Server-sent push reminders (Phase 2).
- Weekly report PDF or email (Phase 2).
- Any job that writes to an external calendar (never).
