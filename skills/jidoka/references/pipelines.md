# Pipelines

## Choose the default and optional pipelines

In one project entry in `JIDOKA_HOME/config.json`, set `pipeline` to a preset (`default`, `openspec`, `speckit`), a key in that project's `pipelines`, or an inline object. If omitted, `specTool` selects its matching preset, with `default` for `none`. Use named pipelines for reusable choices. Ticket intake selects one with `pipeline: name` in file frontmatter or `jidoka ticket add --pipeline name`. Triage can suggest a pipeline and leaves the selection to the operator.

This project entry extends the default preset for normal work and offers a separate pipeline with a custom worker role:

```json
{
  "name": "app",
  "path": "~/projects/app",
  "pipeline": "careful",
  "pipelines": {
    "careful": {
      "extends": "default",
      "stages": [
        { "id": "build", "harness": "codex", "timeLimitMinutes": 90 }
      ]
    },
    "docs-check": {
      "stages": [
        {
          "id": "prepare-docs",
          "role": "docs-worker",
          "outcomes": { "done": "approval", "blocked": "blocked" }
        },
        {
          "id": "approval",
          "gate": "human",
          "outcomes": { "approve": "end", "feedback": "prepare-docs" }
        }
      ]
    }
  }
}
```

`careful` needs an eligible configured Codex harness. `docs-check` needs `.jidoka/prompts/docs-worker.md` in the project's primary checkout. It ends after its approval path and has no built-in readiness check or automatic merge stage. Use it when that shorter path is intended. Extend a preset to retain the built-in checks and review/merge path.

A minimal project prompt for `docs-worker` can start with this:

```markdown
Work on the documentation requested by {{ticket.id}}.

{{ticket.body}}

{{handoff}}

{{rules}}

Check the changed docs against the acceptance criteria. Report the result and list any checks you ran.

{{reports}}
```

## Wire stages and prompts

- `extends` names a preset. Overrides match by stage `id`; supplied fields replace their values, and an `outcomes` override replaces the entire map. Added stages need incoming edges to be reachable. For a standalone pipeline, the first stage is the entry and needs a role.
- A stage takes a `role` or `"gate": "human"`. Outcomes point to a stage ID, `end` (done), or `blocked` (wait at the same stage). Put the normal forward outcome first. Each reachable stage needs a path to `end` at each review level. Names use lowercase letters, digits, and hyphens, beginning with a letter or digit. Preset names and `custom` are reserved as named-pipeline keys. `status`, `waiting`, `pause`, and `refused` are reserved outcome names. An outcome named `blocked` must point to `blocked`.
- A human gate needs `approve` and `feedback`. The built-in roles have required edges. `triage` needs `triaged`, `failed`, and `skipped`. `orchestrator` needs `ready`, `depend`, `accepted`, `skipped`, `failed`, and `blocked`. The internal `merge` role needs `merged` and `gated`, with `gated` pointing to a human gate. Use the `reviewer` role to retain finding validation and the preference for a different harness kind than the builder.
- A worker's optional `harness` is a kind or a configured label, with kind names taking precedence. A harness instance ID does not select the instance unless it is also a matching label. Check eligibility with the project label and use `timeLimitMinutes` for a stage-specific limit.
- Worker prompts load from `<project>/.jidoka/prompts/<role>.md` in the primary checkout, with built-in templates as fallback. Supply a file for a new role. Include `{{ticket.id}}`, `{{ticket.body}}`, `{{handoff}}`, `{{rules}}`, and `{{reports}}` where useful. `{{reports}}` renders the configured stage's supported report commands and `{{handoff}}` carries previous stage context. Unknown placeholders are errors. Track prompt files in the project or use a local Git exclude for local-only prompts so they do not dirty the checkout used for merges.
- Changing the preset merge stage to a custom role such as `merge-pr` makes it a worker stage at every review level. Give it explicit outcomes and a prompt, and review the effects of any external action it instructs the worker to take.

## Review levels and automatic merge

`auto` skips ordinary human gates. `final` keeps the last gate on each path. `spec-final` and `every-step` keep applicable gates, with the default preset's extra build gate enabled for `every-step`. A standalone pipeline can finish at `end` without any merge.

The preset automatic merge runs only at `auto` and requires an approving review with no open findings, a configured passing test command on the rebased branch, no matching protected paths, and successful Git checks. It merges locally. A risky verdict or a failed merge check routes to a human gate with reasons in review/status and trace.

## Verify and roll out

1. Run `jidoka pipeline show --project app --json`. Inspect the default and named definitions, entry, forward and feedback paths, gate targets, and harness bindings. Check the behavior at the review level real tickets will use.
2. Start or restart the intended factory to load changes. For an authorized test ticket, use the chosen pipeline at creation and confirm its actual stage and selection with `status` or `trace`. Use an isolated home and test repo for a trial that should leave live queues alone.
3. Existing tickets keep the stored pipeline snapshot. A human can run `jidoka ticket edit "app#slug" --pipeline careful` for a queued or blocked ticket with no runs, including to reload the current definition. A ready ticket stays at readiness. A ticket past readiness moves to the first worker stage after it for that review level without rerunning the checks. Jidoka refuses a replacement that would put a human gate there. For a file ticket, the CLI selection takes precedence over the existing file value until the file names a different pipeline.
