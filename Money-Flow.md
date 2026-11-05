# Money Flow

How money moves when a User buys a Path, and when its Guide withdraws. Decided Nov 5, 2026, after the Stripe spike. The decisions are in [#229](https://github.com/ianjmacintosh/dreamport/issues/229), and the spike results are in its comments.

Each Guide's share goes to their own Stripe account the moment the sale happens. Dreamport's Stripe account only ever holds Dreamport's money, so it can pay out to Ian's bank automatically without touching anything owed to a Guide.

## One $8 sale, then a withdrawal

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant App as Dreamport app
    participant DSA as Dreamport's Stripe account
    participant GSA as Guide's Stripe account
    actor Guide
    participant GB as Guide's bank
    participant IB as Ian's bank

    Note over User,DSA: The sale
    User->>App: Clicks Buy
    App->>User: Sends them to Stripe Checkout ("All sales are final.")
    User->>DSA: Pays $8.00
    DSA->>GSA: $6.80, the Guide's 85%, sent at once
    Note over DSA: Keeps $1.20 less Stripe's 53¢ fee = $0.67
    DSA-->>App: Webhook: payment succeeded
    App->>User: The Path is Added
    Note over App: Ledger row: sale, +$6.80, available in 14 days

    Note over DSA,IB: Every day
    DSA->>IB: Pays out Dreamport's balance (free)

    Note over GSA: Holding period: the $6.80 waits 14 days (manual payouts)

    Note over Guide,GB: The withdrawal, whenever the Guide wants
    Guide->>App: Clicks Withdraw
    App->>GSA: Pull back the $3.00 payout fee
    GSA->>DSA: $3.00
    App->>GSA: Pay out the rest
    GSA->>GB: $3.80
    Note over App: Ledger row: withdrawal, −$6.80
    Note over DSA: Stripe charges Dreamport its Connect fees for the payout. The $3.00 covers them.
```

## Where each dollar of an $8 sale ends up

| | Amount |
|---|---|
| The User pays | $8.00 |
| Stripe's processing fee (2.9% + 30¢), out of Dreamport's share | −$0.53 |
| Dreamport keeps, of its 15% ($1.20) | $0.67 |
| The Guide's 85% | $6.80 |
| The payout fee the Guide pays on withdrawal | −$3.00 to the Guide, +$3.00 to Dreamport |
| Stripe's Connect fees on that payout, charged to Dreamport | −$2.00 for the Guide's first payout of the month, plus 0.25% + 25¢ |

The $3.00 fee is per withdrawal, not per sale. A Guide who saves up ten sales and withdraws once pays it once.

## Rules that keep it safe

- **A Guide must finish Stripe onboarding before their Path can be bought.** The $6.80 needs somewhere to go at the moment of sale.
- **Guides can't pay themselves out from Stripe's dashboard.** That would skip the $3.00 fee and the 14-day holding period. Only Withdraw in Dreamport pays them out.
- **Withdraw only pays out what's available**, meaning sales older than 14 days, according to Dreamport's ledger.
- **A withdrawal can't happen twice.** Its payout and its $3.00 pull-back each carry an idempotency key, so a retry is ignored.
- **All sales are final** this iteration. There are no refunds to send back.

## Open questions

- **Funds-routing fee.** Stripe's pricing also lists "0.25% of payout volume" for funds routing. If it's on top of the 0.25% + 25¢, the $3.00 covers a first monthly withdrawal up to about $150 instead of $300. Ask Stripe.
- **Disputes.** A buyer's bank can reverse a charge at any time. While the Guide's money is still in their Stripe account, Dreamport can pull it back. After it's paid out, Dreamport absorbs the loss. Disputes are handled by hand this sprint.
