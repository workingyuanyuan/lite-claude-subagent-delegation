---
name: advisor-claude
description: Add a Claude advisor (Fable for an Opus main agent, Opus for a Fable one) to the delegate skill's roster for this session.
disable-model-invocation: true
---

Load the delegate skill if you have not, and add the row for your model to its roster.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| Agent tool `fable`, only when you are Opus | `medium` | Advisor. |
| Agent tool `opus`, only when you are Fable | `high` | Advisor. |
