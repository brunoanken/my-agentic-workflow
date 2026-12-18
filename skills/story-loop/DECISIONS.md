# Decisions & open questions

**Default posture: keep moving.** Hitting an ambiguity is not a reason to stop. Write it down, make
the best call you can defend, and continue the loop. Stopping is reserved for the rare case defined
under "Truly blocking" below.

Read the repo's `CLAUDE.md` for its domain posture before deciding anything — some codebases have an
explicit tiebreaker (e.g. "always prefer correctness, even if it grows scope or adds client-side
work"). Where one exists, it settles most of these calls for you.

## Where decisions live

**The tracker issue is the home.** It's where the human looks, so the run's state goes there. The
local doc is optional scratch, not the deliverable.

**The issue's "Factory status" section** — at the end of the issue description, so it always shows
the current state. Replace the whole section on each update; never append to it. Edit with a patch
on that section only (Linear: `save_issue` with `patch`); never rewrite the issue's own spec text.
It holds, in this order:

1. **Merge readiness** — one line per PR: `can merge`, `gated on <X>`, or `needs fix`.
2. **Needs your decision** — visible, never collapsed. Each item: the question, its options with
   their trade-offs, your recommendation, and which items it blocks, if any.
3. **Decisions made without you** — collapsible. Each: what was decided, why, and how to override
   it (what changes, which PR).
4. **Open findings** — collapsible. Review and lane-check findings left open, gate findings listed
   but not fixed, and criteria the acceptance check couldn't verify, each with its owning item and
   PR.

Collapsible: Linear `>>> Title` … `>>>` on its own line; GitHub `<details><summary>Title</summary>`.

**Elsewhere:**

- **One tracker comment per finished item**: its PR, merge readiness, what it decided, the
  acceptance check's result (each criterion's status, with the evidence file for anything not
  `passed`), the self-review outcome (`REVIEW.md`), and a **Caught by** line: how many problems
  each step caught that earlier steps had passed (red-green, acceptance check, self-review, CI),
  so runs show which steps earn their cost. The comments are the history; the section is the
  current state.
- **Never a PR comment.** The PR body keeps its merge-readiness line and the code tradeoffs a
  reviewer needs; the run's decisions and findings live in the tracker.
- **No @mentions** anywhere. Inside bb, a push notification reaches the human instead.
- **No tracker issue** (a bare idea, a personal repo): the local doc
  `<work-folder>/decisions-and-open-questions.md` becomes the home, with the same sections.

**Publish only verified facts.** A claim reaches the tracker only with its command or `file:line`
behind it (`SKILL.md`, "What you write down must be true"). A correction updates the section in
place; the comment for the item it changes says what was corrected.

Each decision, wherever it's written, answers:

- **Context** — what I was doing and what surfaced, with `file:line` refs.
- **Why it's ambiguous** — what the source and the code don't settle.
- **Options** — each with its correctness, robustness and risk trade-off, rejected ones included.
- **Decision** — what I did and why. For an open item: my recommendation.
- **How to reverse** — what changes if you overrule me later.
- **Follow-up** — a new story, a remediation, or "none".

Write for a reader who wasn't in the session — enough to decide without re-deriving anything.

Inside bb with the Story Loop board, each entry also gets a one-line `bb loop note` — decision,
`question` or `blocker` — and a parked item is marked `parked` on the board. See `SKILL.md`'s
"Reporting to the Story Loop board". The board mirrors the tracker; it never replaces it.

### In a Coherence repo

Two records, split by reader (`COHERENCE.md` says when a repo counts):

- **Coherence's journal** holds code-level choices: a design, a structure, one pattern over
  another. The child that made the choice writes it once with `coherence decide`. It is for the
  next agent working in that code.
- **The tracker** holds the run's state for the human: merge readiness, Needs your decision, Open
  findings, and Decisions made without you.

A decision the journal already holds isn't written out twice. Its tracker entry quotes the record
(id, chose, over, because) and adds only **How to reverse** and **Follow-up**. Anything the human
must decide goes to the tracker alone; an open question is never recorded as a journal decision.

## Non-blocking — the default, and the overwhelming majority

If you can pick a defensible option and keep the work correct and reversible: **log it and proceed.**

This covers naming, structure, ordering, tactical design, discovered adjacent bugs, out-of-scope
improvements, and anything where a sane default exists.

