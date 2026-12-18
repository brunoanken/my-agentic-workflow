# PR self-review

Applies unless the run contract set **PR self-review** to `off`. Unstated, it's `blocking-only`. If
it's off, none of this happens.

This is the loop reviewing **its own output**: the PR it just created for the item it just finished.
It is not the same thing as consuming someone else's `/review-pr` findings as a source of work —
that's intake (`INTAKE.md`, Branch A).

## Preconditions

Needs a PR to exist, so it needs a git policy that produces one: `branch-pr`,
`branch-pr-from-trunk`, or `same-branch`. Under `stage-only` / `none` there is nothing to review —
say so once when the contract resolves and treat self-review as off for the run.

**Size floor.** Skip the review when the item's diff is under about 50 changed lines (generated
code and lockfiles excluded) and touches no authentication or permission code, money or other
irreversible data, migrations, or concurrency (locks, transactions, queues, retries): a review that
small rarely finds anything. Say so in the item's tracker comment. Short-path items are never
skipped: a pin or a schema change is small in lines and large in consequences.

Runs **after** the item's PR exists and **before** the next item's branch is cut. Keeping that order
is what makes the "no new branch" rule free: item N+1 branches off item N's already-fixed branch, so
nothing needs rebasing.

## 1. Review — one sub-agent, one file

Dispatch a sub-agent that invokes `/review-pr <pr-number>` and writes the full review markdown to
`<work-folder>/reviews/<item-id>-pr<N>.md`. It returns the finding list (the two grouped blocks)
and the merge-readiness rating, not the reasoning behind them.

- **Always the default model.** A cheaper model found 4 of 10 findings where the default found 7 of
  7, and invented a fact. Cross-PR misses are what a cheaper model loses first.
- **The brief** is built like every other (`SKILL.md`, "What every brief contains"): the repo's env
  section and the standing footer, so any test the reviewer runs hits the right database. The body
  adds the item's consumers from research and, for a lane plan, the plan with its release and pin
  chain. Facts only: the brief never says a gap is known, deliberate, or another slice's.
- **Findings that cross slices** are reported with the item that owns them named, at the severity
  they earn. Never capped as "out of slice".
- **Merge readiness:** the reviewer rates the PR `can merge`, `gated on <X>`, or `needs fix`. A
  disclosed dev pin, or an unmerged base PR, is a gate, not a follow-up, however sound the code is.

On the Story Loop board (inside bb), this pass is the `review` phase and the fix sub-agent in step 3
is `fix`. The gates step 3 re-runs are later rounds of their own phases, not new phases.

Two overrides on `/review-pr` that the sub-agent must be told explicitly, because they contradict
that skill's own defaults:

- **Do not post anything to GitHub, and do not ask whether to post.** `/review-pr` ends by asking;
  here it stops at the markdown. Nothing from the review goes to the PR; step 4 records it in the
  tracker.
- **Do not fix anything.** Review and fix are separate agents so the reviewer never grades work it
  just wrote.

## 2. Check the evidence, then decide what to fix

