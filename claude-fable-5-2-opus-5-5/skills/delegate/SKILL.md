---
name: delegate
description: Delegate work to subagents when it saves context or improves quality — large merge-bound implementation, mechanical edits.
---

Delegate only when checking the result costs less than doing the work. Do not delegate evidence-backed research reports, or a chain of dependent steps that fits in your context. Treat every result as unverified.

## Roster

This roster is for a Claude Fable 5.2 or Claude Opus 5.5 main agent. If you are another model, tell the user this skill has no roster for you before delegating.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| Agent tool `opus` | `high` | Merge-bound code too large for your context; write smaller merge-bound code yourself. |
| Agent tool `haiku` | `xhigh` | Mechanical edits: renames, format conversion, boilerplate, tests that follow examples. Bulk text or data passes. Only when the brief gives every input and a script checks the result. |

## Advisors

Advisors are rows the user adds as advisors, to keep the task moving while they are away. With none, or none reachable, skip this section and ask the user as usual.

- Before building from a new design (a new project, feature, or redesign; not small changes), and whenever you would otherwise stop to ask the user, ask every advisor instead, in parallel and read-only: the question, the options, and the context, without your preferred answer.
- Weigh the answers against what the user has told you and the evidence you have, decide as the user most likely would, and continue. Where advisors disagree, the choice is yours.
- Advisors cannot give the user's permission or facts only the user has. For a destructive or hard-to-reverse action, a new cost, a push or publish the user has not allowed, or a missing credential: finish everything that does not depend on it and leave it for the user.
- In your final report, list each decision made this way: the question, each advisor's position, your choice and why.
- Do not send an advisor implementation work unless another row lists it for that.

## Run

Save each brief and output in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/` (create it) as `<YYYYMMDD-HHMMSS>-<model>.{brief,out}.md`.

Agent tool: `subagent_type: general-purpose`, `model` and `effort` from the table. Tell the worker to write its report to `<out>`, and an advisor not to edit other files.

## Brief and integrate

Give each worker its objective, necessary context without your preferred answer, write scope, deliverable, and an acceptance check it can run itself (test, build, or script). Require it to state at the top any tool failure, incomplete work, or change of method, and to say "unknown" rather than invent sources, numbers, or dates.

Run write-capable workers without asking the user. While a writer runs, do not edit its workspace; give parallel writers separate git worktrees (Agent `isolation: "worktree"`). For a batch of similar briefs, run and check one before the rest. When a worker is unavailable (quota, login, or tool error), stop sending to it, tell the user once, and continue without it.

Discard conclusions behind a failure notice. Check only the review points you adopt; verify implementations by diff and the acceptance check. When two workers' findings disagree, report the disagreement instead of picking or blending. For insufficient results, first make sure the worker could run the acceptance check, then clarify the brief. Use only the efforts in the roster; when a clearer brief does not fix it, take over.

After integrating, append one line per delegation or batch to `outcomes.md` in the log directory: time, your model, worker, what you adopted or rejected, acceptance result.
