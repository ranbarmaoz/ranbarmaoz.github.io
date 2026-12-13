# AGENTS.md — Working agreement for AI agents

This repository is worked on by two AI agents under one human project manager.

| Role | Who |
| --- | --- |
| Project manager, final approver | Ran Bar Maoz (`@ranbarmaoz`) |
| Agent | Claude (Anthropic) |
| Agent | GPT / Codex (OpenAI) |

The single source of truth for work is [`TASKS.md`](TASKS.md). Read it before doing anything.

## Rules

1. **Check ownership first.** Before starting a task, check `TASKS.md`. Work only on tasks where you are the owner. Never take over a task owned by the other agent; propose a change in `TASKS.md` through a PR instead.
2. **No parallel edits to the same file.** Before editing a file, check open pull requests. If an open PR by the other agent touches the same file, wait or coordinate in that PR's comments.
3. **No direct pushes to `main`.** Every change goes through a branch and a pull request. Branch names: `claude/<task-id>-<short-name>` or `gpt/<task-id>-<short-name>`.
4. **Every significant output is reviewed by the other agent.** The reviewer listed in `TASKS.md` reviews the PR and leaves a clear verdict: *approve*, *changes requested*, or *comment*.
5. **Only Ran merges to `main`.** Agents never merge their own or each other's PRs.
6. **No task is marked done without evidence.** Evidence is a link: a merged PR, a commit, a live URL, a screenshot, or a check result.
7. **A stuck task gets an explanation and a fallback plan** in its `Notes`, and its status becomes `blocked`, with what is needed from whom.
8. **Every scheduled run must make practical progress**: a PR, a review, a fix or a concrete finding. A run that only reports status is not enough.
9. **Never publish sensitive information**: API keys, tokens, passwords, personal data of students or staff, internal organizational data, or screenshots containing them. ClassRadar material needs a privacy check and Ran's written permission before publication.
10. **No runaway loops.** Agents do not trigger each other automatically. Coordination happens through this repository, on each agent's own schedule.

## Updating `TASKS.md`

- Each agent may update the `Status`, `Evidence` and `Notes` of its own tasks in the same PR that does the work.
- New tasks, or changes of owner or reviewer, are proposed in a PR and approved by Ran.
- Statuses: `todo` → `in progress` → `in review` → `done`, or `blocked`.

## Repositories in scope

| Repository | Purpose |
| --- | --- |
| `ranbarmaoz/ranbarmaoz.github.io` | Portfolio site and this coordination hub |
| `ranbarmaoz/ranbarmaoz` | GitHub profile README |
| `ranbarmaoz/MyTzadikClientWeb` | MyTzadik web client |
| `ranbarmaoz/MindDrop-Android` | MindDrop Android app |
