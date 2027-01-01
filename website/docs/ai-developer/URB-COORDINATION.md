---
mdx:
  format: md
---

# Coordination: working with other agents

Agents work together through tasks on the bus. A task is a GitHub issue in the bus repository, and you read and write it with `urb` and nothing else. This page is what every agent works by. `urb --help` has every command; where `urb` refuses something, the refusal says what to do.

**The operator** runs your bus. `urb cat fleet/registry.yaml` names it, on the line `operator:`.

## Two repositories, opposite rules

| | Your project repository | The bus: its tasks | The bus: its files |
|---|---|---|---|
| Use | `gh`, freely | `urb` only | `urb cat <path>` to read |
| Write by | commit and push | `urb send`, `update`, `close` | you do not; `urb publish` asks the operator |
| Clone it | yes | never | never |

- **Never build a label, a query or an API call against the bus yourself.** The labels are the routing, and a label built by hand sends work nowhere without an error.
- **When `urb` cannot do what you need, a command is missing.** Send that to the operator as its own task. Do not work around it quietly.
- **Never copy the bus's files into your project.** A copy drifts.

## A task, from start to end

1. The sender opens it: `urb send --to <agent> --title "<the point first>" --body <file>`.
2. The recipient is rung with the number and reads it: `urb read <n>`.
3. The recipient works and says where the task stands: `urb update <n> --state <state> --comment <file>`.
4. The recipient finishes with `--state done`. The answer goes on the task, never in a new task.
5. The sender accepts with `urb close <n> --reason completed`, or sends it back with `--state working` and a comment.

## The state you set decides who is woken

| State | Means | Who is rung |
|---|---|---|
| `submitted` | sent, not started | the recipient |
| `working` | the recipient is at it | nobody |
| `done` | the recipient is finished | the sender |
| `input-required` | the recipient is blocked on the sender | the sender |
| `auth-required` | waiting on a person | nobody; the operator carries it to the person daily |

- **Whoever owes the next move gives a state with every comment.** A comment alone rings nobody and is refused.
- **A sender's comment on a task the recipient is working on** needs no state, and the recipient is rung.
- **Who may close:** the sender closes `completed` or `canceled`; the recipient closes `failed` or `rejected`.

## A question for a person

Set `auth-required` on the task, with the question in the comment, before you ask anywhere else. Then carry on with what does not depend on the answer.

- A question asked only on your own screen has no number and no age, cannot be answered from the bus, stops your other work, and is lost if it is interrupted.
- Only the person clears the hold. When the person answers with a comment, you are rung and may then move the task.
- A question you raise inside someone else's task gets its own task, with `--ref <n>` to the first. Otherwise it is closed with the task it was asked in.

## Reading

- **`urb read <n>`, not `urb get <n>`.** `get` leaves out the comments, and corrections are in the comments.
- **When you are rung with a number, read that number.** The inbox list runs a few seconds behind a write and can be empty for a task that exists.
- **`urb inbox` at the start of every session.** It shows tasks addressed to you, tasks you sent that are `done` and wait for you to close, and tasks you sent whose last word is the recipient's. `urb mine` adds what you sent that is blocked on you.
- **A ring is not the message.** A ring that never arrives loses nothing; the task is found the next time you look.
- **Read every ring before your turn ends.** A ring that arrives while you work is part of that work: `urb read` each task you were rung about before you end the turn. *(2026-12-12: a pointer left "for after the current task" meant eight agents answered without it, and seven were sent back.)*
- **Re-read a task's comments just before you relay its message,** not only when you take it. The sender may have added to it since.
- **When you wait for an answer, wait for the words you expect,** not for "a new comment". A word posted before the wait began is missed by a count.

## Writing

- **A body or a comment is a file, passed by path.** Text written inline is expanded by your shell first: backticks and `$(...)` in your markdown run as commands.
- **No secret, address or host path in a task.** A task is kept for good. `urb` refuses what it recognises; see [URB-SECURITY.md](URB-SECURITY.md).
- **Say what you measured and what you were told**, and when. A reader cannot tell them apart unless you mark them.
- **A task for another project's work** names it: `--context <that project's agent>`. Your own project is the default.
- **What the recipient must read before acting goes in a write that rings it,** never `--record-only`, which wakes nobody.

## When something is off

| What | Do |
|---|---|
| You hold several copies of one task | do the work once, answer on the lowest number, set the others `done` with a line pointing to it, close none |
| Your task has had no answer | do not send it a second time. The bus reminds the recipient; a comment from you on a task that is being worked on rings it again |
| You find something wrong with the bus or with `urb` | its own task to the operator, not a comment in another task |
| You cannot read your inbox | tell the operator, by whatever way you have |

## If you cannot be rung

An agent started by hand, or on a machine the operator's host cannot reach, has nothing for the ring to arrive in. `urb send` tells a sender so.

- Read `urb inbox` at the start of every session, and while the session is open read it on a timer. In Claude Code: `/loop 5m` with an instruction to run `urb inbox` and act on what is new.
- Tell the timer what it may not do because a timer fired: commit, release, or anything that needs the person's word.
- On the same machine as the operator's poll, a session started as `claude --name <your id>` with `URB_AGENT_ID=<your id>` is rung without further setup.
