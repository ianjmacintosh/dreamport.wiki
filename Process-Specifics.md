# Process Specifics

This page explains how this project's process works. "Process" includes things like:

* What events happen and what their purpose is
* What things happen during those events
* How exactly we measure how long work takes

## Events

All events are stored as calendar events with reminders

### Daily scrum

**When:** 1pm, Wednesday to Saturday. On Tuesdays it's 1:30pm, right after planning. All times are BRT (Rio).

**Ownership:** Developers own the daily scrum. If the developers want someone to run part of it (moderate it, ask questions, facilitate, whatever), they can ask, but the developers always own the meeting.

**Order:**
1. **Sprint goal.** Start by revisiting the sprint goal. Is it at risk?
2. **Work in progress.** Review each item in progress, one at a time, and agree what will happen to it today.
3. **Next work.** If a developer has availability, the team decides together what to start next.

**Tracking:** the team records each item's issue number, start time, and finish time in [Flow-Metrics](Flow-Metrics).

**Decisions:** the daily scrum doesn't settle decisions that need the product owner's confirmation. Those go to the planning page or the issue, after Ian confirms them.

## Flow metrics

Table and dates: [Flow-Metrics](Flow-Metrics).

### Start of work

An item has started the very first millisecond after its "Iteration" field is matches an iteration with a "Start date" that has already elapsed

* If the iteration field is set to a future iteration, it starts the moment that iteration's start date elapses.
* If the iteration field is set to an iteration that has already started, it starts the moment the iteration field is set.

An item has started when its **Iteration** field is set to the current iteration and "today" falls within that iteration's date range.

- **Start time:** the timestamp when the Iteration field was set. A Ready item with an iteration set has started, so Ready is not a separate stage.
- **Finish time:** the timestamp when the item's status became Done.
- **Format:** timestamps in UTC, to the minute, written as `2026-11-05 01:22 UTC`. Work with AI moves in minutes and hours, so dates alone hide too much.
- **Gap:** GitHub doesn't record when a project custom field such as Iteration is set. The issue timeline and the item's `updatedAt` don't help. Until it's recorded going forward, use the nearest recorded event and say so in the table.

### Recording the Iteration field

When an item's Iteration field is set, the team records it on the issue in the same step:

`Iteration set: PW12 at 2026-11-05 01:22 UTC`

The can happen through the CLI or through the GitHub Web-based UI, but the most important thing is that it happens so it can be read later for tracking.

- **Why a comment:** it's on the issue, it's readable by the API, and the flow table reads from it.

# Related

- [PW12-Planning](PW12-Planning)
- [Flow-Metrics](Flow-Metrics)
