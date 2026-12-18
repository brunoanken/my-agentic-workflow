# Changelog

What changed in this repo and why. Newest first.

This tracks *skills and repo structure*, not code releases — there is no version number.
Entries are grouped by date, and each line names the skill it touches.

**Conventions**

- `Added` — a new skill, reference file, or section of the setup.
- `Changed` — behaviour of an existing skill changed in a way I'd want to remember.
- `Removed` — a skill dropped from the repo. Always say where it went or why it's gone;
  this is the record that keeps me from re-adding it six months later.
- Skip pure typo fixes and wording polish. If the entry doesn't change how a skill behaves
  or what's installed, it doesn't need a line.
- New dependency? It goes in the README's Dependencies table *and* gets a line here.

---

## 2026-12-17 — the loop runs what it built, and review findings need proof

No step of `story-loop` ever started the app. "Works" meant tests the implementer wrote, a
sub-agent reading the diff against the criteria, and CI. A survey of how labs and practitioners run
these loops put the gap there: an independent agent drives the running product against criteria
fixed before coding, and returns a status and its own evidence per criterion. Review was closer
than it looked, so those changes are small. None of this has met a real run yet.

Left out on purpose: a second-model review (thin, mostly vendor-sourced evidence), findings quotas
and until-clean loops (documented failures), and `record-demo-video` as a gate (a rehearsed happy
path with no assertions).

### Added

- `verify-acceptance` — runs each acceptance criterion against the running app and returns one row
  per criterion (`passed`, `failed`, `blocked`, `not run`) with evidence it captured itself. Never
  edits code. Has a loop mode.
- README — `agent-browser` as an optional CLI dependency; Tidewave and Chrome DevTools are
  `verify-acceptance`'s other browser drivers.

### Changed

- `story-loop` (2.5.0) — research writes a verification plan, one check per criterion, frozen
  before the implementer starts; the acceptance check (step 6) runs it through
  `/verify-acceptance` instead of reading the diff. Failed rows get two fix cycles, then the item
  parks; `blocked` and `not run` rows gate the PR. PR self-review defaults to `blocking-only`, with
  a size floor for small low-risk diffs. A review's bug finding needs its trigger and path, and the
  fixer reproduces it with a failing test first. The enhance gate fixes only High and Medium
  findings on changed lines. Pre-flight check 7: the app starts and a browser driver answers. The
  tracker comment carries the per-criterion result and a "Caught by" line.
- `write-user-stories` (1.6.0) — every acceptance criterion names where it's observed, the state
  it starts from, and the exact result, or is marked `(static)`. Both templates updated.
- `test-coverage` (2.8.0) — red-green: each new or changed test must fail against the code without
  the change, run in a temporary worktree. The audit reports every existing test the diff deleted,
  skipped or loosened; an unexplained one is Critical.
- `review-pr` (2.6.0) — an attack lens on risky or large diffs: concrete failure scenarios, at most
  five, no minimum. Lens agreement no longer counts as evidence, and a bug finding with no concrete
  trigger is dropped.
- `enhance-code` — a caller can narrow what gets fixed; findings left unfixed are still listed.

## 2026-12-17 — the loop and the review skills work inside a Coherence repo

Coherence (`@posthog/coherence`) hooks every session of a repo that adopts it, sub-agents included.
Read against its hook code and a sandbox, five things in these skills would have fought it: a stop
hook could replace a child's `## Summary`, decisions had two homes, read-only children were told to
write, Coherence's records landed in reviewed diffs, and fresh worktrees had hooks but no package.
None of this has met a real run yet; correct it from the first pilot.

### Added

- `story-loop` — `COHERENCE.md`: how to detect a Coherence repo, the pre-flight check, the footer
  block for writer and read-only briefs, staging, and CI.
- README — `coherence` listed as an optional CLI dependency.

### Changed

- `story-loop` (2.4.0) — a new "Inside a Coherence repo" section and pre-flight check 6. The
  standing footer tells every child to repeat its `## Summary` after a stop hook holds it back.
  `DECISIONS.md` splits the records: code-level choices in Coherence's journal, run state in the
  tracker, a journal-held decision quoted there rather than rewritten.
- `enhance-code`, `test-coverage` (2.7.0), `review-pr` (2.5.0), `review-simplifications` (1.2.0) —
  in a Coherence repo they skip `.coherence/**` and read a changed `*.spec.md` as requirements,
  not code.

