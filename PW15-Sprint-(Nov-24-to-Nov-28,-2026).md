# Sprint Goal

Users can see the Guide's terms before requesting access to a "By Request" Path.

# Calendar

## Tue, Nov 24

* 2:30pm: [Planning](https://calendar.google.com/calendar/event?eid=ODJpNHFoc2hyaTNqcTNnazZscHBwOGVkZTAgaWFuam1hY2ludG9zaEBt) ([notes](#planning-tue-nov-24))
* 3:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=Ym44a3U5bTZsYmhoYTVxNGd2bDByN3Y2b2sgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-tue-nov-24))

## Wed, Nov 25

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=Ym5vOGg0Nmowa29qbWQ3Y3E1Z3A0M2d1NGMgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-wed-nov-25))

## Thu, Nov 26

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=YzBwczI1NWpiaXV0azloYWMydHRjdGFrcTQgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-thu-nov-26))

## Fri, Nov 27

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=bnFhZWx2a2hyaHE1ZWNkMmQzbmZnNWoxdGsgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-fri-nov-27))

## Sat, Nov 28

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=aGVqbWthbTYxbXR2ZDVnOWo3bnRocjBvcm8gaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-sat-nov-28))
* 5:00pm: [Review](https://calendar.google.com/calendar/event?eid=NWU3MmJjcnZxcDJxODRlbmVxdDRtNG05c28gaWFuam1hY2ludG9zaEBt) ([notes](#review-sat-nov-28))
* 5:30pm: [Retro](https://calendar.google.com/calendar/event?eid=OXM5NjhjaDUwOXRkMGV0amhlaG5tbzJvM2MgaWFuam1hY2ludG9zaEBt) ([notes](#retro-sat-nov-28))

# Event Notes

Daily scrum entries follow the format on [Daily Scrum Notes](Daily-Scrum-Notes), and are added after each scrum.

## Planning, Tue Nov 24

Scheduled Tue Nov 24, 2:30pm, but skipped that day. Held Wed Nov 25 in the evening. The goal and the three PBIs were set, and added to the sprint at 00:01 UTC on Nov 26.

- **Goal:** Users can see the Guide's terms before requesting access to a "By Request" Path.
- **PBIs:**
  - [#246](https://github.com/ianjmacintosh/dreamport/issues/246): the Guide writes their terms. Prototype round first.
  - [#247](https://github.com/ianjmacintosh/dreamport/issues/247): Users see the terms before they Request. Same prototype round.
  - [#248](https://github.com/ianjmacintosh/dreamport/issues/248): one Access setting, Closed, By Request and Open. Stretch.
- **Notes:**
  - Editor access and versioning rough edges: parent issue [#249](https://github.com/ianjmacintosh/dreamport/issues/249), which needs definition before its sub-issues join a sprint.
  - [#228](https://github.com/ianjmacintosh/dreamport/issues/228): the older-version Request prompt, with two open decisions.
  - Payments ([#243](https://github.com/ianjmacintosh/dreamport/issues/243)): in parallel, not part of the goal. [#244](https://github.com/ianjmacintosh/dreamport/issues/244) is choosing a provider and getting approved before building. [#231](https://github.com/ianjmacintosh/dreamport/issues/231) and [#232](https://github.com/ianjmacintosh/dreamport/issues/232) are on hold under it.

## Daily Scrum, Tue Nov 24

Skipped.

## Daily Scrum, Wed Nov 25

Skipped.

## Daily Scrum, Thu Nov 26

Held at 1:00pm.

- **Sprint goal:** on track. Nothing has moved yet, which is expected the day after planning.
- **Plan:** prototype [#246](https://github.com/ianjmacintosh/dreamport/issues/246) and [#247](https://github.com/ianjmacintosh/dreamport/issues/247) together in one round today, then build both together on Friday. One without the other isn't worth much.
- **Decisions:**
  - [#248](https://github.com/ianjmacintosh/dreamport/issues/248) stays the stretch item. The editor UI improvements ([#249](https://github.com/ianjmacintosh/dreamport/issues/249)) are the super-stretch.
  - [#229](https://github.com/ianjmacintosh/dreamport/issues/229) stays open as the feature: Users pay Guides for Paths in Dreamport. It was rewritten without Stripe, is blocked by [#244](https://github.com/ianjmacintosh/dreamport/issues/244), and moved to Backlog. The PW12 Stripe plan is kept in a comment on it.
- **Flow table:** no change.

## Daily Scrum, Fri Nov 27

Held at 10:35pm, late. It wasn't held at the scheduled 1:00pm. It closed at 10:47pm, inside the timebox.

- **Flow table:** no change.
- **Sprint goal:** on track. PR [#253](https://github.com/ianjmacintosh/dreamport/pull/253) covers [#246](https://github.com/ianjmacintosh/dreamport/issues/246) and [#247](https://github.com/ianjmacintosh/dreamport/issues/247) and meets the goal once it merges.
- **Work in progress:**
  - [#246](https://github.com/ianjmacintosh/dreamport/issues/246) and [#247](https://github.com/ianjmacintosh/dreamport/issues/247): In review in PR #253, with checks passing. After the scrum, Ian and an agent apply the migration to staging and merge it.
  - [#248](https://github.com/ianjmacintosh/dreamport/issues/248): starts Saturday, not today.
- **Decisions:**
  - Nothing outranks #248 for the goal. PR [#251](https://github.com/ianjmacintosh/dreamport/pull/251) ([#250](https://github.com/ianjmacintosh/dreamport/issues/250)) is a small merge worth clearing alongside #253.
  - Board: [#232](https://github.com/ianjmacintosh/dreamport/issues/232) moved from Ready to Backlog. It's on hold under [#244](https://github.com/ianjmacintosh/dreamport/issues/244).

## Daily Scrum, Sat Nov 28

Not held yet.

## Review, Sat Nov 28

Not held yet.

## Retro, Sat Nov 28

Not held yet.

**Items to revisit:**
- **Event guides for planning, review and retro.** Only the daily scrum has a written format, in Process Specifics. Decide whether to write one process page covering all three, with the agenda and the record each produces (from the PW12 retro, 2026-11-24).
