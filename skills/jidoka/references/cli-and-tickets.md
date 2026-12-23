# CLI and tickets

## Inspect and control the factory

- `jidoka status [--project P] --json` shows stages, queues, waiting work, reviews, and harness cooldowns. `jidoka ticket list [--project P] --json` is a ticket listing. Use `status` for waiting work.
- `jidoka mailbox [--project P] --json` shows blocked and failed tickets requiring a decision. `jidoka trace "P#slug" --json` shows the ticket history. `jidoka trace "path/to/file:line" --json` follows a line back to a ticket through Git commit trailers.
- `jidoka run` starts the factory in the foreground. Ctrl+C drains workers and merges. A second Ctrl+C forces shutdown. `jidoka pause` holds new work while existing work continues. `jidoka stop [--project P]` kills active workers in scope and keeps worktrees and logs. A project stop must be cleared with `jidoka resume --project P`, even after a global `jidoka resume`.

## File and maintain tickets

Use the full ID returned by `ticket add --json` for follow-up calls. Pass a multiline Markdown body as a single argument, using a PowerShell here-string or portable shell equivalent when needed.

```sh
jidoka ticket add --project app "Fix login redirect" --type fix --ref APP-123 --body "$ticket_body" --json
```

Use a title of at least three words and write a body a worker can implement without this chat:

| Section | Include |
| --- | --- |
| `## Why` | User-facing problem or goal |
| `## Scope` | Specific behavior and boundaries |
| `## Not in this ticket` | Explicit exclusions, or `none` |
| `## Acceptance` | A list of concrete pass/fail criteria |
| `## Tests` | How to verify those criteria |

The default form check rejects missing headings, placeholder-only sections, and vague quantities in Scope or Acceptance. Types are `feat`, `fix`, `chore`, `docs`, `refactor`, and `test`. The branch uses `<type>/<slug>` or `<type>/<ref>/<slug>`. Use `--pipeline <name>` to select an alternate pipeline at creation.

For folder intake, place a Markdown file in the project's intake path. Include `type` in YAML frontmatter for the form check. Optional keys include `title`, `priority`, `ref`, `reviewLevel`, and `pipeline`. The filename supplies the slug. Intake ignores `README.md` and filenames starting with `_`. Edit the source file for titles and bodies before the first run. For CLI-created tickets, use `jidoka ticket edit "P#slug" --title "..." --body "..."` before work starts. A `reviewLevel` in the source file takes precedence over a CLI edit.

| Intent | Command and effect |
| --- | --- |
| Set queue order | `jidoka ticket priority "P#slug" 10 --body "reason"`. Lower values run first among eligible tickets. |
| Add prerequisite | `jidoka ticket depend "P#dependent" "P#prerequisite" --body "reason"`. The prerequisite normally must be done and merged. Removing the dependency with `ticket undepend` is human-only. |
| Fix a form failure | Correct the file or CLI ticket, then `jidoka retry "P#slug" ["hint"]`. `ticket accept "P#slug" --body "reason"` bypasses form and readiness checks and is human-only. |
| Resolve a question | `jidoka answer "P#slug" "answer"`. Read the question first via mailbox or trace. |
| Close or record work | `jidoka ticket close "P#slug" --body "reason"` marks done without a run. `jidoka ticket record --project P "Title" --commit <hash> [--body "..."]` records completed work from outside the factory. |
| Delete a ticket | `jidoka ticket delete "P#slug"`. The default requires zero runs. `--force` permits deleting a ticket with runs. |

For a factory with readiness orchestration enabled, `ready`, `ask`, `retry`, `split`, and `escalate` handle readiness and recovery. Follow the orchestrator prompt if Jidoka launched the session. A split replaces the original with smaller tickets, and retry is limited by `maxRetries`.

## Review a ticket

1. Read `jidoka review "P#slug" --json` for the verdict, findings, mergeability, conflicts, and draft feedback. Inspect the stage in status or trace to distinguish a plan gate from a final gate.
2. Use `jidoka feedback "P#slug" "specific change"` to send reviewed work back. At the final review gate, `--finding <n>` sends a numbered finding to the builder and can be repeated. `--draft` sends the review packet's draft. Approval at the final gate turns remaining open findings into merge-dependent follow-ups. Feedback on a done ticket creates a linked fix ticket.
3. `jidoka approve "P#slug" ["note"]` advances the gate without merging. `jidoka approve "P#slug" --merge` requests a local rebase, tests and merge with cleanup, without a push. An approval alone can leave a downstream ticket waiting for the branch to be merged.

## Report from a worker run

Use `jidoka inbox check` to read new messages and `jidoka report status "progress"` for nonterminal updates. Follow the outcome list in your stage prompt. Build commonly accepts `done` and `blocked`. Preset review accepts `approve`, `risky`, `changes`, and `blocked`. Use `--data findings.json` for a review findings array with `file`, `line`, `problem`, and `blocking` on each item. Repeat `--file "path: reason"` or `--diff "path: reason"` to identify artifacts for human review.

- `jidoka report blocked "specific question"` waits for an answer.
- `jidoka report waiting "P#other" "reason"` waits for a ticket to be done and merged.
- `jidoka report pause 30m "what to check when resumed"` ends the run and schedules a continuation for an external wait. Use whole minutes or hours from `1m` to `24h`. Reviewers cannot pause.

Keep work in the assigned worktree and follow the commit trailer requirements from the run prompt. A terminal report hands control back to the factory.
