---
mdx:
  format: md
title: 'Active plans'
sidebar_label: 'Active'
sidebar_position: 1
---

# Active plans

At most one or two `PLAN-*.md` files live here while they are being implemented.

When nothing is in progress, say so on this page (do not leave the folder empty of a readable
file — Docusaurus needs a doc). Point at [`../backlog/1PRIORITY.md`](../backlog/1PRIORITY.md)
for what would be next.

INVESTIGATE files never live here — see [PLANS.md](../../PLANS.md).

## In progress

More than "one or two" sit here right now because four went untouched for 69–148 days before
`urb plan check` (2026-12-03) flagged them; none was actually done or blocked on someone, so
each stays active rather than being parked. Picking one of these up is exactly what
[`1PRIORITY.md`](../backlog/1PRIORITY.md) ranks.

| Plan | Where it stands |
|---|---|
| [PLAN-finish-move-to-helpers-no](PLAN-finish-move-to-helpers-no.md) | Started 2026-12-03. Phases 1–2 done; phase 3 (clean up remaining `terchris` references) open. |
| [PLAN-dct-init-command](PLAN-dct-init-command.md) | The bash command shipped in 1.9.0/1.9.1. Open: the PowerShell port (phase 2b) and the end-to-end test on Terje's PC (3.3). Quiet since 2026-09-25. |
| [PLAN-fix-windows-quickstart](PLAN-fix-windows-quickstart.md) | Phase 1 (cross-shell `initializeCommand`) and most of phase 2 shipped. Open: CI jobs (1.2, 2.6), the plain-language message rewrite (2.3), the backup-deletion and folder-safety fixes (2.4, 2.7), the non-developer tester pass (3.3), and the version bump (3.4). Quiet since 2026-09-25. |
| [PLAN-p1-dct-shim](PLAN-p1-dct-shim.md) | Phases 1–2 shipped in 1.7.36+. Phase 3 (end-to-end test with the rewritten template READMEs) open — 1PRIORITY.md ranks it. Quiet since 2026-07-08. |

[PLAN-dct-exec-host-helper](../completed/PLAN-dct-exec-host-helper.md) closed 2026-12-03: shipped
in 1.8.0, its remaining boxes were environment limits or deferred to Terje, not open work.
