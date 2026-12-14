---
name: delegate-codex
description: Add Codex (GPT) workers to the delegate skill's roster for this session.
disable-model-invocation: true
---

# Delegate add-on: Codex

The user has made these workers available for the rest of this session. Load the delegate skill if you have not, add these rows to its roster, and follow its rules.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | Review of merge-bound code you wrote, before you deliver it, including large or risky diffs; non-merged backend work: repro scripts, load tests, one-off tools, backend investigation. |
| `gpt-6.3-astra` | `medium` | Advisor: design discussion and second opinions; root-cause hypotheses before you act. End-to-end from-scratch builds, including frontend visuals and 3D interaction; cross-architecture or engine migrations and refactors. |

## Run

Write the command in the syntax of the shell you are running (bash or PowerShell):

`codex exec -m <model> -c model_reasoning_effort="<effort>" -s <read-only|workspace-write> -o <out> -`, brief on stdin.

- Use `run_in_background` for long runs.
- An empty `<out>` means the run failed.
- Review through `codex exec` with the diff range in the brief; `codex review` rejects `-m`.
- Tests that write temp files fail under `read-only`: run them yourself and put the results in the brief.
- Give a parallel writer its own git worktree with `-C <worktree>`.
- A build or migration can take hours: give it its own git worktree and start it detached so it outlives the background-command time limit.
