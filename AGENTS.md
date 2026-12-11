# AGENTS.md

## What this repo is

A fork of the upstream project [massgravel/Microsoft-Activation-Scripts](https://github.com/massgravel/Microsoft-Activation-Scripts)
(MAS, Windows batch scripts). As of 2026-12-11, every commit on `master` comes from upstream; this fork has no local code changes.

## Rules

- Treat everything under `MAS/`, plus `README.md`, `LICENSE` and `.gitattributes`, as upstream-owned. Do not restructure, reformat, rename or "fix" those files here. Fixes belong upstream.
- Keep local changes minimal and limited to fork-only files (currently `AGENTS.md` and the `CLAUDE.md` symlink to it), so syncing from upstream stays conflict-free.
- Sync from upstream with a fast-forward or merge of `massgravel/Microsoft-Activation-Scripts` `master`. Never rewrite upstream history.
- Make fork-only changes on a branch and open a PR against `master` on `rpbush/Microsoft-Activation-Scripts`. Do not push directly to `master`.
- Never commit secrets, tokens or personal data. This repository is public.

## Gotchas

- The `.cmd`, `.txt`, `.html` and `README.md` files use CRLF line endings. Batch scripts can break if they are converted to LF. Do not let an editor or git setting normalize them.
- `MAS/All-In-One-Version-KL/MAS_AIO.cmd` is upstream's single-file bundle of the scripts in `MAS/Separate-Files-Version/`. Upstream keeps the two in sync; do not edit one without the other.
- There is no build or test system. The scripts only run on Windows, so nothing can be verified from Linux beyond `git diff`.

## Offloading work to a local-model CLI agent (maintainer's workstation only)

On the maintainer's main workstation, `opencode` is set up with two
self-hosted models (a Qwen4 model on a home server and a smaller local Qwen
model), so a session there can hand small jobs to a separate CLI agent instead
of spending its own context and vendor usage on them. Both models are
self-hosted, so work given to them stays on the maintainer's own
infrastructure. This applies on that workstation only; anywhere else, check
what is installed first.

- **What to offload:** light admin work, simple coding tasks, online lookups
  and other small, self-contained jobs. Give the agent one clear task and the
  paths it needs. You stay responsible for the result: read it and check it
  before you rely on it. Commits and pushes stay with you.
- **How to start one:** `o4 "<task>"` runs one job on the server model,
  `o9 "<task>"` runs one job on the local model, and `oc` is the same wrapper
  for anything else. Always go through these wrappers: they supply the
  credentials. The agent works in the directory it is started in. Put
  `OPENCODE_ENABLE_EXA=1` in front of the command when the task needs web
  search; the search queries are the one part that goes to an external
  service, so keep private data out of a task that has it turned on.
- **Exit watcher, required.** Whoever starts a CLI agent (opencode or any
  other) must hold a watcher that notifies that same session, inside its own
  terminal interface, when the agent exits. Use your harness's own mechanism:
  in Claude Code, start the agent with Bash `run_in_background` (the session
  is notified when it exits) or watch it with Monitor; in other CLIs, their
  equivalent tracked background task. If yours has none, run the agent in the
  foreground within the tool's time limit, so that the call returning is the
  notice. A log file, a marker file, mail or any other place nobody is
  watching is not a watcher, and neither is a detached process (`nohup`, `&`,
  `setsid`, a detached tmux) that reports nothing back to your session. The
  agent's output may go to a file; the exit notice may not. If the agent has
  exited and no notification appeared in your session, the wrong watcher is
  configured: fix it before you start another agent. Start agents
  non-interactively (`o4`, `o9`, `oc run`), not in the interactive `oc`
  screen.
