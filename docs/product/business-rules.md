# Business rules

Last updated: 09-11-2026

Every rule has an identifier (`R1`, `R2`, ...) that other documents and, later,
tests reference. Examples use the glossary terms (`glossary.md`) and the
entities of `../data-model/erd.md`. All computations happen in the user's
timezone unless a rule says otherwise.

## Time and periods

### R1. The user's timezone defines "today"

- Every date boundary (day, week, month) is computed in the user's IANA
  timezone stored on the account, never in the server's or the browser's
  current timezone.
- A `HabitLog` stores `logged_at` as a UTC instant plus the `local_date`
  (`YYYY-MM-DD`) it belongs to, computed on the device with the user's
  timezone at logging time. Reports group by `local_date`.

Edge cases:

- **The user changes timezone.** Past logs keep their `local_date`; nothing is
  recomputed retroactively. From the change onward, new logs use the new
  timezone. The weekly report of a week that spans the change uses the
  timezone in force at generation time.
- **Travel without changing the setting.** The device logs with the account
  timezone, not the device's. The Settings view shows a notice when the two
  differ, with a one-tap switch.
- **Daylight saving transitions.** A day with 23 or 25 hours is still one
  `local_date`. Durations of sessions are computed from UTC instants, so a
  session across a transition counts its real minutes.

### R2. Period boundaries

- Daily period: one `local_date`.
- Weekly period: seven days starting on the user's week start day.
- Monthly period: the calendar month in the user's timezone.
- A habit is evaluated once per period of its frequency. "X times per period"
  habits are met when the count of qualifying days or logs in the period
  reaches X.

## Compliance

### R3. Positive habit: met and fully achieved

- The period value is the **sum** of the `HabitLog` values of the period for
  units `minutes`, `hours`, `liters`, `grams` and `times`, and 1 if any
  check exists for unit `check`.
- Met: period value >= minimum.
- Fully achieved: period value >= target.
- Partial: 0 < period value < minimum.
- Missed: period value = 0 at period end (or a streak freeze applied, see R19).

Example: water, minimum 1.5 L, target 2 L. Logs of 0.5 L, 0.7 L and 0.4 L sum
1.6 L: met, not fully achieved.

Edge cases:

- **Several logs per day** are allowed and summed (R3), never averaged.
- **A log with value 0** is allowed (an explicit "nothing today") and does not
  count as met.
- **Negative values** are rejected.
- **Hours and minutes** are stored in the habit's unit; a session (R16) adds
  minutes, converted to hours with two decimals when the habit unit is hours.

### R4. Negative habit: clean days and relapses

- Each `local_date` is **clean** unless a relapse log exists for it. A relapse
  is a `HabitLog` with `is_relapse = true`; several relapses on one day still
  count as one relapse day.
- The streak is the number of consecutive clean days up to today, counted
  since the last relapse day (exclusive), bounded by the habit's creation
  date.
- No minimum or target applies. The weekly report shows "X of 7 days clean".

Edge cases:

- **Relapse logged for a past day** resets the streak as of that day and
  recomputes later milestones (R9): milestones that no longer hold are marked
  `revoked`, not deleted.
- **A negative habit with frequency weekly or monthly** is evaluated per
  period: the period is met when it has no relapse day.

### R5. Streaks count in the frequency unit

- A daily habit's streak counts days, a weekly habit's streak counts weeks, a
  monthly habit's counts months.
- A period counts toward the streak when it is met (positive) or clean
  (negative), or when a streak freeze covers it (R19).
- The current period does not break the streak until it ends; the Today view
  shows it as "in progress".

### R6. Habit edited mid-period

- Changing minimum, target, unit or frequency applies from the **current
  period onward**. Past periods keep the values that were in force, stored as
  a snapshot on the period evaluation (`HabitLog` keeps the raw value; the
  evaluation stores `minimum_at_eval` and `target_at_eval`).
- Changing the unit resets the current period's value to 0 and asks the user
  to confirm; past logs keep their original unit for display.
- Changing frequency recomputes the current streak from the stored period
  evaluations; the streak never increases because of a frequency change.

### R7. Habit deletion versus archive

- Deleting a habit is a soft delete: logs and sessions stay for export and
  dashboards until the account is deleted; the habit disappears from every
  view and its streak stops.
- Archive (R8) is reversible and keeps everything visible in the Archive view.

## Archive and milestones

