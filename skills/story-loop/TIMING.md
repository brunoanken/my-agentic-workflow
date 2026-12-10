# Timing log

Only applies when the run contract set timing to **on**. If timing is off, none of this happens —
don't create the file, don't mention it.

## Location

`<work-folder>/timing-log.md`, unless the invoking text names a different path. Create it if it
doesn't exist, with this header:

```markdown
| Item | Phase | Thread | Model | Active writer | Start (UTC) | Finish (UTC) | Duration | PR |
|---|---|---|---|---|---|---|---|---|
```

Two kinds of row share the table:

- **Item rows** — Phase `item`. One per item, from the start of its first phase (research included)
  to green CI. This is the item's duration.
- **Phase rows** — one per sub-agent round: `research`, `implement`, `gates`, `acceptance`,
  `review`, `fix`, `ci`, and `r2` rounds. Written when the child is spawned, closed when it returns.

Columns filled at spawn, from what you passed, never from memory later:

- **Thread** — the child's id (bb thread id, or the `Agent` call's description outside bb).
- **Model** — the `--model` you passed, or `default`.
- **Active writer** — the repo whose checkout the phase writes to, or `—` for a read-only phase
  (research, review, acceptance). Two overlapping rows with the same repo here broke the
  one-writer rule.

## The gate

Your first action after the run contract resolves is a **file write** — not a `date` command, not a
mental note. Append the first item's row with Finish/Duration/PR left as `—`:

```markdown
| S3 — Ledger reconciliation | item | — | — | — | 2026-07-30T14:02:40Z | — | — | — |
```

Only once that row exists on disk may you do anything else — reading the source doc, `git log`,
dispatching sub-agents, any of it.

**GATE:** if you are about to read the source and no start row exists, stop and write it first.

## What "start" means

The first item's start is **the moment you begin working** — i.e. when `/story-loop` was invoked.
It is **not** branch checkout, and it is not "after research finished." Every later item starts
when its first phase does, which may be research run ahead of time or alongside another item.

If the run contract needed questions in Step 0, the row still records the invocation time; the few
seconds spent asking are part of the work. Write the row the instant the answers land.

If an older note in an existing `timing-log.md` defines start differently, **that note is wrong** —
correct it rather than following it.

## Closing a row

Edit **the same row** to fill in Finish (UTC), Duration (human-readable, e.g. `1h 12m`), and for
item rows the PR link (`—` if the git policy created none).

An item row closes when the item is done: CI green on its PR, after any review fixes. For non-PR
git policies, when the item's last phase returns. Never fold two items into one row.

## Wall clock

At the end of the run, add one line under the table:

```markdown
**Wall clock:** 2026-07-30T14:02:40Z → 2026-07-30T14:39:47Z = 37m07s
```

Item durations overlap under parallel work, so their sum isn't the run's length; this line is.

## Blocking stops the clock

When you hit a genuinely blocking question (see `DECISIONS.md`), fill in Finish + Duration on the
item's row **before** you park it. Time spent waiting on an answer is not billable.

**On resume:** add a **new item row** with a fresh start time. Do not reopen or extend the closed
row. Same item title is fine — two rows for one item is the correct record of what happened.

## Multi-item runs

Rows are written as things start and closed as they end. Don't batch them at the end — a session
that dies mid-run should leave an accurate partial record.
