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
  - [#301](https://github.com/ianjmacintosh/dreamport/issues/301), product home: the app's White colours merged yesterday (PR #308). Ian is making tweaks before opening the pull request for the signed-in home, and will merge it once the tests pass.
  - [#307](https://github.com/ianjmacintosh/dreamport/issues/307), walkthrough: Ian is tidying now, and will do a walkthrough later today that may turn up more to tidy.
- **Open:** the changes check, whether to move #307 to In progress. Not covered before the timebox ran out.
- **Refinement list:** the sign-in code email looks very rough.

## Review, Sat Dec 19

## Retro, Sat Dec 19

**Flagged topics:**
- **Two cycle times: how to manage them.** The flow table starts an item when it's committed to the sprint (Iteration set), so it measures the queue plus the work. GitHub also records when an item moves to In progress, which measures the work itself. On Dec 17, the 19 finished items took up to 9 days by the first measure and at most 1.36 days by the second. The SLE (3 days) was set from the first. Raised at the Dec 17 and 18 daily scrums.
