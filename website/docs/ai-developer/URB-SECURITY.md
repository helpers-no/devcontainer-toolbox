---
mdx:
  format: md
---

# Security: what never goes into a repository or onto the bus

Read this before you write anything that could be a credential, an address or a list of machines.

## Never written down, anywhere git or the bus can keep it

- **Credentials:** a token, a password, a private key, a kubeconfig, a webhook secret, a bot token.
- **Where things are:** an IP address, a hostname that is not public, a home-folder path on a host, a session or socket name.
- **How a machine is reached:** its address, ssh name, key file or kube context. (Where an agent runs, by the machine's name only, may be on the bus. The operator alone writes it, with `urb agent place`.)

The test is one sentence: **if a value can leak, expire, move, or be wrong after a restart, it does not belong in git.** It belongs on the host that uses it. A private repository does not change this, and neither does deleting it afterwards: git keeps every version, and a task on the bus is kept in its timeline.

## When a command refuses you

`urb` refuses a body, a title or a published file that holds an address, a credential shape or a host path. **The refusal is right.** Reword it. Do not look for a flag that lets it through, and do not put the same thing in a file the command does not check.

## When you find one that is already there

Say **where** it is and **what kind** of thing it is. Never copy the value: not into a task, not into a report, not into a commit message. Then tell the person. Whether history is rewritten is theirs to decide.

## What the person decides, and an agent does not

Writing to production, making something public, spending money, anything about credentials, and deleting what cannot be brought back. When your work needs one of these, set the task to `auth-required`, say which decision is needed, and wait. Never put the credential itself in the task.

## Your repository's own rules

A repository may be stricter, or public, or have a gate of its own. That is in its `project.md`, and where it differs from this page it is right.
