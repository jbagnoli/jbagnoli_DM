# Decision records

A design change to the Bastion Tracker gets a new file in this folder before or with the change. Future changes must add an ADR. Do not rewrite an accepted record; add a new one if a decision changes.

Number files `0001-short-name.md` and add a line to the index below.

## Template

Copy this shape:

```
# NNNN. Title

- Status: Accepted
- Date: YYYY-MM-DD

## Context

What problem or request this answers.

## Decision

What we will do.

## Consequences

What changes for the table, and what we are not doing.
```

## Index

- [0001](0001-bastion-turns-and-harptos-date.md) — Bastion turns are the only counter, and the date comes from an anchor. 12 November 2026.
- [0002](0002-any-member-can-set-the-date.md) — Any signed-in member can set the in-game date. 14 November 2026.
- [0003](0003-release-goods-and-storehouse-orders.md) — Release reserved goods, and Storehouse buy and sell ask for their own fields. The level markup stays automatic. 14–15 November 2026.
- [0004](0004-journal-and-backup.md) — Journal is the steward’s report. Backup keeps the plain list. 14 November 2026.
- [0005](0005-turn-length-and-festivals.md) — A tenday is the default length, and festival days can be skipped. 15 November 2026.
- [0006](0006-session-label-follows-the-date.md) — The session label becomes each new turn’s in-game date. 15 November 2026.
- [0007](0007-defenders-are-a-count.md) — Defenders are a count. People entries are for named folk and special-facility hirelings. 15 November 2026.
- [0008](0008-loans-on-the-home-page.md) — Loans show on the home page and can be paid during a turn. 15 November 2026.
- [0009](0009-turn-notes.md) — A turn can carry a short note. 15 November 2026.
- [0010](0010-people-tab-layout.md) — The People tab is one compact line per person. 15 November 2026.
- [0011](0011-no-session-date.md) — There is no separate session date. The turn line is the date. 15 November 2026.
- [0012](0012-honor-system-level.md) — Saving a level does not grant replacements. Below 5 is refused. 15 November 2026.
- [0013](0013-stable-sale-and-shown-dice.md) — Stable sales add 20 percent. The Theater die and circle spell level are shown. 15 November 2026.
- [0014](0014-journal-ledger.md) — The journal is a short ledger of committed turns only. 15 November 2026.
- [0015](0015-estate-backdrop.md) — The estate art is the page background, with a dark scrim and brass accents. 15 November 2026.
- [0016](0016-one-level-path.md) — Every level change uses the same checks and does not grant replacements. 15 November 2026.
- [0017](0017-turn-page-heading.md) — The Turn page heading is the turn number, with the date underneath. 15 November 2026.
- [0018](0018-current-turn-heading.md) — The home section heading is the current turn and its date. 21 November 2026.
- [0019](0019-supabase-keepalive-github-action.md) — A free scheduled job pings the public API for two weeks. 29 November 2026. Superseded by 0020.
- [0020](0020-stop-supabase-keepalive.md) — Stop every keepalive. Resume the free project by hand when it pauses. 12 December 2026.
