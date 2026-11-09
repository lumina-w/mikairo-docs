# Glossary

Last updated: 09-11-2026

Canonical names used in every Kairo document and, later, in code. Entity
names match `../data-model/erd.md`. A rename happens everywhere in one change.

| Term | Definition |
|---|---|
| **Habit** | Something the user wants to do regularly (positive) or stop doing (negative). Has a type, a title, a description, a category, a link mode, a unit, a minimum, a target, a frequency, reminders and a status. Entity `Habit`. |
| **Positive habit** | A habit to implement. It is **met** on a period when the logged value reaches the minimum, and **fully achieved** when it reaches the target. |
| **Negative habit** | A habit to quit. Each day is marked **clean** or a **relapse** is logged. Its streak counts days since the last relapse. Minimum and target do not apply. |
| **Linked habit** | A habit with link mode `calendar`: it is associated with one calendar block or a recurring event series of a connected calendar. It is the only kind of habit that can have focus sessions. |
| **Free habit** | A habit with link mode `free`: done throughout the day with no calendar block (drinking water). It never has focus sessions. |
| **Category** | A user-created grouping of habits with a name and a color. No limit. Entity `Category`. |
| **Unit** | How a habit is measured: `minutes`, `hours`, `liters`, `grams`, `times` or `check` (done / not done). |
| **Minimum** | The value a positive habit must reach in a period to count as met. Example: water, minimum 1.5 L. |
| **Target** | The value a positive habit aims for in a period. Reaching it is a full achievement. Target is greater than or equal to minimum. Example: water, target 2 L. |
| **Frequency** | How often the habit is evaluated: `daily`, `weekly` or `monthly`, with either specific weekdays or "X times per period". |
| **Period** | The unit of evaluation implied by the frequency: a day, a week (starting on the user's week start day) or a calendar month, in the user's timezone. Streaks and the archive count periods. |
| **Check-in** | The act of logging a value for a habit on a date. A check-in creates or updates a `HabitLog`. A habit can have one or several check-ins per day. |
| **HabitLog** | One logged value for a habit on a date, with a source (`manual` or `session`), a client-generated UUID and `updated_at`. Entity `HabitLog`. |
| **Source** | Where a `HabitLog` came from: `session` (focus minutes added by the sessions module, preferred) or `manual` (entered by the user). |
| **Streak** | Consecutive periods in which a habit was met (positive) or stayed clean (negative). Counted in the habit's frequency unit. Broken by a missed period or a relapse, unless a streak freeze covers the period. |
| **Relapse** | A logged event on a negative habit meaning the user did the thing they want to quit. Resets the streak. |
| **Clean day** | A day on which a negative habit had no relapse. |
| **Streak freeze** | A protector bought with coins that saves one missed period: the streak continues as if the period had been met. Entity `StreakFreeze`. Price is the configurable parameter `STREAK_FREEZE_COST`. |
| **Coins** | The gamification currency. Earned by meeting habits (parameters `COINS_PER_*`), spent on streak freezes. Every movement is a `CoinTransaction`. |
| **Archive** | Where a habit goes after 30 consecutive compliant periods. It stays loggable but leaves the priority list of the Today view. Status `archived`. The user can also archive by hand. |
| **Milestone** | An in-app congratulation and motivation message at 7, 14, 30, 90, 180 and 365 consecutive compliant days, for positive and negative habits. Entity `Milestone`. |
| **Session** (focus session) | A pomodoro-style block of work on a linked habit: work and break intervals, optional cycles and long break. Only real focus minutes count. Entity `FocusSession`. |
| **Focus preset** | A saved session configuration: the defaults 25/5 and 50/10 plus custom ones (work, break, cycles, optional long break). Entity `FocusPreset`. |
| **Calendar connection** | A user's authorization for Kairo to read one external calendar provider (Google Calendar in the MVP), with encrypted tokens and the list of selected calendars. Entity `CalendarConnection`. |
| **Calendar block** | A cached event of a connected calendar. A linked habit points at a block or a recurring series. Entity `CalendarEventCache`. |
| **Week header** | The label of the current week: ISO-style week number and the date range, computed from the user's week start day. Example: "Week 46 · Nov 9 to 15". |
| **Weekly report** | An in-app summary generated on the last day of the user's week, detailing each habit against its minimum. Entity `WeeklyReport`. |
| **Outbox** | The client-side queue of pending changes made offline, replayed to the server when the connection returns. |
| **Last-write-wins** | The conflict rule of the sync protocol: the version with the latest `updated_at` is kept. |
| **Today view** | The main screen: the habits due today in priority order, with quick check-in. |
| **MVP** | The only scope under construction until it is complete. Defined in `mvp-scope.md`. |
| **Phase 2 / Phase 3+** | Everything else, listed only in `../ROADMAP.md`. |
