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
| 2026-10-30 | 3 (#214, #215, #216) | 1 (#217) | 0 | #216 waits for #215's backend to merge |

## Item log

| Item | Moved to In progress | Moved to Done | Notes |
|---|---|---|---|
| #214 Access setting | 2026-10-30 | | Build started; Radio component committed |
| #215 Request and version rules | 2026-10-30 | | Backend first; UI signed off |
| #216 Guide's Request list | 2026-10-30 | | UI signed off; waits for #215 backend |
| #217 Terms | | | Ready; not started |

## At the retro

- Compare the daily WIP counts with the goal: did items move, and did the goal move with them?
- Note any day WIP stayed high while nothing merged.
- Record the final start and end dates per item above.
