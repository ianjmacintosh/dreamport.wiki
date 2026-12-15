This page explains how this project's process works. "Process" includes things like:

* What events happen and what their purpose is
* What things happen during those events
* How exactly we measure how long work takes

# Events

All events are stored as calendar events with reminders, on Google Calendar. The scrum master creates and updates the invitations. All times are BRT (Rio).

| Event | When | Length |
|---|---|---|
| Planning | Tuesday, 2:00pm, at the start of the sprint | 30 minutes |
| Daily scrum | 1:00pm, Wednesday to Saturday. On Tuesdays, 1:30pm, right after planning | 15 minutes |
| Sprint review | Saturday, 5:00pm, closing day of the sprint | 30 minutes |
| Sprint retro | Saturday, 5:30pm, after the review | 60 minutes |

Sprints run Tuesday to Saturday. Sunday and Monday are off.

**Timeboxes:** each event ends at its scheduled length, even if its agenda isn't finished. At the halfway point, the scrum master says how much time is left and which steps remain, and nudges things along whenever the event is falling behind. If time runs out, the scrum master announces the close and asks when to cover the rest. Anything left over goes in the event's record as open.

**Conflicts:** when scheduling an event would conflict with a team member's availability, the scrum master asks the team whether they should cancel or reschedule it.

**Weekend events:** If an event falls on a weekend, even if this project works Tue-Sat, there should be a double check for any weekend plans that might conflict with weekend scrum events.

**Close announcements:** each event's close announcement goes on its own line, in bold, with the time, before anything else in the message. For example: **Sprint Retrospective is over, 7:37pm.**

## Daily scrum

**Ownership:** Developers own the daily scrum. If the developers want someone to run part of it (moderate it, ask questions, facilitate, whatever), they can ask, but the developers always own the meeting.

