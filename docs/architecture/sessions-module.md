# Sessions module

Last updated: 09-11-2026

The pomodoro-style focus session module. Implements MVP item 11 and rules R15,
R16 and R17 of `../product/business-rules.md`.

## Preconditions

- An active `CalendarConnection` for the user.
- A habit with `link_mode = calendar`, `linked_block_status = active`, unit
  `minutes` or `hours`, status active or archived.
- Validated twice: the client disables the start action and explains why; the
  server answers `422` with a problem detail (`type: .../session-precondition`)
  listing the failed precondition. Free habits never pass.

## Presets

`FocusPreset`: `name`, `work_minutes`, `break_minutes`, `cycles` (optional,
null means open-ended), `long_break_minutes` (optional), `long_break_every`
(cycles between long breaks, optional). Two presets are created for each
user **on first use of the module, on request**, not as default data: the
Sessions view offers "25/5" and "50/10" as suggestions and creates the row
only when the user picks one. Custom presets are unlimited.

## State machine

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> working: start
    working --> paused: pause
    paused --> working: resume
    working --> on_break: work interval ends
    on_break --> working: break ends or skip break
    on_break --> paused: pause
    working --> finished: finish
    paused --> finished: finish
    on_break --> finished: finish
    finished --> [*]
```

- `start` records `started_at` (UTC), the preset snapshot (work, break,
  cycles, long break) and, when a cached calendar instance of the linked
  series is in progress, its `calendar_event_id`.
- `pause` and `resume` append to `pauses` (list of `{paused_at, resumed_at}`);
  the client stores them in Dexie immediately.
- The work interval end and the break end are computed from timestamps: the
  client schedules a local notification for the computed instant and, when
  the app regains focus, compares `now` with the expected transitions to catch
  up (R16).
- `finish` sets `ended_at` and computes `focus_seconds`.

## Focus time computation

```
focus_seconds = sum over work intervals of (interval_end - interval_start)
                minus pauses that overlap each work interval
```

- Breaks never count. Skipping a break shortens the session, it adds no focus.
- A session finished during a break counts the completed work intervals only.
- The value is computed identically on the client (for immediate display) and
  on the server (authoritative, from the stored timestamps). A mismatch over
  60 seconds is logged for diagnostics and the server value is kept.

## Logging into the habit

At `finish` (or when the server receives a finished session through sync), the
server creates or updates `HabitLog`s with `source = session`:

- One log per `local_date` the session touched (split at the user's local
  midnight, R16 edge case), `client_id` derived deterministically from
  `(session.client_id, local_date)` so retries never duplicate.
- Value in the habit unit: minutes, or hours with two decimals.
- The day's sessions add up through the normal period value sum (R3).

Example: habit "Deep work", minimum 2 h, target 4 h. Two sessions of 75 focus
minutes log 2.5 h: met, not fully achieved.

Manual logs on the same habit are allowed with `source = manual` and shown
separately in the dashboard (planned versus logged, session versus manual).

## Notifications

- End of work and end of break: local notification with sound and vibration
  (Notifications API + Vibration API when available), scheduled by the client
  from the computed transition instants.
- iOS limitations, to be stated in the app and the landing FAQ: notifications
  require the PWA installed to the home screen (iOS 16.4+), and background
  timers are not guaranteed; when the app is reopened it catches up from the
  timestamps, so no focus time is lost even if the alert did not fire.
- Server push is Phase 2 and is only listed in `../ROADMAP.md`.

## Offline behavior

- Every action writes to Dexie and the outbox; the running session survives a
  reload (persisted state) and an offline period (timestamps).
- A session finished offline syncs later; the server recomputes
  `focus_seconds` from the timestamps and creates the logs.
- Two devices cannot run the same session: a session belongs to the device
  that started it (`device_id`); the other device sees it read-only once
  synced.

## Data

`FocusSession` fields are listed in `../data-model/erd.md`. The preset
snapshot is copied onto the session so editing or deleting a preset never
changes history.

## Dashboard contributions

- Focus minutes per habit and per category (sum of `focus_seconds` by
  `local_date`).
- Planned hours (duration of linked cached calendar blocks in the period)
  versus logged hours, split by source.
