---
mdx:
  format: md
---

# Plans and investigations

What a plan and an investigation contain, how their state is kept, and the `urb plan` commands. [URB-WORKFLOW.md](URB-WORKFLOW.md) has the flow and the nine rules; read that first.

## The idea in four lines

- **A plan's state is data, not a sentence.** It is the front matter at the top of the file.
- **Only commands change it.** Nobody moves a file or edits a status by hand.
- **The repository owns its rules.** They are in `plan-rules.yaml` in the plans folder, not in the tool.
- **Something notices.** `urb plan check` reports what is out of place, and it runs by itself at the moments a mistake is made.

## The folders, and the two kinds of file

```
plans/
├── plan-rules.yaml   this repository's rules
├── backlog/          waiting: every investigation, and plans not yet started
├── active/           plans being worked on
└── completed/        done, kept for reference
```

| | `PLAN-*.md` | `INVESTIGATE-*.md` |
|---|---|---|
| For | work whose answer is known | work whose answer is not known yet |
| Lives in | `backlog/`, then `active/`, then `completed/` | `backlog/` for its whole life, then `completed/` |
| Is worked on in | `active/` only | `backlog/`; it is never in `active/` |
| Ends | when it is closed, parked or overtaken | when every plan made from it has shipped, or with the reason when none will be written |

- **A plan does not just stay in `backlog/`.** A plan nobody will pick up is closed, parked with the reason, or turned back into an investigation.
- **`urb plan close` refuses to close an investigation** while a plan made from it is open, and names the plans.
- **A helper's report** is `NOTES-<topic>.md` beside the investigation that links to it.
- **Several plans from one investigation**, each useful by itself. When they have a real order, number them (`PLAN-001-…`, `PLAN-002-…`) and state the order in `depends_on`.

## The commands

Run them at the top of the repository. `<name>` is the file's name without its prefix and `.md`, or the start of it. Each takes `--dry-run`. `urb plan --help` has the rest.

| Command | What it does |
|---|---|
| `urb plan list` | what is in flight, what waits, how many are completed. `--summary` adds a line about each |
| `urb plan check` | what is out of place, as facts about named files. It reports and never stops anything |
| `urb plan new plan "<title>"` | a plan in `backlog/`, with its front matter and the sections to fill in |
| `urb plan new plan --from <task>` | the same from a task: takes its title, and names the task in the plan |
| `urb plan new plan "<title>" --investigation <name>` | a plan from an investigation; says so, once, when the investigation is not checked |
| `urb plan new investigation "<the question>"` | an investigation in `backlog/`, as notes |
| `urb plan stage <name> <stage>` | how far an investigation has come: `notes`, `rewritten`, `checked`. On the person's word |
| `urb plan start <name>` | to `active/`. Also starts a parked or blocked plan again |
| `urb plan tick <name> <number>` | ticks the box with that number, for example `1.2` |
| `urb plan link <name> <task>` | names a task as work this plan is for |
| `urb plan close <name> --reason "<how it ended>"` | to `completed/`. Names every box still open and shows the closing checklist |
| `urb plan park <name> --reason "<why>"` | set aside, back in `backlog/`. `--as blocked` waits where it is; `--as superseded` goes to `completed/`; `--as investigation` makes it an investigation again |

- **A move also** moves the file with `git mv`, writes the date, repairs every link to the file, and leaves a line on each task the plan names.
- **A move the rules do not allow is refused**, with what to do instead. Open boxes at close are only named; the plan closes.

## Front matter: where the state is

`urb plan new` writes it and the commands keep it.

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

