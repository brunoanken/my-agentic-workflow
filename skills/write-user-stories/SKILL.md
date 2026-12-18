---
name: write-user-stories
description: Transform a PRD into sequenced, implementation-ready user stories with test specifications, plus a delivery plan (slices, repos, bases, dependencies, merge order) when the work spans several PRs or repos. Use this skill after write-prd has produced a PRD (and write-tech-design, when there is one) and you need actionable stories before implementation.
metadata:
  author: Bruno Zaninello
  version: "1.6.0"
---

# Write User Stories

Transform a PRD (Product Requirements Document) into a sequenced set of implementation-ready user stories. Each story is a concrete unit of work with acceptance criteria and a test plan. The output is a single markdown file at `docs/YYYY_MM_DD_feature_name/user-stories.md`, alongside the source PRD.

## Philosophy

1. **Stories are work units, not documentation** - Each one has a clear deliverable and a definition of done
2. **Stories implement the PRD, nothing more** - A story adds no scope beyond the PRD. If genuinely missing work surfaces while writing stories, flag it to the user as a PRD gap — don't silently absorb it into a story
3. **Sequence matters** - Stories build on each other in implementation order. Dependencies flow forward, never backward
4. **Tests are first-class** - Every story specifies what to test and how, with specific assertions, not vague "verify it works"
5. **Templates are non-negotiable** - You MUST read the template file with the Read tool before writing each story type. No improvising sections from memory
6. **Hand off decisions, not menus** - Never "A or B". Write "Decided: X, because Y" (citing the tech design if it decided), or state the constraints and leave the choice to the implementer. An undecided public-surface choice goes to Open Questions for the user, never to the implementer
7. **Simplest solution, existing patterns** - A story asks for the simplest behavior that meets the PRD. For edge cases (concurrency, retries, failure modes, error codes) the default is whatever the codebase already does in the closest existing feature. A story asks for more only when the PRD or tech design gives the product reason, and cites it. Anything else beyond the default is an Open Question, never an acceptance criterion
8. **Behavior, not implementation** - Stories state observable behavior plus the technical context an implementer can't find alone: a constraint, a contract another story relies on, a decided item from the tech design (cited, not restated). They don't prescribe mechanisms, algorithms, locking, internal structure, private names, or exception classes. The implementer follows the repo's patterns
9. **Criteria get checked by running the app** - `story-loop` verifies each criterion against the running system, and the bar is fixed here, before any code exists. So each one names where it's observed (a page, an endpoint, a command), the state it starts from, and the exact result; one that nothing at runtime can show (no new dependency, a type-level contract) is marked `(static)`. State the check, not a script: no selectors, boot commands, or test names

## Workflow

### Step 1: Read the PRD

Accept a path to a PRD, or find the most recent one in `docs/`. If a `tech-design.md` sits beside it (from `write-tech-design`), read it too. Its Decided items are settled: stories cite them and don't reopen them.

Parse it fully — understand:
- Goals, non-goals, and their rationale
- API surface (endpoints, schemas, error formats)
- Data model changes (tables, columns, migrations)
- Key files (existing files to modify, new files to create)
- Open questions (anything unresolved)

**Non-Goals are hard boundaries, not context.** The PRD records deliberately-descoped complexity there, with reasons. A story that implements or partially implements a non-goal is a defect. When a story's natural shape brushes against one, scope the story to stop at the boundary and note it.

Identify all distinct pieces of work that need stories.

### Step 2: Classify Each Piece of Work

Every piece of work gets classified as **UI** or **Backend**:

- **UI story** — The primary deliverable is something a user sees or interacts with: a page, form, drawer, component, modal, CLI output, or visual change
- **Backend story** — The primary deliverable is system internals: an endpoint, migration, service logic, business rules, configuration, or data processing

**Mixed work:** When a piece of work has both UI and backend deliverables, split it into two stories. The backend story comes first in sequence, and the UI story declares a dependency on it.

### Step 3: Read the Appropriate Template

