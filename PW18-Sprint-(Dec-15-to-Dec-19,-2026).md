# Sprint Goal

I wouldn't need to apologize to a new user for Dreamport's UI, because the UI immediately instills confidence

# Scheduled Events

## Tue, Dec 15

* 3:00pm: [Planning](https://calendar.google.com/calendar/event?eid=dHR0NnRhcWVucDgzOWdmOW12MjVibDNtMDggaWFuam1hY2ludG9zaEBt) ([notes](#planning-tue-dec-15))
* 3:45pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=dDc5YWQ4NDZjNzA2N25ocHB1cG5kdDB0YWMgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-tue-dec-15))

## Wed, Dec 16

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=MmFpZHMzOHBuNzMzdms0N3A5cmwwZ2xwMmsgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-wed-dec-16))

## Thu, Dec 17

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=a2xqcXY2YmZ1OGtyYmw5OW81cGVkamd0ZG8gaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-thu-dec-17))

## Fri, Dec 18

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=N3E3bW9sbTBiOWs4bWE4ZmszMTE5M3QwYTAgaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-fri-dec-18))

## Sat, Dec 19

* 1:00pm: [Daily Scrum](https://calendar.google.com/calendar/event?eid=YWE2OG9mMnN1cGtoMGR0ZzlqY2gwdDQ2ZTggaWFuam1hY2ludG9zaEBt) ([notes](#daily-scrum-sat-dec-19))
* 5:00pm: [Review](https://calendar.google.com/calendar/event?eid=bm1wdHU5b3Jlb2JnODF1YjZvbjVudjQzbGsgaWFuam1hY2ludG9zaEBt) ([notes](#review-sat-dec-19))
* 5:30pm: [Retro](https://calendar.google.com/calendar/event?eid=MTVodnFkaWpsaWh1cWt0NWNiMnBoaW9zNHMgaWFuam1hY2ludG9zaEBt) ([notes](#retro-sat-dec-19))

# Event Notes

Daily scrum entries follow the format on [Daily Scrum Notes](Daily-Scrum-Notes), and are added after each scrum.

## Planning, Tue Dec 15

Scheduled 3:00pm (moved from 2:00pm, after PW17's review and retro), held 3:07pm to 3:35pm, inside the 30-minute timebox.

- **Direction:** Dreamport won't generate revenue, and effort on changing that is waste. Its value is guiding Ian's own product building and as a portfolio piece. This settles the PW17 review's open direction: back-burner it, no revenue work.
- **Goal:** I wouldn't need to apologize to a new user for Dreamport's UI, because the UI immediately instills confidence. At minimum: the landing page and the product home. Checked at the review by walking both on production, desktop and phone.
- **PBIs:**
  - [#300](https://github.com/ianjmacintosh/dreamport/issues/300): landing page, a polished design. First step: a prototype round (three to five variants), Ian picks, then build. May absorb #254.
  - [#301](https://github.com/ianjmacintosh/dreamport/issues/301): product home, a polished design. Same first step. May absorb #147.
  - [#296](https://github.com/ianjmacintosh/dreamport/issues/296): blank screens while loading. Stretch, first.
  - [#124](https://github.com/ianjmacintosh/dreamport/issues/124): primary button contrast. Stretch, second.
- **Notes:**
  - Ian is still weighing, big picture, whether this work is worthwhile compared to other uses of his time.
  - [#244](https://github.com/ianjmacintosh/dreamport/issues/244), payment provider research, closed as not planned. ADR 0021 stays on the local branch `244-guide-payment-provider`, unpushed. GitHub set its board status to Done on close; it isn't Done under the Definition of Done, and Flow-Metrics records no finish time.
  - Iteration set to PW18 on #300, #301, #296 and #124 at 2026-12-15 18:33 UTC. Start rows added to [Flow-Metrics](Flow-Metrics).
  - SLE (set at the PW17 retro): 90% of items in 3 days or less. Both screen items are expected to fit.
  - **Retro change:** "Dreamport has at least one eval agents can use, possibly even for hill-climbing"
  - Weekend check: no conflicts raised for Sat, Dec 19.

## Daily Scrum, Tue Dec 15

## Daily Scrum, Wed Dec 16

Scheduled 1:00pm, held 2:01pm to 2:14pm BRT, inside the 15-minute timebox.

- **Flow table:** no change. Nothing has finished; the four start rows were added at planning.
- **Sprint goal:** On Schedule, not yet met. Nothing delivered yet; four working days left, today included.
- **Work in progress:**
  - [#300](https://github.com/ianjmacintosh/dreamport/issues/300), landing page: Ian builds the video asset for the homepage with AI tooling today and expects to wrap it up, giving the product home a head start. The prototype's picks so far: the "Marker" layout, the Crimson & Sky palette and the dream-reel motif.
- **Decisions:** no board changes. Tuesday's 3:45pm daily scrum has no note.

## Daily Scrum, Thu Dec 17

Scheduled 1:00pm, held 3:12pm to 3:20pm BRT, inside the 15-minute timebox.

- **Flow table:** no change. Nothing has finished.
- **Sprint goal:** At Risk. The product home hasn't started and has two working days left, not the three the SLE allows. The stretch items (#124, #296) are at more risk still.
- **Work in progress:**
  - [#300](https://github.com/ianjmacintosh/dreamport/issues/300), landing page: Ian finishes it today. It was almost done last night; the time went into tuning the homepage elements.
  - [#301](https://github.com/ianjmacintosh/dreamport/issues/301), product home: Ian starts it today.
- **Decisions:** no board changes.
- **Open question:** Ian isn't sure the landing page and product home alone meet the goal. A user who goes into a part of the product still on the old styles might be something to apologize for. Left for the Product Owner outside the daily scrum.

## Daily Scrum, Fri Dec 18

Scheduled 1:00pm, held 1:26pm to 1:29pm BRT, inside the 15-minute timebox.

- **Flow table:** added #300's finish time, 2026-12-18 00:56 UTC, when PR #306 merged. Ian confirmed it's live on production.
- **Sprint goal:** On Schedule. The landing page is done and the product home is in progress with about 28 hours left. Ian expects the app to look half-old, half-new, since only some parts get the new look.
- **Work in progress:**
  - [#301](https://github.com/ianjmacintosh/dreamport/issues/301), product home: Ian is working on it now.
- **Decisions:** no board changes during the scrum. Right after it, Ian added [#307](https://github.com/ianjmacintosh/dreamport/issues/307) to the sprint: a walkthrough of the app once the product home is in, to decide whether quick tidying would make it look less half-baked.

## Daily Scrum, Sat Dec 19

Scheduled 1:00pm, held 2:44pm to 2:59pm BRT. The timebox ran out before the changes check.

- **Flow table:** no change. Nothing has finished.
- **Sprint goal:** no status given at the close. Ian believes the remaining work can be met before the 5:00pm review.
- **Work in progress:**
  - [#301](https://github.com/ianjmacintosh/dreamport/issues/301), product home: the app's White colors merged yesterday (PR #308). Ian is making tweaks before opening the pull request for the signed-in home, and will merge it once the tests pass.
  - [#307](https://github.com/ianjmacintosh/dreamport/issues/307), walkthrough: Ian is tidying now, and will do a walkthrough later today that may turn up more to tidy.
- **Open:** the changes check, whether to move #307 to In progress. Not covered before the timebox ran out.
- **Refinement list:** the sign-in code email looks very rough.

## Review, Sat Dec 19

Scheduled 5:00pm, held late, 5:26pm to 6:02pm BRT, over the 30-minute timebox. Not recorded. A user walked through the app with Ian and gave feedback.

- **Goal result:** met, live on production. The user said it gives her confidence that it's a real site: professionalism. The details she named came from paying extra-close attention. Ian still sees more polish to do, because he wants it to be perfect.
- **Release notes:** no release yet; the latest is [v0.10.0](https://github.com/ianjmacintosh/dreamport/releases/tag/v0.10.0). This Sprint merged the landing page (PR #306), the app in White (PR #308) and the signed-in home (PR #309).
- **Walkthrough findings:**
  - Praise: it looks good and feels professional, the black-and-white color scheme works, and it doesn't throw tons of information at the user.
  1. The app takes a very long time to load: new issue [#311](https://github.com/ianjmacintosh/dreamport/issues/311).
  2. An account Ian thought had Products showed zero after sign-in: new issue [#312](https://github.com/ianjmacintosh/dreamport/issues/312).
  3. Adding an idea is slow: in [#311](https://github.com/ianjmacintosh/dreamport/issues/311).
  4. The Pathfinder screen is a wall of text: comment on [#269](https://github.com/ianjmacintosh/dreamport/issues/269#issuecomment-7874529874).
  5. The dropdown arrow sits too close to the edge: comment on [#307](https://github.com/ianjmacintosh/dreamport/issues/307#issuecomment-7874530949).
  6. "Current Journey" in the breadcrumbs feels clumsy: new issue [#313](https://github.com/ianjmacintosh/dreamport/issues/313).
  7. The worksheet's lines make it look like you can write only 3 lines: comment on [#200](https://github.com/ianjmacintosh/dreamport/issues/200#issuecomment-7874530415).
  8. The app needs a better "back" button: new issue [#314](https://github.com/ianjmacintosh/dreamport/issues/314).
  9. It isn't clear whether "Abandon Journey" destroys information or can be undone: new issue [#315](https://github.com/ianjmacintosh/dreamport/issues/315).
  10. The "Dream Sequence" heading needs more space above its subheadings: comment on [#307](https://github.com/ianjmacintosh/dreamport/issues/307#issuecomment-7874530949).
- **Direction:** time to say goodbye to Dreamport and hello to something else. Payments aren't happening. The polished sign-in code email (#134) is a definite yes. Maybe some polish, if an agent can work through a batch of it with Ian reviewing at the end. Open for planning: the walkthrough tidying (#307), today's new issues, the stretch items (#124, #296) and #134.
- **Parked for the retro:** Ian would have liked to walk through the app alone before the review; coming up with feedback on the spot disrupted it.

## Retro, Sat Dec 19

Scheduled 5:30pm, held late, 7:15pm to 7:50pm BRT, inside the 60-minute timebox.

**Last retro's change:** "Dreamport has at least one eval agents can use, possibly even for hill-climbing"
- **Did it work?** No. There's no eval on main, and no issue or branch for one. Ian still doesn't know much about evals.

**Went well:**
- The Increment looks far better than before, not even close. Some polish, the "little big details", would still add a lot, and real user testing is what would uncover it.
- Ian is experimenting with Antigravity, Google's AI tool. It's worse than Claude Code for this work, but he's glad to be trying something different.
- Including Ian's wife in the Sprint Review brought human feedback.
- Side note, outside Dreamport: a more realistic run-through of how Scrumbag works.

**Didn't go well:**
- Ian didn't walk through the app alone before the review. He felt underprepared, and to him some rough edges really showed.
- The review's walkthrough felt awkward: working out how to fit an agent Scrum Master into the conversation, reading off the screen while trying to connect with an audience who isn't really a user.
- Shipping was a last-minute scramble; the app overhaul got over the finish line just in time for the review.
- There are still no release notes for this Sprint.
- An overall feeling of "what's the point?" about the project, since Ian knows he needs to abandon it.
- The e2e tests are very slow. Ian's agent is working on it.

**Flagged topics:**
- **Two cycle times: how to manage them.** The flow table starts an item when it's committed to the sprint (Iteration set); GitHub also records when an item moves to In progress. On Dec 17, the 19 finished items took up to 9 days by the first measure and at most 1.36 days by the second. The SLE (3 days) was set from the first. **Outcome:** keep measuring from commitment. The In progress to Done time stays available in GitHub's history when it's useful, for example to understand how long the work itself takes.
- **Saturday's daily scrum ran out of time before the changes check** (whether to move [#307](https://github.com/ianjmacintosh/dreamport/issues/307), the walkthrough, to In progress). **Outcome:** #307 stays open in the backlog. It's still useful for uncovering rough edges, and doing it before the review would have avoided some of today's stumbles.

**One change for PW19:** "Before Sprint Review, walk through everything I'll show solo (on production, at least an hour before Sprint Review) and record rough edges"