## 2026-12-15 — fewer, better code comments from the loop

Agents in the loop wrote comments that restated the code. The rule lived in `global/COMMENTS.md`,
which only reaches sub-agents that load `~/.claude/CLAUDE.md`, and `enhance-code` had it as half
of a "Noise" bullet whose removals were question-first.

### Changed

- `story-loop` (2.3.0) — the standing footer carries the comment rule, so every brief that writes
  code gets it: comment only for links to other code, product or business rules, or external
  quirks, and state the rule rather than the ticket. The implementer's summary lists each comment
  it added with the fact it records.
- `enhance-code` — a comment the diff adds must pass a deletion test, or it's removed. Not
  question-first, and comments the diff didn't add are left alone.
- `test-coverage` (2.6.0) — no narration comments in tests.
- `global/COMMENTS.md` — names links to other code and product context as reasons to comment, and
  asks for the rule instead of a ticket reference.

## 2026-12-11 — stories ask for the simplest behavior; new patterns need a precedent

A story required a specific gRPC error code for the losing side of a concurrent save. A unique
constraint already kept the data consistent, so the error code was the only thing missing. To
return it, the loop built the service's first advisory lock, a new exception and a new status
mapping. Research had seen that the constraint was enough, but the orchestrator's brief leaned
toward the lock, and the decision was logged as non-blocking. Reviews checked the code against
the ticket, so the lock passed as "met". A wrong code comment, copied from the research, also got
through, and a review repeated its claim as fact. The whole design was removed after a human
review.

### Changed

- `write-user-stories` (1.5.0) — stories ask for the simplest behavior that meets the PRD. Edge
  cases default to what the codebase already does; anything more needs a product reason or becomes
  an open question. Stories state behavior and needed context, not mechanisms or internal
  structure. A simplicity pass runs before review. The backend and UI templates keep concurrency
  and edge-case sections to PRD-required behavior.
- `story-loop` (2.2.0) — research runs a precedent check: a pattern the repo doesn't use anywhere
  must show the existing handling and what it fails, and the simplest option that meets the
  criteria wins. Research briefs carry no orchestrator leaning. Code comments must be true of the
  code, not copied rationale. `DECISIONS.md`: a first-of-its-kind pattern is never the default;
  build with the existing handling and put the gap under Needs your decision.
- `review-pr` (2.4.0) — the completeness lens checks precedent: a first-of-its-kind pattern the
  existing handling makes unnecessary is blocking over-engineering, even when the ticket asks for
  its output. Rationale in comments and the PR body is checked before being repeated.
- `enhance-code` — flags untrue comments and first-of-its-kind patterns.

## 2026-12-10 — story-loop stops commenting on PRs

`story-loop` posted a self-review comment on every PR, and the PRs got noisy for their human
reviewers. The tracker issue already holds the run's state, so the comments moved there.

### Changed

- `story-loop` (2.1.0) — never comments on a PR. What the self-review comment said (fixed, not
  fixed, rejected for lack of evidence) goes in the item's tracker comment. The PR body still
  updates in place.
- `create-pr` (1.2.0) — loop mode never comments, and keeps the run's decision log out of the PR
  body: "Decisions & tradeoffs" holds only what a code reviewer needs.

## 2026-12-10 — factory runs 1 and 2: plans, proof and the tracker

Two autonomous `story-loop` runs over a multi-repo lane each got an independent review. Both shipped
small, clean PRs and both left the same problems. Every review missed findings that cross PRs or
stories (7 of 11 misses). The disclosed dev pin, the one thing that stopped every PR from merging,
was rated a follow-up both times, partly because briefs pre-excused it. Reviewers ran tests on the
wrong database because review briefs lacked the env section. Children stated runtime behaviour they
never ran, and the orchestrator copied it forward. Missing inputs and releases were knowable before
launch. A hand-written run contract carried rules the skill didn't have.

### Changed

