# Process Specifics

How the team runs its sprint events and records flow. The PW12 planning and retro pages are the examples. This page is the rules.

Status: **draft, not yet confirmed by Ian.** Items marked *(to confirm)* are proposals.

## Daily scrum

**When:** Wednesday to Saturday at 1pm, with a reminder on the calendar. On Tuesdays it runs at 1:30pm, right after planning. *(Reminder timing to confirm.)*

**Ownership:** the developers own the daily scrum. If the developers want someone to run it on their behalf, they can ask, but the developers always own the meeting.

**Order:**
1. **Sprint goal.** Start by revisiting the sprint goal. Is it at risk?
2. **Work in progress.** Review each item in progress, one at a time, and agree what will happen to it today.
3. **Next work.** If a developer has availability, the team decides together what to start next.

**WIP count:** recorded once per day, during the daily scrum. WIP is the number of items with status In progress in the current iteration. The count goes on the [Flow-Metrics](Flow-Metrics) page. *(Where it's logged to confirm.)*

**Decisions:** the daily scrum doesn't settle decisions that need the product owner's confirmation. Those go to the planning page or the issue, after Ian confirms them.

**Reminders:** the calendar event for each daily scrum has a reminder on Ian's phone. Feeds don't alarm, so the reminder is the check.

**Retro check:** at the retro, the team checks whether every daily scrum happened, whether the reminder fired each day, and whether the WIP count is recorded for every day.

## Flow metrics

Table and dates: [Flow-Metrics](Flow-Metrics).

### Start of work

An item has started when its **Iteration** field is set to the current iteration and today falls within that iteration's date range.

- **Start time:** the timestamp when the Iteration field was set. A Ready item with an iteration set has started, so Ready is not a separate stage.
- **Finish time:** the timestamp when the item's status became Done.
- **Format:** timestamps in UTC, to the minute, written as `2026-11-05 01:22 UTC`. Work with AI moves in minutes and hours, so dates alone hide too much.
- **Gap:** GitHub doesn't record when a project custom field such as Iteration is set. The issue timeline and the item's `updatedAt` don't help. Until it's recorded going forward, use the nearest recorded event and say so in the table.

### Recording the Iteration field

When an item's Iteration field is set, the team records it on the issue in the same step:

`Iteration set: PW12 at 2026-11-05 01:22 UTC`

- **Through the CLI:** the command that sets the field also posts this comment.
- **In the GitHub UI:** the set time isn't captured automatically. At the daily scrum board check, compare each item's Iteration field with its issue comments, and add the comment with the time it was set, or the closest known time, marked as reconstructed.
- **Why a comment:** it's on the issue, it's readable by the API, and the flow table reads from it.

## Related

- [PW12-Planning](PW12-Planning)
- [Flow-Metrics](Flow-Metrics)
