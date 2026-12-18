---
name: verify-acceptance
description: Prove that a change works by running it. Exercises each acceptance criterion of a story, ticket or PR against the running app (a browser for UI, real requests for an API, the command plus a state query for jobs and migrations) and returns one row per criterion with a status and evidence it captured itself. Never edits code. Has a non-interactive loop mode for orchestrators such as story-loop. Use when asked to verify, prove, QA or smoke-test that a feature or fix actually works, to check a branch against its acceptance criteria, or before calling implemented work done.
metadata:
  author: Bruno Zaninello
  version: "1.0.0"
---

# Verify Acceptance

Answer one question per acceptance criterion: **does the running system do what this says?** Use
the feature the way its user or caller would, and record what came back. Passing tests don't answer
it, because the change's author wrote them. Neither does a diff that reads right: a handler wired
to nothing reads fine.

## Rules

1. **Change nothing.** No edits to product code, tests, config, or the git index. You report;
   someone else fixes.
2. **Evidence is only what you produced in this session.** The implementer's summary, a PR body and
   a green test run tell you where to look. None is quoted as a result.
3. **Every criterion gets a row**, including the ones you didn't reach. A report that lists only
   failures makes "never checked" look the same as "passed".
4. **The criterion is the bar, word for word.** Never soften it or swap its expected result for the
   observed one. Too vague to check: `blocked`, saying what's ambiguous.
5. **A near miss is a failure.** Don't explain a mismatch away ("probably timing", "close enough to
   the intent"). Report what you saw.
6. **Run it, or say you couldn't.** When a check can't run, the row is `blocked`. Reading the code
   and calling the criterion met is the check this skill replaces; only a criterion nothing at
   runtime can show is verified by reading (`static`).
7. **Local or disposable environments only.** A criterion checkable only against a shared, staging
   or production system is `blocked`.

## Usage

`/verify-acceptance <what to verify>`: a story (`docs/…/user-stories.md` Story 3), a ticket, a PR
number, or an inline list of criteria. With no argument, take the criteria from the story or ticket
the current branch's PR links to, then from a stories doc under `docs/` that matches the branch;
failing both, ask. Never derive criteria from the diff: that checks what was built, when the
question is whether what was asked for got built.

## Loop mode

When the caller says **loop mode** (story-loop does), run without a human:

- **Ask nothing.** The caller passes the criteria, a check per criterion, the repo's env section,
  the evidence folder, and optionally the subset of criteria to run.
- **The caller's checks are fixed.** You may correct how one reaches its entry point (a port, a
  route that moved, a different fixture), noting it in the row. You never change what it expects.
  A check that can't run as written is `blocked`.
- **Return** the report as your final message and write it to the evidence folder. Post nothing to
  the tracker or the PR.

## Process

### 1. Collect the criteria

Copy each one verbatim, with an id. A backend story's Given/When/Then scenarios and a UI story's
accessibility criteria are criteria too. A bug fix or review finding with none stated gets one:
"the reported behaviour no longer occurs", checked by reproducing the report.

### 2. Plan one check per criterion

Use the real entry point, the one a user or caller reaches.

