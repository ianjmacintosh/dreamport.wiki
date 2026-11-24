# PW12 Sprint Review

Held late, on Tue Nov 24, 2026. The sprint ran Oct 31 to Nov 7. Goal: [PW12 Planning](PW12-Planning), #229.

## Goal result

**Not met as designed.** Users can pay Guides through Dreamport's marketplace model, but Stripe closed Dreamport's account for risk, and the appeal was denied. Payment is paused.

**Interim:** Guides sell through By Request. The Guide and the User agree payment outside Dreamport, and the Guide approves the Request once paid. Dreamport takes no cut.

## What happened

- Planned: a $8.00 Path version, Dreamport keeps 15% ($1.20), the Guide gets $6.80 into their own Stripe account, a 14-day holding period, and a withdrawal with a $3.00 fee.
- Stripe flagged the account late in the sprint, after code had shipped.
- Stripe asked for photo ID twice, closed the account for "an unacceptable level of risk", and denied the appeal without a reason. Ian emailed Stripe support on Nov 21-22. No reply yet.
- No real money moved. Production is unaffected.

## Shipped to main

- #230: a Guide connects a Stripe account through hosted onboarding (PR #236).
- #233: the ADR 0015 amendment, CONTEXT.md entries, and `docs/going-live.md` (PR #242).
- #235 and #239: AGENTS.md rules for moving an issue to In progress, and for shared memory during builds.
- #241: the copy guide, with US spelling.

## Built, not shipped

- #231, Paid Paths: 12 commits on `231-paid-paths-buy`. No PR. Not merged.

## Not started

- #232, Withdraw and the admin ledger.

## Current state

- Production has no Stripe key. The Connect button is hidden everywhere.
- The sandbox test key may stop working at any time.
- Don't open another Stripe account without asking Stripe first.
- Carries over to any provider: Paid as an Access value, the ledger, the 14-day holding period, the withdrawal rules, and the admin ledger table.

## Likely cause (not confirmed)

Stripe hasn't given a reason. The likeliest factors are that the account was a US individual account, run from Brazil, with a masked email and VPN use, a thin business description, and a marketplace model that pays third parties. This is inference only.

## Product direction (Ian, at review)

Dreamport started as a place to store product ideas, and became a platform for "paths" that help founders get from idea to profitable product. Paths could cover any goal: fitness, career, anything. Guides sell step-by-step journeys in their own field, and Dreamport takes a cut. The cut has to be big enough for Dreamport to earn a profit, and small enough for Guides to choose Dreamport over alternatives.

## Open for planning

- Payment research: a time-boxed look at paid marketplace providers that would work for a Brazil-based owner with a US entity. Candidates not yet checked: PayPal's marketplace product, and Dodo Payments. Ian chose not to research "Users pay Dreamport" (money transmission and tax reporting), and not to fix Stripe in the app, since it's an appeal.
- Whether to pause #231 and close #232 as "not planned", or leave them open.
- Whether By Request needs a dedicated "how to get access" field in the Path, which would mean a UI prototype round.
- Path editor rough edges, mainly access control and versioning.
- #229: whether it finishes when this review is recorded, or stays open until a payment path exists.