**Before writing any story, you MUST use the Read tool to read the template file for that story type.** This is mandatory — do not write stories from memory.

- For UI stories: read `ui-story-template.md`
- For Backend stories: read `backend-story-template.md`

Both templates sit in this skill's own directory, alongside this file.

You only need to read each template once per session (not once per story), but you must read it before writing the first story of that type.

Follow the template's mandatory sections exactly. Include optional sections only when they apply.

For each UI story, invoke the `review-accessibility` skill via the Skill tool in requirements mode,
handing it the story's interaction flow and visual states. Its output fills the template's
**Accessibility** section and adds scenarios to the Test Plan.

### Step 4: Sequence the Stories

Order stories so each one's dependencies are fulfilled by earlier stories:

1. **Data model / migration stories first** — Schema changes that everything else depends on
2. **API / backend logic stories next** — Endpoints, services, business rules
3. **UI stories last** — They depend on backend being ready

Within each tier, order by dependency chain. Number stories sequentially: Story 1, Story 2, etc.

### Step 5: Write Test Specifications Per Story

Each story gets a **Test Plan** section containing:

- **Required setup** — What state, data, or fixtures must exist before tests run
- **Test scenarios** — Each scenario has:
  - Scenario name
  - Preconditions
  - Actions / inputs
  - Expected assertions (be specific: exact values, status codes, state changes, UI text)
- **Edge cases** — Unusual inputs, boundary conditions, error paths
- **What NOT to test** — Explicitly scope the tests to avoid redundant coverage (e.g., "Don't test auth middleware — covered by shared test suite")

**Scale the test plan to the story's risk.** Cover the acceptance criteria and realistic failure paths; don't enumerate every input permutation for low-risk work.

### Step 6: Cross-Reference & Validate

Every requirement in the source PRD must be covered by at least one story.

Add a **Traceability Matrix** at the end of the document mapping PRD requirements to stories. Flag any requirements that couldn't be mapped — these become open questions.

**Then run a simplicity pass on every story.** For each scenario, criterion, and optional section, ask:

- Does it trace to a PRD requirement? If not, remove it.
- Does it ask for behavior the codebase doesn't have anywhere (a status code nothing else returns, a lock, a retry, an ordering guarantee)? Check the closest existing feature. If its existing handling already keeps the PRD's intent (data stays consistent, the caller gets an error), write the criterion as that invariant and drop the extra. Example: "two saves never leave a mixed list" holds through an existing unique constraint, so the story doesn't also require a specific error code for the losing caller.
- Is it implementation detail rather than behavior or needed context? Remove it.
- Could someone holding only the running app check it? "Handles duplicates gracefully" can't be; "saving a unit whose name already exists shows *A unit with this name already exists* and keeps the form open" can. Rewrite it with its entry point, starting state and exact result, or mark it `(static)`.

Cutting a criterion is a decision: if the PRD's wording seems to want the stronger behavior, list it under Open Questions instead of keeping it silently.

### Step 7: Write the Delivery Plan

Write one when the stories ship as more than one PR per story or span more than one repo. Skip it
when each story is one PR in one repo, merged in story order. `story-loop` reads it as a lane plan:
its scope, order and preconditions come from here.

1. **Slice each story into PRs.** One concern per PR, about 300 changed lines (generated code and
   lockfiles excluded), and each passes CI on its own. A change that only moves a dependency pin, or
   only a schema/proto and its generated code, is its own slice.
2. **For each slice, state:**
   - **Repo** and **base** — the trunk, or the slice it stacks on.
   - **Depends on**, by kind: `code` (another slice), `release` ("the release that contains 1-1"),
     `input` (a file path), `decision` (an open question).
   - **Consumers** — what later slices or stories need from it, quoted from their criteria or the
     tech design's Contracts section. A stale-save check another story's test relies on belongs here.
3. **Order by mergeability.** Within a repo, slices that build on the dependency versions already
   pinned come first; a slice that pins a pre-release build goes after them.
4. **Add the lane facts** below the table: the release and pin chain, the merge order, deploy
   windows, and the preconditions a run checks before it starts.

