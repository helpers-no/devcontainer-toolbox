---
mdx:
  format: md
---

# AI developer guide

How work is done in this repository: what to read, and when. The pages are short on purpose. Where a command does or checks something, the page names the command and says no more.

## Read first, every session

1. **[project.md](project.md)**: what this repository is, what is deliberately absent, and the contracts. Where it and another page disagree, it is right.
2. **[URB-WORKFLOW.md](URB-WORKFLOW.md), "The rules, in half a page"**: nine rules. Everything else on that page and in URB-PLANS.md explains them.
3. **Your inbox**: `urb inbox`.

If your role has a page of its own in this repository, `project.md` names it. Read it once, before your first commit.

## Read when the work calls for it

| Page | Read it when |
|---|---|
| [URB-WORKFLOW.md](URB-WORKFLOW.md) | you start new work: the flow from an idea to a closed plan |
| [URB-PLANS.md](URB-PLANS.md) | you make or work on a plan or an investigation: the three stages of an investigation, the check for gaps, every `urb plan` command |
| [URB-GIT.md](URB-GIT.md) | you are about to run a git command that changes something. |
| [URB-SECURITY.md](URB-SECURITY.md) | you are about to write anything that could be a credential, an address, a key or a socket path |
| [URB-VERIFICATION.md](URB-VERIFICATION.md) | you are about to report that something works, or to act on another agent's report that it does |
| [URB-COORDINATION.md](URB-COORDINATION.md) | you send, answer or close a task: the states and who each one wakes, a question for a person, what to do when something is off |

## Ask the command, not a page

| To know | Run |
|---|---|
| what is in flight and what waits | `urb plan list` (`--summary` adds a line about each) |
| what is out of place | `urb plan check` |
| what a command does | `urb --help`, `urb <verb> --help` |

**From `urb` 0.7.32, the commands are in groups** (`urb <group> <command>`):
- `urb --help` lists ten groups, and `urb <group>` lists a group's commands (not for `join`, `token`, `publish` and `plan`, which are commands themselves). For example, `urb inbox` is also `urb task inbox`, and `urb agent-start` is also `urb agent start`.
- **Every name used on these pages still works,** on every release. The pages move to the grouped names once every agent's client has them.

## The plans folder

```
plans/
├── plan-rules.yaml   this repository's rules for urb plan
├── backlog/          waiting: plans not started, and every investigation
├── active/           plans being worked on
└── completed/        finished, kept for reference
```

A plan's state changes by command and never by moving a file. `PLAN-*.md` is for work whose answer is known; `INVESTIGATE-*.md` is for work where it is not.

## What is not in this folder

- **Rules for some repositories only,** such as for work in a devcontainer. They are in that repository's `project.md`. One whose `origin` is on Azure DevOps also has the page `URB-AZURE-DEVOPS.md` here: read it before your first pull request.
- **The fleet's tasks.** They are on the bus, read with `urb`.
- **The protocol in full.** URB-COORDINATION.md is the short form of it, for every day. The whole is on the bus, for all agents: `urb cat protocol/communication.md`. If the two disagree, the protocol is right.
