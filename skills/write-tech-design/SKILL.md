---
name: write-tech-design
description: Turn a PRD into a short technical design that settles the decisions implementation would otherwise make on its own — public shapes, which existing feature each part mirrors, what reuse brings along, and the contracts between stories. Use after write-prd and before write-user-stories for backend or cross-repo work, when a feature adds or changes a public type, factory, client method, endpoint, or exported function, or when asked for a tech design or design doc.
metadata:
  author: Bruno Zaninello
  version: "1.1.0"
---

# Write Tech Design

Turn a PRD into a short design doc that decides what would otherwise get decided mid-implementation,
by whoever happens to be writing the code. Output: `docs/YYYY_MM_DD_feature_name/tech-design.md`,
beside the PRD. `write-user-stories` and `story-loop` treat its Decided items as settled.

## Philosophy

1. **Short** — Half a page for a small change, a page or two when several components move. It
   records decisions; it links the PRD instead of restating it
2. **Precedent over invention** — Every part mirrors a sibling feature that already exists, cited
   with `file:line`. An option that mirrors nothing needs a stated reason
3. **Convention is what interfaces do** — What callers happen to do today is evidence, not
   convention. "Callers build a new client per request" is a habit; "`client.send(message)` takes
   request data as an argument" is the convention
4. **Reuse brings behavior along** — Reusing a type, builder, or factory also brings its filters,
   validation, defaults, and error handling. Name what comes along and whether each piece applies
5. **Simple means clear contracts** — The clearest contracts and the lowest total system complexity,
   not the fewest lines or files. A separate type for a different contract can be simpler than an
   optional parameter on an existing one. Design for the modes the PRD asks for; no extension points

## Workflow

### Step 1: Read the PRD and find the real decisions

Read the PRD and whatever sits above it (ticket, comments). List the decisions: choices where
reasonable engineers would diverge and the answer changes a public surface, user-visible behavior,
or which component owns what. Naming and file layout aren't decisions here unless they're public.
If there are none, say so and stop. The PRD goes straight to `write-user-stories`.

### Step 2: Research the sibling features

For each part, find the existing feature it mirrors, with `file:line`. Use the Explore agent for
anything beyond a couple of files. For each sibling, note the conventions its interfaces follow:

- where request data flows (constructor, method args, input DTO)
- object lifetimes (per request, per process, injected)
- which types are public or exported, and who imports them
- how the last new mode or variant was added: its own class, or a flag on an existing one

### Step 3: Name the contracts between parts

Wherever one part produces what another consumes (an RPC, a message, a table another service reads,
a package version another repo pins), write the contract down. Later stories get built against it,
often by someone who never sees the producer's PR.

- **Producer and consumer** — which part provides it, which part relies on it.
- **Shape** — the fields, and which are optional.
- **Semantics the consumer relies on** — errors it must tell apart, what happens on a stale or
  concurrent write, ordering, empty versus missing.
- **How it ships** — the release that contains it, and who pins what until then.

A consumer need the producer's shape can't meet (a two-tab save the API can't detect) is a decision
for Step 4, not a detail to leave to the stories.

### Step 4: Draft options

Two or three options per decision. Each one states:

- what it is, concretely enough to implement
- the precedent it mirrors (`file:line`)
- the behavior it brings along, including anything inherited by reuse, and whether each piece
  applies ("inherits the search filters: region applies, the user's saved preferences don't")
- its cost

Write your recommendation down separately, outside the options.

### Step 5: Adversarial review

Dispatch a fresh sub-agent (the `Agent` tool, `general-purpose`) with the code pointers and the
options, **not** your recommendation or your reasoning for it — the review only works blind. Brief
it to argue against each option: what breaks, what it inherits that doesn't apply, which convention
it breaks, what a caller in another repo would trip over. Also ask for any option you missed.
Read-only; no edits.

Fold the findings back in: fix an option, drop it, or add the cost to it. If the review sinks your
recommendation, change the recommendation.

### Step 6: Decide with the user

- **Public-surface choices are the user's.** A new or changed DTO, factory, client method, endpoint,
  or exported function, or anything another repo imports. Present the options with their costs and
  ask, even when one looks obvious. Don't record one as decided until the user picks.
- **Everything else gets a recommendation.** Record it as decided. The user can overrule it.

Ask the public-surface questions together in one `AskUserQuestion` call.

### Step 7: Write the doc

Create `docs/YYYY_MM_DD_feature_name/tech-design.md`, using the PRD's date and feature name:

```markdown
# Tech Design: [Feature Name]

> Source: `docs/YYYY_MM_DD_feature_name/prd.md`
> Generated: YYYY-MM-DD

## Decided

### D1 — [decision]
**Decided:** X, because Y. Mirrors `path/to/sibling.py:42`.
**Brings along:** [behavior it sets or inherits: "filtered by A and B, not by C"]
**Decided by:** user | recommendation
**Rejected:**
- [Option B] — one line on why
- [Option C] — one line on why

## Contracts

### C1 — [producer] → [consumer]: [what]
**Shape:** [fields; which are optional]
**Consumer relies on:** [errors it tells apart, stale or concurrent writes, ordering, empty vs missing]
**Ships in:** the release that contains [PR or story]; [who pins a dev build until then]

## Left open

### O1 — [choice]
**Constraints:** what any solution must meet. The implementer picks within them.
```

Omit "Left open" when nothing is, and "Contracts" when no part feeds another. Never write "A or B"
under Decided.

### Step 8: Review with the user

Present the draft and iterate until it's approved. Next step: `write-user-stories`, invoked via the
Skill tool, which reads this doc beside the PRD and cites its contracts as each slice's consumers.
