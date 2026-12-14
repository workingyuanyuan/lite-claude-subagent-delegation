---
name: advisor-agy
description: Add an agy (Gemini) advisor to the delegate skill's roster for this session.
disable-model-invocation: true
---

# Advisor add-on: agy

The user has made this advisor available for the rest of this session. Load the delegate skill if you have not, add this row to its roster as an advisor, and follow its rules.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `gemini-4-carbon-medium` | in ID | Advisor. |

## Run

Write the command in the syntax of the shell you are running (bash or PowerShell):

`agy --model <model> --dangerously-skip-permissions --disable-slash-commands --print-timeout 20m -p <brief text>`, stdin closed (`</dev/null` in bash), stdout and stderr to `<out>`. Use `run_in_background` for long runs. An empty `<out>` means the run failed.
