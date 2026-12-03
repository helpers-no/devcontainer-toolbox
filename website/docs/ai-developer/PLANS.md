---
mdx:
  format: md
---

# Implementation Plans

What a plan and an investigation contain, how their state is kept, and every `urb plan` command.

**Related:** [WORKFLOW.md](WORKFLOW.md) — the flow from idea to change, and the rules in half a page

---

## The idea in four lines

- **A plan's state is data, not a sentence.** It is the front matter at the top of the file: a few fields a program reads.
- **Only commands change it.** `urb plan start`, `tick`, `close` and `park` write the status, the dates and the folder in one step. Nobody moves a file or edits a status by hand.
- **The repository owns its rules.** They are in `plan-rules.yaml` in the plans folder, not in the tool. Changing a rule is editing that file.
- **Something notices.** `urb plan check` reports what is out of place, and it runs by itself at the moments a mistake is made.

---

## Folder structure

```
plans/
├── plan-rules.yaml   # this repository's rules: kinds, statuses, moves, limits, closing checklist
├── backlog/          # waiting: investigations, and plans not yet started
│   └── 1PRIORITY.md  # what to look at next, across the investigations
├── active/           # plans being worked on now (one or two at a time)
└── completed/        # done, kept for reference
```

### The two lifecycles

```
PLAN-*.md:        backlog/ → active/ → completed/
                               │
                               └─ parked or blocked, with the reason, when work stops

INVESTIGATE-*.md: backlog/ ─────────────────────► completed/
                     │
                     └─ one or more PLAN-*.md are made from it, each on its own loop
```

**A plan is worked on only in `active/`.** A plan may wait in `backlog/` until its turn, but it does not just stay there: a plan nobody will pick up is closed, parked with the reason, or turned back into an investigation.

**An investigation stays in `backlog/` for its whole life**, also while the plans made from it are being built. It is never in `active/`: the live thing is the plan carrying out the recommendation. It moves to `completed/` once every plan made from it has shipped, or, when no plan will be written, with the reason. `urb plan close` refuses to move it earlier and names the plans still open.

---

## The commands

Run them at the top of the repository. `<name>` is the file's name without its prefix and `.md`, or the start of it.

### Reading

| Command | What it says |
|---------|--------------|
| `urb plan list` | What is in flight, what is waiting, and how many are completed. `--all` names the completed ones; `--json` for a program |
| `urb plan check` | What is out of place, as facts about named files. It reports and never stops anything |

### Changing state

| Command | What it does |
|---------|--------------|
| `urb plan new plan "<title>"` | A plan in `backlog/` with its front matter and the sections to fill in |
| `urb plan new investigation "<the question>"` | The same, for an investigation |
| `urb plan new plan --from <task>` | A plan from a task: takes the task's title when you give none, and names the task in `work_items` |
| `urb plan start <name>` | `backlog/` → `active/`, status `active`, the start date. Also starts a parked or blocked plan again |
| `urb plan tick <name> <number>` | Ticks the box with that number, for example `1.2` |
| `urb plan close <name> --reason "<how it ended>"` | → `completed/`, with the date. Names every box still open and shows the closing checklist |
| `urb plan park <name> --reason "<why>"` | Set aside: status `parked`, back in `backlog/` |
| `urb plan park <name> --as blocked --reason "<what it waits for>"` | Waiting on something; stays where it is |
| `urb plan park <name> --as superseded --reason "<by what>"` | Overtaken: → `completed/` |
| `urb plan park <name> --as investigation --reason "<what was learned>"` | The plan becomes an investigation again, in `backlog/` |

Every one of them takes `--dry-run`, which prints what it would do and changes nothing.

**What a move does besides the status.** It moves the file with `git mv`, writes the date, repairs every link inside the moved file and every link to it from other Markdown files, and leaves one line on each task named in the plan's `work_items`, so that whoever reads the task sees that work has begun, ended or stopped.

**A move the rules do not allow is refused**, with the reason and what to do instead. Open boxes at close are different: they are named as a warning, and the plan closes.

---

## Front matter: where the state lives

`urb plan new` writes it; the commands keep it. It is YAML between two `---` lines at the very top of the file.

