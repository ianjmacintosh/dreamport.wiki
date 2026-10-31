# Flow Metrics, PW11 (2026-10-24 to 2026-10-31)

Daily counts for the PW11 sprint. Kept by hand, once a day. Definitions are working definitions and may change before the retro.

## Definitions

- **Start:** the day an item moves to **In progress** on the project board.
- **End:** the day an item moves to **Done**.
- **WIP:** the number of items **In progress** at the end of the day. The parent item (#213) is not counted, because it's a wrapper and no agent works on it.
- **Blocked:** an item that can't move, with the reason written next to it.

## Daily counts

| Date | In progress (WIP) | Ready | Done | Blocked and why |
|---|---|---|---|---|
| 2026-10-30 | 3 (#214, #215, #216) | 1 (#217) | 0 | #215 waits for #214's backend; #216 waits for #215 |
| 2026-10-31 | 0 | 0 | 4 (#214, #215, #216, #217) | None |

## Item log

| Item | Moved to In progress | Moved to Done | Notes |
|---|---|---|---|
| #214 Access setting | 2026-10-30 | 2026-10-30 | Merged in PR #220. Labels became Everyone and By Request |
| #215 Request and version rules | 2026-10-30 | 2026-10-30 | Merged in PR #221 |
| #216 Guide's Request list | 2026-10-30 | 2026-10-30 | Merged in PR #222 |
| #217 Terms | not recorded | 2026-10-30 | Merged in PR #223. Start not logged; it was Ready on the Oct 30 count |

Parent #213 closed 2026-10-30 (PR #224 for follow-ups).

## At the retro

- Compare the daily WIP counts with the goal: did items move, and did the goal move with them?
- Note any day WIP stayed high while nothing merged.
- Record the final start and end dates per item above.
- Gap: the daily count didn't run on days before Oct 30, and the In progress date for #217 wasn't recorded. Flag it at the retro.
