---
mdx:
  format: md
---

# Workflow: from an idea to a closed plan

How an idea or a task becomes a change, and how anyone can see how far it has got.

## The rules, in half a page

Read this before the first change. The rest of this page and [URB-PLANS.md](URB-PLANS.md) explain it.

1. **Work that changes files needs a plan, also small work.** From a task, one command makes it: `urb plan new plan --from <task number>`. Answering, reporting and closing a task need none; nor do the routine changes the repository's rule file names.
2. **A plan is worked on only in `active/`.** `urb plan start <name>` before the first change. Never work from `backlog/`.
3. **A plan's state changes by command, never by hand.** `urb plan start`, `tick <name> <box number>`, `close <name> --reason "<how it ended>"`, `park <name> --reason "<why>"`. Each writes the status, the dates and the folder in one step and keeps every link right. Do not move a plan file, and do not edit its `status`.
4. **A plan does not just stay.** When work stops: close it, park it with the reason, or turn it back into an investigation (`urb plan park <name> --as investigation --reason "<why>"`).
5. **An investigation stays in `backlog/`**, while it is worked on and while the plans made from it are built, and is closed when every one of them has shipped, or with the reason when none will be written.
6. **An investigation is about one subject and goes through three stages: notes, rewritten, checked.** It starts as a pile, the person says when it is rewritten into one document, and it is checked for gaps and contradictions before a plan is made from it. The stage is the person's call; the agent may suggest it. [URB-PLANS.md](URB-PLANS.md#an-investigation-goes-through-three-stages) has the whole of it.
7. **A question to the person carries a label and plain words**, so that the answer can be "Q3=yes, Q5=b". A label is used once. The answer is written into the file as a decision, in the person's words.
8. **Ask the command, not the folder.** `urb plan list` says what is in flight and what is waiting. `urb plan check` says what is out of place, as facts about named files. Run it before you say a plan is done.
9. **The repository's own rules are `plan-rules.yaml`** in the plans folder: its statuses, its kinds, its limits, its closing checklist. Where it differs from this page, it is right.

These rules are not left to memory. Three things say so when one is missed, and none of them stops anything: `urb update <n> --state working` says when no plan in `active/` names the task; after you edit a plan file, the check says what is out of place in it; and a plan whose task has not moved for a month is reported to the fleet's operator.

**A repository with no `plan-rules.yaml` has not taken the commands on yet.** See [Taking the commands on](URB-PLANS.md#taking-the-commands-on). Until then, a plan says its state in its text and is moved by hand.

## The flow

| Step | Who | What |
|---|---|---|
| 1 | the person | says what is wanted, or a task arrives |
| 2 | the agent | makes an investigation when the answer is not known, a plan when it is |
| 3 | the person | reads it, asks for a check for gaps, approves |
| 4 | the agent | `urb plan start`, then works phase by phase and ticks each box as it is done |
| 5 | the person | reads the result |
| 6 | the agent | `urb plan check`, then `urb plan close` |

- **Most of the time belongs in step 2.** A plan that is wrong costs more than the time it takes to get it right.
- **After each phase the agent says what was done, and goes on to the next.** It stops only for a question that is open: one the plan does not settle and only the person can answer. Approving the plan is approving its phases.
- **An approval comes from the person, to the plan's owner, directly:** in the owner's session, or as the person's own comment on the bus. Another agent's relay of it is not the approval; the owner asks the person to say it.
- **An agent that drives a plan looks at it on a timer,** for example hourly. When one side has waited for hours, it asks on the bus; when the plan is finished, it asks for the next. A session's timer ends with the session, so it is made again after a restart.
- **Commit, push and merge happen on the person's word**, as [URB-GIT.md](URB-GIT.md) says. Approving a plan is not that word.
- **Closing a plan does not close the task it came from.** The task is closed on the bus.
- **`urb plan close` names every box still open.** That is a warning, never a refusal: strike a box that was overtaken, or say why it stays open.

## Which file to make

| The work | Command |
|---|---|
| The answer is not known | `urb plan new investigation "<the question>"` |
| The answer is known | `urb plan new plan "<what it delivers>"` |
| It came as a task | `urb plan new plan --from <task number>` |
| A plan from an investigation | `urb plan new plan "<what it delivers>" --investigation <name>` |

Small work gets a plan too, and it is three commands: `new`, `start`, `close`.

## An investigation, in three stages

The person decides when each stage is over. The agent may suggest it, and records it with `urb plan stage <name> <stage>`.

Rule 6 names the stages, and [URB-PLANS.md](URB-PLANS.md#an-investigation-goes-through-three-stages) has the whole of it. A plan is made only from an investigation that has been checked.

While the notes are made, the agent measures in the repository first, then asks the agent that owns the thing, then searches outside. What it believes about a tool from memory it checks against a current source.

## When work stops before it is done

A plan left in `active/` that nobody works on is what this page exists to prevent. Say what happened, with one command:

| What happened | Command |
|---|---|
| Waiting on something or someone | `urb plan park <name> --as blocked --reason "<what it waits for>"` |
| Set aside, may come back | `urb plan park <name> --reason "<why>"` |
| Overtaken by other work | `urb plan park <name> --as superseded --reason "<by what>"` |
| The approach was wrong | `urb plan park <name> --as investigation --reason "<what was learned>"` |
| Done as far as it will go | `urb plan close <name> --reason "<how it ended>"` |

A parked plan is started again with `urb plan start <name>`.

## For the person: what to say

| You say | The agent does |
|---|---|
| "I want X" or "Fix Y" | makes an investigation or a plan, and asks you to read it |
| "Work on #42" | `urb plan new plan --from 42`, fills it in, asks you to read it |
| "Also look at this" | adds it to the investigation's notes |
| "That is enough, rewrite it" | turns the notes into one document |
| "Check it for gaps and contradictions" | checks, writes the result in, and asks you labelled questions |
| "Q1=a, Q2=yes" | writes your answers in as decisions, in your words |
| "Approved, start" | `urb plan start`, then works phase by phase |
| "What are we working on?" | `urb plan list` |
| "Is everything in order?" | `urb plan check` |
| "Complete it" | `urb plan check`, `urb plan close` |
| "Commit" or "release" | that, and only then |
| "Put this aside" | `urb plan park <name> --reason "<why>"` |