```markdown
---
schema: urb-plan/1
kind: plan
ref: fix-mobile-nav
status: active
owner: <agent>
created: 2026-12-03
started: 2026-12-04
investigation: INVESTIGATE-navigation.md
work_items: [1234]
---

# Fix the navigation on mobile

One-line purpose abstract: what this plan delivers (not its status). Plain prose, no links.
```

| Field | Meaning | Who writes it |
|-------|---------|---------------|
| `schema` | `urb-plan/1`: this file is kept by the commands | the commands |
| `kind` | `plan` or `investigation`, or a kind the rule file adds | the commands |
| `ref` | The file's name without prefix and `.md`; what you type as `<name>` | the commands |
| `status` | One of the rule file's statuses | **only the commands** |
| `owner` | The agent or person whose plan it is | the commands; you may change it |
| `created`, `started`, `completed` | Dates | the commands |
| `investigation` | The investigation this plan was made from | you |
| `work_items` | The task numbers this plan is the work for | `new --from`; you may add to it |
| `depends_on` | Plans that must be completed first | you |
| `not_before` | A day before which the plan is not expected to move, so it is not reported as quiet | you |

**The rule about editing by hand is narrow: never `status`, never the dates, never the folder.** The fields marked "you" are yours to write.

**Other fields stay.** A documentation site's own front matter (`title`, `sidebar_label`, `mdx`) and any field of your own are kept byte for byte beside these. The fields are named `ref` and not `id`, and there is no `title`, because a documentation site gives those two names a meaning of its own.

**There is no `## Status` line in the text and no "read and follow" blockquote.** A status in two places drifts apart, and `urb plan check` reports a file that has both.

---

## The rule file: `plan-rules.yaml`

`urb plan init` writes it once, from built-in defaults. From then on it is this repository's, and the tool never overwrites it. It holds:

| Section | What it decides |
|---------|-----------------|
| `kinds` | The file prefixes and whether a kind has steps. Built in: `plan` (`PLAN-`) and `investigation` (`INVESTIGATE-`) |
| `statuses` | Each status, the folder it belongs in, and older spellings still read from old files |
| `moves` | Which status may follow which |
| `quiet_after_days` | How long a plan in `active/` may go with no commit before it is reported as quiet (30) |
| `exempt_changes` | Kinds of change that need no plan, such as a version pin made by a script |
| `closing_checklist` | What `urb plan close` shows before a plan leaves |

The built-in statuses:

| Status | Meaning | Folder |
|--------|---------|--------|
| `backlog` | Waiting to start | `backlog/` |
| `active` | Being worked on | `active/` |
| `blocked` | Waiting on something else | where it is |
| `parked` | Set aside, may come back | `backlog/` |
| `completed` | Done | `completed/` |
| `superseded` | Overtaken by other work | `completed/` |

A repository that needs another status, another kind, a longer limit or its own checklist edits the file. Nothing in the tool has to change.

---

## What the check reports

`urb plan check` reads every plan and investigation and says, about named files:

- **Mistakes, a move made wrongly:** a status that disagrees with the folder; a status the rule file does not have; a status both in the front matter and in the text; an investigation moved to `completed/` while a plan made from it is open; a plan with ticked boxes still in `backlog/`.
- **Omissions, a move not made:** a plan in `active/` whose every box is ticked; a plan in `active/` with no commit for longer than the limit.
- **Notes:** a box number used twice; the priority page older than the newest change.

It reports. It never refuses a commit and never stops a command.

**Files closed before the commands are history.** A file in `completed/` that no command ever gave front matter is not checked and never rewritten.

### It runs without being asked

| When | What happens |
|------|--------------|
| A task is set `working` and no plan in `active/` names it | `urb update` prints one line saying so, with the command that makes a plan. `URB_PLAN_NOTICE=0` turns it off |
| An agent has just written or edited a plan file | The check runs on that file, and anything out of place is handed back to the agent at once |
| A plan's task has not moved for a month | The fleet's driver reports it to the operator. Only plans that name a task in `work_items` can be seen there |

---

## File types

### INVESTIGATE-*.md

For work that **needs research first**. The problem exists but the solution is unclear.

**This is the most important part of the workflow.** Spend most of the time here. A thorough investigation leads to a good plan, which leads to clean implementation. A rushed investigation leads to rework.

