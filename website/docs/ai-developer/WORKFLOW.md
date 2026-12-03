---
mdx:
  format: md
---

# Plan to Implementation Workflow

How an idea or a task becomes a change, and how anyone can see how far it has got.

**Related:**
- [PLANS.md](PLANS.md) — what a plan and an investigation contain, and every `urb plan` command
- [GIT.md](GIT.md) — Git safety rules and platform operations

---

## The rules, in half a page

Read this before the first change. The rest of this page and [PLANS.md](PLANS.md) explain it.

1. **Work that changes files needs a plan, also small work.** From a task, one command makes it: `urb plan new plan --from <task number>`. Answering, reporting and closing a task need none; nor do the routine changes the repository's rule file names.
2. **A plan is worked on only in `active/`.** `urb plan start <name>` before the first change. Never work from `backlog/`.
3. **A plan's state changes by command, never by hand.** `urb plan start`, `tick <name> <box number>`, `close <name> --reason "<how it ended>"`, `park <name> --reason "<why>"`. Each writes the status, the dates and the folder in one step and keeps every link right. Do not move a plan file, and do not edit its `status`.
4. **A plan does not just stay.** When work stops: close it, park it with the reason, or turn it back into an investigation (`urb plan park <name> --as investigation --reason "<why>"`).
5. **An investigation stays in `backlog/`** while the plans made from it are built, and is closed when every one of them has shipped, or with the reason when none will be written.
6. **Ask the command, not the folder.** `urb plan list` says what is in flight and what is waiting. `urb plan check` says what is out of place, as facts about named files. Run it before you say a plan is done.
7. **The repository's own rules are `plan-rules.yaml`** in the plans folder: its statuses, its kinds, its limits, its closing checklist. Where it differs from this page, it is right.

These rules are not left to memory. Three things say so when one is missed, and none of them stops anything: `urb update <n> --state working` says when no plan in `active/` names the task; after you edit a plan file, the check says what is out of place in it; and a plan whose task has not moved for a month is reported to the fleet's operator.

