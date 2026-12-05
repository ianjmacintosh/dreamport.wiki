# Sprint Goal

A Guide can update and publish a path intuitively, without warnings and confusing dialog windows.

# Scheduled Events

## Tue, Dec 1

* 5:11pm: [Planning](https://calendar.google.com/calendar/event?eid=OW9lamowbDI3MTNtazRpYjBzbHBuMTg5NjQgaWFuam1hY2ludG9zaEBt) ([notes](#planning-tue-dec-1))

## Wed, Dec 2

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=NGZwNHE3dmc1N3JyMWNic2d2YWUxMDVoZ28gaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-wed-dec-2))

## Thu, Dec 3

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=Zjd0MGQwYWxsdnM4a245OTdxcTk1cGljM2cgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-thu-dec-3))

## Fri, Dec 4

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=MDAxdGV1N3MydGhkbDBtdWNmYXEyZnJjaWMgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-fri-dec-4))

## Sat, Dec 5

* 7:00pm: [Review](https://calendar.google.com/calendar/event?eid=cmgzMnJkYzU2dTJwdmU3djJpcG44Z3FwcmsgaWFuam1hY2ludG9zaEBt) ([notes](#review-sat-dec-5))
* 7:30pm: [Retro](https://calendar.google.com/calendar/event?eid=c2ZxNDRycGdzMmZhbmFranR1ZzNpdnBscXMgaWFuam1hY2ludG9zaEBt) ([notes](#retro-sat-dec-5))

# Event Notes

Daily scrum entries follow the format on [Daily Scrum Notes](Daily-Scrum-Notes), and are added after each scrum.

## Planning, Tue Dec 1

Scheduled 2:00pm, held 5:11pm to 5:44pm, 3 minutes over the 30-minute timebox. Run with the scrumbutt planning skill.

- **Capacity:** Wed, Thu and Fri are full days. Saturday has family obligations, so any work is in the morning or at night. No Saturday daily scrum; the review and retro move to 7:00pm to 8:00pm, with the retro cut to 30 minutes for this sprint.
- **Goal:** A Guide can update and publish a path intuitively, without warnings and confusing dialog windows.
- **PBIs:**
  - [#259](https://github.com/ianjmacintosh/dreamport/issues/259): prototype the Path editor overhaul and pick a design. The variants solve every editor problem flagged so far. Prototype round on Wednesday with Emil Kowalski's prototyping skills; if they don't work out, other skills.
  - [#260](https://github.com/ianjmacintosh/dreamport/issues/260): build the picked design's updating and publishing. Blocked by #259. Thursday and Friday.
  - [#248](https://github.com/ianjmacintosh/dreamport/issues/248): one Access setting, Closed, By Request and Open. Stretch, carried over from PW15, not started.
- **Notes:**
  - The versioning problems Ian named: the Manage Versions screen is clunky; changing the Notes About Getting Access shows a message that the old notes are still displayed; the Guide has to pick which version to publish, and several versions can be published at once.
  - #259 and #260 are sub-issues of [#249](https://github.com/ianjmacintosh/dreamport/issues/249), the editor overhaul.
  - Iteration set to PW16 on #248, #259 and #260 at 2026-12-01 20:45 UTC. The flow table isn't updated until the start-time question below is settled.
  - **For PW17 planning:** Ian travels Tue Dec 8 to Thu Dec 10, is back Fri Dec 11, and is mostly unavailable Sat Dec 12.

## Daily Scrum, Tue Dec 1

Skipped. Planning ran after the 1:30pm slot.

## Daily Scrum, Wed Dec 2

Scheduled 1:00pm, held 1:26pm to 1:30pm, inside the 15-minute timebox.

- **Flow table:** finish times added for #246 and #247 (2026-11-28 01:53 UTC). After the scrum, Ian asked for start rows for #259 and #260 using the documented rule (Iteration set to PW16): both start 2026-12-01 20:45 UTC.
- **Sprint goal:** on track, not at risk. The first prototype round (four variants, Tuesday night) didn't produce a design Ian likes. #259 needs more exploration than one round of AI-generated options.
- **Work in progress:**
  - [#259](https://github.com/ianjmacintosh/dreamport/issues/259): Ian works on it all day until a design feels right.
  - [#257](https://github.com/ianjmacintosh/dreamport/issues/257) (outside the sprint): a break task between #259 sessions. PR #258 is open and green. Moved from In progress to In review.
- **Next work:** none. #260 stays blocked until #259 is done.
- **Decisions (after the scrum, confirmed by Ian):**
  - In the changes check, flow-table changes are shown as a box-drawn table under 80 characters wide, with columns PBI, Title, Start, Finish and Add'l notes. Added to [Process Specifics](Process-Specifics#daily-scrum).
  - In conversation, PBIs are named by short title with the number, not by number alone. Added to Process Specifics.
  - Start times follow the documented rule until the retro decides otherwise.

## Daily Scrum, Thu Dec 3

Scheduled 1:00pm, held 1:10pm to 1:18pm, inside the 15-minute timebox.

- **Flow table:** finish time added for [#259](https://github.com/ianjmacintosh/dreamport/issues/259) (2026-12-02 20:28 UTC, when PR #261 merged).
- **Sprint goal:** on track, not at risk. Ian picked the Save Bar design, and an agent is building it in the background.
- **Work in progress:**
  - [#260](https://github.com/ianjmacintosh/dreamport/issues/260) (the Save Bar build): the agent finishes, Ian reviews the work, and a PR is expected tonight.
  - [#257](https://github.com/ianjmacintosh/dreamport/issues/257) (outside the sprint): PR #258 is green, behind `main` with no conflicts. Ian merges it today.
  - [#262](https://github.com/ianjmacintosh/dreamport/issues/262) (outside the sprint): already in PR #258 ("Closes #262"). Moved from In progress to In review.
- **Next work:** none. #260 is the day's work.
- **Decisions:** none.

## Daily Scrum, Fri Dec 4

Scheduled 1:00pm, held 1:10pm to 1:16pm, inside the 15-minute timebox.

- **Flow table:** finish time added for [#260](https://github.com/ianjmacintosh/dreamport/issues/260) (2026-12-03 20:04 UTC, when PR #266 merged).
- **Sprint goal:** met in the build. The Save Bar (#260) merged Thursday, so the goal's main work is done.
- **Work in progress:**
  - [#248](https://github.com/ianjmacintosh/dreamport/issues/248) (the Access setting): Ian finishes it today and opens a PR, expected to merge this afternoon. It comes first because it's the most urgent.
  - [#244](https://github.com/ianjmacintosh/dreamport/issues/244) (outside the sprint, choosing a payments provider): stays In progress. A provider turned Dreamport down Thursday. Without a provider that can do payouts, the business model may have to change.
- **Next work:** once #248 merges, Ian spends the rest of the day thinking through the business model and preparing for the sprint review and retro.
- **Decisions:** none. Open for refinement: whether the business model shifts, and writing the prep work for the review and retro into [Process Specifics](Process-Specifics).

## Daily Scrum, Sat Dec 5

Not on the calendar (planning dropped the Saturday scrum), held 5:38pm to 5:44pm, inside the 15-minute timebox.

- **Flow table:** finish time added for [#248](https://github.com/ianjmacintosh/dreamport/issues/248) (2026-12-04 23:39 UTC, when PR #270 merged).
- **Sprint goal:** Achieved. All three sprint items (#259, #260, #248) are Done.
- **Work in progress:**
  - [#244](https://github.com/ianjmacintosh/dreamport/issues/244) (outside the sprint, choosing a payments provider): stays In progress. Ian picks it up after the retro.
- **Next work:** none. The rest of the day goes to preparing for the review and retro.
- **Decisions:** none. Open: Ian's critiques of the daily scrum format, discussed right after the scrum. The first: asking whether the goal is at risk is pointless once it's clearly met.

## Review, Sat Dec 5

Scheduled 7:00pm, held 7:02pm to 7:18pm, inside the 30-minute timebox. Not recorded.

- **Goal result:** met, live on production. It gives Guides a Path editor they don't have to fight, bringing Dreamport closer to sellable. There are still more wins to be had in the editor.
- **Release notes:** [v0.9.0: Trailblazer 1.0](https://github.com/ianjmacintosh/dreamport/releases/tag/v0.9.0).
- **Walkthrough findings:**
  - A tab left open kept the old bundle until a manual refresh. Filed as [#271](https://github.com/ianjmacintosh/dreamport/issues/271).
  - Opening the editor from the Pathfinder is slow. Folded into [#255](https://github.com/ianjmacintosh/dreamport/issues/255).
  - "See all versions" takes several seconds, which feels broken. Folded into [#255](https://github.com/ianjmacintosh/dreamport/issues/255).
  - Access is hidden behind "Edit Settings" and belongs on the main edit screen, next to "Latest version" and the Shareable URL. Folded into [#249](https://github.com/ianjmacintosh/dreamport/issues/249).
  - Open question: should a Path have only one published version? Folded into [#249](https://github.com/ianjmacintosh/dreamport/issues/249).
  - The Shareable URL is the first thing that grabs the eye. Folded into [#249](https://github.com/ianjmacintosh/dreamport/issues/249).
  - "Manage Milestones" sounds like where you rename a Milestone, but that's "Edit Milestone". Folded into [#249](https://github.com/ianjmacintosh/dreamport/issues/249).
  - Good: the Trailhead shows the version number. Dropped.
- **Direction:** payments next, including deciding the payment model ([#244](https://github.com/ianjmacintosh/dreamport/issues/244)). Ian also wants to commit to the navigation speed fix ([#255](https://github.com/ianjmacintosh/dreamport/issues/255)) next sprint, expecting an agent to handle it quickly. Also open for planning: editor usability ([#249](https://github.com/ianjmacintosh/dreamport/issues/249), [#268](https://github.com/ianjmacintosh/dreamport/issues/268)), Pathfinder clarity ([#269](https://github.com/ianjmacintosh/dreamport/issues/269)), and the unused-columns cleanup ([#267](https://github.com/ianjmacintosh/dreamport/issues/267)). PW17 is short: Ian travels Tue Dec 8 to Thu Dec 10 and is mostly away Sat Dec 12.

## Retro, Sat Dec 5

Scheduled 7:30pm, held 7:18pm to 7:37pm, inside the 30-minute timebox planning set for this sprint.

**Last retro's change:** planning checks capacity before committing. **Worked.** The problem it targeted, committing to more than the week allowed so that stretch items never started, didn't happen: the goal was done Thursday and the stretch item (#248) Friday. Note: planning dropped the Saturday daily scrum for a family obligation without saying it departed from Process Specifics. From now on, when an event conflicts with the calendar, the scrum master asks Ian whether to cancel or reschedule it.

**What went well:**
- The goal was the right size.
- The events mostly happened, and Ian likes having Claude manage the calendar invitations.
- Payments: Ian thought of an alternative business model. Guides bring their own payment processor and Dreamport keys off it, instead of taking a cut of each sale and charging for withdrawals. It needs more exploration, but Dreamport isn't locked into the marketplace model, which may not be possible anyway.

**What didn't go well:**
- The goal wasn't clearly defined. Usability goals are hard to define, and Ian wants to get better at it (Jared Spool may have thoughts).
- Ian was late to some events.
- The app still feels clunky. The header and footer work felt like a big step up a few weeks ago, but now it feels rinky-dink again. Higher standards and a deliberate focus on features over polish explain some of it, but working on something that doesn't feel real is upsetting.
- Another payment provider declined Dreamport. It was quick, so no overcommitment, but few marketplace payment providers are left.

**Flagged topics:**
- **When an item starts:** keep the current rule (Committed, via the "Iteration set:" comment). GitHub logs every Status change with a timestamp (checked on #248: In progress at 2026-12-03 20:06 UTC), so a Started column can be added later with full history, as long as items move to In progress when work begins, which AGENTS.md requires. The broken `Process-Specifics#start-of-work` link on Flow-Metrics now points to `#flow-metrics`.
  - **Reading (done Wed Dec 2):**
    - **The guides leave it to the team.** The [Kanban Guide](https://kanbanguides.org/english/) defines cycle time as "the elapsed time between when a work item started and when a work item finished", where the team's Definition of Workflow sets "started". The guide says a workflow "may have more than one started or finished point", and [Scrum.org](https://www.scrum.org/resources/blog/what-cycle-time) says the same. No rule is wrong in itself, as long as the team writes its rule down.
    - **The common names:** practitioners usually call time from commitment to Done *lead time* and time from work starting (In progress) to Done *cycle time*. The gap between the two is time spent waiting in the queue ([Nave](https://getnave.com/blog/lead-time-vs-cycle-time-in-kanban/), [Kanban University](https://kanban.university/category/foundations)). Our current rule measures from commitment (joining a started sprint), so by these names it's lead time. The wiki doesn't name the metric either way yet.
    - **What each option tells us:** the current rule (Committed) shows how long a sprint commitment takes to deliver, which is what stakeholders care about, but carry-overs like the Access setting (#248) inflate it. Picked up (Started) shows how long the work itself takes. Both shows each of those plus how long work waits after it's committed.
    - **Cost:** a status change to In progress shows up in the issue timeline (PW12 used the Ready move that way), so Started can be read from GitHub. Committed still needs the "Iteration set" comment. Recording both adds a column, not a manual step.
- **Daily scrum format:** the "at risk?" critique was fixed in today's Process Specifics edits. Ian writes scrumbutt skills for the review and retro right after this retro.
- **Review and retro prep in Process Specifics:** the "Before" paragraphs are enough for now. Nothing to do.
- **Retro step 1 (raised during the retro):** Process Specifics now asks for a yes-or-no verdict on last retro's change, with follow-up questions until the answer is clear.

**One change for PW17:** try one new AI workflow technique from what Ian has saved, and use it every day for the whole sprint. Candidates: poteto's piece on outgrowing several terminal sessions, or Dex Horthy's ["12 Rules for a Software Factory That Doesn't Ship Slop"](https://www.youtube.com/watch?v=-NFMsM2y0Vk). Planning reserves the time.