**When to make one:**
- Complex work where options need evaluation
- A bug with an unknown root cause
- A feature requiring design decisions or architectural choices
- The choice of a tool or library

**Naming:** `urb plan new investigation "<the question>"` makes `INVESTIGATE-<topic>.md` from the title.

**Cluster naming:** `INVESTIGATE-<id><nn>-<topic>.md` — when several investigations belong to one programme, they share a short cluster id plus a two-digit number: `INVESTIGATE-api01-the-plan.md`, `INVESTIGATE-api02-taxonomy.md`. The id groups the family in every file listing and gives each member a short stable handle ("api07"). Numbers are allocated in creation order, are **identity not sequence**, and are **never reused or renumbered**.

**What makes a good investigation:**

- **Research best practices** — use web search to find how others have solved similar problems, what patterns exist, what pitfalls to avoid
- **Find tools and libraries** — and verify they are actively maintained, recently updated, and have healthy community adoption. AI knowledge has a cutoff date and can recommend abandoned projects.
- **Analyse options** — document the pros and cons of each approach with clear reasoning
- **Check for gaps** — after drafting, ask "are there gaps?" or "what could go wrong?"
- **Verify findings** — AI can hallucinate tools, libraries, or best practices that do not exist. Ask it to verify against current sources.
- **Iterate** — investigations improve through several rounds of questions. The first draft is rarely complete.

The investigation is a **living document**: it captures decisions, rejected options, and the reasoning behind choices. When someone asks "why did we do it this way?" months later, the investigation has the answer.

**After the investigation:** make one or more plans with the chosen approach, each with `investigation:` in its front matter naming this file. Or close it with the reason, when the answer is that nothing should be built.

### PLAN-*.md

For work that is **ready to implement**. The scope is clear, the approach is known.

**When to make one:**
- Any change to files, also a small one
- A bug fix with a known solution
- A feature with clear requirements
- Work scoped by a completed investigation

**Naming:**

| Format | Use | Example |
|--------|-----|---------|
| `PLAN-<short-name>.md` | A standalone plan | `PLAN-fix-mobile-nav.md` |
| `PLAN-<nnn>-<short-name>.md` | One of an ordered sequence | `PLAN-001-data-migration.md` |

#### Ordered plans (PLAN-nnn-*)

When an investigation produces several plans that must be carried out in order, three-digit numbers show the sequence, and `depends_on` in the front matter states it:

```
PLAN-001-data-migration.md        # first
PLAN-002-schema-update.md         # depends_on: [PLAN-001-data-migration.md]
PLAN-003-ui-components.md         # depends_on: [PLAN-002-schema-update.md]
```

Use the numbers when there are three or more related plans with a real order. Do not use them for a standalone fix or for plans that can be done in any order.

### Splitting an investigation into several plans

When an investigation covers a large initiative, make separate plans, not one large one. Each should be completable and useful by itself.

1. **Group by dependency and risk** — phases that need different prerequisites are separate plans
2. **Group by completeness** — each plan delivers something useful alone
3. **Keep optional work separate** — do not mix required work with nice-to-haves

---

## What a plan contains

`urb plan new` writes the front matter, the title and the empty sections. You fill them in.

### 1. Title and one-line abstract (required)

```markdown
# Plan Title

One-line purpose abstract: what this plan delivers (not its status). Plain prose, no links.
```

**The abstract is the first prose line after the title.** Index pages and documentation sites take a file's summary from it. Describe the plan's purpose; it should add something the title does not say. An investigation's abstract describes the question it explores.

### 2. The problem (required)

What is wrong or what is needed. Be specific.

### 3. Phases with numbered tasks (required)

Break the work into phases. Each task is a box with a number, and each phase ends with a validation.

```markdown
## Phase 1: Setup

### Tasks

- [ ] 1.1 Create the config file
- [ ] 1.2 Add validation rules
- [ ] 1.3 Test with sample data

### Validation

User confirms phase is complete.

---

## Phase 2: Implementation

### Tasks

- [ ] 2.1 Update the main component
- [ ] 2.2 Add error handling
- [ ] 2.3 Write tests

### Validation

User confirms implementation works correctly.
```

