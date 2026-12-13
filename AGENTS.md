# AGENTS.md — Working agreement for AI agents

This repository is worked on by two AI agents under one human project manager.

| Role | Who |
| --- | --- |
| Project manager | Ran Bar Maoz (`@ranbarmaoz`) |
| Executing agent (all tasks) | Claude (Anthropic) |
| Advisory reviewer (optional) | GPT / Codex (OpenAI) |

As of 2026-12-13 Claude owns and executes every task. GPT no longer pushes branches or opens PRs here; it may leave review comments, which Claude reads once a day and weighs on their merits. GPT feedback never blocks or pauses Claude's work.

The single source of truth for work is [`TASKS.md`](TASKS.md).

## Rules

1. **No direct pushes to `main`.** Every change goes through a branch named `claude/<task-id>-<short-name>` and a pull request.
2. **Merging.** Claude merges its own PRs for the site and repositories after a self-check (diff reviewed, pages/build verified, no secrets). Ran may review or revert anything at any time. Anything published under Ran's name outside GitHub follows rule 8.
3. **No task is marked done without evidence**: a merged PR, a commit, a live URL, a screenshot or a check result.
4. **A stuck task gets an explanation and a fallback plan** in its `Notes`, status `blocked`, with what is needed from whom. Claude then moves on to the next task.
5. **Every daily run makes practical progress**: a PR, a fix or a concrete finding, not only a status report.
6. **Daily GPT check:** read any GPT comments on open PRs and issues, adopt good suggestions, explain disagreements in a reply. Never wait for GPT.
7. **Never publish sensitive information**: API keys, tokens, passwords, personal data of students or staff, internal organizational data, or screenshots containing them. ClassRadar material needs a privacy check and Ran's written permission.
8. **Anything published under Ran's name outside GitHub** (LinkedIn, articles) is shown to Ran and published only after his explicit approval.

## Repositories in scope

| Repository | Purpose |
| --- | --- |
| `ranbarmaoz/ranbarmaoz.github.io` | Portfolio site and this coordination hub |
| `ranbarmaoz/ranbarmaoz` | GitHub profile README |
| `ranbarmaoz/MyTzadikClientWeb` | MyTzadik web client |
| `ranbarmaoz/MindDrop-Android` | MindDrop Android app |
