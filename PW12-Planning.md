# PW12 Planning (Oct 31 to Nov 7, 2026)

Planning ran Wed Nov 4 at 1pm, moved from Tuesday because the office was closed for a holiday.

## Sprint goal

Users can pay Guides for Paths on the Dreamport platform. The User gets the Path, the Guide gets the money. As long as keys can be updated to "go live," test mode is OK while approvals are pending.

**Checkable at review:**
- Two test accounts: a Guide sets a price, and the other User buys the Path and it's Added.
- The Guide's payout shows after the 14-day refund window. How that's shown in test mode is an implementation check.
- A refund inside the window is recorded.
- The path to live is written down: keys are updated, no code change needed.

## Decisions made at planning

- **Refund window:** 14 days from the purchase. Refunds inside it are plain platform refunds. The Guide's transfer is created only after it closes.
- **Charges:** separate charges and transfers, with Dreamport as merchant of record (ADR 0015, `docs/research-stripe-connect.md`).
- **Entity:** Ian as a US citizen, with a US bank account.
- **Stripe pre-approval** for restricted businesses: Ian is asking now. The goal doesn't wait on it.

## Decisions made at planning (continued)

- **Guide onboarding:** Stripe's hosted onboarding, the default. It's in scope this sprint.
- **Processing fees:** Dreamport absorbs them. The Guide's share isn't reduced by Stripe's fee.
- **Prices:** fixed for this sprint.

## Open

- The cut percentage Dreamport takes per sale. The research used 10% as a placeholder. Needed before the price display is signed off.
- What "prices will be fixed for this sprint" means for the Guide's price setting. Working assumption: a Guide can't set their own price this sprint. Needs confirming.
- Cut order if the sprint runs short. Not yet agreed; onboarding is no longer the first cut.

## Live-readiness checklist (proposed, not yet reviewed)

- [ ] Stripe pre-approval for restricted businesses.
- [ ] Purchase and Guide terms, written in plain English (refunds, the 14-day window, disputes).
- [ ] 1099 filing: Dreamport files under platform pricing. Check IRS thresholds before the first payout.
- [ ] ADR 0015 amended: disputes are Dreamport's exposure; recovery from Guides is best effort.
- [ ] Live-mode webhook endpoints, including the Connect endpoint for account events.
- [ ] Live keys set as Worker secrets through the Cloudflare dashboard.

## Out of scope

- Live charges until the checklist is done.
- Stripe Tax, EU sales, and non-US Guides.

## Related

- Guide sign-up form (parked for PW13).
- Guide granting in-app (parked for PW13).
- #143 legal review: still gates opening sign-up to strangers.
