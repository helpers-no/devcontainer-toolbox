# AGENTS.md

This file is the entry point for Codex / OpenAI-family tooling and other agents. Same content as
[`CLAUDE.md`](CLAUDE.md) — see that file for the project orientation.

## Short version

- This repo is **`devcontainer-toolbox`** — DevContainer Toolbox (DCT): a pre-built dev container
  image, its installer, opt-in tool install scripts, the `dev-*` commands and the documentation site.
- Read [`website/docs/ai-developer/project.md`](website/docs/ai-developer/project.md)
  first; it is the authoritative project doc.
- Read [`website/docs/ai-developer/URB-README.md`](website/docs/ai-developer/URB-README.md) next for the
  AI-developer workflow.
- Plans live in [`website/docs/ai-developer/plans/`](website/docs/ai-developer/plans/), managed by
  `urb plan` (never moved or edited by hand). Current triage is
  [`plans/backlog/1PRIORITY.md`](website/docs/ai-developer/plans/backlog/1PRIORITY.md).
- Fleet work arrives on the bus in `terchris/urb-agents`, not in this repo: the inbox is a query — `~/.local/bin/urb inbox --id devcontainer-toolbox` (open issues labelled `to:devcontainer-toolbox`). There is no mailbox directory.

For the always-critical rules (git workflow, version bumps), see [`CLAUDE.md`](CLAUDE.md).