**The number is how a box is addressed:** `urb plan tick <name> 2.1`. A number is used once in a file. A task that was overtaken is struck through, not deleted, so the record stays: `- [ ] ~~2.3 Write tests~~ — covered by 2.2`.

### 4. Acceptance criteria (required)

```markdown
## Acceptance Criteria

- [ ] Feature works correctly
- [ ] No regressions
- [ ] Documentation updated
```

### 5. Implementation notes (optional)

Technical details, gotchas, code patterns to follow.

### 6. Files to modify (optional but helpful)

```markdown
## Files to Modify

- `path/to/file.ext`
- `path/to/other.ext`
```

### What an investigation contains

```markdown
# Investigate: [Topic]

One line: the question this investigation answers.

## Questions to answer

- **[Q1]** [Question]
- **[Q2]** [Question]

## What is true today

[What exists now, checked, not assumed]

## Options

### Option A: [Name]

**For:**
-

**Against:**
-

### Option B: [Name]

## Recommendation

[What we do, and why]
```

---

## Keeping a plan true while you work

**The plan file is the record of where the work stands.** If a session is interrupted or its context is lost, the plan shows exactly where to pick up.

- **Tick each task when it is done, not at the end:** `urb plan tick <name> 2.1`.
- **Write down what you found.** When the work showed something the plan did not expect, or you did a step differently, say so under that step. A plan that reads as if everything went as drafted is hiding what the next reader needs.
- **When blocked, say so in the state:** `urb plan park <name> --as blocked --reason "<what it waits for>"`.
- **When done, check and close:** `urb plan check`, then `urb plan close <name> --reason "<how it ended>"`.

---

## Validation

Every phase ends with validation. The simplest form is asking the user to confirm.

### Default: user confirmation

The AI asks: "Phase 1 complete. Does this look good to continue?"

```markdown
### Validation

User confirms phase is complete.
```

### Optional: an automated check

When a command can verify the work, include it:

```markdown
### Validation

\`\`\`bash
# Command that verifies the work
some-check-command
\`\`\`

User confirms output is correct.
```

Do not force automated validation where it is impractical. User confirmation is valid and often the best approach.

---

## Decision-point IDs (`[Q<N>]`)

Investigation files accumulate many numbered lists: questions to answer, options within sections, open questions, decisions made. Without a stable way to refer to them, "I agree with 1" is ambiguous because "1" exists in many places. This convention gives every decision-point in a document a short, unique ID.

### The rule

Every **decision-point** in an investigation or plan gets a stable ID of the form `[Q<N>]`.

A decision-point is anything the reader might say yes or no to, or pick between options for:

- Topics in **"Questions to answer"**
- **Options** discussed within a section
- **Rejected alternatives** (so they can be revisited)
- Items in **"Open questions"**
- **Decisions** made during planning
- The **plans** proposed in a recommendation

Pure narrative, code examples, and tables that are not options do not need IDs.

### Format

- `**[Q3]**` at the **start** of each decision-point: bold and in brackets so it stands out from prose.
- **Sequential and unique in the document.** Allocate in document order.
- **Never reused.** When a question is resolved, its `[Q<N>]` keeps its number and travels with it.
- **Sub-options** use letter suffixes: `Q11a` or `Q11b` for "pick A or B" within Q11.

### Example

```markdown
The right answer is both:

1. **[Q11]** Store the value exactly as the source gives it — no conversion on the way in.
2. **[Q12]** Add a derived column beside it — never overwrite the original.
3. **[Q13]** Document the unit on the column — the reader should not have to guess.

Rejected alternatives:
- **[Q14]** Convert on the way in — loses the source's own number.
- **[Q15]** Leave the unit undocumented — every reader guesses differently.
```

In open questions:

```markdown
1. **[Q70]** Does the upstream API require a key for live polls?
2. ~~**[Q71]**~~ Should the vocabulary be ~22 or ~40 entries? **Resolved** → 22, see Appendix A.
3. **[Q72]** Where do the first rows come from?
```

### How to give feedback

The reader can write:

- *"Q11 yes, Q14 also worth keeping in the rejected list, Q70 = no key needed for v1"*
- *"Q11a not Q11b"*
- *"Q33 looks wrong because…"*