- `story-loop` (2.0.0):
  - A lane plan (a stories doc's Delivery Plan) can be the source: slices, repo and base per slice,
    depends-on, consumers. It replaces a hand-written run contract. The contract can also name an
    env file outside the repos, an insights doc and the previous run's review.
  - New pre-flight step: inputs, upstream PRs and releases, CI log access, env. A miss parks the
    dependent items, notifies the human (push notification inside bb), and the run continues.
  - Run rules moved in from the contract: order by mergeability with dev-pin slices last; a short
    path for pin-only and proto-only slices; one gates child, acceptance in a separate child;
    implementers write the Test Plan and `/test-coverage` audits it; parallel writers across repos,
    one per repo.
  - Research adds "Consumers" (what later stories need, quoted) and "Repo facts" (each with its
    proof).
  - Every brief is body + the repo's env section + a standing footer, review briefs included. The
    footer requires a command or `file:line` for any runtime claim and bans future release numbers.
    Briefs state facts, never verdicts; phrases like "known follow-up" are banned.
  - Shared spec docs are never edited for status. PRs go through `/create-pr` loop mode with a
    merge-readiness line. A new CI step: done only on green; a fast death is rerun first.
  - After each ticket, a small repo-docs PR with verified repo facts. After each lane, a lane check
    on the default model and a merge runbook in the tracker.
  - `DECISIONS.md`: the tracker issue is the home. A "Factory status" section in its description,
    replaced on each update: merge readiness, Needs your decision, Decisions made without you, Open
    findings. One comment per finished item, no @mentions, the local doc only as scratch. Gaps
    between stories are open questions even when the item's own criteria pass.
  - `REVIEW.md`: reviews always on the default model, with the env section, consumers and plan;
    cross-slice findings name their owner instead of being capped "out of slice"; the reviewer rates
    merge readiness, and a disclosed dev pin is a gate; claims without evidence are rejected before
    anything is fixed or published.
  - `INTAKE.md`: a lane plan branch that derives order, parallelism and the pre-flight list.
  - `TIMING.md`: phase rows with thread, model and active-writer columns filled at spawn, item rows
    that include research, and a wall-clock total.
- `review-pr` (2.3.0) — rates merge readiness apart from blocking; disclosed gates block merging
  even when the code is fine. Runtime claims need a command or `file:line`. Checks the PR against
  consumers and a delivery plan when given.
- `test-coverage` (2.5.0) — "a test must be able to fail": the audit asks whether each test would
  fail if the code were wrong, and flags lock tests that only hold the lock, "rows unchanged" under
  a session that never rolls back, and values the fixture supplies.
- `create-pr` (1.1.0) — a non-interactive loop mode: no questions, reads the tracker, adds a
  merge-readiness line and the run's decisions, writes `Part of` for one of several PRs. Every PR
  keeps the repo's PR template checklist.
- `write-user-stories` (1.4.0) — a Delivery Plan for work across several PRs or repos: per-slice
  repo, base, depends-on and consumers, plus the release and pin chain, merge order, deploy windows
  and preconditions.
- `write-tech-design` (1.1.0) — a Contracts section names what each part hands another: shape, the
  semantics the consumer relies on (including stale or concurrent writes), and how it ships.
- README: the push-notifications bb plugin, optional, for `story-loop`.

## 2026-12-10 — no tests for declaration-only changes

A PR review flagged tests an agent wrote for a schema-only change (a new table and migration, no
logic): unique and check constraints, FK cascade, server-default timestamps. They only restated
the declaration. The ownership test didn't catch them, because the constraint is ours: changing
it does fail the test.

### Changed

- `test-coverage` (2.4.0) — The Bar gains "test behavior, not declarations": a schema, migration,
  config value, constant or type definition gets no tests of its own. Its rules are tested
  through the first use case that relies on them. Step 3 flags tests that only re-assert a
  declaration as removal candidates.

## 2026-11-25 — design decisions get made on purpose

A teammate closed and redesigned an agent-built PR to a shared library. The ticket wrote a product
decision as an implementation detail ("with the same filters as X"), so nobody reviewed the behavior
it brought along. Research treated matching fields as one type and copied a caller's habit as a
convention. The loop then decided a public shape on its own, though the ticket offered two options.
"Simplest" got read as "smallest diff", in the PRD and again in a simplification pass.

### Added

- `write-tech-design` (1.0.0) — a short design step between `write-prd` and `write-user-stories`
  for backend or cross-repo work: the sibling feature each part mirrors, 2–3 options per decision
  with what each brings along, a blind adversarial review by a fresh sub-agent, and the user's call
  on public surfaces. Writes `tech-design.md`.

### Changed

- `story-loop` (1.7.0):
  - The reuse check cuts both ways: reuse brings filters, validation and defaults along, so
    research confirms each applies. Same fields, different contract: separate types. Conventions
    come from interfaces, not callers.
  - `DECISIONS.md`: a new or changed public shape in a shared or version-pinned library, and an
    A-or-B design menu in the source, are blocking even with a recommendation.
  - A `tech-design.md` is settled input: research and implementation follow its Decided items.
- `review-simplifications` (1.1.0) — merging two modes or contracts behind an optional parameter
  or mode flag is always tier 2, with "keep them separate" as an option.
- `enhance-code` — "Parallel types" no longer flags overlapping fields under a different contract.
- `write-prd` (2.2.0) — every "reuse X" / "same as Y" states the behavior the user gets. Simple
  means clear contracts and low total complexity, not fewest lines. Points to `write-tech-design`.
- `write-user-stories` (1.3.0) — stories hand off decisions, not menus (new Design Decisions
  section in the backend template). Same behavior rule for "reuse" criteria. Reads
  `tech-design.md` beside the PRD.

## 2026-11-12 — a11y criteria that hide content from heading navigation

An agent-built time picker passed every a11y criterion and its own review, then a human reviewer
found two screen-reader defects. Requirements mode wrote them into the criteria. Both came from
sr-only status announcements: the picked time lived in a live region placed before its heading,
with the visible summary `aria-hidden` to avoid a double read. Jumping to the heading skipped the
time entirely, and the "Change" button gave no context. Review mode treated the criteria as its
scope, so it never questioned them.

### Changed

- `review-accessibility` (1.2.0):
  - Requirements mode gets two new patterns. **Reading order**: content follows its heading in the
    tree, and visible text is never `aria-hidden` to stop a double read. **Generic action controls**:
    "Change", "Edit" and similar buttons name what they act on, using the disclosure-card pattern.
  - Test scenarios test reading order through jsdom proxies.
  - Review mode treats the story's criteria as a floor rather than the scope, and walks each new
    heading as a screen reader would.

## 2026-11-12 — catch parallel types before and after implementing

An agent-written PR added a new slot type that repeated an existing one's fields plus one more,
then copied fields from one into the other. It got through research, implementation, and several
reviews. The research sketch proposed it, the ticket's "other fields don't change" was read as
freezing the existing type's shape, and `enhance-code`'s DRY check only looked for duplicated logic
inside the diff.

### Changed

- `story-loop` (1.6.0) — research names the closest existing type or helper for every new one it
  proposes, and says why it extends it or adds a new one. `INTAKE.md` reads "doesn't change" in a
  contract as values and meaning, not shape: extend the existing type unless a consumer validates
  strictly.
- `enhance-code` — new "Parallel types" maintainability check, including types outside the diff
  and code that copies fields one by one from one type into another.

## 2026-11-04 — record-demo-video links its video; dead third-party skills dropped

### Changed

- `record-demo-video` — the final report references the video with the `<tidewave-video>` tag that
  `startRecording` logs, so the user gets a player and a download button instead of a bare path.
  This edit existed only in a local copy and is now in the repo.

### Removed

- `building-native-ui`, `native-data-fetching` (expo/skills) and `installing-tigris-storage`
  (tigrisdata/skills) — deleted upstream, so dropped from the README's reference table.

## 2026-10-28 — story-loop claims its ticket

`story-loop` already read the tracker issue behind a source for context, but left its status alone,
so a ticket being actively worked still sat in Todo.

### Changed

- `story-loop` (1.5.0) — when an item starts, its tracker issue (Linear, Jira, GitHub issue) moves
  to in-progress. Intake records each item's issue. Forward-only: a ticket already started, in
  review, done, or canceled is left alone, and the loop never moves one past in-progress.
  Best-effort; a failed update is reported, not a stop.

## 2026-10-27 — Comment rules for every session, and tests that don't test libraries

Agents over-comment, explaining what the code does instead of why. That's a rule for every session,
not just when a skill loads, so it lives in a new `global/` directory, imported from
`~/.claude/CLAUDE.md` rather than symlinked.

Separately, a PR review caught a test that only exercised a UI library's keyboard navigation
through our wrapper. `test-coverage` wrote it, so the fix went there, with `enhance-code` as the
backstop.

### Added

- `global/COMMENTS.md` — comment the why, never the what. Prefer small end-of-line or line-above
  comments next to the code over big header blocks. Imported from `~/.claude/CLAUDE.md`; see
  README Install.

### Changed

- `test-coverage` (2.3.0) — The Bar gains an ownership test: *if our code changed and the library
  didn't, could this assertion fail?* If not, don't write the test. A wrapper's promises are
  tested once, in the wrapper's test file, and when ownership is unclear the test isn't written.
  Step 3 flags failing tests as removal candidates and Step 6 applies the same check.
- `enhance-code` — "Redundant tests" uses the same ownership test and removes unclear cases
  rather than raising them as questions. "Noise" now flags what-not-why comments and large
  comment blocks.

## 2026-10-07 — `story-loop` runs its sub-agents as bb threads and reports to a board

I run `story-loop` inside bb. Its sub-agents were `Agent` tool calls inside the orchestrator's own
session, so bb never saw them, and I couldn't open, watch or steer a worker. Inside bb they're now
child threads nested under the orchestrator, and the run's progress goes to my Story Loop bb
plugin's board. Outside bb, nothing changes.

Smoke-testing the dispatch showed that a child going idle doesn't mean it's finished. A child that
backgrounds a command ends its turn with an interim message, then wakes up when the command
finishes. So the brief tells the child to stay in the foreground and end with a `## Summary`
heading, and the orchestrator treats an idle child without that heading as unfinished.

### Changed

- `story-loop` (1.4.0) — new **Dispatching a sub-agent** section with two paths: the `Agent` tool
  outside bb, `bb thread spawn` / `wait` / `output` inside it. Waits are capped at 9 minutes because
  the Bash tool kills foreground commands at 10. An errored child gets one retry. A child that goes
  idle before its summary is either blocked on a question (park it per `DECISIONS.md`) or nudged
  with `bb thread tell`. New **Reporting to the Story Loop board** section maps the loop steps to
  `bb loop` calls. Reporting is best-effort and never stops the loop. The board's run id goes in
  `progress.md` so a resumed session can `adopt` it. `INTAKE.md`, `DECISIONS.md` and `REVIEW.md`
  each gained a short pointer.

### Added

- Dependency (optional): the `bb` CLI and the Story Loop bb plugin, both for `story-loop`.

## 2026-10-06 — `review-accessibility` checks component aria props

Came out of a PR review nit: custom components took `ariaLabel` instead of `aria-label`. React DOM
and component libraries use the native names, and typing them from React's own types lets any aria
attribute through, not just the one someone anticipated. The rule went into `review-accessibility`
rather than `enhance-code`: `enhance-code`'s React guidance is performance-focused, and it already
calls `review-accessibility` for every UI diff, as does `review-pr`.

The rule distinguishes two cases. A prop passed straight through is an aria attribute and should
use the native name. A prop that also builds visible text or other names is a label and should be
called `label`. A blanket "use hyphens" rule gets the second case wrong.

### Changed

- `review-accessibility` — new **Component APIs** check: new or changed components that forward
  accessibility attributes accept them as `aria-*` props. Low impact, only for props the diff adds
  or changes. A repo's own consistent convention wins. Adds the `[A11y: Component API]` tag.

## 2026-10-06 — README install fixes

### Changed

- Third-party install commands now pass `-g -a claude-code`. Without `-g` the `skills` CLI installs
  into the current project, so running the README's commands from this repo's checkout vendored
  third-party skills into it.

### Added

- Dependency: `vercel-react-best-practices`, required by `enhance-code` for any JSX/TSX diff. It was
  already required but listed under "no skill here needs them" — an unrecorded dependency.

## 2026-10-06 — Accessibility built in from the start, via `review-accessibility`

Accessibility had no real place in the flow. The UI story template had an *optional*
"Accessibility Notes" section that got skipped, `enhance-code` had no a11y category, and
`test-coverage` defaulted to `data-testid` locators that pass even when a button has no name. So
a11y only came up if a reviewer happened to notice — after the code was written, when a missing
focus-return means rework.

The fix runs at both ends of every UI story. Up front, the story gets testable a11y acceptance
criteria and names the repo's existing accessible primitives to reuse. After implementation, the
diff gets reviewed against those criteria. Both modes live in one hand-written skill. WCAG guidance
comes from a third-party skill rather than being rewritten here.

Choosing the upstream: `addyosmani/web-quality-skills`'s `accessibility` — WCAG 2.2 AA, cites
success criteria, has an evidence-led Lighthouse/axe workflow, MIT, widely installed. Considered
and passed on:
- `jakubkrehel/better-accessibility` — strong review rubric, but hands contrast and typography to
  two more sibling skills.
- `ibelick/fixing-accessibility` — no WCAG references.
- `anthropics/knowledge-work-plugins/accessibility-review` — WCAG 2.1, and lists 2.5.5 (AAA) as AA.
- `web-design-guidelines` (already installed) — overlaps, but has no WCAG references, no license,
  and fetches its rules at runtime.

React Native is deliberately out of scope. No dependable RN a11y skill exists, and the ones that do
have API errors.

### Added

- `review-accessibility` — web a11y in two modes. **Requirements** turns a UI story into testable
  criteria (role + accessible name + WCAG SC) scaled to what the story actually builds. **Review**
  checks the diff, grouped by impact, and fixes it: native elements over ARIA, the repo's
  primitives over hand-rolled ones, no new dependencies. When `enhance-code` or `review-pr` calls
  it, it returns findings and lets the caller own the report.
- Dependency: `accessibility` from addyosmani/web-quality-skills, required by `review-accessibility`.
- Dependency (optional): Chrome DevTools MCP, for a Lighthouse audit and accessibility-tree
  snapshot when a dev server is already running.

### Changed

- `write-user-stories` — **Accessibility** is now a mandatory UI story section (it was optional
  "Accessibility Notes"), filled by `review-accessibility` in requirements mode. Each criterion gets
  a test scenario. A story with no new surface says so in one line.
- `story-loop` — for UI items, research carries the story's a11y criteria forward, or derives them
  when the source has no stories. The research brief names the primitives to reuse. The acceptance
  check now covers a11y criteria. No new gate: the review side runs inside `enhance-code`.
- `enhance-code` — invokes `review-accessibility` when the diff touches web UI and folds its
  findings into the report under a new Accessibility category.
- `review-pr` — the UX lens now includes accessibility. A new a11y defect that blocks a task for
  keyboard or screen-reader users counts as a new bug, so it's blocking. The code-quality lens skips
  `enhance-code`'s a11y pass so it isn't reviewed twice.
- `test-coverage` — role and label locators (`getByRole`, `getByLabel`) are the default for
  anything interactive, with `data-testid` kept for content that has no role or name. The Bar gains
  a row for it. `UI_ASSERTIONS.md` gains an Accessibility Assertions section (focus return,
  keyboard-only flows, live-region announcements, a scoped axe scan if the project already has
  axe), and validation errors are asserted via `toHaveAccessibleDescription`.

## 2026-08-25 — `review-simplifications` added

Wanted a skill that specifically hunts for simplification opportunities — cleaner code for
the current approach, but also structural alternatives (different data structure, different
state-handling strategy, different module boundary) — and presents them rather than quietly
picking one. Neither existing skill fit: `simplify` (built-in) auto-applies mechanical
cleanups with no presentation step, and `enhance-code` bundles over-engineering findings
alongside bugs/security/performance, which is the opposite of a narrowly-scoped pass. Kept
it as its own skill rather than folding into either — mixing "propose options and wait" into
`enhance-code`'s "scan and fix everything" model would have changed its interaction contract
for every other category it covers.

The two-tier split (apply directly vs. present as options) came out of a live example: a
reorder/dedup loop was rewritten to two list comprehensions for readability, then verified
against the existing test suite before calling it done. That verification step is now a hard
requirement in the skill, not a courtesy — a change that reads as behavior-preserving can
still break something a quick read won't surface (object identity, exception type, ordering),
which is exactly what happened on the first pass of that same example.

### Added

- `review-simplifications` — simplification-only review of changed code. Applies
  no-tradeoff wins directly (re-verified against tests/lint/types after each one); writes up
  anything with a real tradeoff — architecture, data structure, state handling — as 2-3
  labeled options instead of choosing. Explicitly excludes database schema, migrations, and
  query design, deferring those to `database-change-modeler` / `review-postgres-schema`.

## 2026-08-19 — Postgres guidance comes from skills; Tiger MCP and TimescaleDB dropped

`database-change-modeler` and `review-postgres-schema` read their schema-design guidance through
Tiger MCP's `view_skill` tool, which meant standing up an MCP server and a Tiger Cloud account just
to read reference markdown. That content is public, Apache-2.0, and installable on its own from
[timescale/pg-aiguide](https://github.com/timescale/pg-aiguide) — so both skills now invoke it by
name via the Skill tool instead. Same upstream, one less moving part.

TimescaleDB went out with it. Hypertables are a Tiger product feature rather than stock Postgres,
and nothing in this setup runs them.

### Added

- Dependency: the pg-aiguide Postgres reference skills, required by `database-change-modeler` and
  `review-postgres-schema` — `npx skills add timescale/pg-aiguide`. Five of them only:
  `design-postgres-tables`, `postgres-database-migration`, `design-postgis-tables`,
  `pgvector-semantic-search`, `postgres-hybrid-text-search`. All five are generic Postgres or
  open-source-extension knowledge.
- `database-change-modeler` now consults `postgres-database-migration` for DDL lock levels, timeout
  and retry patterns, batched backfills, and rollback planning, feeding its `Data Migration /
  Backfill` and `Recommended Migration Order` sections. The skill was always producing a migration
  order without a migration-specific source behind it. Its Fork-Based Migration Testing section
  names two providers as the only ones supporting fast forking; the modeler is told to disregard
  that list and recommend whatever the project actually has.

### Changed

- `review-postgres-schema` — invokes `design-postgres-tables` by name instead of calling
  `mcp__tiger__view_skill`.
- `database-change-modeler` — same swap for every design skill it references. Its Modeling Rules
  line on time-series and append-heavy tables now points at native declarative partitioning, BRIN
  indexes on the time column, and a retention strategy. The design concern was worth keeping; the
  hypertable answer to it was not.

### Removed

- **Tiger MCP**, as a dependency of anything here — not required, not optional. The pg-aiguide
  skills replaced `view_skill`, and `database-change-modeler` no longer calls `search_docs`: live
  doc search is the one thing that genuinely needs the server, and it doesn't justify an MCP server
  plus a cloud account on its own. Reach for `WebFetch` against the Postgres docs instead. Note the
  README row had pointed at `timescale/tiger-mcp`, which 404s — the server actually lives at
  [timescale/tiger-cli](https://github.com/timescale/tiger-cli).
- Hypertable guidance from `database-change-modeler` — the `setup-timescaledb-hypertables` and
  `find-hypertable-candidates` rows. TimescaleDB-specific.
- The `postgres` index skill reference from `database-change-modeler`. It's a router, and its
  "Database Management" section sends the reader to a third-party managed-database product;
  `design-postgres-tables` already covers what the row was there for.

## 2026-08-14 — Initial import

`skills/` becomes the source of truth. Previously these lived unversioned in
`~/.agents/skills/` and were symlinked into `~/.claude/skills/`; that directory is now
replaced by this repo, with `install.sh` recreating the same symlinks.

### Added

- `write-prd` — feature idea → PRD.
- `write-user-stories` — PRD → sequenced stories, with UI and backend templates.
- `database-change-modeler` — Postgres schema changes as a design exercise.
- `story-loop` — the autonomous implementation loop, plus its `INTAKE`, `DECISIONS`,
  `REVIEW`, and `TIMING` reference files.
- `test-coverage` — writes tests for staged changes and audits assertion quality;
  carries `API_ASSERTIONS` and `UI_ASSERTIONS`.
- `enhance-code` — staged-diff review across correctness, safety, security, performance,
  and over-engineering.
- `review-postgres-schema` — staged migration and query review.
- `review-pr` — multi-lens PR review against the linked ticket.
- `create-pr` — draft PRs, Linear-backed or personal.
- `record-demo-video` — stakeholder video walkthrough of a branch.

### Removed

Deliberately left out of the repo:

- `audit-tests`, `write-tests` — merged and deduped into `test-coverage`. The two
  overlapped heavily and drifted apart; one skill that writes *and* audits is the version
  I actually use.
- `commit-session`, `fix-types-and-lint`, `frontend-summary` — no longer part of my flow.
