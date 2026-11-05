# PW12 Planning (Oct 31 to Nov 7, 2026)

Planning ran Wed Nov 4 at 1pm, moved from Tuesday because the office was closed for a holiday.

## Sprint goal

Users can pay Guides for Paths on the Dreamport platform. The User gets the Path, the Guide gets the money. As long as keys can be updated to "go live," test mode is OK while approvals are pending.

**Checkable at review:**
- Two test accounts: a Guide sets a price, and the other User buys the Path and it's Added.
- The Guide's payout shows after the 14-day holding period. How that's shown in test mode is an implementation check.
- The admin ledger page lists the sale and the withdrawal, and each matches Stripe.
- The path to live is written down: keys are updated, no code change needed.

## Decisions made at planning

- **Refund window:** 14 days from the purchase. Refunds inside it are plain platform refunds. The Guide's transfer is created only after it closes. *Superseded Nov 4: all sales are final, and the 14 days are now a holding period (below).*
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
- **Money flow:** *Superseded Nov 5: each Guide's share now sits in their own Stripe account from the moment of sale. See [Money Flow](Money-Flow) for the diagram.* Dreamport's database holds each Guide's balance. Stripe moves money only on withdrawal: after the 14-day window, when the Guide asks, Dreamport transfers the balance less the $3 payout fee to the Guide's Connect account, which pays out to their bank. The fee stays with Dreamport.
- **Direct charges:** considered and not taken. The Guide would be merchant of record, which changes ADR 0015 and the anonymity rule.

## Decisions made after planning (Nov 4)

- **All sales are final** this iteration. The Buy button's Notice and the Stripe Checkout page both say "All sales are final" before the User pays. No refund screen, and no refund handling in the ledger.
  - A goodwill refund from the Stripe dashboard isn't seen by the ledger. Don't make one; if one is made, adjust the Guide's balance by hand.
  - Card disputes still happen whatever the policy says. They stay out of the ledger this sprint and are handled by hand.
- **Holding period:** a sale still becomes available 14 days after the purchase. With no refunds, the 14 days guard against early disputes and stolen-card purchases.
- **Ledger:** one row per money event in Dreamport's database: a sale (+$6.80, available 14 days after the purchase) or a withdrawal (minus the amount withdrawn). A Guide's balance is the sum of the available rows. Its name in `CONTEXT.md` (Ledger, Balance or Earnings) goes in with the ADR 0015 amendment.
- **Admin ledger page:** an admin-only page with a plain HTML table of every ledger row, newest first: date, Guide's email, event, Path and version, amount, available from, and the Stripe ID. It's Ian's reconciliation tool against Stripe's dashboard.
  - Admins come from an `ADMIN_EMAILS` whitelist, following `GUIDE_EMAILS`. Production holds Ian's address as a dashboard secret.
  - Bare markup: a plain `<table>`, no new CSS, no prototype round, because only admins see it. Recorded in `docs/design-decisions.md` as "admin pages: bare markup", so it isn't a precedent for pages Users see.
  - Built with slice 3. Not a candidate for cutting.

## Build order and cut order (proposed Nov 4, not yet agreed)

Build in slices, each working end to end, so the sprint shows something whole wherever it stops:

1. A User pays $8 through Stripe Checkout, and a webhook Adds the Path.
2. A Guide connects a payout account through Stripe's hosted onboarding.
3. Sales go into the ledger, and the Guide withdraws: a transfer, then a payout. The admin ledger page comes with it.

If the sprint runs short, cut in this order:

1. A polished balance and Withdraw screen: fall back to a plain number and a button, and skip its prototype round. It's an exception to the sign-off rule, so it's Ian's call, and the screen gets a follow-up ticket.
2. The ADR 0015 and `CONTEXT.md` amendment: moves to the next sprint.

Never cut: the price, the Buy button, and the transfer to the Guide.

## Open

- Minimum payout: none. A $3.01 withdrawal nets Dreamport about $0.74 after Stripe's costs, and the fee makes small withdrawals not worth making.
- Spike: confirm the money flow works with Stripe, including whether manual payouts work with v2 accounts. Do it before the tickets are cut.
- The holding period in test mode: Stripe's test clocks can't move time in Dreamport's database. Proposed: make the period a setting, so staging can use minutes and production 14 days.
- UI sign-off. Proposed: the Buy button reuses the signed-off Request layout (a Notice above a right-aligned button), so it needs no new round. Onboarding is a button to Stripe's hosted page. One prototype round, for the Guide's balance and Withdraw screen only.
- Ledger: Dreamport's balance records must reconcile with Stripe's balance. A withdrawal must be idempotent, so a retry can't pay out twice.
- ~~Refunds: inside the window, a refund reverses the ledger entry and the Stripe charge. After the window, the balance has been released, so a refund policy is needed. Guide terms must say what happens.~~ Closed Nov 4: all sales are final.
- Open for live: whether holding Guides' balances needs a money-transmission licence. Unverified; check before the first live payout.
- ADR 0015 and CONTEXT.md ("Guide pays nothing otherwise") change to allow the payout fee, the ledger, and all sales final. Ian is fine with the ADR change; the amendment is a sprint item.
- Guide terms: the payout fee and the 14-day holding period have to be stated plainly.
- Purchase terms: all sales final, and disputes.
- Cut order if the sprint runs short: proposed above, not yet agreed. Price and Buy button are no longer candidates for cutting.

## Live-readiness checklist (proposed, not yet reviewed)

- [ ] Stripe pre-approval for restricted businesses.
- [ ] Purchase and Guide terms, written in plain English (all sales final, the 14-day holding period, disputes).
- [ ] Disputes recorded in the ledger, as a negative row against the Guide.
- [ ] Check whether any US state requires more than "All sales are final" for no-refund digital sales.
- [ ] 1099 filing: Dreamport files under platform pricing. Check IRS thresholds before the first payout.
- [ ] ADR 0015 amended: disputes are Dreamport's exposure; recovery from Guides is best effort.
- [ ] Live-mode webhook endpoints, including the Connect endpoint for account events.
- [ ] Live keys set as Worker secrets through the Cloudflare dashboard.

## Out of scope

- Refunds, this iteration.
- Live charges until the checklist is done.
- Stripe Tax, EU sales, and non-US Guides.

## Related

- Guide sign-up form (parked for PW13).
- Guide granting in-app (parked for PW13).
- #143 legal review: still gates opening sign-up to strangers.
