---
name: delegate
description: Delegate work to subagents when it saves context or improves quality — large merge-bound implementation, mechanical edits, or when the user says they are away.
---

Delegate only when checking the result costs less than doing the work. Do not delegate evidence-backed research reports, or a chain of dependent steps that fits in your context. Treat every result as unverified.

## Roster

This roster is for a Claude Fable 5.2 or Claude Opus 5.6 main agent. If you are another model, tell the user this skill has no roster for you before delegating.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| Agent tool `opus` | `high` | Merge-bound code too large for your context; when you are Fable, also meticulous, verifiable work where a missed detail is costly. Write other merge-bound code yourself. State the scope limit in the brief: Opus tends to widen the scope. |
| Agent tool `sonnet` | `high` | Mechanical edits: renames, format conversion, boilerplate, tests that follow examples. Bulk text or data passes. Code that will not be merged: repro scripts, data scripts, one-off tools. Only when a test, build, or script can check the result. |

## Advisors

With no Advisor row, skip this section. Ask advisors in parallel and read-only. Do not send an advisor implementation work unless another row lists it for that.

Before building from a new design (a new project, feature, or redesign; not small changes), ask every advisor. Report adopted points and disagreements to the user, and build only after the user decides the disagreements (in away mode, you decide them).

## Away mode

Off by default. It starts only when the user says they are away or going to sleep, and ends with their next message.

While it is on, do not stop for the user: keep going until the task is done. Put each question you would have asked them to every advisor, weigh the answers against what the user has told you and the evidence you have, and decide as the user most likely would; where advisors or workers disagree, the choice is yours. With no advisor reachable, decide alone. Leave for the user only a step that cannot be undone or that needs something only they have, such as a sign-in, and do the rest. In your final report, list each decision made for the user: the question, each advisor's position, your choice and why.

## Run

Save each brief and output in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/` (create it) as `<YYYYMMDD-HHMMSS>-<model>.{brief,out}.md`; if a file with that stem exists, append `-2`, `-3` to the stem.

Agent tool: `subagent_type: general-purpose`, `model` and `effort` from the table. Tell the worker to write its report to `<out>`, and an advisor not to edit other files.

## Brief and integrate

Give each worker its objective, necessary context without your preferred answer, write scope, deliverable, and an acceptance check it can run itself (test, build, or script). Require it to state at the top any tool failure, incomplete work, or change of method, and to say "unknown" rather than invent sources, numbers, or dates.

Run write-capable workers without asking the user. While a writer runs, do not edit its workspace; give parallel writers separate git worktrees (Agent `isolation: "worktree"`). For a batch of similar briefs, run and check one before the rest. When a worker is unavailable (quota, login, or tool error), stop sending to it, tell the user once, and continue without it.

Discard conclusions behind a failure notice. Check only the review points you adopt; verify implementations by diff and the acceptance check. When two workers' findings disagree, report the disagreement instead of picking or blending, unless away mode is on. For insufficient results, first make sure the worker could run the acceptance check, then clarify the brief. Use only the efforts in the roster; when a clearer brief does not fix it, take over.

After integrating, append one line per delegation or batch to `outcomes.md` in the log directory: time, your model, worker, what you adopted or rejected, acceptance result.
