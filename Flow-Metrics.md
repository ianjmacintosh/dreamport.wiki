# Flow Metrics

Times are UTC, to the minute. Source: GitHub issues and the project board. See [Process Specifics](Process-Specifics) for the rules.

We track each item's issue number, start time, and finish time. WIP is inferred from those times when needed, not counted separately.

## Start and finish

| PBI Number | Start Time | Finish Time | Add'l notes |
|---|---|---|---|
| #213 | 2026-10-29 20:01 UTC | 2026-10-30 20:22 UTC | Parent item. See note 3. See note 1 |
| #214 | 2026-10-29 20:01 UTC | 2026-10-30 16:36 UTC | See note 1 |
| #215 | 2026-10-29 20:01 UTC | 2026-10-30 17:09 UTC | See note 1 |
| #216 | 2026-10-29 20:01 UTC | 2026-10-30 18:04 UTC | See note 1 |
| #217 | 2026-10-29 20:01 UTC | 2026-10-30 19:14 UTC | See note 1 |
| #225 | 2026-10-31 16:24 UTC | 2026-10-31 17:38 UTC | See note 1 |
| #229 | 2026-11-04 16:29 UTC | | Parent item. See note 3. See note 2 |
| #230 | 2026-11-05 01:22 UTC | 2026-11-05 21:44 UTC | See note 2 |
| #231 | 2026-11-05 01:22 UTC | | See note 2 |
| #232 | 2026-11-05 01:22 UTC | | See note 2 |
| #233 | 2026-11-05 01:22 UTC | 2026-11-06 22:46 UTC | See note 2 |
| #246 | 2026-11-26 00:01 UTC | 2026-11-28 01:53 UTC | |
| #247 | 2026-11-26 00:01 UTC | 2026-11-28 01:53 UTC | |
| #248 | 2026-11-26 00:01 UTC | 2026-12-04 23:39 UTC | |
| #259 | 2026-12-01 20:45 UTC | 2026-12-02 20:28 UTC | |
| #260 | 2026-12-01 20:45 UTC | 2026-12-03 20:04 UTC | |
| #244 | 2026-12-08 16:38 UTC | | Closed as not planned at PW18 planning (2026-12-15 18:33 UTC); no finish time |
| #255 | 2026-12-08 16:38 UTC | 2026-12-10 01:41 UTC | |
| #273 | 2026-12-08 16:38 UTC | 2026-12-08 19:55 UTC | |
| #274 | 2026-12-08 16:38 UTC | 2026-12-10 18:54 UTC | |
| #275 | 2026-12-08 16:38 UTC | 2026-12-11 15:36 UTC | |
| #278 | 2026-12-08 23:33 UTC | 2026-12-09 22:12 UTC | Added to PW17 after planning |
| #279 | 2026-12-08 23:33 UTC | 2026-12-10 18:31 UTC | Added to PW17 after planning |
| #300 | 2026-12-15 18:33 UTC | 2026-12-18 00:56 UTC | PR #306 merged; live on production (Ian confirmed at the Dec 18 daily scrum) |
| #301 | 2026-12-15 18:33 UTC | | |
| #296 | 2026-12-15 18:33 UTC | | Stretch |
| #124 | 2026-12-15 18:33 UTC | | Stretch |
| #307 | 2026-12-18 16:31 UTC | | Added to PW18 right after the Dec 18 daily scrum |

Start is defined in [Process Specifics](Process-Specifics#flow-metrics). Finish is the time the item's status became Done.

**Note 1 (PW11):** The iteration-set time isn't recorded, so the start is the first In progress event. The PW11 retro says these items were tagged on Oct 30, so their true start is probably Oct 30, not Oct 29.

**Note 2 (PW12):** GitHub doesn't record when Iteration is set, so each child issue (#230–#233) has an "Iteration set" comment with an estimated time. The estimate is the Ready move, the status change in the issue's timeline at 01:22 UTC on Nov 5. #229 has no such comment, so its start is the nearest recorded event, the time it was added to the project. Anyone may mark a time as reconstructed or estimated, based on the evidence.

**Note 3 (parent items):** #213 and #229 are goals, not PBIs. They're included so the goal's timing is visible. Their times aren't the sum of their children's.

## Finish Time

The time an item's status became Done

### Research Questions

* What terms do we use for started and finished? Resolved in [Process Specifics](Process-Specifics).
* Do we count parent items? Yes, marked as parent items in the table.
* Do we just count WIP or do we count items closed and items opened in a given day? Resolved: WIP is inferred from the start and finish times.

## ~~Definition of "In Progress"~~

~~An item that has its iteration marked as the current iteration and is marked as "In Progress" status is in progress~~

Superseded: see [Process Specifics](Process-Specifics#flow-metrics).
