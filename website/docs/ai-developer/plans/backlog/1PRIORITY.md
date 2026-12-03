---
mdx:
  format: md
title: '1PRIORITY — what this agent does next'
sidebar_label: '1PRIORITY (triage)'
sidebar_position: 1
---

# 1PRIORITY — what this agent does next

**Last updated: 2026-12-03** · agent `devcontainer-toolbox` · state **idle**

A triage view, ordered by *what each item unblocks* — not a roadmap and not a plan.
[`index.md`](index.md) says what every backlog item **is**; this file says what to **do next**
and what is stuck behind whom. Kept current on a change, not on a schedule.

Fleet work is on the bus in `terchris/urb-agents` —
`~/.local/bin/urb inbox --id devcontainer-toolbox`; there is no mailbox directory.

---

## Do next — mine, unblocked

| # | What | Why this one |
|---|---|---|
| **1** | [PLAN-fix-windows-quickstart](../active/PLAN-fix-windows-quickstart.md): the message rewrite and folder-safety fixes (2.3, 2.4, 2.7), both CI jobs (1.2, 2.6), then release | The Windows-machine test (3.2) passed 2026-09-25; what is left no longer needs Terje's hardware. |
| **2** | [PLAN-dct-init-command](../active/PLAN-dct-init-command.md) phase 2b: port `dct-exec`/`dct-find-container` to PowerShell | The bash command shipped in 1.9.0/1.9.1; Windows has no equivalent yet. |
| **3** | [PLAN-p1-dct-shim](../active/PLAN-p1-dct-shim.md) phase 3: end-to-end test of the `uis` shim with `python-basic-webserver-database` | The shim is shipped but has never been confirmed end to end. First check the prerequisite: the template README no longer mentions `docker exec`, but it also has no `uis connect` / `uis status` sections for tasks 3.2–3.3 to test. |

[PLAN-dct-exec-host-helper](../completed/PLAN-dct-exec-host-helper.md) closed 2026-12-03 — shipped
in 1.8.0, its open boxes were environment limits, not work to do.

## Waiting on someone — ordered by what it unblocks

| What | Who | Since | Unblocks | Raised |
|---|---|---|---|---|
| Whether to open follow-up issue 5.3 in `helpers-no/sovdev-logger` | Terje | 2026-09-24 | Nothing now — PLAN-dct-exec-host-helper closed without it (2026-12-03) | This session |
| A non-developer office user to run the Quick Start cold (task 3.3) | Terje | 2026-09-25 | Releasing PLAN-fix-windows-quickstart | [the plan](../active/PLAN-fix-windows-quickstart.md) |
| An owner agent for helpers-no/client-provisioning | ops-dev | 2026-09-25 | The one-command install (PLAN-host-installer-handover phases 3–4) | urb-agents bus |

## If Terje wants work started, these rank highest

1. [PLAN-host-installer-handover](PLAN-host-installer-handover.md) — DCT's side of the one-command install; the host installer itself goes to client-provisioning
2. [INVESTIGATE-outdated-software-versions](INVESTIGATE-outdated-software-versions.md) — every user gets the base image
3. [PLAN-windows-testing](PLAN-windows-testing.md) — DCT claims Windows support that has never been tested
4. [INVESTIGATE-image-retention](INVESTIGATE-image-retention.md) — every release adds image tags to ghcr.io

This ranking is the agent's proposal, not an agreed order. When this file's one-liner changes,
refresh `fleet/status/devcontainer-toolbox.md` with `urb publish-status` (do not write that file
by hand).
