---
name: delegate-codex
description: Add Codex (GPT) subagents to the delegate skill's roster for this session.
disable-model-invocation: true
---

Load the delegate skill if you have not, and add these rows to its roster.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | Review of merge-bound code, yours or a worker's, before you deliver it, including large or risky diffs; non-merged backend work: repro scripts, load tests, one-off tools, backend investigation. |
| `gpt-6.3-astra` | `medium` | End-to-end from-scratch builds, including frontend visuals and 3D interaction; cross-architecture or engine migrations and refactors. |

## Run

Write the command in the syntax of the shell you are running (bash or PowerShell):

`codex exec -m <model> -c model_reasoning_effort="<effort>" -s <read-only|workspace-write> [-C <worktree>] -o <out> -`, brief on stdin.

- Use `run_in_background` for long runs.
- An empty `<out>` means the run failed.
- Review through `codex exec` with the diff range in the brief; `codex review` rejects `-m`.
- Tests that write temp files fail under `read-only`: run them yourself and put the results in the brief.
- A build or migration can take hours: give it its own git worktree and start it detached so it outlives the background-command time limit.
