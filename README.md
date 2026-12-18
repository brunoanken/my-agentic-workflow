# my-agentic-workflow

My personal [Claude Code](https://claude.com/claude-code) setup: the skills I've written for my
own development workflow, plus the pointers needed to rebuild the environment on a new machine.

Everything in `skills/` is hand-written. Third-party skills and MCP servers aren't vendored —
they're listed under [Dependencies](#dependencies) with their upstream sources. These are shaped
around how I work (Postgres-heavy backends, React/React Native frontends, PR-driven flow), so take
what's useful and treat the rest as a starting point.

## Install

```bash
git clone https://github.com/<you>/my-agentic-workflow.git
cd my-agentic-workflow
./install.sh
```

This symlinks each directory in `skills/` into `~/.claude/skills/`, so the repo stays the source of
truth — edit a skill in either location and it's the same file, captured by `git` instead of lost
on the next laptop. Then install the [dependencies](#dependencies) the skills you use require.

`global/` holds always-on instructions that apply to every session, not just when a skill loads.
Import each one from `~/.claude/CLAUDE.md`, using the path to your clone:

```
@~/Development/my-agentic-workflow/global/COMMENTS.md
```

| File | What it does |
|---|---|
| `COMMENTS.md` | Comment the why, never the what; small comments next to the code over big header blocks. |

## The skills

They're built to chain:

```
write-prd  →  write-tech-design  →  write-user-stories  →  story-loop
              (backend / cross-repo)                           │
                    per story: test-coverage → enhance-code → review-simplifications
                               → review-postgres-schema (if schema touched)
                               → verify-acceptance → create-pr → review-pr
```

`story-loop` orchestrates the quality gates itself, so running it invokes most of the others. Each
also stands alone — `/enhance-code` on a staged diff is useful without the surrounding machinery.

`review-accessibility` isn't a step of its own in that chain — it runs at both ends of every UI
story instead. Up front, `write-user-stories` (or `story-loop`'s research step, for sources without
stories) uses it to turn the story into testable a11y acceptance criteria. Afterwards,
`enhance-code` and `review-pr` call it as a lens on the diff.

### Planning

| Skill | What it does |
|---|---|
| `write-prd` | Feature idea → PRD: the why, what, and scope, before any code. |
| `write-tech-design` | PRD → a short design doc for backend or cross-repo work: the sibling feature each part mirrors, 2–3 options per decision, a blind adversarial review, and the user's call on anything public. |
| `write-user-stories` | PRD (plus tech design, if any) → sequenced, implementation-ready stories with test specs, each classified UI or backend. Every acceptance criterion names where it's observed, its starting state and the exact result, so `story-loop` can check it against the running app. For work across several PRs or repos, also a delivery plan (slices, repos, bases, dependencies, merge order) that `story-loop` runs from. |
| `database-change-modeler` | Models Postgres schema changes, migrations, and indexes as a design exercise — tradeoffs, not implementation. |

### Implementation

| Skill | What it does |
|---|---|
| `story-loop` | The big one. Autonomous loop over a work source (lane plan, stories doc, PRD, Linear issue, PR findings): pre-flight → research → implement → quality gates → acceptance check against the running app → commit → PR → self-review → green CI, per item, via sub-agents. Publishes merge readiness, decisions and open questions to the tracker issue, and ends a lane with a cross-PR check and a merge runbook. |

### Quality gates

| Skill | What it does |
|---|---|
| `test-coverage` | Writes tests for staged changes and audits assertion quality — exact values over vague checks, identity over count, state over status. Runs each new test against the code without the change to show it can fail, and reports existing tests the diff deleted, skipped or loosened. |
| `enhance-code` | Scans staged code for correctness, safety, security, performance, and over-engineering. Treats *removal* as a first-class fix. |
| `review-simplifications` | Simplification only, no bug-hunting: applies no-tradeoff cleanups directly, presents structural alternatives (data structures, state handling, module boundaries) as options instead of picking one. Skips DB schema/migrations/queries — that's `review-postgres-schema`'s job. |
| `review-postgres-schema` | Reviews staged migrations and queries, delegating to `design-postgres-tables` and Supabase guidance for authority. |
| `review-accessibility` | Web a11y (WCAG 2.2 AA) at both ends of a UI story: derives testable acceptance criteria before implementation, reviews and fixes the diff after. Prefers native elements and the repo's own primitives over added ARIA. Delegates WCAG guidance to `accessibility`. Web only. |
| `review-pr` | Multi-lens PR review against the linked ticket, separating blocking from non-blocking findings. Adds an attack lens on risky or large diffs; a bug finding needs a concrete trigger and a path that reaches it. |
| `verify-acceptance` | Proves a change works by running it: checks each acceptance criterion against the running app (browser, real requests, commands) and returns a status per criterion with evidence it captured itself. Never edits code. A non-interactive loop mode lets `story-loop` call it. |

### Shipping

| Skill | What it does |
|---|---|
| `create-pr` | Drafts PRs with succinct, thoughtful descriptions. Two modes: Linear-backed, or personal. A non-interactive loop mode lets `story-loop` call it. |
| `record-demo-video` | Records a stakeholder-facing video walkthrough of the user-facing changes on a branch. |

## Dependencies

None of these are bundled. Install what the skills you actually use require.

### MCP servers

| Server | Required by | Where to get it |
|---|---|---|
| **Tidewave** | `record-demo-video`; `review-postgres-schema` *(optional — falls back to static analysis)*; `verify-acceptance` *(optional — a browser driver, and reads server-side state)* | <https://tidewave.ai> |
| **Linear** | `create-pr`, `story-loop`, `review-pr` | <https://mcp.linear.app/sse> |
| **Chrome DevTools** | `review-accessibility` *(optional — adds a Lighthouse audit and accessibility-tree snapshot when a dev server is already running; falls back to static review)*; `verify-acceptance` *(optional — a browser driver)* | <https://github.com/ChromeDevTools/chrome-devtools-mcp> |

`verify-acceptance` (and so `story-loop`'s acceptance check) needs **one** browser driver to check
UI criteria: Tidewave, Chrome DevTools, or the `agent-browser` CLI below. With none, UI criteria
come back `blocked` instead of verified, and the PR carries them as a gate. API, job and migration
criteria need no driver.

Where a skill mentions an issue tracker generically (`review-pr`, `create-pr`, `story-loop`), any equivalent MCP
or CLI works — Jira, GitHub issues, `gh`. Linear is just what I use.

### Third-party skills

Install these **globally** with `-g -a claude-code`. Without `-g`, the `skills` CLI installs into the
current project — run from this repo's checkout, that vendors third-party skills into this repo,
which is exactly what it's set up to avoid. With `-g`, the CLI writes each skill to
`~/.agents/skills/` and symlinks it into `~/.claude/skills/`.

Hard dependencies:

**Postgres reference skills** — [timescale/pg-aiguide](https://github.com/timescale/pg-aiguide),
`skills/`. Required by `database-change-modeler` and `review-postgres-schema`;
`design-postgres-tables` is the one both skills lean on. `database-change-modeler` also
uses `postgres-database-migration` for anything touching a populated table, and reaches for
`design-postgis-tables`, `pgvector-semantic-search`, and `postgres-hybrid-text-search` when a change
calls for them.

The Tiger MCP server serves this same content through its `view_skill` tool — don't install that
server just to read it. These are plain Apache-2.0 markdown files in a public repo, so installing
them directly skips the server, the Tiger Cloud account, and a network round-trip per reference
file, while staying pinned to the same upstream.

```bash
npx skills add timescale/pg-aiguide -g -a claude-code
```

That prompts for which skills to install; `--skill design-postgres-tables` installs a single one
non-interactively. Take only the five named above. Leave pg-aiguide's TimescaleDB skills
(`setup-timescaledb-hypertables`, `find-hypertable-candidates`,
`migrate-postgres-tables-to-hypertables`) alone — hypertables are a Tiger product feature, not
stock Postgres. Skip its `postgres` index skill too: it's a router, and one of its sections points
at a third-party managed-database product.

**`supabase-postgres-best-practices`** — <https://github.com/supabase/agent-skills>,
`skills/postgres-best-practices/`. Required by `review-postgres-schema`.

**`accessibility`** — [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills),
`skills/accessibility/`. Required by `review-accessibility`, which makes it a dependency of
`write-user-stories`, `story-loop`, `enhance-code`, and `review-pr` for any UI work. WCAG 2.2 AA,
MIT. Without it, `review-accessibility` falls back to its own WCAG knowledge and says so.

```bash
npx skills add addyosmani/web-quality-skills --skill accessibility -g -a claude-code
```

Take only `accessibility`. The repo's other skills (performance, SEO, Core Web Vitals) aren't used
here.

**`vercel-react-best-practices`** — [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills),
`skills/react-best-practices/`. Required by `enhance-code`, which must invoke it before analyzing
any diff containing JSX/TSX — and so by `story-loop` and `review-pr` for React work.

```bash
npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices -g -a claude-code
```

The rest of what I keep installed, for reference — no skill here needs them:

| Source | Skills |
|---|---|
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `vercel-react-native-skills` (`skills/react-native-skills/`), `web-design-guidelines` |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | `find-skills` |
| [tigrisdata/skills](https://github.com/tigrisdata/skills) | `conventional-commits`, `tigris-bucket-management`, `tigris-object-operations`, `tigris-snapshots-forking` |
| [anthropics/skills](https://github.com/anthropics/skills) | `frontend-design` |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `ui-ux-pro-max` |
| [saadeghi/daisyui](https://github.com/saadeghi/daisyui) | `daisyui` (`skills/daisyui/`) |
| [resend/resend-skills](https://github.com/resend/resend-skills) | `resend` |

### CLI tools

- `git`
- [`gh`](https://cli.github.com) — required by `create-pr` and `review-pr`
- [`agent-browser`](https://github.com/vercel-labs/agent-browser) — optional, for
  `verify-acceptance`: the browser driver for repos that run neither Tidewave nor the Chrome
  DevTools MCP server. Install per its README.
- `bb` — optional, for `story-loop`. It's on `PATH` inside [bb](https://getbb.app) threads. When
  `story-loop` runs in a bb thread, it dispatches its sub-agents as bb child threads nested under
  the orchestrator thread. Without bb, it uses Claude Code's `Agent` tool.
- `coherence` ([`@posthog/coherence`](https://github.com/PostHog/coherence)) — optional, for
  `story-loop`. It's a dev dependency of each repo that adopted it, never installed globally. In
  such a repo, `story-loop` follows its `COHERENCE.md`, and `enhance-code`, `test-coverage`,
  `review-pr` and `review-simplifications` skip Coherence's records. Without it, nothing changes.

### bb plugins

**Story Loop** (plugin id `story-loop`, adds `bb loop`) — optional, for `story-loop`. Inside bb, the
skill reports each run's items, phase rounds, PRs and decisions to the plugin's board. Without it,
the skill skips reporting; `progress.md` and the tracker updates are unaffected. It's my own plugin,
installed from a local checkout with `bb plugin install <path>`.

**Push notifications** (plugin id `push-notifications`, adds `bb push-notifications`, ships with bb) —
optional, for `story-loop`. The skill uses it to tell you when pre-flight parks an item or a
question needs your decision. Without it, those still land in the tracker issue's "Needs your
decision" list.

## Changelog

[`CHANGELOG.md`](CHANGELOG.md) records what's changed here — skills added, behaviour changed, and
skills retired along with why they're gone.

## License

MIT