One line: what this plan delivers. Plain prose, no links.
```

- **Never edit by hand:** `status`, the dates, `stage`, and the folder the file is in.
- **Yours to write:** `owner`, `investigation`, `depends_on` (plans that must be completed first), and `not_before` (a day before which the plan is not expected to move, so that it is not reported as quiet).
- **Other fields stay as they are**, such as a documentation site's own.
- **No status in the text.** A status in two places drifts apart, and the check reports a file that has both.
- **The first prose line after the title is the abstract.** `urb plan list --summary` prints it. It says what the plan delivers, or what the investigation asks.

## The rule file

`urb plan init` writes `plan-rules.yaml` once. From then on it is the repository's, and the tool never overwrites it. It holds the kinds of file, the statuses and their folders, which status may follow which, how many days a plan in `active/` may go without a commit before it is reported as quiet (30), the kinds of change that need no plan, and the checklist `urb plan close` shows. A repository that needs another status or its own checklist edits the file.

## What the check reports

- **A move made wrongly:** a status that disagrees with the folder, or that the rule file does not have; a status both in the front matter and in the text; an investigation in `completed/` while a plan made from it is open; a plan with ticked boxes still in `backlog/`.
- **A move not made:** a plan in `active/` with every box ticked, or with no commit for longer than the limit.
- **A note:** a box number used twice.

A file in `completed/` from before the commands is history: not checked, never rewritten.

**It runs without being asked:**

| When | What happens |
|---|---|
| A task is set `working` and no plan in `active/` names it | `urb update` says so in one line |
| An agent has just edited a plan file | the check runs on that file and hands back what is out of place |
| A plan's task has not moved for a month | the operator is told |

## What a plan contains

`urb plan new` writes the sections; you fill them in: the problem, the phases, the acceptance criteria.

```markdown
## Phase 1: Setup

- [ ] 1.1 Create the config file
- [ ] 1.2 Add the validation rules
- [ ] ~~1.3 Write tests~~ covered by 1.2
```

- **Each task is a box with a number, used once in the file.** The number is how the box is ticked.
- **A task that was overtaken is struck through, not deleted.**
- **A task says one specific thing:** "update the config in this file", not "fix it".
- **Small phases.** After each the agent says what was done and goes on. It stops only for an open question, as [URB-WORKFLOW.md](URB-WORKFLOW.md) says.
- **When a plan changes behaviour that a page describes, changing that page is a numbered task in the same phase**, not a later plan.

## An investigation goes through three stages

It is not written once to a template. It starts as a pile and arrives at a document. **The stage is the person's call**; the agent may suggest that the time has come.

| Stage | What the person does | What the agent does |
|---|---|---|
| **Notes** | says what the subject is and keeps adding; decides when there is enough | adds each thing as it comes, with the date and how it is known. Does not tidy: tidying early loses findings |
| **Rewritten** | asks for the rewrite, reads it and revises | turns the notes into one ordered document. Nothing found is dropped |
| **Checked** | asks for the check, often more than once; answers the questions it raises; says when a second agent should check too | reads the document as a critic and writes the result into the file |
| *then a plan* | asks for a plan | drafts it, and says so if the investigation is not yet checked |

- **The stage is not the status.** The status says where the file is; the stage says how far it has come. `urb plan list` shows the stage in brackets.
- **Anything added to a checked investigation puts it back to rewritten**, until it is checked again.

### Rules that hold at every stage

- **One subject.** When a second appears, the agent says so, and splits the file when the person says yes.
- **Each fact says how it is known:** run, counted, read in the code, told by whom, or assumed.
- **A wrong finding stays in the file**, marked as withdrawn with the date, and the right one beside it.
- **Research in this order:** measure in the repository; ask the agent that owns the thing, with a question that can be answered in a line; search outside. What the agent believes about a tool from memory is checked against a current source before it is written as a fact.
- **Each decision of the person's is written in, in the person's own words, with the date.**

### What it contains when rewritten

As notes, the file is what `urb plan new investigation` writes: the question, who raised it and in what words, questions so far, dated notes, and what is not known yet. Rewritten, it has these sections, leaving out any that would be empty:

1. **Decided:** each decision with a label (D1, D2), in the person's words, with the date.
2. **Questions to answer.**
3. **What is true today:** each fact with how it is known and when.
4. **Not established:** what was not measured, not read, or rests on one case.
5. **Options,** each with what speaks for and against it.
6. **Recommendation.**
7. **Gap check,** with its date, added by the check.
8. **Next steps:** who does what.

## The check for gaps and contradictions

The step with the most to gain, and the one most often skipped. A section called "Gaps" or "What could go wrong", written by the author with the first draft, is a list of risks for the build. It is useful and it is **not this**. The check is done afterwards, on the whole document, by reading it as someone who wants to find it wrong.

**Who checks.** The agent that wrote it, first. A second agent as well when the person says the subject matters: a writer reads what it meant to write. Where plans went well, somebody other than the author had usually measured or corrected.

**What it is checked against:** the code, the document's own figures, and what the person asked for.

**What to look for.** Each line is a kind of fault that has been found in a real investigation.

*In the text itself*
1. Two statements that contradict each other, or the same thing counted three ways.
2. A statement that was true when written and is not now: a file called uncommitted that is committed, a feature recommended that has shipped.
3. Two words for one thing, or one word for two things.
4. A label used twice.
5. The document says what it is about in two places, and the two disagree.

*In the evidence*
6. A figure used as exact that is one measurement, or an upper bound.
7. "It would have ended differently", stated and not shown.
8. Measured on one machine, one session or one repository, when the fleet is not that.
9. Measured on input that lacked the hard cases.
10. "It does not exist", after a search for one's own wording.
11. One section of an earlier file quoted, and its conclusion missed.
12. Only one side was read: the protocol and not the driver, the page and not the code.
13. A check that cannot fail, or a guard said to give more than it gives.

*In the recommendation*
14. An option missing from the list, stronger than the one recommended.
15. The same fault on the other side, not counted because the count looked one way only.
16. A warning that would speak every time, and so be ignored the one time it matters.
17. A habit treated as a thing to patch, when the habit is itself a way round the fault.
18. An exemption that would cover the first offender.
19. The recommendation rests on asking someone, when the answer can be seen.

*In what a plan will need*
20. Where each thing runs, and under which credential, assumed and not read.
21. The order: what must be true before what, and who is told.
22. A piece the plan depends on that is not built.
23. The test of success measures the wrong thing.
24. It is two plans.

*For the person*
25. Something the person asked for that the document does not address.
26. A question the document asks and never answers.
27. A decision that is the person's, still open. Put it as a labelled question.

**How the result is written.** As a section in the investigation, with the date:

```markdown
## Gap check, [date]