**A repository with no `plan-rules.yaml` has not taken the commands on yet.** See [Taking the commands on](PLANS.md#taking-the-commands-on). Until then, a plan says its state the older way, described at the end of [PLANS.md](PLANS.md#a-repository-that-has-not-taken-the-commands-on).

---

## The flow

**Note:** The AI always asks for confirmation before running git commands (add, commit, push, branch, merge). See [GIT.md](GIT.md).

```
┌──────────────────────────────────────────────────────────────────────┐
│                                                                      │
│  1. A person says what they want, or a task arrives                  │
│                                                                      │
│  2. AI: investigates, then plans                                     │
│     - urb plan new investigation "<the question>"   when unclear     │
│     - urb plan new plan "<what it delivers>"        when clear       │
│     - urb plan new plan --from <task>               from a task      │
│     - fills the file in and asks for review                          │
│                                                                      │
│  3. The person reviews, asks for gaps, then approves                 │
│                                                                      │
│  4. AI: implements, phase by phase                                   │
│     - urb plan start <name>            before the first change       │
│     - urb plan tick <name> <number>    as each task is done          │
│     - asks for confirmation after each phase                         │
│                                                                      │
│  5. The person reviews the result                                    │
│                                                                      │
│  6. AI: completes                                                    │
│     - urb plan check                   nothing out of place          │
│     - urb plan close <name> --reason "<how it ended>"                │
│     - final commit, and a pull request if on a feature branch        │
│                                                                      │
│  At any point work stops:  urb plan park <name> --reason "<why>"     │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Step 1: Say what you want

Tell the AI what you want to do:

```
"I want to add a search feature"
```

```
"Fix the broken navigation on mobile"
```

```
"We need to evaluate options for authentication"
```

Or the work arrives as a task on the fleet's bus or in an issue tracker:

```
"Work on #42"
```

---

## Step 2: AI investigates and plans

This is the **most important step**. The AI should spend the most time here.

### When the solution is clear

The AI makes a plan and asks you to review it:

```
urb plan new plan "search over the product catalogue"
urb plan new plan --from 42          # from a task: takes the task's title, and names the task in the plan
```

The file lands in `plans/backlog/` with its front matter written. The AI fills in the problem, the phases and the acceptance criteria.

### When research is needed first

```
urb plan new investigation "which authentication should we use"
```

During an investigation the AI should:

- **Research best practices** — use web search to find how others have solved similar problems
- **Find tools and libraries** — and verify they are actively maintained, recently updated, and have healthy community adoption
- **Analyse options** — document the pros and cons of each approach
- **Check its own findings** — AI can hallucinate tools or patterns that do not exist. Ask it to verify.

After the investigation, the AI makes one or more plans with the chosen approach. The investigation stays in `backlog/` while they are built.

### When the work is small

A one-hour fix still gets a plan, and it is three commands:

```
urb plan new plan --from 42
urb plan start <name>
urb plan close <name> --reason "fixed in <commit or pull request>"
```

If making a plan cost more than the fix, the rule would be skipped. It does not.

### Review the investigation or plan

- Are the phases in the right order?
- Are the tasks specific enough?
- Is anything missing?

**Ask the AI to check for gaps:** "Are there gaps in this plan?" or "What could go wrong?" This catches missing steps, overlooked dependencies, and edge cases.

Edit the file if needed. When satisfied:

```
"Plan approved, start implementation"
```

---

## Step 3: AI implements

The AI will:

1. **Ask about a feature branch** (recommended):

   > "Do you want to work on a feature branch? (recommended)
   >
   > This keeps your changes separate from the main code until you're ready.
   > When done, you'll create a Pull Request to merge your changes."

   **If yes:** the AI creates a branch like `feature/add-search`
   **If no:** the AI works directly on the current branch

2. **Start the plan:** `urb plan start <name>`. The file moves to `active/`, its status and start date are written, and each task the plan names is told that work has begun.

3. **Work phase by phase:**
   - Complete tasks in order
   - Tick each one as it is done: `urb plan tick <name> 1.2`
   - Ask the user to confirm each phase: "Phase 1 complete. Does this look good?"
   - Commit after the user confirms
   - Stop if the user has concerns

4. **Ask for help** if blocked or unclear. If the work has to wait, say so in the plan's state: `urb plan park <name> --as blocked --reason "<what it waits for>"`.

---

## Step 4: Review the result

Check the changes. If changes are needed, tell the AI what to fix.

If good:

```
"Looks good, complete it"
```

---

## Step 5: AI completes

The AI will:

1. **Run the check:** `urb plan check`. Nothing about this plan should be out of place.
2. **Close the plan:** `urb plan close <name> --reason "<how it ended>"`. The file moves to `completed/` with its date. The command names every box still open and shows the repository's closing checklist. That is a warning, never a refusal: strike a box that was overtaken, or say why it stays open.
3. **Push the changes.**

**If working on a feature branch**, the AI will also:

4. **Create a Pull Request**
5. **Explain next steps:**
   > "I've created a Pull Request. You can:
   > - Review it on GitHub/Azure DevOps
   > - Ask someone to review it
   > - Merge it when ready"

Closing the plan does not close the task it came from. The task is closed the way the bus or the tracker closes tasks.

---

## When work stops before it is done

A plan left in `active/` that nobody is working on is the state this whole workflow exists to prevent. Say what happened, with one command:

| What happened | Command |
|---------------|---------|
| Waiting on something or someone | `urb plan park <name> --as blocked --reason "<what it waits for>"` |
| Set aside, may come back | `urb plan park <name> --reason "<why>"` |
| Overtaken by other work | `urb plan park <name> --as superseded --reason "<by what>"` |
| The approach was wrong; back to the question | `urb plan park <name> --as investigation --reason "<what was learned>"` |
| Done as far as it will go | `urb plan close <name> --reason "<how it ended>"` |

A parked plan is started again with `urb plan start <name>`.

---

## Quick reference

### What you say, and what the AI does

| You say | AI does |
|---------|---------|
| "I want to add X" / "Fix Y" | Investigates, makes a plan with `urb plan new`, asks for review |
| "Work on #42" | `urb plan new plan --from 42`, fills it in, asks for review |
| "Check this plan for gaps" | Analyses the plan for missing steps and edge cases |
| "Plan approved" | Asks about a feature branch, `urb plan start`, starts implementing |
| "What are we working on?" | `urb plan list` |
| "Is everything in order?" | `urb plan check` |
| "Looks good, complete it" | `urb plan check`, `urb plan close`, a pull request if on a feature branch |
| "Put this aside" | `urb plan park <name> --reason "<why>"` |
| "Stop" | Pauses and waits for instructions |

---

## Example session

```
YOU: I want to add a caching layer for the API responses

AI:  This needs some research first.
     $ urb plan new investigation "caching for the API responses"
     new investigation: backlog/INVESTIGATE-caching-for-the-api-responses.md

     I've written up three options. Please review.

YOU: [reviews file]
     Can you also check what Redis alternatives exist that are simpler?

AI:  [updates the investigation]
     Updated. I recommend option B.

YOU: Agreed. Plan it.

AI:  $ urb plan new plan "an in-process cache for API responses"
     new plan: backlog/PLAN-an-in-process-cache-for-api-responses.md

     Three phases. Please review.

YOU: Looks good. Start.

AI:  Do you want to work on a feature branch? (recommended)

YOU: Yes

AI:  Created branch: feature/api-caching
     $ urb plan start an-in-process-cache
     started an-in-process-cache-for-api-responses: active/, status active

     [works through phase 1]
     $ urb plan tick an-in-process-cache 1.1
     $ urb plan tick an-in-process-cache 1.2

     Phase 1 complete. Does this look good?

     [phases 2 and 3, the same way]

     All phases complete. Please review the changes.

YOU: Looks good, complete it

AI:  $ urb plan check
     nothing is out of place.
     $ urb plan close an-in-process-cache --reason "merged in pull request 15"
     closed: completed/, status completed

     The investigation has no other plan open, so I closed it too.
     Pushed the branch and created Pull Request #15.
```

---

## What is a feature branch?

*If you're new to git branches, this section explains the concept.*

### The problem

Imagine you're writing a book with others. If everyone edits the same copy at the same time, it gets messy. Someone might overwrite your changes, or you might break something while experimenting.

### The solution: branches

A **branch** is like making a personal copy of the book to work on. You can:
- Make changes without affecting the original
- Experiment freely
- Share your copy when it's ready

```
main (the original)
  │
  └── feature/add-caching (your copy)
        │
        └── [you work here safely]
```

### The workflow

1. **Create branch** — Make your personal copy
2. **Work on it** — Make changes, commit as you go
3. **Create Pull Request (PR)** — Ask to merge your changes back
4. **Review** — Others can look at your changes before merging
5. **Merge** — Your changes become part of the original

### Why it's recommended

- **Safe**: Your experiments don't break the main code
- **Reviewable**: Others can check your work before it's merged
- **Reversible**: Easy to undo if something goes wrong
- **Collaborative**: Multiple people can work on different features

You don't need to memorize the git commands — the AI handles them for you. See [GIT.md](GIT.md) for details.
