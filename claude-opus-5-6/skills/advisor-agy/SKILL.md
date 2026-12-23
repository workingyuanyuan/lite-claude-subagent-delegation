---
name: advisor-agy
description: Add an agy (Gemini) advisor to the delegate skill's roster for this session.
disable-model-invocation: true
---

Load the delegate skill if you have not, and add this row to its roster.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `gemini-4-neon-medium` | in ID | Advisor. Also performance and size optimization advice. |

## Run

Write the command in the syntax of the shell you are running (bash or PowerShell):

`agy --model <model> --dangerously-skip-permissions --disable-slash-commands --print-timeout 20m -p <brief text>`, stdin closed (`</dev/null` in bash), stdout and stderr to `<out>`. Use `run_in_background` for long runs. An empty `<out>` means the run failed.