[Who checked, and against what. What was not covered.]

- **[G1]** [The finding.] *Changes the recommendation: [how].* → Q7
- **[G2]** [The finding.] *Does not change the recommendation.*

### The recommendation after this check

[Written again, with the changes.]
```

Then the questions that came out of it are put to the person, each with a label and a recommendation. When they are answered and written in, the investigation is checked.

## Labels for questions and decisions

Every question in an investigation or a plan has a label, `**[Q3]**`, at its start, so that an answer can name it. Options under it are `Q3a`, `Q3b`. Decisions are `D1`, `D2`; findings of a check are `G1`, `G2`.

- **Unique in the file, and never used again.** A new question in the middle of the file gets the next free number; nothing is renumbered.
- **An answered question keeps its label,** struck through, with the answer beside it.

**In conversation too.** Every question an agent puts to the person carries a label, is in plain words, names the options (`a`, `b`) where there is a choice, and says which the agent recommends. Then the answer can be one line: "Q6=yes, Q8=a".

- **A label is used once:** not twice in a conversation, and not for one thing in the file and another in the talk.
- **A question nobody understood is not answered by repeating it.** Say the idea in plain words first; then ask.
- **When the answer comes, it is written into the file** as a decision, with the words and the date.

## The priority page

`priority.md`, beside the project page, holds what no command can say: the order of work agreed with the person and why, what waits on the person, faults that are known and have no plan, and what the person has parked. Change it when the order changes. It does not say what is in flight; `urb plan list` does.

## Taking the commands on

A repository does this once.

```
urb plan init                writes plan-rules.yaml from the built-in defaults
urb plan adopt               a dry run: what it would do to every live file
urb plan adopt --yes         does it
urb plan check               should say: nothing is out of place
```

**Read the dry run before the third command.** It names each file it would give front matter, and each file it will not place and why, with the one command that places it on your word. Nothing in `completed/` is touched.

**A script that reads a plan file's first line must be changed first.** With front matter the first line is `---`, and such a script then goes wrong without an error.

Until a repository has a `plan-rules.yaml`, its plans say their state in their text and are moved by hand. `urb plan list` and `urb plan check` work there too and change nothing.
