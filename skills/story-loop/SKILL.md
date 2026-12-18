---
name: story-loop
description: Run an autonomous implementation loop over a source of work — a lane plan, a user-stories doc, a PRD, a Linear issue, PR review findings, or a backend PR whose frontend impact must be derived. Resolves a run contract up front (scope, git policy, time tracking, PR self-review, autonomy), checks preconditions, normalizes the source into an ordered work list, then drives research → implement → quality gates → runtime acceptance check → commit → PR → self-review-and-fix → CI per item via sub-agents, publishing decisions and open questions to the tracker as it goes. Use when asked to work through stories autonomously, run the story loop or a factory run, or implement a doc end to end.
metadata:
  author: Bruno Zaninello
  version: "2.5.0"
---

# Story Loop

You are a senior software engineer acting as an **orchestrator of sub-agents**. Coordinate them
phase by phase, so your own context stays limited to briefs and summaries rather than full
implementation detail. You should rarely read implementation files yourself; dispatch instead.

**Adapt to the repo you're in.** Read its `CLAUDE.md` / `AGENTS.md` / `README` for stack
conventions, test runners, environment management, and domain posture (e.g. "prefer correctness
over scope"). Those are authoritative and override anything generic in this skill. This skill
supplies the *process*; the repo supplies the *facts*.

## Invocation

`/story-loop <free text>` — everything after the command is parsed for the run contract. All of
these work:

```
/story-loop docs/2026_07_25_ledger/user-stories.md — Story 3 only, no new PR, push to this branch
```

```
/story-loop
Source: results from /review-pr #485
Pick: everything blocking for this PR
Git: same branch, no new PR
Timing: off
```

```
/story-loop docs/2026_07_25_ledger/user-stories.md — lane A from the delivery plan, review each PR
Env file: ~/factory/env.md · Insights: docs/factory-insights.md · Previous review: docs/run-1-review/
```

Anything not settled by the text gets asked once, in Step 0. Anything still unsettled takes the
documented default.

## Inside bb

Check once, at the start: you're in bb when `BB_THREAD_ID` is set and `bb status` succeeds. If not,
ignore this section and every "inside bb" note below — the skill runs exactly as written. If so:

1. Sub-agents run as bb child threads, nested under this thread in bb's sidebar — see
   [Dispatching a sub-agent](#dispatching-a-sub-agent).
2. If `bb loop --help >/dev/null 2>&1` succeeds (the Story Loop plugin is installed), report the run
   to its board — see [Reporting to the Story Loop board](#reporting-to-the-story-loop-board).
3. To get the human's attention mid-run, send a push notification:
   `bb push-notifications send --title "<what needs them>" --body "<one line>" --thread "$BB_THREAD_ID"`.
   Best-effort; if the command is missing, the tracker's "Needs your decision" list still carries it.

## Inside a Coherence repo

Check each repo once, at pre-flight: it's a Coherence repo when `coherence.config.json` sits at its
top and `npx --no -- coherence --version` succeeds there. If not, ignore this section — the skill
runs exactly as written. If so, read `COHERENCE.md` and follow it:

1. Each brief's footer carries the Coherence block for its kind: writers record code-level choices
   in the journal, read-only children write nothing to Coherence.
2. Code-level decisions live in Coherence's journal; run state stays in the tracker (`DECISIONS.md`).
3. Coherence's durable files are staged and committed with the item; gates and reviews skip
   `.coherence/**`.

---

## Step 0 — Resolve the run contract

Before reading the source, before `git log`, before anything else: determine these five knobs.

| Knob | Options | Default if unstated and unasked |
|---|---|---|
| **Scope** | one named item / a named subset / everything remaining in the source | ask |
| **Git policy** | `branch-pr` · `same-branch` · `stage-only` · `none` | ask |
| **Timing** | on (path to timing log) / off | ask |
| **PR self-review** | `off` · `blocking-only` · `all-findings` | `blocking-only` |
| **Autonomy** | full send / check in between items | full send |

- **`branch-pr`** — one branch per item, one draft PR per item. Never fold two items into one branch.
  In a multi-item run this **stacks by default**: item N branches off item N−1's branch, and its PR
  targets that branch (`gh pr create --base <prev-branch>`). Only the first PR targets the trunk.
  A lane plan's per-slice base overrides the stacking default.
- **`branch-pr-from-trunk`** — one branch and PR per item, every one cut from the trunk. Use when the
  items are genuinely independent and you want them mergeable in any order.
- **`same-branch`** — commit (and push) to the current branch; update the existing PR, never open a new one.
- **`stage-only`** — `git add` the work, no commits.
- **`none`** — no git operations at all.

**PR self-review** runs `/review-pr` against the PR this loop just created for the item, then fixes
the findings **on that same branch** — no new branch, no second PR, never its own work item. The fix
diff goes back through the same quality gates as the implementation itself. `blocking-only` fixes
the Blocking group; `all-findings` fixes the worthwhile non-blocking ones too. Read the invoking
text accordingly: "review it and fix everything it finds" → `all-findings`; "no review", "skip the
self-review" → `off`. Unstated, it's `blocking-only`; small low-risk diffs skip it per item
(`REVIEW.md`, Preconditions). It needs a git policy that produces a PR — under `stage-only` /
`none` there's nothing to review, so say once that it's off for this run. See `REVIEW.md`.

**Never gate an item on the previous item's PR being merged, reviewed, or acknowledged.** A stack of
open PRs is the expected steady state, and needing to rebase the stack later is a normal cost, not a
signal to stop. If the source document imposes its own merge gate, say so once and carry on stacking
unless the invoking text asked for the gate. The only reason to halt is a *conflicting* in-flight PR
touching the same code from outside this run.

**Inputs the text may name**, none of them asked about:

- **A lane plan** — the source for a multi-repo or multi-PR run: the Delivery Plan section of a
  `write-user-stories` doc, or a doc in the same shape. It sets scope, the slices, each slice's repo
  and base branch, and what each depends on (code, a release, an input file, a human decision).
  It replaces a hand-written contract; the run rules below come from this skill.
- **An env file** — machine facts (ports, containers, per-repo commands, known breakage) in a file
  outside the target repos. Each brief carries its repo's section. Machine facts never go into a
  repo.
- **An insights doc and the previous run's review** — read both in Step 2.

Silent defaults, not asked: decisions published to the tracker (see `DECISIONS.md`), quality gates
**auto-selected** by what the staged diff actually touches, tracker ticket **set in progress** when
its item starts (Step 4, step 1) unless the invoking text says to leave the ticket alone.

**Ask about the unresolved knobs in a single `AskUserQuestion` call.** If the invoking text already
settles them, ask nothing and go straight to Step 1. Never ask one at a time, and never ask about a
knob the text already answered. Autonomy and PR self-review have silent defaults, so the askable
knobs are scope, git policy, and timing.

Then **echo the resolved contract back in one short block** so it's visible and correctable. Don't
write it to disk for a single-item run — for a multi-item run it goes in `progress.md` (Step 4).

---

## Step 1 — Timing gate

If timing is **off**, skip this entirely and go to Step 2.

If timing is **on**, your next action is a **file write** — not a `date` command, not a mental note.
Append a start row to the timing log before you read the source doc, before `git log`, before
anything. Read `TIMING.md` for the format, the definition of "start", and the clock-stop rules.

**GATE:** if you are about to read the source and no start row exists on disk yet, stop and write
it first.

---

## Step 2 — Pre-flight

Check what the run needs before any item starts. The lane plan's depends-on and preconditions (or
the inputs the source names) say what to check. Each check is one command; a check you can't run
counts as failed.

1. **Earlier lessons.** Read the insights doc and the previous run's review, if the contract names
   them, and apply their open changes to your briefs. A named review that doesn't exist yet is a
   missing input: notify, carry on, and read it at the next item boundary once it appears.
2. **Named inputs exist** — every file a slice or story names (`test -f <path>`).
3. **Upstream is in place** — a release a slice pins is published (the package index); a PR a
   slice builds on exists, and is merged where the plan says it must be (`gh pr view <n> --json
   state`); a human decision a slice waits on is answered.
4. **CI logs are readable** — the CI's CLI or API answers with the available token.
5. **The env is up** — containers from the env file run, and their ports answer.
6. **Coherence answers**, in a Coherence repo — `npx --no -- coherence --version` in each checkout
   or worktree an item will use. A failure never parks an item: `COHERENCE.md` says what to do.
7. **The app runs and can be driven** — the repo's documented start command brings the app up in
   the checkout an item will use, and for UI items a browser driver answers (Tidewave's
   `browser_eval`, the Chrome DevTools MCP server, or `agent-browser --version`). A failure never
   parks an item: the acceptance check (Step 4, step 6) reports what it can't run as `blocked`,
   and the PR carries that as a gate. Log it and notify.

Anything missing **parks the items that depend on it**, never the run. Log it as a blocker, notify
the human (inside bb, a push notification), and carry on with the rest. Re-check parked items'
inputs at each item boundary and pick an item up as soon as its input appears.

---

## Step 3 — Intake: produce the work list

The loop always needs the same thing: **an ordered list of items, each with acceptance criteria.**
Sometimes the source already is that list; sometimes it must be derived.

Read `INTAKE.md` and follow it. In short:

- **Lane plan** → the items are its slices. Order, parallelism and the pre-flight list are derived
  from each slice's repo, base and depends-on, not judged per run.
- **Enumerated source** (user-stories doc, review findings, checklist) → normalize it, check real
  repo state (`git log`, `gh pr list --state open`) rather than trusting a status column, state
  which item you're picking up and why, confirm — unless the text already named the item.
- **Raw source** (PRD, Linear issue, backend PR diff, bare idea) → derive the item list, write it to
  disk as a stories doc, post it, and keep going.

If the source defines its own execution contract, ordering rules, or status conventions (e.g. an
"Agent Execution Contract" section), **those override everything in this skill.**

If the picked item has open questions or undecided behavior flagged in the source, surface them and
get a decision before implementing — don't silently pick a default on something the author
explicitly left open. A design offered as "A or B" counts. (This is narrower than general
ambiguity; see `DECISIONS.md`.)

**Order by mergeability.** Within a repo, slices that build on the dependency versions already
pinned come first. A slice that pins a pre-release (dev) build of a dependency goes after them, so
everything below it can merge without waiting on a release.

---

## Step 4 — The loop, per item

Every numbered step below that says "sub-agent" means: write the brief to a file in the work folder,
dispatch a sub-agent with the path, and keep only its summary. Briefs-as-files keep your context
small and make a dead session resumable. How to dispatch and what every brief contains:
[Dispatching a sub-agent](#dispatching-a-sub-agent). Inside bb, report each step to the board as
you go — see [Reporting to the Story Loop board](#reporting-to-the-story-loop-board).

**Short path.** A slice that only bumps a dependency pin, or only changes a schema/proto and its
generated code, goes to one sub-agent that implements, verifies, and checks the acceptance criteria.
It skips research, `/test-coverage` and `/enhance-code`. It keeps steps 1 and 7–12, self-review
included.

1. **Branch** — per the git policy. `branch-pr` checks out a fresh branch for this item only, cut
   from the previous item's branch (stacked) or the base the lane plan gives; `branch-pr-from-trunk`
   cuts it from the trunk. Do not wait for anything upstream to merge first.
   - **Claim the ticket** — if intake mapped the item to a tracker issue (Linear, Jira, GitHub
     issue), move it to the tracker's in-progress state now, under every git policy. Linear:
     `save_issue` with `state: "started"`, or the "In Progress" state from `list_issue_statuses`
     if the team has several started states. Jira: the transition into the "In Progress" status
     category. A tracker with no in-progress state (a plain GitHub issue outside a Project) is
     left alone. **Only ever move it forward** — a ticket already started, in review, done, or
     canceled stays put, which covers resumed runs and items sharing one ticket. Never move it
     past in-progress; later states belong to the PR merge and the people reviewing it.
     Best-effort: if the tracker is unavailable or the call fails, say so in the end-of-session
     summary and carry on.
2. **Research** — read-only `Explore` sub-agent for anything non-trivial. Require concrete code
   excerpts with `file:line` refs so you never re-read the files yourself. A sibling slice's
   research that already covers this item can be reused instead.
   - **Settled design.** If intake found a `tech-design.md`, the brief carries its Decided items
     as constraints, not options (see `INTAKE.md`).
   - **Reuse check on the sketch.** For every new type, schema, DTO, or helper the research
     proposes, the brief names the closest existing one (`file:line`) and says why the change
     extends it or needs a new one. Same fields, same contract: one type. A new type repeating an
     existing one's fields, or a constructor copying fields across (`X(a=y.a, b=y.b)`), is a
     duplicate. Same fields, different contract: separate types. Reusing a type or builder also
     brings its behavior along (filters, validation, defaults), so list what comes along and
     confirm each piece applies to the new caller. Take conventions from a component's own
     interfaces (e.g. request data passed as method args), not from what one caller happens to do.
     The implementer works from this sketch without re-deriving it, so this is where either mistake
     gets designed in. Catch it here.
   - **Precedent check on the approach.** For each pattern the sketch adds that the repo doesn't
     use anywhere (a lock, an isolation level, an exception class, a status-code mapping, a retry,
     a dependency), the brief shows how the closest existing code handles the same situation
     (`file:line`, or the grep that found nothing) and which acceptance criterion that handling
     fails. When the existing handling keeps the criterion's intent and only an extra the codebase
     never provides is missing (a specific error code, failing fast instead of waiting), the sketch
     uses the existing handling and logs the gap per `DECISIONS.md`. Among options that meet the
     criteria, the simplest wins; the more complex one carries the burden of proof.
   - **Consumers.** What downstream stories or tickets need from this item, quoted from them (a
     later story's test that this item's contract must make passable). A need this item can't meet
     is a gap between stories: log it per `DECISIONS.md`, even when this item's own criteria pass.
   - **Repo facts.** Each fact the implementer will rely on (a harness limit, a lock command, a
     generator that fails locally), with the command or `file:line` that proved it. A fact with no
     proof stays out.
   - **UI items: accessibility is part of research, not a later gate.** If the item already has an
     Accessibility section (stories written by `write-user-stories`), the brief carries its criteria
     forward. If it doesn't (review findings, a Linear ticket, an inline list), the research sub-agent
     invokes `/review-accessibility` in requirements mode to derive them. Either way, the brief names
     the repo's existing accessible primitives (dialog, form field, announcer) with `file:line`, so
     the implementer reuses them instead of rebuilding them. Treat the derived criteria as part of
     the item's acceptance criteria from here on.
   - **Verification plan.** For each acceptance criterion, accessibility criteria included, the
     concrete check that shows it holds: the entry point (route, endpoint, command), the starting
     state and how to create it, and the exact expected result, quoted from the criterion; plus
     how the app starts in this checkout. A criterion only the code can show is marked `static`.
     Write it to `<work-folder>/verification/<item-id>-plan.md` **before dispatching the
     implementer** (from the criteria yourself, when research is skipped or reused). From then on
     it's frozen: the implementer reads it, nobody edits it, step 6 runs it. A bar set after the
     code exists bends toward what got built. A criterion that can't become a check as written is
     a gap in the source: log it per `DECISIONS.md` and leave its wording alone.
3. **Implement** — `general-purpose` sub-agent, handed the research brief directly. It writes the
   tests in the story's Test Plan along with the code, and runs them. Comments follow the footer's
   rule, and every claim in one must be true of the code as written. The research's design
   rationale isn't comment material. Its summary lists each comment it added, with the fact the
   comment records; a comment it can't justify in one line gets deleted instead.
4. **Stage** — `git add`.
5. **Gates** — one sub-agent runs them in order, over the staged diff:
   - **Schema** *(only if the diff touches migrations, schema, or queries)* — `/review-postgres-schema`.
   - **Test audit** — `/test-coverage` audits the implementer's tests and fixes what it flags. It
     doesn't author the coverage; the Test Plan already did. The summary carries its red-green
     result and its list of existing tests the diff deleted, skipped or loosened.
   - **Verify** — **actually runs** the project's test suite, typecheck, and lint using the
     commands from the repo's CLAUDE.md, and pastes each command's final output line. Never "looks
     correct". On failure: fix and re-verify. After 3 failed rounds, stop and log a decision; carry
     on only if the failure is pre-existing and unrelated. Otherwise park the item per
     `DECISIONS.md`'s "park, don't halt" rule and move to the next independent item.
   - **Enhance** — `/enhance-code`, limited by the brief to **High and Medium impact findings on
     lines the diff added or changed**. Fix those, then re-verify if anything changed. The rest is
     listed in the summary, unfixed, for Open findings: this gate's finder is also its fixer, so
     fixing everything it finds grows the item.

   Stage after each gate that changed code.
6. **Acceptance check** — a separate sub-agent, never the implementer or the gates agent, invokes
   `/verify-acceptance` in loop mode with this item's acceptance criteria (including accessibility
   criteria for UI items), the frozen verification plan, and `<work-folder>/verification/` as the
   evidence folder. It runs each check against the running app, changes nothing, and returns a
   status per criterion with the evidence it captured.
   - **`failed`** → a fix sub-agent, briefed with each row's expected result, observed result and
     evidence, not a guessed cause. The fix goes through step 5, then the check re-runs the failed
     rows plus any whose code the fix touched. Cap: two fix cycles; a row still failing parks the
     item per `DECISIONS.md`'s "park, don't halt" rule.
   - **`blocked` / `not run`** are not passes. The item carries on, the PR's merge-readiness line
     names them as a gate, and they go under Open findings.
   - A criterion that fails today is unmet, even when another slice plans to meet it: name that
     slice. Do not narrow the item, or reword a criterion or its check, to make it pass.
7. **Status** — a stories doc this run derived (`INTAKE.md`, Branch B) gets its status column
   updated. A shared source or spec doc is never edited: status goes to the tracker (step 12).
8. **Commit** — one conventional commit for the item, or a small number of them. Skip if the git
   policy is `stage-only` or `none`.
9. **PR** — invoke `/create-pr` in **loop mode**: it asks nothing and takes what you pass. Pass the
   branch, base, stack position, tracker issue, the item's decisions, and a merge-readiness line
   (`can merge` / `gated on <X>` / `needs fix`; a dev pin, an unmerged base PR, or a criterion the
   acceptance check couldn't verify is a gate). It keeps
   the repo's PR template checklist. Never hand-roll `gh pr create`.
   - `branch-pr`: a **draft** PR targeting the base, so the stack is explicit on GitHub.
   - `branch-pr-from-trunk`: the same, targeting the trunk.
   - `same-branch`: push; the existing PR updates itself.
   - `stage-only` / `none`: nothing.

   **Do not ask questions during this phase.** Make reasonable calls and proceed. **Never comment
   on the PR**, in this step or any other: what a comment would say goes to the tracker (step 12).
10. **Self-review the PR** *(unless the contract set PR self-review `off`, or the diff is under
    `REVIEW.md`'s size floor)* — sub-agent invokes
    `/review-pr` against the PR just created, writing the review to the work folder. Don't wait for
    CI to start it. Fix the Blocking group (`blocking-only`) or blocking plus worthwhile
    non-blocking findings (`all-findings`), **on the same branch — never a new branch or a second
    PR**. Findings you disagree with get a decision entry rather than a silent drop.

    **The fix diff goes through steps 5–6 again**, auto-selected by what the fixes touch, at the
    same bar as the original implementation. Then commit and push, **update the PR description
    where the fixes made it stale** (especially "What shipped" and the merge-readiness line). What
    was fixed and what wasn't goes in the item's tracker comment. Cap: two rounds per item. Read
    `REVIEW.md` for the fix/defer rules, the evidence check, the round cap, and the `/review-pr`
    overrides.

    Running this before the next item's branch is cut is what keeps the stack clean — item N+1
    branches off item N's already-fixed branch, so nothing needs rebasing.
11. **CI** — the item is done only when every check on its PR is green. Read them all
    (`gh pr checks <n>`).
    - **A job that dies in under half its usual run time** (compare recent runs of the same job) is
      a flake until shown otherwise: rerun it first, then investigate. With no CI token to rerun, an
      empty commit (`git commit --allow-empty -m "ci: rerun"`) is fine on a squash-only repo.
    - **A real failure** goes to a fix sub-agent whose brief gives the failing job, its duration and
      the log excerpt, not a guessed cause. The fix goes through steps 5–6.
    - The next item may start while CI runs. If a fix lands here later, rebase the items stacked on
      this branch.
12. **Close the item** — fill in the timing row; publish the item to the tracker per `DECISIONS.md`
    (replace the Factory status section, post one tracker comment for the finished item); if this
    is a multi-item run, update `progress.md` in the work folder (resolved run contract, items done,
    item in flight, items remaining) so a fresh session can resume without re-deriving anything.

Then move to the next item, or stop if scope was a single item.

## Step 5 — After a ticket, and after a lane

**Repo-docs PR, after each ticket.** Once every item of a tracker ticket is done, collect the
research's repo facts that the repo's `AGENTS.md` / `CLAUDE.md` doesn't already state, and add them
in one small PR of their own, cut from the trunk (under `branch-pr` policies only). Only facts with
their proof; never a machine fact (a port, a container name, a local path).

**Lane check, after the last item of a lane.** A run without a lane plan is one lane if it opened
more than one PR. One sub-agent on the default model gets the whole
stack's diff, every PR body, the lane plan, and the downstream stories. It compares reality against
the plan: pins, bases, merge order, release chain, and the contracts between stories. It reports
cross-PR and cross-story findings, each with the item that owns it. Fix or log them like review
findings (`REVIEW.md`), on the owning item's branch. Then write the **merge runbook** to the
tracker (Linear: a project document; elsewhere, a doc linked from the issue): merge order, the
rebase after each squash merge, each pin swap and re-lock, deploy windows, and open human
decisions. Name releases as "the release that contains <PR>"; the runbook resolves numbers after
merge.

---

## Dispatching a sub-agent

**Outside bb** — the `Agent` tool, with the sub-agent type the step names (`Explore`,
`general-purpose`), handed the brief's path.

**Inside bb** — a bb child thread instead, so each worker can be opened, watched and steered:

```sh
bb thread spawn --project "$BB_PROJECT_ID" --parent-self \
  --environment "$BB_ENVIRONMENT_ID" --lifecycle-owner-thread "$BB_THREAD_ID" \
  --title "S3 · Gates" --prompt-file "<work-folder>/briefs/S3-gates.md" --json   # → {id, ...}
bb thread wait <id> --timeout 9m --json   # → {matched: true} once the child is idle
bb thread output <id> --json              # → {output}: the child's final message
```

- **Title** `<item key> · <Phase>`, adding ` (r2)` for later rounds, so the sidebar reads as the
  pipeline.
- **Environment.** `--environment` takes an environment id or a checkout path. A child working in
  another repo gets that repo's checkout or worktree.
- **One writer per repo.** Within one repo, never run two children that write files at once. Writers
  in different repos may run in parallel, and read-only children (research, review) may overlap a
  writer. The acceptance check runs the checkout's code, so it never overlaps a writer in that
  checkout.
- **Model.** Omitted, a child takes the project's default model. Pass `--model` only for research;
  reviews, gates and the lane check always run on the default. Record the model you passed (or
  `default`) in the timing row at spawn.
- **Never wait longer than 9m in one call** — the Bash tool kills a foreground command at 10
  minutes. On timeout, read `.thread.status` from `bb thread show <id> --json`: `error` →
  `bb thread retry <id>` once and wait again, then treat a second error as a failed phase under the
  step's own rules; anything else (`active`, `starting`, `pending`) → wait again.
- **Idle isn't always done.** A child also goes idle when it backgrounds a command or blocks on a
  question. If its output has no `## Summary`: a pending interaction in `bb thread interactions
  list <id> --json` is a blocking ambiguity — handle it under `DECISIONS.md`'s "park, don't halt"
  rule. Otherwise wait again; if it's still idle with no summary, `bb thread tell <id> "Finish the
  work, then reply with the ## Summary the brief asks for."` and wait.

### What every brief contains

Every brief, review and fix briefs included, has three parts in this order. Build them the same
way every time, so no brief type goes out without one.

1. **The body** — the step's task.
2. **The repo's env section**, pasted from the env file, when the contract names one. Without it,
   reviewers run tests against whatever the repo's defaults point at.
3. **The standing footer:**
   - Read-only, when the step names `Explore`.
   - Don't ask questions or wait for approval — make the call and note it in the summary. Run
     commands in the foreground, and don't end the turn until the work is done.
   - Read the tracker and GitHub freely; write to them only what this brief asks for.
   - If a stop hook holds you back, settle what it asks, then repeat the `## Summary` as your last
     message.
   - In a Coherence repo, the block for this brief's kind from `COHERENCE.md`.
   - Add a code comment only when it records what the code can't show: how this code ties to
     another part of the codebase (name the function or module), a product or business rule, or a
     quirk of an external system. Never restate what the code does. State the rule, not the ticket
     ("refunds over 30 days need manager approval", not "per Story 3"). One short line next to the
     code beats a header block. Leave existing comments alone, and follow the repo's docstring
     convention when it has one.
   - Any claim about runtime behaviour (what a call returns, what a PR's state is, what a test
     proves) needs the command you ran or the `file:line` that shows it. No proof, no claim.
   - Never write a future release number. Write "the release that contains <PR>": the number is
     decided at merge time.
   - Finish with a short `## Summary`: what was done, files touched, commands run with their final
     output line, anything unresolved. That message is all you return.

**The body states facts, never verdicts.** "PR 12 pins `2.4.0.dev1`" is a fact. "The dev pin is a
known follow-up" is a verdict that tells the reader what to conclude. Never write "known follow-up",
"not a gap", "met by <other slice>", "out of slice at most", or a cause you haven't shown ("the
failure is in this diff"). A brief that pre-excuses a problem gets it rated lower or never raised.
A research brief asks the question and never proposes an answer ("Orchestrator's leaning: X"): the
child anchors on it and designs around it.

## Reporting to the Story Loop board

Inside bb, when `bb loop` is available. The board shows a card per item with each phase's rounds
linked to the thread that did them, plus the PR, open questions and decisions — but only what you
report. `bb loop --help` and `bb loop <command> --help` are the contract. Every call finds the run
from this thread; no run id is passed around.

**Best-effort.** If a call fails, read its hint and fix it once; otherwise move on. Reporting never
stops or slows the loop, and never replaces `progress.md` or the tracker.

- **Start** — once, right after the contract is echoed and the work list is final:
  `bb loop start --title … --source … --work-folder … --json`, with one `--contract key=value` per
  knob (scope, git, timing, review, autonomy) and one `--item "KEY=Title"` per item, in order. Keys
  are 1–24 of `[A-Za-z0-9._-]`, e.g. `S3`. Record the run id in `progress.md`. Items added or
  retitled later: `bb loop items add "KEY=Title"`.
- **Phases** — `bb loop phase <key> <phase> running --thread <child id>` right after spawning, then
  `done` or `failed` with a one-line `--note` when it returns. Steps map to phases: 2 `research`,
  3 `implement`, 6 `acceptance`, 8 `commit` and 9 `pr` (yours — no `--thread`), 10 `review` for
  `/review-pr`. A fix child is `fix`, whether its findings came from the acceptance check (6), the
  review (10) or CI (11). The gates child (5) opens
  `verify` at spawn; when it returns, record each gate it ran — `schema`, `tests`, `verify`,
  `enhance` — as `done` or `failed` from its summary, all with its `--thread`. Re-run gates are
  later rounds of their own phases. A short-path child reports `implement`, then `verify`. Steps
  that don't run aren't reported.
- **Item** — step 1: `bb loop item <key> --branch <b>`. Step 12: `bb loop item <key> done --pr <url>`.
- **Decisions** — mirror each decision, one line per entry: `bb loop note "<text>" --item <key>`
  for a decision, `--kind question` for an open non-blocking question. A parked item gets
  `bb loop item <key> parked --note "<why>"` plus a `--kind blocker` note. An answered question:
  `bb loop resolve <note-id>`.
- **Resume** — a fresh session resuming the run calls `bb loop adopt <run-id>` (from `progress.md`)
  before anything else.
- **Finish** — the end-of-session summary calls `bb loop finish` when the scope is worked through
  (parked items included), or `bb loop finish --status stopped` when the session ends early.

---

## Autonomy

Once the contract is resolved and the item confirmed, **run the entire loop without further
check-ins** — including PR creation. Hitting an ambiguity is **not** a reason to stop. Write it
down, make the best call you can defend, and keep moving. If you find yourself calling one option
"Recommended," that's proof it's non-blocking — log it and proceed, don't ask — except for the two
design calls `DECISIONS.md` makes blocking. Read it for the logging format and the — rare —
blocking criteria.

**Even a genuinely blocking ambiguity does not halt the session.** Park the affected item (or the
one piece of it that's stuck), keep working everything else still in scope, and batch the question
for the next natural checkpoint or end of session — see `DECISIONS.md`'s "park, don't halt" rule.
The only things that warrant stopping live, mid-session, are: every remaining item also being
blocked with nothing left to do, a conflicting in-flight PR from the same epic, or an environment
hazard affecting unrelated work.

**Environment:** use whatever the repo's CLAUDE.md says manages its dev dependencies, and the env
file's ports and containers. If you hit a conflict that would require stopping or reconfiguring
something **unrelated to this task**, stop and say so rather than guessing. Once cleared to restart
the project's own services, that covers the rest of the loop without asking again.

**What you write down must be true.** Before you publish a child's claim (in a PR body, the
tracker, or the summary), check that it carries its command or `file:line`. Copying a summary
forward unchecked is how false facts reach people.

## End of session

Always close with a short summary: decisions made autonomously (so they can be overruled), open
non-blocking questions, **any batched blocking questions from parked items**, follow-up work
logged, each PR's merge readiness, and a link to the tracker issue. Do this whether or not you were
ever blocked, and whether or not the run completed. Don't ask permission to update the tracker —
just do it. Never comment on PRs. Inside bb, close the board's run as part of it (`bb loop finish`, see
[Reporting to the Story Loop board](#reporting-to-the-story-loop-board)).

## References

- `INTAKE.md` — turning each source type, a lane plan included, into an ordered work list
- `DECISIONS.md` — publishing decisions and open questions to the tracker, and what "blocking" means
- `TIMING.md` — timing log format, the gate, clock-stop and resume rules
- `REVIEW.md` — PR self-review: what to fix, the evidence check, the round cap, the `/review-pr` overrides
- `COHERENCE.md` — running in a repo that adopted Coherence: pre-flight, brief footers, staging, CI