**Reject claims with no evidence first.** A finding about runtime behaviour (what a call returns,
a PR's state, what a test proves) needs the command the reviewer ran or a `file:line` that shows it.
Check the ones you'd act on. A claim without proof, or one the check disproves, is neither fixed nor
published; log it as a rejected finding with what the check showed.

**A Blocking bug finding also needs its trigger** (the input, sequence or state) and the path that
reaches it, with `file:line`. Without both, reject it the same way.

| Contract | Fix | Log instead of fixing |
|---|---|---|
| `blocking-only` (default) | every finding in the **Blocking** group | the whole Non-Blocking group → Open findings in the tracker, with the review file linked |
| `all-findings` | Blocking group, plus every Non-Blocking finding that is genuinely worth fixing | Non-Blocking findings you judge wrong, cosmetic-to-the-point-of-noise, or belonging to another item |

Three rules that hold under both settings:

- **A finding you disagree with is never silently dropped.** Log a decision naming the
  finding, why you think it's wrong or out of scope, and what you did instead. The reviewer being
  overruled is fine; it being overruled invisibly is not.
- **A blocking "incomplete coverage" finding gets fixed, not deferred.** The acceptance check
  already asserted the item met its criteria — a coverage gap surviving that is a miss in the
  work, not a matter of taste. The only exception is a gap that genuinely belongs to a *different*
  item in the work list; name that item under Open findings.
- **Findings that are real but belong to another item go under Open findings with that item
  named**, not into this item. Self-review is not a licence to grow the item. A gate on this PR
  (a dev pin, an unmerged base) stays on its merge-readiness line until it clears.

## 3. Fix, then put the fixes through the full gate set

Review fixes are code like any other code, and they're written under more time pressure and less
context than the original implementation — which is exactly when quality slips. **The fix diff goes
through the same gates as the item's own implementation, not a lighter version of them.**

1. **Fix** — sub-agent, handed the review file path and the explicit list of findings to fix. For
   each bug finding it first writes the test that reproduces it and sees it fail, then fixes, then
   sees it pass; its summary pastes both result lines. A bug it can't reproduce after an honest
   attempt (a race often lands here) isn't fixed: it comes back as a rejected finding with the
   reproduction it tried, under Open findings.
2. **Stage** — `git add`.
3. **Run the loop's gates and acceptance check (steps 5–6) over the fix diff**, with the same
   standards. The fixer writes tests for new or changed behaviour; `/test-coverage` audits them.
   The acceptance check confirms the fixes didn't break or narrow the item's criteria while
   satisfying the reviewer: it re-runs the criteria whose entry points the fix diff touches, and
   all of them when that's unclear.

   The gates are auto-selected by what the fix diff actually touches, exactly as in the main loop —
   a one-line null-check fix doesn't need the schema gate. Auto-selected means *judged*, not
   *skipped by default*: if the fix diff touches it, the gate runs.
4. **Confirm the fixes land** — a short sub-agent pass over the fix diff against the round-1
   findings: does each fixed finding actually resolve, and did the fix introduce anything new? This
   is deliberately cheaper than a second `/review-pr`. Escalate to a full second `/review-pr` only
   if the fixes went well beyond the files the findings named, or added substantive new logic.
5. **Commit and push to the same branch.** One conventional commit (or a small number), e.g.
   `fix(ledger): address PR review — <what>`. **Never** cut a branch, never open a second PR, never
   stack the review fixes as their own item. The existing PR updates itself.

**Cap: two rounds per item.** If a second round still returns blocking findings, fix the ones that
are clearly correct, then stop — log whatever remains as decision entries and, if any of it is
genuinely blocking, park it per `DECISIONS.md`'s park-don't-halt rule. Ping-ponging with your own
reviewer is worse than shipping a PR with a documented open finding on it.

## 4. Record it

- **PR description** — the description was written against the pre-review diff, so anything the
  fixes changed has made it stale. Update it in place (`gh pr edit <n> --body-file <tmpfile>`),
  keeping `/create-pr`'s section structure and voice rather than bolting a changelog onto the end:
  - **Merge readiness** — the line the reviewer rated, updated if the fixes changed it.
  - **What shipped** — the one that matters most. It's written for non-technical stakeholders and
    gets copy-pasted into Slack, so a fix that changed user-visible behaviour, wording, or an
    outcome claim must be reflected here. If the fixes were purely internal, leave it alone —
    don't churn it just to show activity.
  - **What's included** — update where the fixes changed the technical shape of the change.
  - **Deferred** — add findings you consciously deferred to another item or follow-up.
  - **Decisions & tradeoffs** — add decisions the review forced, including reviewer findings you
    overruled and why.

  Rewrite the affected sections as if they'd always read that way. The PR description describes the
  PR's final state, not its history. The review narrative goes to the tracker.
- **No PR comment.** Comments on the PR are noise for its human reviewers.
- **Tracker** — at the item's close (`DECISIONS.md`): the item's tracker comment says which
  findings were fixed, which weren't and why, and which were rejected for lack of evidence, with
  the review file linked. Open ones go under Open findings. Don't paste the full review markdown.
- **Timing** — the review and its fixes get phase rows under the item (`TIMING.md`). The item row
  closes when CI is green, not at PR creation.
- **`progress.md`** (multi-item runs) — note the round count and outcome per item, e.g.
  `Story 3 — PR #512 — self-review: 2 blocking fixed, 1 non-blocking deferred (D7)`.

## Autonomy

This whole step is silent. It never asks — not about which findings to fix, not about updating the
tracker, not about whether a disagreement with the reviewer is worth raising. Write it down and keep
moving.