### R8. Automatic archive after 30 consecutive compliant periods

- When a habit reaches 30 consecutive compliant periods (R5), the nightly job
  sets `status = archived`, `archived_at = now`, `archive_reason = auto` and
  creates an in-app notice.
- An archived habit stays loggable; new logs still count toward its history
  and its streak. It leaves the priority section of the Today view.
- The user can unarchive it; automatic archive triggers again only after 30
  new consecutive compliant periods counted from the unarchive date.
- Manual archive is always available with `archive_reason = manual`.

### R9. Milestones at 7, 14, 30, 90, 180 and 365 days

- For positive and negative habits, when the streak **in days** reaches a
  threshold, one `Milestone` per habit and threshold is created with a
  congratulation and motivation message in the user's language.
- For weekly and monthly habits, the streak in days is the number of days
  covered by the consecutive compliant periods.
- A milestone is shown once, on the next app open, and stays listed in the
  habit history.
- If a retroactive relapse or a log deletion breaks the streak that earned a
  milestone, the milestone is marked `revoked` and hidden, never deleted
  (audit trail).

## Reports and week

### R10. Habits at risk

- A habit is at risk when the current period is more than 70 percent elapsed
  and the period value is below the minimum (positive), or when the user
  logged a relapse in the last 7 days (negative). The threshold is the
  configurable parameter `AT_RISK_ELAPSED_RATIO` (default 0.7).

### R11. Weekly report

- Generated by the background job during the last day of the user's week
  (R12), after 20:00 local time, and again at week end if new logs arrived
  (`generated_at` updated, same `WeeklyReport` row).
- One row per active habit of the week, in the template "<title>: minimum
  <minimum> <unit>, average <average> <unit>, <met | not met>" for positive
  habits with daily frequency (average of the daily values over the days the
  habit was due), "<title>: total <value> <unit>, <met | not met>" for weekly
  and monthly positive habits, and "<title>: <clean days> of <due days> days"
  for negative habits.
- Includes totals: habits met, habits fully achieved, focus minutes, coins
  earned, streak freezes used.
- Shown in the Week view; never emailed or exported as PDF in the MVP.

Example: "Water: minimum 1.5 L, average 1.6 L, met. Quit smoking: 5 of 7
days."

### R12. Week header and week start day

- The week is the seven days starting on the user's week start day. The week
  number is computed with the user's week start: week 1 is the week that
  contains January 4 (ISO rule) shifted to start on the configured day.
