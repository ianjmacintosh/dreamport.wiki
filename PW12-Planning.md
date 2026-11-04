# PW12 Planning (Oct 31 to Nov 7, 2026)

Planning ran Wed Nov 4 at 1pm, moved from Tuesday because the office was closed for a holiday.

## Sprint goal

A Guide sets a price on a Path, and a User buys it in Stripe test mode and gets the Path Added.

**Checkable by:** Ian runs a purchase on two accounts in test mode. The Path is Added to the buyer. A refund inside the 14-day window is recorded.

**Clear path to live:** the goal also includes a live-readiness checklist in this wiki, with each item done or owned. The code has one payment path. Test and live differ only in the keys, which go into the Worker through the Cloudflare dashboard as encrypted secrets. Nothing in the code branches on test versus live. Live charges stay off until every checklist item is done.

## Decisions made at planning

- **Refund window:** 14 days, from the purchase. Refunds inside the window are plain platform refunds. The Guide's transfer is created only after the window closes.
- **Charges:** separate charges and transfers, with Dreamport as merchant of record. See [[docs/research-stripe-connect.md]] in the repo and ADR 0015.
- **Processing fee:** not decided. Open for Ian before live charges.

## Live-readiness checklist

- [ ] Entity and Stripe account country decided.
- [ ] Stripe Support asked for pre-approval (content-creation platform, restricted business). Test mode may not need it; unverified.
- [ ] Purchase terms written in plain English (refunds, the 14-day window, disputes). Ian writes these.
- [ ] Guide-facing terms say disputed sales can be recovered from future earnings, if that's the decision.
- [ ] 1099 filing: Dreamport files them under platform pricing. Check the IRS thresholds before the first payout.
- [ ] ADR 0015 amended: disputes are Dreamport's exposure; recovery from Guides is best effort.
- [ ] Webhook endpoint set up in live mode, with a Connect endpoint for account events.
- [ ] Live keys set as Worker secrets through the dashboard.

## Out of scope this sprint

- Live keys and live charges.
- The delayed transfer to Guides (the cron that creates transfers after the window). Test-mode transfers may be stubbed.
- Stripe Tax, EU sales, and non-US Guides.
- Accountant review. Ian decided it isn't needed for zero users. The 1099 item above still applies.

## Still open

- Whether the Guide's Stripe onboarding is part of this sprint. Not decided; default is no.
- Price setting and the Buy button are UI. They need sign-off before the build (AGENTS.md).

## Related

- Guide sign-up form (parked for PW13).
- Guide granting in-app (parked for PW13).
- #143 legal review: still gates opening sign-up to strangers, and raising it is still an open action.
