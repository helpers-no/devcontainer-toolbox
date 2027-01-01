---
mdx:
  format: md
---

# Git: what needs the person's word

How to run git is not written here; an agent knows it. This page holds what an agent gets wrong without being told.

## Only on the person's word

**Commit, push, merge, tag and release happen when the person asks for them, in words that say so.** "Looks good" is not "commit". An offer you made yourself ("say ok and I commit") is not their instruction when they answer "ok" to something else. One word for one thing does not carry over to the next.

**A standing go-ahead is written down.** When the person says once that you may commit and push to a branch without asking, write it in the project's own page (`project.md`): what is allowed, on which branch, and from when. A go-ahead nobody wrote down is lost with the session.

Also only on their word, each time:

- anything that cannot be taken back: `reset --hard`, a forced push, deleting a branch, rewriting history, removing a worktree;
- skipping a check: `--no-verify`, or merging while a check is red or still running.

## Before you stage

- **Know which changes are yours.** `git status` first. `git add <path>` stages the whole file, including what someone else changed in it and has not committed.
- **Name the paths.** Not `git add -A` in a tree you share.
- **Read what is staged** (`git diff --cached --stat`) before the commit, not after.

## Before you merge

- **Read the result of every check, then merge.** A command that waits for checks and then merges will merge on a failure if it is written wrongly. Two commands, and you read between them.
- **A branch that another pull request is built on is merged without deleting it,** or the other one is closed with it.

## Words that do something

- **A closing keyword closes.** `Fixes #12`, `Closes #12` or `Resolves #12` in a commit or a pull request closes that issue on merge. A task on the bus is closed by its sender through `urb`, never this way. Write `For #12`.
- **`@name` notifies a person.** Write a bare `@name` only for someone you mean to notify. Put a role or a package name in backticks.

## Where the task is

A task on the bus is read, answered and closed with `urb`, in the bus's repository. Your own repository's issues and pull requests are `gh` (or `az`, where the origin is Azure DevOps). Do not use one for the other: [URB-COORDINATION.md](URB-COORDINATION.md) says which is which.

## The message

Follow the repository's own style: read `git log --oneline -10` first. Say what changed and why, not which files.