- Header format: "Week <n> · <short range>", localized (es: "Semana 46 · 9 al
  15 de nov", en: "Week 46 · Nov 9 to 15"). The middle dot is the only
  separator allowed.
- **Changing the week start day** applies from the current week: the current
  week is redefined to the week containing today under the new start day, the
  weekly report of that week is regenerated with the new boundaries, and past
  reports are not recomputed. Streaks of weekly habits are recomputed from
  stored period evaluations; a period that becomes shorter than seven days
  because of the change is evaluated on the days it has.

## Offline and sync

### R13. Idempotent logs

- Every `HabitLog`, `FocusSession` and `CoinTransaction` created on a device
  carries a `client_id` (UUID v4 generated on the device) and the device's
  `updated_at`.
- The server upserts by `(user, client_id)`: a replayed entry with the same
  `client_id` updates the row or is ignored when older, never duplicated.
- Conflict rule: last-write-wins by `updated_at`. On equal `updated_at` the
  server copy wins. The losing version is returned in the sync response under
  `rejected` with the reason, so the client can show it in the sync report.
- Protocol detail in `../architecture/offline-sync.md`.

Edge cases:

- **Duplicate offline logs.** The same check-in sent twice (retry after a
  timeout) has the same `client_id`: one row.
- **The same habit logged on two offline devices.** Two different
  `client_id`s: both rows are kept and summed (R3). That is correct: they are
  two check-ins.
- **Edit of a log on two devices.** Same `client_id`, two `updated_at`: the
  latest wins, the other goes to `rejected`.
- **Clock skew.** The server rejects an `updated_at` more than 24 hours in the
  future, replacing it with the server time and flagging the entry.

### R14. Calendar block removed

- When an incremental sync reports a linked block or series as cancelled or
  missing, the habit keeps `link_mode = calendar`, gets
  `linked_block_status = orphaned` and keeps all history and sessions.
- The Today view shows the habit with a notice "Calendar block no longer
  exists" and offers: relink to another block, convert to a free habit, or
  archive. Nothing is deleted automatically.
- A session cannot start on an orphaned habit until it is relinked.

## Sessions

### R15. A session needs a linked habit and a connected calendar

- Starting a session requires an active `CalendarConnection` and a habit with
  `link_mode = calendar` and `linked_block_status = active`. Validated on the
  client (button disabled with reason) and on the server (422 with a problem
  detail, `../api/README.md`).
- Free habits never have sessions. Manual logs are the only way to add time to
  them.

### R16. Only real focus minutes count

- A session has `started_at`, optional pauses (`paused_at`, `resumed_at`
  pairs), `ended_at` and `focus_seconds` = sum of work intervals actually
  elapsed, excluding pauses and breaks. Skipping a break adds no focus time.
- The timer is derived from timestamps, never from an interval counter, so a
  backgrounded tab, a locked phone or an offline device compute the same
  value when they resume.
- Finishing early keeps the focus seconds accumulated so far. A session is
  never deleted because it was short.
- At finish, the session creates or updates one `HabitLog` per `local_date`
  with `source = session`, value = focus minutes converted to the habit unit
  (minutes or hours; sessions are not allowed on habits with other units).

Example: minimum 2 h, target 4 h. Two sessions of 1 h 15 min each log 2.5 h:
met, not fully achieved.

Edge cases:

- **Session across midnight.** Focus seconds are split at the user's local
  midnight into two `HabitLog`s, one per `local_date`, each with its own
  `client_id` derived deterministically from the session id and the date.
- **Session across a week boundary.** Same split; each part counts in its
  week.
- **Device sleeps mid-session.** On resume the client recomputes elapsed time
  from `started_at` and the pause history; if the work interval ended while
  asleep, the session is marked ended at the planned end time.
- **Block in progress.** If a cached calendar block of the linked series is in
  progress at `started_at`, the session stores its `calendar_event_id`.

### R17. Manual logs on linked habits

- Allowed, with `source = manual`. Dashboards show session time and manual time
  separately (`planned_vs_logged`). The weekly report sums both.

## Gamification

### R18. Coins

- Parameters (server configuration, values in `../VARIABLES.md`):
  `COINS_PER_MET_PERIOD` (5), `COINS_PER_FULL_ACHIEVEMENT` (5, extra on top
  of met), `COINS_PER_CLEAN_DAY` (5, negative habits), `COINS_MILESTONE_BONUS`
  (5, per milestone).
- Example: a positive daily habit that reaches its target earns 10 coins for
  the day (5 met plus 5 full achievement); a week of clean days on a negative
  habit earns 35 coins; reaching the 7-day milestone adds 5.
- Coins are granted when a period closes as met (or a day closes clean), by
  the nightly job, never at check-in time, so an edit within the period cannot
  farm coins. Each grant is one `CoinTransaction` with `kind = earn` and a
  reference to the habit and period.
- A later edit that unmakes a met period creates a compensating
  `CoinTransaction` with `kind = adjust`; balances can go to zero but never
  below.

### R19. Streak freeze

- Price: `STREAK_FREEZE_COST` coins (100). Buying creates a `StreakFreeze`
  with `status = available` and a `CoinTransaction` with `kind = spend`.
- When the nightly job finds a missed period on a habit with a streak of at
  least one period, and the user has an available freeze, it applies the
  freeze automatically (`status = used`, `habit`, `period_start`) and the
  period counts as compliant for streak purposes only: no coins are earned for
  a frozen period and it does not count toward the 30 periods of R8.
- At most one freeze per habit per week (`MAX_FREEZES_PER_HABIT_WEEK`, default
  1). The user can disable auto-apply per habit.

## Import

### R20. CSV import

- The template has one row per habit with columns: `title`, `description`,
  `type` (`positive` | `negative`), `category` (name, created if missing after
  confirmation), `link_mode` (`free` only in CSV; calendar links are made in
  the app), `unit`, `minimum`, `target`, `frequency`, `weekdays`
  (`mon,tue,...`), `times_per_period`, `reminders` (`HH:MM;HH:MM`).
- Each row is validated with the same rules as the habit form. Errors are
  reported per row and field. The user chooses "import valid rows" or "fix and
  retry".
- Import is online-only in the MVP (it runs on the server and can create many
  rows); the UI says so when offline.
