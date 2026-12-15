# Sprint Goal

Users can connect their agent to Dreamport so their agent can guide them through the path

# Scheduled Events

## Tue, Dec 8

* 1:15pm: [Planning](https://calendar.google.com/calendar/event?eid=aGwzZm8xMGhvbzNyamRpZjFobXZjNWwyamsgaWFuam1hY2ludG9zaEBt) ([notes](#planning-tue-dec-8))
* 1:45pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=ZHYzM2tiZmNjb21nN2gzNjc2MHNjbWZpZnMgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-tue-dec-8))

## Wed, Dec 9

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=dDI5cWtobjdtYjJpMWNxMWdxZW11MjVoYzAgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-wed-dec-9))

## Thu, Dec 10

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=cDlrdnUzcm1pcXNmbm4ybzU0aXFhMzU1dmMgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-thu-dec-10))

## Fri, Dec 11

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=bHFtZGhyMGk3aDhqdGxzMWlyZXZrODg1ZGcgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-fri-dec-11))

## Sat, Dec 12

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=Y2NuYTI1MnUyajl0bjllZGQzYWRjY204OGsgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-sat-dec-12))

## Tue, Dec 15

The review and retro moved here from Sat, Dec 12. Ian may hold them on Sun, Dec 13 instead.

* 1:00pm: [Review](https://calendar.google.com/calendar/event?eid=NnVtanA2Y3B0MW91aGEycHU2ZmZhcGEzZTggaWFuam1hY2ludG9zaEBt) ([notes](#review-sat-dec-12))
* 1:30pm: [Retro](https://calendar.google.com/calendar/event?eid=M21vcXBsNTBiOW83dDlyZzNoOTN2MmhiM3MgaWFuam1hY2ludG9zaEBt) ([notes](#retro-sat-dec-12))

# Event Notes

Daily scrum entries follow the format on [Daily Scrum Notes](Daily-Scrum-Notes), and are added after each scrum.

## Planning, Tue Dec 8

Scheduled 2:00pm, held 1:15pm to 1:39pm, inside the 30-minute timebox. Run with the scrumbutt planning skill.

- **Capacity:** the full sprint, Tuesday to Saturday. The trip planned for Dec 8 to Dec 10 is off.
- **Goal:** Users can connect their agent to Dreamport so their agent can guide them through the path. Checked at the review with Claude Code, on production.
- **PBIs:**
  - [#273](https://github.com/ianjmacintosh/dreamport/issues/273): spike on how an agent connects: where the MCP server runs, and how a User signs in from Claude Code. Ends with a decision. First, starting today.
  - [#274](https://github.com/ianjmacintosh/dreamport/issues/274): the agent reads the User's Products, Ideas, Journeys and the Paths they hold. Blocked by #273.
  - [#275](https://github.com/ianjmacintosh/dreamport/issues/275): the agent updates the User's progress and Ideas, and the dashboard shows the changes. Blocked by #273.
  - [#255](https://github.com/ianjmacintosh/dreamport/issues/255): navigation speed. Stretch, first. Expected to be a quick fix for an agent.
  - [#244](https://github.com/ianjmacintosh/dreamport/issues/244): research payment providers for the new model. Stretch, second.
- **Notes:**
  - Payments was the first pick for the goal, worded as "Dreamport allows guides to connect a payment system to their path, automatically unlocking access for paying users". It moved out because no provider is picked yet. In the new model, each Guide sells on their own payment account and Dreamport only checks whether a User bought the Path. The goal is saved on #244 for a later sprint. Lemon Squeezy is likely out, since Stripe owns it.
  - A Journey only makes sense alongside its Product, so the agent needs the User's Products and their Ideas too.
  - #273, #274 and #275 are sub-issues of [#272](https://github.com/ianjmacintosh/dreamport/issues/272), which holds the goal and stays out of the sprint.
  - Iteration set to PW17 on #244, #255, #273, #274 and #275 at 2026-12-08 16:38 UTC. Start rows added to [Flow-Metrics](Flow-Metrics).
  - **Retro change:** "Learn how to advance past babysitting 5 agents", starting with poteto's guidance, on the calendar right after each daily scrum: an hour on Wednesday, 15 minutes Thursday to Saturday.
  - Also considered for the goal: richer things a Milestone can hold, and a design-system pass on the UI that feels clunky.

## Daily Scrum, Tue Dec 8

Scheduled 1:45pm, held 2:30pm to 2:37pm BRT, inside the 15-minute timebox.

- **Flow table:** no change. Start rows for all five sprint items were added at planning, and nothing has finished.
- **Sprint goal:** On Schedule. Planning ended under an hour before the scrum, and five working days remain.
- **Work in progress:**
  - [#273](https://github.com/ianjmacintosh/dreamport/issues/273), the agent connection spike: Ian defines what the agent connection covers (MCP or otherwise), then an agent takes the spike on its own.
  - [#244](https://github.com/ianjmacintosh/dreamport/issues/244), payment provider research: Ian makes a short list of providers to vet. An earlier draft, `docs/research-guide-payment-links.md` (Dec 4, uncommitted), already covers Guides selling on their own storefront.
  - [#255](https://github.com/ianjmacintosh/dreamport/issues/255), navigation speed: an agent starts on it today.
- **Decisions:**
  - The first version of the agent connection supports only Claude.
  - The agent doing an item's work moves it to In progress, not the scrum master. #273 moved from In progress back to Backlog.
  - #244 stays In progress, since its work has already started. It was moved to Backlog in the changes check and moved back after the close.

## Daily Scrum, Wed Dec 9

Scheduled 1:00pm, held 1:07pm to 1:20pm BRT, inside the 15-minute timebox.

- **Flow table:** #273's finish set to 2026-12-08 19:55 UTC. Rows added for [#278](https://github.com/ianjmacintosh/dreamport/issues/278) and [#279](https://github.com/ianjmacintosh/dreamport/issues/279), each starting 2026-12-08 23:33 UTC, per their Iteration comments.
- **Sprint goal:** On Schedule. The agent connection spike is done. For the goal to show at Saturday's review on production, #278, #274 and #279 must land and deploy first, and #275 if guiding includes updating progress, since agents stay off in production until disconnecting ships.
- **Work in progress:**
  - [#278](https://github.com/ianjmacintosh/dreamport/issues/278), connecting Claude Code to Dreamport: a little over halfway. Ian approves the consent-screen design, the agent builds the rest, and it merges today.
  - [#255](https://github.com/ianjmacintosh/dreamport/issues/255), navigation speed: PR [#282](https://github.com/ianjmacintosh/dreamport/pull/282) is open with checks passing. Ian reviews it while the agent builds #278.
  - [#244](https://github.com/ianjmacintosh/dreamport/issues/244), payment provider research: bottom of the list, no plan for today.
- **Next work:** nothing new starts. #274, #275 and #279 are all blocked by #278.
- **Decisions:**
  - Today's aim is getting #278 merged so its dependents can start.
  - Rough timeline: #278 merged today; #274 and #275 in parallel, plus #279's prototype and pick, Thursday; #274 and #275 merged and #279's PR open by Friday; #279 merged, production migration and deploy by about 2:00pm Saturday, then a try on production before the 5:00pm review.
  - After the close, Ian wrote the team's Definition of Done, now on [Process Specifics](Process-Specifics#definition-of-done).

## Daily Scrum, Thu Dec 10

Scheduled 1:00pm, held 1:01pm to 1:11pm BRT, inside the 15-minute timebox.

- **Flow table:** finish times set for [#278](https://github.com/ianjmacintosh/dreamport/issues/278) (2026-12-09 22:12 UTC) and [#255](https://github.com/ianjmacintosh/dreamport/issues/255) (2026-12-10 01:41 UTC). Both meet the Definition of Done; `verify:production` confirmed production is fully migrated after #278's migrations 0034 and 0035.
- **Sprint goal:** On Schedule, not yet met. #278 landed early. No scope-down.
- **Work in progress:**
  - [#279](https://github.com/ianjmacintosh/dreamport/issues/279), managing sessions and connecting/disconnecting agents: prototype, pick, build and merge today.
  - [#274](https://github.com/ianjmacintosh/dreamport/issues/274), the agent reads the User's data: starts after #279 and is finished today, run after #279 rather than alongside it to avoid yesterday's memory trouble on the machine.
  - [#244](https://github.com/ianjmacintosh/dreamport/issues/244), payment provider research: waits, nothing today.
- **Next work:** nothing else starts today. [#275](https://github.com/ianjmacintosh/dreamport/issues/275), the agent updates progress, takes Friday. Saturday is for the release notes before the 5:00pm review. (Plan for #275 and Saturday confirmed by Ian after the close.)
- **Decisions:**
  - Filed [#284](https://github.com/ianjmacintosh/dreamport/issues/284), `migrate:status:<env>` scripts for checking pending migrations, with a new `infra` label.
  - `verify:production` reported one failure: the subdomain/preview check couldn't read the Cloudflare API, likely the token's scope. Held for refinement.
  - Ian is considering adding the `verify:production` health check to the Definition of Done, possibly run by CI after the production build. Held for refinement.

## Daily Scrum, Fri Dec 11

Scheduled 1:00pm, held 12:57pm to 1:01pm BRT, inside the 15-minute timebox.

- **Flow table:** finish times set for [#279](https://github.com/ianjmacintosh/dreamport/issues/279) (2026-12-10 18:31 UTC), [#274](https://github.com/ianjmacintosh/dreamport/issues/274) (2026-12-10 18:54 UTC) and [#275](https://github.com/ianjmacintosh/dreamport/issues/275) (2026-12-11 15:36 UTC). All three meet the Definition of Done: merged, production build passed, CI passed, no migrations, and agents are on in production.
- **Sprint goal:** Achieved on what has shipped. Every item the goal needed is merged and deployed to production. The team confirms it with Claude Code on production at Saturday's review.
- **Work in progress:**
  - [#244](https://github.com/ianjmacintosh/dreamport/issues/244), payment provider research: Ian starts a short list by hand, building on the untracked drafts `docs/research-guide-payment-links.md` and `docs/research-stripe-connect.md`, and hands part of the research to an agent.
- **Next work:** nothing else starts. Ian spends the 15 minutes on the calendar after the scrum on the retro change, learning how to advance past babysitting 5 agents.
- **Decisions:** no board changes. #244 stays In progress.

## Daily Scrum, Sat Dec 12

Scheduled 1:00pm, held 9:06pm to 9:10pm BRT, inside the 15-minute timebox.

- **Flow table:** no change. Nothing has finished since Friday's update.
- **Sprint goal:** Achieved. Every item the goal needed is merged and deployed to production. The Sprint Review hasn't confirmed it on production yet.
- **Work in progress:**
  - [#244](https://github.com/ianjmacintosh/dreamport/issues/244), payment provider research: nothing today. ADR 0021 is committed on the local branch `244-guide-payment-provider`, not pushed and with no PR.
- **Decisions:**
  - No board changes. #244 stays In progress.
  - Open: whether there's time tonight for the Sprint Review and Sprint Retrospective (scheduled 5:00pm and 5:30pm, not yet held).

## Review, Sat Dec 12

Held late: scheduled Sat, Dec 12, 5:00pm, held Tue, Dec 15, 1:01pm to 1:30pm BRT, inside the 30-minute timebox. Not recorded.

- **Goal result:** Met, live on production. Ian connected Claude Code to production, the agent read his Products and Journeys and filled the missing fields on a Worksheet, and Revoke Now cut off its access. What it gives users: they can do their work from their agent, building their product in the chat where they already are, instead of going through the UI every time.
- **Release notes:** [v0.10.0: Agentic Workflow Support](https://github.com/ianjmacintosh/dreamport/releases/tag/v0.10.0).
- **Walkthrough findings:**
  1. Settings is blank for a moment while it loads. Filed with 2 as [#296](https://github.com/ianjmacintosh/dreamport/issues/296).
  2. The Connect Claude Code screen is blank for a while before it shows. Filed as [#296](https://github.com/ianjmacintosh/dreamport/issues/296).
  3. The consent screen shows a `localhost` redirect address, which reads as broken. Filed as [#297](https://github.com/ianjmacintosh/dreamport/issues/297).
  4. Going back to the consent screen after approving lets you click Deny, which leads to a `localhost` error page. Filed as [#298](https://github.com/ianjmacintosh/dreamport/issues/298).
  5. Settings briefly shows no authorized agents before the agent appears. Filed as [#299](https://github.com/ianjmacintosh/dreamport/issues/299).
  6. After Revoke Now, the agent retried for about 30 seconds before reporting lost access. Dropped: most likely Claude Code's retrying.
  - Praise: the Settings dialog's instructions are straightforward; the agent's table of Products and Journeys and its Worksheet fill worked well; Revoke Now works.
  - Not Dreamport: the `localhost` callback failed because Claude Code runs in the devcontainer; pasting the callback URL into Claude Code finished the sign-in. The wait while connecting is Claude Code's.
- **Direction:** open. Ian has major doubts about the project, because a payment provider that supports a "marketplace lite" (Guides keep 100% of payments and pay Dreamport for their listing) looks practically impossible to get. Three options:
  1. Abandon it: not viable without investing in an LLC.
  2. Back-burner it: keep improving Paths and the overall experience, for its value to users (Ian included) and as a portfolio piece, with no work on revenue.
  3. Grind it out: file an LLC, keep trying payment processors, possibly query Venmo or Zelle directly, and reopen license keys.

  Ian leans toward 2, but worries about throwing good time after bad. Open for planning: payment provider research (#244, ADR 0021 on a local branch), the Polar sandbox check (#292), a Guide revokes a buyer's access (#293), remove Stripe (#245), Gemini (#294) and Grok (#295) agents, the rough edges #296 to #299, and pending-migration scripts (#284).

## Retro, Sat Dec 12

Held late: scheduled Sat, Dec 12, 5:30pm, held Tue, Dec 15, 1:36pm to 2:01pm BRT, inside the 60-minute timebox.

**Last retro's change:** "try one new AI workflow technique from what Ian has saved, and use it every day for the whole sprint. Candidates: poteto's piece on outgrowing several terminal sessions, or Dex Horthy's "12 Rules for a Software Factory That Doesn't Ship Slop". Planning reserves the time." **Didn't work.** Planning put time on the calendar after each daily scrum, but Ian did nothing on improving his AI workflow this sprint.

**What went well:**
- The MCP server is up and running, so Claude Code can now drive Ian's Dreamport Journeys.
- The Scrumbag skills are working: Ian runs Scrum without spending much time facilitating, the agent asks thoughtful questions, and improvements go back to the Scrumbag dev agent as he spots them.
- The events happen more predictably, and they give real value, not only happening.
- The flow table is becoming a decent dataset to base an SLE on.

**What didn't go well:**
- Another payment provider declined Dreamport late in the sprint, during #244's research. Possibly good news in disguise, since the bad news came quickly, but it adds to the doubt that Dreamport can earn revenue at all.
- Ian didn't make last retro's change.

**Flagged topics:**
- **Saturdays are tricky for the review, the retro and everything else** (PW17's review and retro moved to Tue, Dec 15; Saturday's daily scrum ran at 9:06pm): Saturdays stay. Hard Saturdays were a trend for two weeks, not every week; this one came from plans with Ian's wife and mother-in-law. Added to [Process Specifics](Process-Specifics#events), in Ian's words: "If an event falls on a weekend, even if this project works Tue-Sat, there should be a double check for any weekend plans that might conflict with weekend scrum events."
- **Definition of Done:** no change. #278 and #279 met it, and the review found rough edges in them (#296 to #299); those are acceptable this early, especially with abandoning the product on the table, so a production walkthrough isn't part of Done. Adding `verify:production` to the definition: no value, not added.
- **`verify:production` fails its subdomain/preview check** (likely the Cloudflare token's scope): noted on [#284](https://github.com/ianjmacintosh/dreamport/issues/284#issuecomment-7742784895), no separate issue.
- **SLE:** set to "90% of items are solved in 3 days or less", now on [Process Specifics](Process-Specifics#flow-metrics). From the 18 finished items in [Flow-Metrics](Flow-Metrics): 17 (94%) finished within 3 days; 13 (72%) within 2 days; 9 (50%) within 1 day. The outlier is #248 at 9 days. Ian had wanted to check "Flow Metrics for Scrum Teams" first; the team set it now.

**Scrumbag feedback (raised during the retro):** asking "what else went well?" round after round reads as fishing for a specific answer. After an empty-ish answer, move on instead.

**One change for PW18:** "Dreamport has at least one eval agents can use, possibly even for hill-climbing"