**Order:**
1. **Sprint goal.** Read the sprint goal back to the team, word for word, and remind the team when the sprint closes along with how many days (or hours, if we're on the last day). If the goal has already been achieved based on what the sprint has delivered, say so, and guide the discussion to what else the team can do. If the goal has not yet been achieved, consider if there's a shortage of time and if appropriate, ask the developers to decide if the remaining work (likely defined as PBI's) could be scoped down to meet the goal on schedule.
2. **Work in progress.** Review each item in progress, one at a time, and agree what will happen to it today.
3. **Changes check.** One quick question listing the changes the scrum master is about to make to the flow table and the board, for example: "I'll add #246's finish time and move #247 to In review. OK to make these, or do you want to change anything first?" The developers approve or adjust the list, then the scrum master makes the changes. See "Daily table update" and "Upkeep".
4. **Close.** Once the plan is set, the scrum master announces "Daily Scrum is over" with the time.
5. **Plan recap.** Right below the close, the scrum master shows today's plan as a table: who takes the next action, the item (if it's a Sprint Backlog Item, list its short title and issue number), and the action they take today. Today only: work planned for later days stays out.

**Tracking:** the team records each item's issue number, start time, and finish time in [Flow-Metrics](Flow-Metrics).

**Daily table update:** at the end of each daily scrum, in the changes check, the scrum master updates [Flow-Metrics](Flow-Metrics) from GitHub. It adds any items that have finished since the last update (their Done time) and any new start times, then pushes the page. It runs every day the scrum runs, so the table is at most a day behind.

In the changes check, the scrum master shows the proposed flow-table changes as a table drawn with box-drawing characters, one row per item that changes, with columns PBI, Title, Start, Finish and Add'l notes. The notes say what's changing and why. The table stays under 80 characters wide so it doesn't break in a terminal: titles and notes wrap inside their cells, and each timestamp takes two lines, date then time. For example:

```
┌─────┬────────────────────┬────────────┬────────────┬────────────────────┐
│ PBI │ Title              │ Start      │ Finish     │ Add'l notes        │
├─────┼────────────────────┼────────────┼────────────┼────────────────────┤
│ 246 │ Trailhead: a Guide │ 2026-11-26 │ 2026-11-28 │ Adding the finish  │
│     │ writes their terms │ 00:01 UTC  │ 01:53 UTC  │ time, when the     │
│     │ for a By Request   │            │            │ work was merged    │
│     │ Path               │            │            │ and closed         │
└─────┴────────────────────┴────────────┴────────────┴────────────────────┘
```

Board changes are listed below the table. The table on [Flow-Metrics](Flow-Metrics) keeps its own format.

**Upkeep:** the changes check also covers simple board fixes: a sprint item whose work is finished but isn't closed, an item added to the sprint but not marked correctly, or an item outside the sprint whose status is clearly wrong. Anything bigger (rewrites, labels, blocking links) goes on a list for backlog refinement, not into the scrum.

**Facilitation:**
- Lead with the question. Give context only if it's needed to answer.
- Name PBIs by their short title, not just their number: "the Path editor prototype (#259)", not "#259". Nobody should have to memorize ticket numbers to follow along.
- Check the clock before announcing any time, and check the close against the timebox.

**Record:** after each daily scrum, the scrum master writes a short note: the date, what the Flow-Metrics update changed (rows added, times set, or nothing), the sprint goal status, and any decisions. The note goes in the "Event Notes" section of the sprint's page (for example [PW15 Sprint](PW15-Sprint-(Nov-24-to-Nov-28,-2026))), oldest first, so the next scrum can start from it. The format is on [Daily Scrum Notes](Daily-Scrum-Notes).

**Decisions:** the daily scrum doesn't settle decisions that need the product owner's confirmation. Those go to the planning page or the issue, after Ian confirms them.

## Sprint review

**Before:** the sprint's release is published on GitHub. The scrum master can draft it from the merged PRs, and the product owner approves it. If nothing shipped, the record says "No release" and the review goes ahead. The scrum master also gathers the goal, the release link, and any shipped work that might be worth a walkthrough.

**Order:**
1. **Recorded demo (optional).** The scrum master asks every time: record this walkthrough? If yes, the recording is the walkthrough, not a separate demo, and the record links to it.
2. **Sprint goal and its value.** The scrum master reads the goal. The product owner says what it gives users.
3. **Walkthrough.** The product owner drives, on production, as a real user: a Guide account for Guide steps, the product owner's personal Gmail account for User steps. The goal's flow comes first, then any other shipped work that's interesting and practical to demo. Typo fixes and edge-case bugs usually aren't. The product owner types what they see as they go; the scrum master notes each rough edge in a sentence, without discussion.
4. **Goal result.** Based on the walkthrough, the product owner calls it: met, partly met, or not met.
5. **Findings.** The scrum master reads the rough edges back with a proposed action for each: open a new issue (labeled `needs-triage`), add it to an existing issue, or nothing. The product owner agrees or changes each one.
6. **Direction.** The product owner says where the product goes next, and the scrum master lists what's open for planning. An unfinished item comes up only if it matters to the direction. This feeds planning; it doesn't set the next goal.
7. **Close.** The scrum master announces "Sprint Review is over" with the time.

**Not in the review:** flow table and board updates (the daily scrum does those) and a walk through unfinished items (the retro can take that).

**Facilitation:** same as the daily scrum. Lead with the question, and check the clock before announcing any time.

**Record:** after the review, the scrum master writes the record in the Review slot of the sprint page's "Event Notes", with four sections:
- **Goal result:** met, partly met, or not met, and where it's live.
- **Release notes:** a link to the sprint's GitHub release, or "No release."
- **Walkthrough findings:** each rough edge and its outcome, with an issue link where there is one.
- **Direction:** where the product goes next, and what's open for planning.

If the review was held late, the record says so.

## Sprint retro

**Before:** the scrum master gathers last retro's one change, word for word, and the facts on whether it happened (the calendar, the event notes, the board). It also gathers the topics flagged for this retro during the sprint: the sprint page's Retro slot, and anything the review set aside.

**Order:**
1. **Last retro's change.** The scrum master reads the change and the facts, then asks: did it work, yes or no? The team commits to one answer. If the answer hedges ("mostly", "sort of", or a refinement in place of a verdict), the scrum master asks follow-up questions until the answer is clear: what problem the change was meant to fix, and whether that problem showed up this sprint. Caveats and refinements go in the record as notes beside the verdict.
2. **What went well.**
3. **What didn't go well.**
4. **Flagged topics.** One at a time, each with a short outcome: a decision, a change for later, or nothing to do.
5. **One change.** The team picks exactly one change for the next sprint.
6. **Close.** The scrum master announces "Sprint Retrospective is over" with the time.

**Facilitation:** same as the daily scrum. Lead with the question, and check the clock before announcing any time. One question at a time, in plain words; agenda headings aren't questions.

**Record:** after the retro, the scrum master writes the record in the Retro slot of the sprint page's "Event Notes": last retro's change and whether it worked, what went well, what didn't, each flagged topic and its outcome, and the one change. Process changes the team agreed go into this page, after the product owner confirms the wording.

# Definition of Done

* Merged to dreamport's `main` branch (if applicable)
* Cloudflare production environment successfully builds and deploys the new changes
* Server configuration (environment variables, server dependencies, etc) updated on Cloudflare (if applicable)
* Automated tests pass (GitHub Actions)
* Associated PBI status marked as "Done"
  * GitHub can automatically close issues associated with merged pull requests. The "Done" status in GitHub doesn't mean anyone has checked that issue against the Definition of Done; there may still be work to do on it!
* "Iteration set" stored as a comment for flow metrics
* No manual testing requirement yet; problems found in production are reported and escalated appropriately

# Flow metrics

Table and dates: [Flow-Metrics](Flow-Metrics).

- **Start time:** An item starts the moment its "Iteration" field matches an iteration that has started

  - If the iteration field is set to a future iteration, the start time remains unset until that iteration starts. If the iteration starts at 00:00 UTC, the item starts at 00:00 UTC
  - If the iteration field is set to a started or past iteration, the start time is when the iteration field gets set

- **Finish time:** the timestamp when the item's status became Done.
- **SLE:** 90% of items are solved in 3 days or less. Set at the PW17 retro (Dec 15, 2026) from 18 finished items.
- **Format:** timestamps in UTC, to the minute, written as `2026-11-05 01:22 UTC`. Work with AI moves in minutes and hours, so dates alone hide too much.
- **Gap:** GitHub doesn't record when a project custom field such as Iteration is set. The issue timeline and the item's `updatedAt` don't help. Until it's recorded going forward, use the nearest recorded event. Anyone may say in the table that a time is reconstructed or estimated, based on the evidence.

## Recording the Iteration field

When an item's Iteration field is set, the team must record it on the issue:

`Iteration set: PW12 at 2026-11-05 01:22 UTC`

That can happen through the CLI or through the GitHub Web-based UI, but the most important thing is that it happens so it can be read later for tracking.

> *Warning*: If this comment is *NOT* added, there will be a gap in the flow metrics data! This will require researching the issue and estimating based on the available data

- **Why a comment:** it's on the issue, it's readable by the API, and the flow table reads from it.

# Related

- [PW12-Planning](PW12-Planning)
- [Flow-Metrics](Flow-Metrics)