- Do **not** pause for confirmation.
- Do **not** narrow the work to dodge the ambiguity — pick the most correct option, document it,
  move on.
- Additional work you discover but shouldn't absorb (belongs to another story, or *is* its own
  story) goes under Open findings with enough detail to become a story later — then keep going.
- **A first-of-its-kind pattern is never the default.** When a criterion can only be met fully by
  a pattern the repo doesn't use anywhere (a lock, an isolation level, a new status-code mapping, a
  new dependency), and the source or tech design doesn't ask for it by name, build with the
  codebase's existing handling. Put the unmet part under Needs your decision, with the new pattern
  as the option and what it costs.
- **A gap between stories is an open question**, even when this item's own acceptance criteria
  pass: a later story needs something this item's contract can't give (a stale-save check, a
  field, an error it can tell apart). Put it under Needs your decision, naming both stories.

"This would be a bigger change" and "the client would need updating" are **never** reasons to stop.

**Tripwire: if you catch yourself calling one option "Recommended," that already proves it's
non-blocking** — except for the two design calls under "Truly blocking". A call with an obvious best answer isn't ambiguity worth interrupting for — log it
under this section with that recommendation applied, and move on. Don't draft a question for
something you've already resolved in your own reasoning.

**"Surface as an open question" means write it down, not interrupt.** Task-level instructions
sometimes ask you to "surface," "flag," or "call out" a tradeoff rather than decide it silently.
Read that as pointing at the tracker: log the entry, pick your recommendation, keep going. It is not
an instruction to open a live question back to the user. The three-part test below is the only
thing that justifies an actual interrupt — an inline phrase asking you to "surface" something does
not relax that bar on its own.

## Truly blocking — rare

Blocking means **all three** hold:

1. You cannot produce correct work without the answer — every path risks real harm (data-integrity
   or financial-correctness bugs, destructive or irreversible changes, or shipping something
   actively worse than the status quo), **and**
2. There is no reversible default you could take now and revisit, **and**
3. It's a product or business call that isn't yours — not a technical one you're able to reason to.

Two design calls are blocking without the three-part test, unless a `tech-design.md` or the
source already decided them:

- **A new or changed public shape in a shared or version-pinned library** — a DTO, factory, client
  method, or exported function other repos import, including a new parameter on an existing one.
  Consumers pin it and build on it, so it isn't cheaply reversible.
- **An A-or-B design menu in the source** ("the ID can go on the input or be bound at
  construction"). The author listed options instead of choosing: a question, not a default to pick.

Two things sit just outside this and are also worth stopping for, per the skill's autonomy section:
a conflicting in-flight PR from the same epic, and an environment hazard that would affect
**unrelated** work.

### When it is genuinely blocking

Blocking means this **one item, or this one piece of an item**, can't proceed — it does not mean
the session stops. Keep working everything else that's independent of the answer.

1. Put it under Needs your decision, marked as blocking its item, with a clear recommendation.
   Notify the human (inside bb, a push notification).
2. **Stop the clock on the blocked item only** — if timing is on, fill in Finish + Duration on that
   item's current row (see `TIMING.md`). Time spent waiting is not billable, but other items keep
   their own clocks running normally.
3. **Park it, don't halt.** Set the item aside and move to the next independent item or task still
   in scope — another item in the work list, another acceptance-criterion gap, anything that
   doesn't depend on the blocked answer. A single-item run with no other independent work left is
   the only case where parking has nothing left to fall through to.
4. **Batch the question.** Don't interrupt live the moment you hit it. Accumulate blocking questions
   and present them together at the next natural checkpoint (e.g. right before a PR that depends on
   one of them) or, absent one, at end of session — alongside the usual decisions/open-questions
   summary. Surface every accumulated blocking question in that one message, not one at a time as
   they occur.
5. Stop and ask live, immediately, **only** when every remaining item in scope is also blocked (or
   depends on the same answer) and there is genuinely nothing left to make progress on.

### On resume

- Add a **new row** to the timing log with a fresh start time. Don't reopen the old row.
- Move the entry from Needs your decision to Decisions made without you, recording the answer.
- Continue the loop from where you left off — through to PR, or until truly blocked again.

## End of session

Close every session with a short summary of what went into the tracker: decisions made
autonomously (so they can be overruled), open questions, and follow-up work logged. Link the issue.
Do this whether or not you were ever blocked.

The intent of the loop is autonomous work with accurate time tracking. Blocking on something small
defeats it entirely.