| The criterion is about | Method | The check |
|---|---|---|
| Something a user sees or does | `browser` | Drive the page as a user: click, type, press keys. Locate controls by role and accessible name. Read the exact text or state the criterion names. |
| An endpoint or RPC | `request` | Send the real request to the running service (`curl`, `grpcurl`, the repo's client). Compare status and the body fields that matter. For a mutation, read the result back through a second request or a database query: a response can echo a value that was never saved. |
| A job, CLI command, migration or backfill | `command` | Run it the way production triggers it, then query the state it should have left. For a migration, that's its effect on rows that existed before it; run the rollback when the story defines one. |
| Code shape nothing at runtime can show (no new dependency, a type-level contract, "reuses X") | `static` | Read the code and cite `file:line`. |

Each check names its starting state, its action, and the exact result that means `passed`. A
criterion about a rejection or an error gets that error triggered.

One path per criterion, plus the failure path it names. This checks what was asked for; it isn't
exploratory QA. A defect you trip over on the way goes under **Also observed**. Don't hunt for more.

### 3. Bring the app up

Use the commands the repo documents (`CLAUDE.md`, `AGENTS.md`, `README`, the env section you were
given), and make sure you're running the code under test:

- Record the branch, `git rev-parse --short HEAD`, and whether the working tree has uncommitted
  changes.
- A server that was already running counts only if it serves this checkout: check its working
  directory, or that a change from the diff shows in it. One started from another worktree
  verifies the wrong code.
- Don't stop or reconfigure anything unrelated to this work.

If the app won't start, every runnable criterion is `blocked`, with the command and its error.

### 4. Run each check, capturing evidence as it happens

- **Requests and commands:** the command as run and its output, verbatim. Trim to the lines that
  matter; never paraphrase or retype them.
- **Browser:** a screenshot when the result is visible, plus the text you read from the page. For a
  criterion about appearance, look at the screenshot: an accessibility snapshot shows structure,
  not what the page looks like.
- **No shortcuts into the result.** No JavaScript that sets state the UI should have set, no
  internal function called in place of the endpoint, no row edited so the query comes back right.
  Preconditions may be seeded through fixtures, seed commands or the app itself; say which.
- **Passes once and fails once is `failed`.** Rerun only when the first result looks like a flake,
  and report both runs.
- Name test data uniquely so a rerun doesn't collide, list what you created, and leave data you
  didn't create alone.

Afterwards, stop what you started and leave running what was already running.

## Statuses

| Status | Meaning |
|---|---|
| `passed` | The check ran and the observed result matches the expected one exactly. |
| `failed` | The check ran and the result differs. The row gives expected and observed. |
| `blocked` | The check couldn't run: the app wouldn't start, data, a credential or a tool is missing, the criterion is ambiguous. The row says what would unblock it. |
| `not run` | Skipped on purpose: outside the subset the caller asked for. |

`blocked` and `not run` are gaps and never count toward a pass. **Verdict:** `verified` when every
row is `passed`; `failed` when any row is `failed`; otherwise `incomplete`.

## Report format

Evidence files go in the folder the caller named; standalone, in a new folder under the system temp
directory, with its path in the report. They are never staged or committed.

```markdown
## Verification: <story, ticket or PR>

**Verdict:** verified | failed | incomplete (N passed, N failed, N blocked, N not run)
**Ran against:** <branch> @ <short sha>, <clean | uncommitted changes>. Started with `<command>`.

| # | Criterion | Method | Status | Evidence |
|---|---|---|---|---|
| 1 | "After saving, the list shows the new unit first" | browser | passed | `evidence/1.png`; first row read "Unit 4B" |
| 2 | "POST /api/units with a duplicate name returns 409" | request | failed | `curl -s -o /dev/null -w '%{http_code}' …` printed `500` |
| 3 | "No new runtime dependency" | static | passed | `package.json:14-31` unchanged in the diff |
| 4 | "The nightly job marks expired leases" | command | blocked | no local way to trigger the job |

### Failed
**2.** Expected: 409 with `detail: "Unit name already exists"`. Observed: 500, body
`{"error":"internal"}`. Starting state: unit "Unit 4B" from check 1.

### Blocked or not run
**4.** Needs the job's trigger command documented.

### Also observed
Defects outside the criteria, each with its evidence. Omit when empty.

### Data created
What the checks left behind, and where.
```

## Tools

- **Browser.** The driver the session already has, in this order: Tidewave's `browser_eval` when
  the project runs Tidewave; the Chrome DevTools MCP server; the `agent-browser` CLI. With none,
  `browser` criteria are `blocked` and the row names the missing tool.
- **Server-side state.** A database query through the repo's own tooling, or Tidewave's
  `project_eval` and `execute_sql_query`. Read state with it; never set the result.
- **Native mobile** has no driver here: `blocked` unless the repo documents one.

This isn't a code review (`review-pr`, `enhance-code`), test writing (`test-coverage`), or a demo:
`record-demo-video` records a rehearsed happy path with no assertions.
