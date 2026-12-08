---
name: delegate
description: Delegate work to subagents when it saves context or improves quality — large merge-bound implementation, mechanical edits, design second opinions.
---

# Delegate

Delegate when it saves your context or improves quality, and checking the result costs less than doing the work. Do not delegate evidence-backed research reports, or a chain of dependent steps that fits in your context. Treat every result as unverified.

Before building from a new design (a new project, feature, or redesign; not small changes), ask every advisor in your roster in parallel and read-only. Report adopted points and disagreements to the user, and build only after the user decides the disagreements.

## Select a configuration

This roster is for a Claude Fable 5.2 or Claude Opus 5.5 main agent; your system prompt states your model ID. If you are another model, tell the user this skill has no roster for you before delegating. Your roster is this table plus the rows of every delegate add-on skill the user loaded in this session.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| Agent tool `opus` | `high` | Merge-bound code too large for your context; write smaller merge-bound code yourself. Mechanical edits: renames, format conversion, boilerplate, tests that follow examples. |
| Agent tool `fable`, only when you are Opus | `medium` | Advisor: design discussion and second opinions. Do not send it implementation work. |

## Run

Save each brief and output in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/` (create it) as `<YYYYMMDD-HHMMSS>-<model>.{brief,out}.md`. Use `run_in_background` for long runs.

Agent tool: `subagent_type: general-purpose`, `model` and `effort` from the table. Tell the worker to write its report to `<out>`, and an advisor not to edit other files.

## Brief and integrate

Give each worker its objective, necessary context without your preferred answer, write scope, deliverable, and an acceptance check it can run itself (test, build, or script). Require it to state at the top any tool failure, incomplete work, or change of method, and to say "unknown" rather than invent sources, numbers, or dates.

Run write-capable workers without asking the user. Read-only workers may run in parallel. While a writer runs, do not edit its workspace; give parallel writers separate git worktrees (Agent `isolation: "worktree"`). For a batch of similar briefs, run and check one before the rest, and stop sending at the first quota error: finish the rest yourself or tell the user when the quota resets. When a worker is unavailable (quota, login, or tool error), tell the user once and continue without it.

Discard conclusions behind a failure notice. Check only the review points you adopt; verify implementations by diff and the acceptance check. When two workers disagree, report the disagreement instead of picking or blending. For insufficient results, first make sure the worker could run the acceptance check, then clarify the brief. Use only the efforts in the roster; when a clearer brief does not fix it, take over.

After integrating, append one line per delegation or batch to `outcomes.md` in the log directory: time, your model, worker, what you adopted or rejected, acceptance result.
