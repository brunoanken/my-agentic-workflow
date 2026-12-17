# Inside a Coherence repo

[Coherence](https://github.com/PostHog/coherence) (`@posthog/coherence`) wires hooks into every
session of a repo that adopted it: a briefing at session start, checks at each edit, and a review at
each stop. Sub-agents get them too. This file is how the loop works with those hooks, so neither
gets in the other's way.

## Detecting it

Check each repo once, at pre-flight. A repo is a Coherence repo when `coherence.config.json` sits at
its top and `npx --no -- coherence --version` succeeds there. A multi-repo run checks every repo;
the rules below apply only to items in repos that pass. Record the result per repo in `progress.md`.

## Pre-flight

The hooks are committed, but the package they run lives in `node_modules`, which a fresh worktree
doesn't have. In each checkout or worktree an item will use, run `npx --no -- coherence --version`.

- **It fails and the lockfile lists the package** — run the repo's lockfile install (`npm ci`,
  `pnpm install --frozen-lockfile`). That installs what the lockfile already pins; it is not a
  dependency change.
- **It still fails** — the hooks stay silent for that item. Log it as a decision, not a blocker, and
  run the item without this file's rules.
- **Never add the package** to a repo whose `package.json` doesn't list it. That is a dependency
  change, and the human's to make.

## Briefs

The standing footer already tells every child what to do when a stop hook holds it back. In a
Coherence repo, each brief's footer also carries one of these two blocks.

**Briefs that write code** (implement, gates, fix, short path):

- Coherence's hooks run in this repo. What they say at an edit is a finding about your change: act
  on it, or say in the summary why you didn't.
- Record each code-level choice once, in the journal:
  `npx --no -- coherence decide "<chose>" --over "<rejected>" --because "<why>"`, with the
  `--session` and `--agent` values your session start printed. List each record in the summary: its
  id and one line.
- A domain noun your change introduces gets declared in the lexicon as the session start asks.
  List each lexicon change in the summary.

**Read-only briefs** (research, review, acceptance, lane check):

- Write nothing to Coherence: no `decide`, no `lexicon propose` or `apply`, no `enact`, no
  `scaffold … --write`. Read freely: `coherence query …`, `coherence journal`, `coherence spec`.
- Put what you would have recorded in the summary under **For the journal**: each candidate
  decision as chose / over / because, and each undeclared term.
- If a stop hook asks for a record, don't write it. Say in the summary what it asked for.

The orchestrator hands a read-only child's **For the journal** list to the item's next writer brief
(research to implement, review or acceptance to fix). With no writer left for the item, record the
entries yourself from the repo's folder, with your own session's `--session` and `--agent` values;
if your session start printed none, they stay in the tracker entry.

## Decisions

Two records, split by reader. See `DECISIONS.md`, "In a Coherence repo".

## Staging and gates

- **Coherence's durable files are part of the item.** `*.spec.md`, `*.practice.md`, the lexicon,
  `coherence.config.json`, and under `.coherence/` the `journal`, `runs`, `work` and `hooks`
  folders: stage and commit them with the item's code. `.coherence/.gitignore` hides everything
  Coherence regenerates; never `git add -f` a file it ignores.
- **Gates and the acceptance check judge code.** They skip `.coherence/**` and read a changed
  `*.spec.md` as requirements the diff must meet, not as code to review. `/enhance-code`,
  `/test-coverage`, `/review-pr` and `/review-simplifications` carry this rule themselves.
- **Verify runs what the repo's `CLAUDE.md` lists.** Where it lists Coherence's checks
  (`coherence spec --check`, `coherence run`), they are part of Verify like any other command.
  Don't add them where it doesn't.

## CI

A Coherence check on the PR is CI like any other under step 11: a failing one goes to a fix
sub-agent whose brief carries the report's text. The report comment Coherence's workflow posts is
the workflow's, not the run's; the rule against commenting on PRs is unchanged.
