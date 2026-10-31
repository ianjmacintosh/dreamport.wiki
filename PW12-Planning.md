# PW12 Planning (parked ideas)

Pinned ahead of PW12 planning, so the ideas aren't lost. Nothing here is decided.

## Proposed sprint goal

A visitor can apply to become a Guide through a form on the site, and Ian can see the application.

Checkable by: a signed-out visitor fills in the form and submits it. The application shows up where Ian can read it. The form needs sign-off before it's built (AGENTS.md).

## Not the goal: polish

The sprint isn't a polish sprint. The polish needed for "showtime" gets defined during PW12, as its own list, and gets scheduled once it's ordered.

**Time must be set aside in PW12 for defining what's left to polish.** Schedule it on the calendar before the sprint starts, not as leftover time. Without it, the polish list doesn't get written, and it stays a feeling.

## Open questions for planning

- **Granting Guide.** Today a User becomes a Guide only when their address is on the `GUIDE_EMAILS` list (#190). Approving an application that way means editing an environment variable and redeploying. Options:
  - Put granting in the app, so approval doesn't need a deploy.
  - Keep granting manual, and stop the goal at "applications are collected and visible."
- **Notification.** Ian should know an application arrived. Email is still open (#134, #194). The first version may be a page Ian checks.
- **Public launch.** Opening sign-up to strangers is a public launch, which #143 (legal review) gates. Raise #143 at planning.

## Related

- Showtime: the polish list and the buyer's path, to be defined during PW12.
- Payments: manual unlock needs no payment flow in the product. Stripe waits until Dreamport decides whether it handles money.
- The PW11 review (Sat Oct 31) is the input for the polish list.
