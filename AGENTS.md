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
