---
name: advisor-claude
description: Add a Claude advisor (Fable for an Opus main agent, Opus for a Fable one) to the delegate skill's roster for this session.
disable-model-invocation: true
---

Load the delegate skill if you have not, and add the row for your model to its roster.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| Agent tool `fable`, only when you are Opus | `medium` | Advisor. Also a way out when you are stuck, alternative solutions, and a ship-or-iterate verdict on code that is already good enough. |
| Agent tool `opus`, only when you are Fable | `high` | Advisor. Also a check for details your plan or result may have missed. |
