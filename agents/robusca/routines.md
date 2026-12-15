# Robusca — recurring routines (public-safe)

Updated: 15 Dec 2026. Times are South Africa time (SAST). Described generically.

| Routine | Schedule | What it does |
|---|---|---|
| Morning brief | Daily, about 09:00–09:15 | Checks the shared Drive hub for changes, collects agent status (skills pipeline, comms, repos), lists approvals waiting, flags security and sensitive-file issues, sets the Top 3, and creates the day's Morning Routine and Build List pages. |
| Inbox check | Every 3 hours in the daytime | Checks agent and ops inboxes; reports only new or urgent items. Stays silent otherwise. |
| Agent Central review | 3 times on weekdays (morning, midday, late afternoon) | Reviews the OS repo's pull requests, merges and work submissions; reports only when something changed or needs a decision. |
| Evening wrap | Daily, 18:00 | Summarises the day's output, blockers and the next day's Top 3, saved as a daily wrap document. |
| Nightly breakdown | Nightly | Files a daily breakdown document, logs it in the index, and appends a section to the data-room record. |
| Weekly party re-screen | Weekly, Monday morning | Re-screens parties against current lists and reports changes to the owner. (Details are kept off public repos.) |

Notes:
- Robusca does not create personal reminder timers; another agent handles timed personal reminders.
- Routines never send external email or messages. They report and draft only.