No ambiguity, even in long files with many parallel numberings.

### Allocating IDs

For a new investigation: number in document order as you write. For an existing one: walk through in document order and assign Q1, Q2, …

If you insert a new decision-point mid-document later, give it the next free number. Do not renumber: stable references matter more than visual order.

---

## Best practices

1. **Investigate first** — understand the problem before planning the solution
2. **One active plan at a time** — finish before starting another
3. **Small phases** — easier to validate and to recover from errors
4. **Specific tasks** — "Update the config in file.ext", not "Fix the thing"
5. **Tick as you go** — the plan is the record of where the work stands
6. **Close what you stop** — a plan nobody is working on is parked or closed, with the reason
7. **Keep completed plans** — they are the record of what was done and why
8. **Ask for a gap analysis** — "Are there gaps in this plan?" catches problems early

## Keeping the documentation in step

When a plan changes behaviour that this repository documents, **the documentation update is a step of the relevant phase, not a later plan**.

- A plan changes how a tool is configured → the page that documents that configuration changes in the same phase.
- A plan adds a step to a documented workflow → that page gets the step in the same pull request.
- A plan changes a check or gate → the page that describes the check says the new behaviour.

Put the documentation in **Files to Modify** and as a numbered task in the phase. The reviewer flags a pull request that ships a behaviour change without it.

## Keeping `backlog/1PRIORITY.md` current

`plans/backlog/1PRIORITY.md` is the priority view across the open investigations: what to look at next, what waits on something, and what is still only an idea. It is a triage tool, not a roadmap.

**It does not say what is in flight or how far a plan has got.** `urb plan list` says that, from the files. Keep state words out of the priority page, so that it cannot disagree with them.

Update it when:

- A new investigation is added to `backlog/` → place it in the right tier.
- An investigation moves to `completed/` → remove its row, and promote what was waiting on it.
- A plan made from an investigation ships → re-rank the investigation if that changes its priority.
- An idea becomes concrete enough to investigate → promote it, with a short reason.

---

## Taking the commands on

A repository takes the commands on once. The middle step changes nothing.

```
urb plan init                # writes plan-rules.yaml from the built-in defaults
urb plan adopt               # a dry run: what it would do to every live file
urb plan adopt --yes         # does it
urb plan check               # should say: nothing is out of place
```

**Read the dry run before the last step.** It says three things:

1. **Each file it would adopt**, with the status it read and from where. Front matter is added beside whatever the file has; the old status line is removed, and what it said besides the status is kept as a note.
2. **Each file it will not place, and why.** A file with no status, a status the rule file does not have, or a status that disagrees with its folder needs a person's word. The dry run names the one command for each case:

   | The file really is | Command |
   |--------------------|---------|
   | waiting | `urb plan adopt <name> --as backlog` |
   | in flight (a plan) | `urb plan start <name>` |
   | finished | `urb plan close <name> --reason "<why>"` |
   | set aside | `urb plan park <name> --reason "<why>"` |

3. **Scripts that may read a plan file's first line.** With front matter the first line is `---`. A script that builds an index from line 1 then goes wrong without an error. Change it to read the first `# ` heading before adopting.

Nothing in `completed/` is touched. A documentation site that publishes the folder accepts front matter it does not know.

---

## A repository that has not taken the commands on

Until a repository has a `plan-rules.yaml`, a plan says its state in its text and is moved by hand. This is the older form; it is described here so that such files can be read, and it is what `urb plan adopt` converts.

```markdown
# Plan Title

One-line purpose abstract.

> **IMPLEMENTATION RULES:** Before implementing this plan, read and follow:
> - `WORKFLOW.md` - The implementation process
> - `PLANS.md` - Plan structure and best practices

## Status: Backlog | Active | Blocked | Completed

**Goal**: One sentence describing what this achieves.

**Last Updated**: YYYY-MM-DD
```

By hand, the moves are: change the `## Status` line, add `**Completed**: YYYY-MM-DD` at the end, move the file to the folder that matches, and repair every link to it. `urb plan list` and `urb plan check` already work on such a repository and change nothing in it, so they are the way to see how far the hand-kept state has drifted.

Every rule in [WORKFLOW.md](WORKFLOW.md) applies in this form too. Only the means differ.
