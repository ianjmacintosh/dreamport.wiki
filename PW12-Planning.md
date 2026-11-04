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
- **Prices:** fixed for this sprint. Guides can't set their own price. The price is $8.00 USD.
- **Cut:** 15% of each sale, whether the User found the Path through Dreamport or elsewhere. There's no separate rate by channel.
- **Fixed and percentage fees:** Stripe's per-transaction fee and its percentage come out of Dreamport's 15%. The Guide's share isn't reduced by them.
- **Price and Buy button:** core to the goal, not polish. They stay in scope.
- **Payout fee:** $3 per payout, deducted from the Guide's payout. Connect's monthly and per-payout fees are covered by it and by Dreamport's cut. Guides with no payout in a month pay nothing.
- **Money flow:** Dreamport's database holds each Guide's balance. Stripe moves money only on withdrawal: after the 14-day window, when the Guide asks, Dreamport transfers the balance less the $3 payout fee to the Guide's Connect account, which pays out to their bank. The fee stays with Dreamport.
- **Direct charges:** considered and not taken. The Guide would be merchant of record, which changes ADR 0015 and the anonymity rule.

## Open

- Minimum payout: none. A $3.01 withdrawal nets Dreamport about $0.74 after Stripe's costs, and the fee makes small withdrawals not worth making.
- Spike: confirm the money flow works with Stripe, including whether manual payouts work with v2 accounts.
- Ledger: Dreamport's balance records must reconcile with Stripe's balance. A withdrawal must be idempotent, so a retry can't pay out twice.
- Refunds: inside the window, a refund reverses the ledger entry and the Stripe charge. After the window, the balance has been released, so a refund policy is needed. Guide terms must say what happens.
- Open for live: whether holding Guides' balances needs a money-transmission licence. Unverified; check before the first live payout.
- ADR 0015 and CONTEXT.md ("Guide pays nothing otherwise") change to allow the payout fee. Ian is fine with the ADR change; the amendment is a sprint item.
- Guide terms: the payout fee has to be stated plainly.
- Cut order if the sprint runs short. Not yet agreed. Price and Buy button are no longer candidates for cutting.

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
