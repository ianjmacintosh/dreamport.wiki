# Sprint Goal

Users can see the Guide's terms before requesting access to a "By Request" Path.

> ✅ This goal was **achieved**, as determined during Sprint Review!

# Scheduled Events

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

Held late, on Tue Dec 1, 3:04pm to 3:35pm BRT. The timebox ran out after the goal result, so the findings sort and direction ran in an ad-hoc session right after, 3:36pm to 3:47pm. Not recorded on video.

**Goal result:** met. A Guide writes Notes About Getting Access on a By Request Path, and a User reads them before requesting access. Live on production since Nov 27 (PR #253, #246 and #247). Walked through on production with Ian's Guide account and a new User account.

**Release notes:** [v0.8.0: Discretional Access](https://github.com/ianjmacintosh/dreamport/releases/tag/v0.8.0)

**Walkthrough findings:**
- Signed in, the homepage still shows the sales page: filed as [#254](https://github.com/ianjmacintosh/dreamport/issues/254).
- Clicking Pathfinder or a Path shows nothing for several seconds: filed as [#255](https://github.com/ianjmacintosh/dreamport/issues/255).
- "Original path" is a confusing name: filed as [#256](https://github.com/ianjmacintosh/dreamport/issues/256).
- In the Path editor: "n/a" too far from its heading; Open/Closed easy to confuse with By Request; the version notice sits above the notes instead of below; the versioning and publishing workflow is confusing; no clear way to reach the public Path page. All folded into [#249](https://github.com/ianjmacintosh/dreamport/issues/249) as problems for the editor overhaul, not fixes for the current screen.

**Direction:**
- **Vision (open):** people with product ideas get a place to keep them and a clear way to build them instead of floundering alone, so more people make better apps. Ian also sees Paths serving any goal (fitness, relationships, career). Whether the vision is product ideas or any goal is undecided.
- **Next:** the Path editor overhaul ([#249](https://github.com/ianjmacintosh/dreamport/issues/249)) first; one Access setting ([#248](https://github.com/ianjmacintosh/dreamport/issues/248)) second.
- **Open for planning:** write down the product vision.

**For the retro:** what to do when the agenda outruns the timebox; there's no standing test User account in production.

## Retro, Sat Nov 28

Held late, on Tue Dec 1, 3:54pm to 4:04pm BRT.

**Last retro's change:** move the sprint events to Google Calendar, with Claude maintaining the invitations and writing notes after each event. **Worked.** Every PW15 event was on the calendar with reminders, and each event that was held has a note. Events still slipped: 2 of 5 daily scrums were held, and planning, review and retro ran late. Ian puts that down to family health issues and a holiday, not the calendar. The calendar invitations continue.

**What went well:** an achievable goal that made the product more useful, done in the one working day there was.

**What didn't go well:**
- The stretch goals (#248, #249) weren't started.
- Events didn't happen on schedule.
- Planning didn't check whether the week's schedule was realistic. Ian suspected it would be hard and planned as if it wouldn't be.

**Flagged topics:**
- **Event guides:** daily scrum and review are written; the retro section comes from this retro. Planning runs with the scrumbutt planning skill at PW16, and its section is written from that run.
- **Agenda outruns the timebox:** hard stop, then the scrum master asks when to cover the rest. The scrum master gives a halfway check and nudges when an event falls behind. Added to Process Specifics.
- **Test User account in production:** User steps in the review use Ian's personal Gmail account. The address stays out of the wiki.
- **#248 and #249 not started:** one working day; nothing more to add.

**One change for PW16:** planning checks capacity before committing: which days Ian can really work, what's already on the calendar (family, holidays, travel), and whether each event's slot is realistic. The goal and stretch items are sized to that.