Never write a future release number. Name it by the PR it contains; the number is decided at
merge time.

### Step 8: Review with User

Present the draft. Iterate on feedback until the user approves.

## Output Structure

Create the file at `docs/YYYY_MM_DD_feature_name/user-stories.md` using the same date and feature name as the source PRD.

```markdown
# User Stories: [Feature Name]

> Source: `docs/YYYY_MM_DD_feature_name/prd.md`
> Generated: YYYY-MM-DD

## Story Map

| # | Title | Type | Status | Depends On |
|---|-------|------|--------|------------|
| 1 | [title] | Backend | Not Started | — |
| 2 | [title] | Backend | Not Started | Story 1 |
| 3 | [title] | UI | Not Started | Story 2 |

## Stories

[Each story follows its type-specific template]

## Traceability Matrix

| Requirement | Covered By |
|-------------|------------|
| [requirement from PRD] | Story 1, Story 3 |
| [requirement from PRD] | Story 2 |

## Delivery Plan

[Only when stories ship as several PRs or span repos — see Step 7]

| Slice | Story | Repo | Base | Depends on | Consumers |
|-------|-------|------|------|------------|-----------|
| 1-1 | Story 1 | contracts | `main` | — | 2-2: the new RPC; Story 4: an error for a stale save |
| 2-1 | Story 2 | service | `main` | — | 2-3 |
| 2-2 | Story 2 | service | 2-1 | release: the release that contains 1-1 (dev build until then) | 2-3 |
| 2-3 | Story 2 | service | 2-2 | code: 2-2; input: `inputs/mapping.csv`; decision: OQ2 | Story 4 |

- **Release and pin chain:** [which slice publishes a release; which slices pin its dev build, and when each swaps to the release]
- **Merge order:** [the order, and the rebase each squash merge forces on the slice above it]
- **Deploy windows:** [constraints such as "a migration deploys before the code that reads it", or "merge outside business hours"]
- **Preconditions:** [what must hold before a run starts: inputs present, upstream PRs merged, decisions answered]

## Open Questions

[Any requirements that couldn't be mapped to stories, or new questions that emerged during story writing]
```

## Anti-Patterns to Avoid

- **Improvising story sections** — Read the template file. Every time
- **Writing tests as "verify it works"** — Specify exact assertions: status codes, field values, UI text, state changes
- **"Reuse X" or "same as Y" as a criterion** — Follow it with the behavior that brings along ("filtered by A and B, not by C"), so the criterion is testable and the behavior gets reviewed
- **A criterion nobody can observe** — "Works correctly", "handles errors gracefully". The verifier can't run it, so it comes back unverified
- **Accessibility as an afterthought** — Every UI story gets its Accessibility section before implementation, not a review finding after it
- **Backward dependencies** — Story 5 should never depend on Story 7. Re-sequence if this happens
- **Mixing UI and backend in one story** — Split them. Backend first, UI depends on it
- **Skipping the traceability matrix** — Every requirement must be accounted for
- **Pasting code blocks** — Point to files with line numbers, same as the PRD
- **Scope creep via stories** — Adding endpoints, fields, options, or abstractions the PRD didn't ask for
- **Inventing edge-case behavior** — A specific status code, lock, retry, or guarantee the PRD never asked for and the codebase doesn't provide anywhere. The implementer builds exactly what the criterion says, so an invented criterion becomes new machinery
- **Implementation detail as spec** — Mechanisms, helper placement, private names, exception classes, or an "Implementer's call" on something no requirement needs. Leave it out; it's noise the implementer treats as a requirement
- **Over-splitting** — Ten two-line stories for a one-day feature; a story is a meaningful unit of work, not a task-tracker line item

## Output

The final deliverable is a single markdown file:
```
docs/YYYY_MM_DD_feature_name/user-stories.md
```

This document is the input for implementation — each story can be worked on sequentially, and its Delivery Plan, when there is one, is the lane plan `story-loop` runs from.
