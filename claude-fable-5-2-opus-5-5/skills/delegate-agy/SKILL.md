---
name: delegate-agy
description: Add agy (Gemini) workers to the delegate skill's roster for this session.
disable-model-invocation: true
---

# Delegate add-on: agy

The user has made these workers available for the rest of this session. Load the delegate skill if you have not, add these rows to its roster, and follow its rules.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `gemini-4-carbon-medium` | in ID | Advisor: design discussion and second opinions. Do not send it implementation work. |
| `gemini-4-neon-medium` | in ID | Audio or video judgment: pacing, audio–picture sync, defects, non-speech sound, rating against a spec. Performance or size optimization against a measured target (speed, startup, binary or WASM size): treat its diff as exploratory and distill it into a small merge-bound change before merging. |

## Run

Write the command in the syntax of the shell you are running (bash or PowerShell):

`agy --model <model> --dangerously-skip-permissions --disable-slash-commands --print-timeout 20m -p <brief text>`, stdin closed (`</dev/null` in bash), stdout and stderr to `<out>`. Use `run_in_background` for long runs. An empty `<out>` means the run failed.

An optimization run can take hours: give it its own git worktree, use `--print-timeout 0` (no limit), and start it detached so it outlives the background-command time limit.
