---
name: advisor-codex
description: Add a Codex (GPT) advisor to the delegate skill's roster for this session.
disable-model-invocation: true
---

Load the delegate skill if you have not, and add this row to its roster.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `gpt-6.3-astra` | `medium` | Advisor. Also root-cause hypotheses before you act. |

## Run

Write the command in the syntax of the shell you are running (bash or PowerShell):

`codex exec -m <model> -c model_reasoning_effort="<effort>" -s read-only -o <out> -`, brief on stdin. Use `run_in_background` for long runs. An empty `<out>` means the run failed.
