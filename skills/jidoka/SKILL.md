---
name: jidoka
description: Operate a Jidoka AI factory. Use for inspecting factory status, filing and managing Jidoka tickets, reporting worker outcomes, and configuring projects, harnesses, or custom pipelines.
---

# Jidoka

Check the installed command with `jidoka --version` and `jidoka help`. It operates on `JIDOKA_HOME` (defaults to `~/.jidoka`), which holds the config, database, logs, and worktrees. Confirm the active home and project before making changes. Use `--project P` on project-scoped commands and quote full ticket IDs such as `"app#fix-login-redirect"`.

Start diagnosis with the relevant read-only commands:

```sh
jidoka status --project app --json
jidoka mailbox --project app --json
jidoka trace "app#fix-login-redirect" --json
jidoka pipeline show --project app --json
```

Check the exit status before consuming JSON. Diagnostics and logs can appear on stderr. Use the CLI for factory state and ticket actions.

- Read [CLI and tickets](references/cli-and-tickets.md) for intake, ticket edits, dependencies, blocked work, reviews, and worker reports.
- Read [Configuration](references/configuration.md) to register projects or harnesses, change runtime settings, or validate and apply config changes.
- Read [Pipelines](references/pipelines.md) to define a pipeline, wire outcomes and prompts, assign it to a project or ticket, and verify gate behavior.

If running as a worker (`JIDOKA_RUN` is set), follow the stage prompt and report under that run. If running as Jidoka's LLM orchestrator, use the commands in its prompt and record reasons. Leave human-only actions to the operator. Inspect review state before sending feedback or acting on a gate.

Behavior checked against [Jidoka remote main at 1950928](https://github.com/danships/jidoka-factory/tree/1950928b828793e81f263dfd9a89bb6c637c6fc6). If the installed version differs, confirm the applicable flags and behavior before changing live state.
