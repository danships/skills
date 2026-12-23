# Configuration

Jidoka reads strict JSON from `$JIDOKA_HOME/config.json` (default `~/.jidoka/config.json`). `jidoka init` creates an example config and database for a new home. Use a separate home for experiments. Set `JIDOKA_HOME` in the invoking process or shell. For a Jidoka source checkout, `pnpm jidoka:dev` uses that checkout's `.jidoka-dev` home.

Inspect the existing config and edit only the requested keys, preserving unrelated projects, harnesses, and values. Keep web keys and secret environment values out of chat, logs, and Git. Use UTF-8 JSON without comments or trailing commas. Example for a new home with a repo at `~/projects/app` and Codex already logged in:

```json
{
  "maxParallel": 2,
  "harnesses": [
    { "id": "codex-personal", "kind": "codex", "priority": 10 }
  ],
  "projects": [
    {
      "name": "app",
      "path": "~/projects/app",
      "baseBranch": "main",
      "intake": { "type": "folder", "path": "tickets" },
      "testCommand": "pnpm test"
    }
  ]
}
```

## Settings to choose

- Each project needs a unique `name` and a repository `path`. Prefer an absolute path or `~/...`. Defaults are `workType: "software"`, `baseBranch: "main"`, `specTool: "none"`, and folder intake at `tickets`. Relative intake paths resolve under the project. Set `workType: "generic"` for non-software work if you want the presets to omit review and merge. `ticketGate.requiredSections` sets the form headings and `ticketGate.enabled` controls the check.
- Harnesses need unique IDs. Kinds are `claude`, `codex`, `pi`, and `custom`. Lower `priority` is preferred. Omit `home` for the regular login and set it for an additional login. Pi and custom harnesses require `command` and an `args` array with `{prompt}` where the prompt should go. Extra options include `env`, `preflightArgs`, and `resumeArgs`.
- Project `requireLabel` restricts eligible instances to that label. Without it, worker stages generally use unlabeled instances, with an exception when a stage explicitly names a harness label. Check both the project and stage restrictions. Use `reserve.session` and `reserve.weekly` as percentages of Claude/Codex usage to keep available. Cooldowns persist across restarts. Clearing a cooldown is human-only.
- `maxParallel` caps workers. `maxInReview` can hold dispatch when too many tickets await review. `pollSeconds`, `hardLimitMinutes`, `maxAttempts`, `maxRetries`, and `maxReviewRounds` control polling, run limits, recovery, and review loops. Worker hard limits use stage `timeLimitMinutes` first, then complexity limits, then the global hard limit.
- `models` and `efforts` are maps by harness kind. `complexity.<small|medium|large>.models` and `.efforts` override worker and reviewer defaults. `orchestrator.models` overrides the orchestrator model. `triage.models` selects eligible Claude/Codex triage models and enables triage when the section is configured. `orchestratorMinutes` defaults to `0` for the LLM orchestrator. Check valid model names and efforts for the installed harness. Custom launch and resume arguments can use `{model}` and `{effort}`.
- `testCommand` runs in the ticket worktree during a merge. `protectedPaths` is a project-relative glob list that blocks automatic merge when a changed path matches. Web is disabled by default. When enabled it defaults to loopback, uses HTTP and requires a security key. Keep it on loopback unless network access is part of the task.

## Validate and apply

Run `jidoka pipeline show --project P --json` under the target home. It loads and validates the whole config and lists the resolved default and named pipelines without starting workers. Inspect the selected project, stages, role and harness bindings, and outgoing outcomes. Also check repo paths, the base branch, prompt files, and harness availability, which require more than config parsing.

The running factory loads its config at start. To apply changes, restart `jidoka run` in the intended home when authorized to affect that factory. Use a graceful shutdown for active work and check `jidoka status --project P --json` after restart. Config changes to pipelines apply when new tickets receive their snapshots. See [Pipelines](pipelines.md) for existing tickets.

An installed Jidoka and a source checkout are separate. A schema mismatch is an installation or upgrade task. Config edits and normal ticket operations require neither installation changes nor direct database edits.
